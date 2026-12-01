# 仕組み

基盤の中で何が起きているかを、使う人の目で説明する。

## 1. 全体の形

```mermaid
flowchart TB
  admin["基盤の管理者のローカル<br/>make deploy"] -- "イメージ" --> reg[("OCIR<br/>イメージ")]
  admin -- "Run Command" --> afp
  gh["GitHub<br/>（自動のデプロイを使うとき）"] -- "release への push" --> devops["OCI DevOps"]
  devops -- "Run Command" --> afp
  user["ブラウザ"] -- "app-a.afp.example.com を引く" --> dns["OCI DNS<br/>基盤のゾーン"]
  user -- "HTTPS" --> nlb["ロードバランサー（NLB）<br/>TCP をそのまま通す"]
  nlb --> caddy
  subgraph vm["VM（公開 IP なし）"]
    afp["afp"]
    caddy["Caddy<br/>証明書・振り分け"]
    a["app-a のコンテナ"]
    b["app-b のコンテナ"]
    caddy --> a & b
  end
  reg -. pull .-> afp
  os[("Object Storage<br/>bucket-afp-deploy")] -. "一覧・今のバージョン" .-> afp
  afp -- "DB のダンプ" --> dumps[("Object Storage<br/>bucket-afp-dumps")]
  a & b -. "標準出力のログ<br/>（VM のエージェントが送る）" .-> lg[("OCI Logging<br/>log-afp-apps")]
  vault["OCI Vault<br/>シークレット"] -. 読む .-> afp
  a & b --> db[("MySQL HeatWave<br/>プロジェクトごとの DB とユーザ")]
```

- **VM の外のもの**（ネットワーク・DB・バケット・シークレット・DNS のレコード・パイプラインなど）は、基盤の管理者が Terraform でまとめて作る。
- **VM の中のこと**（DB のユーザの作成・入口の設定・コンテナの起動と入れ替え）は、VM の上の `afp` コマンドが受け持つ。

## 2. コンポーネント

コンポーネントの意味は [Home](Home) の用語。使うときに知っておくとよいことだけを書く。

- **Run Command**: VM のエージェントが約 4 分ごとにコマンドを取りに来るので、送ってから始まるまで最大約 5 分かかる。デプロイ・ロールバック・バックアップ・`make platform` は、どれもこれで VM に届く。
- **VM の権限**: VM そのものに OCI の権限（インスタンス・プリンシパル）を与えてあり、VM はそれで Vault・バケット・OCIR・OCI Logging・OCI Monitoring を使う。鍵やパスワードを VM に置かずに済む。
- **Resource Manager**: Terraform を OCI の側で実行し、作ったリソースの記録（state）を預かる。ローカルに state を置かない。
- **ロードバランサー（NLB）**: 外からの入口。HTTP と HTTPS を、そのまま VM の Caddy に通す。証明書は Caddy が持つ。Caddy には、利用者の IP がそのまま届く（NLB は送信元を書き換えない）。アプリへの接続の相手は Caddy なので、アプリは利用者の IP を `X-Forwarded-For` で受ける（[プロジェクトをデプロイする](Project-Owner-Guide) の §4）。VM そのものは外から届かない場所（プライベートなネットワーク）にある。
- **OCI DNS**: 基盤のゾーンに、プロジェクトごとの A レコード（`<名前>.<ゾーン>` → ロードバランサーの公開 IP）を `make apply` が作る。IP が変わっても、`make apply` がレコードを直す。ゾーンは、親のドメインの DNS から一度だけ委任してある（[基盤を立てる](Admin-Setup) の §3.1）。
- **OCI DevOps と通知**: 自動のデプロイを使うプロジェクトだけに、パイプラインを作る。ビルドとデプロイの成否と、週 1 回のダンプの失敗・基盤の監視のアラーム（§6）は、OCI Notifications が基盤の通知先（トピック `topic-afp-devops`。`notification_email` のアドレス）にメールする。

## 3. デプロイ

デプロイの始め方は 2 つある。VM の上で起きることは同じ。

| | ローカルからのデプロイ | 自動のデプロイ（任意） |
|---|---|---|
| 始める人 | 基盤の管理者だけ（`make deploy`。OCI の権限が要る。[Home](Home) の「同じ人が両方を担う前提」） | プロジェクトの管理者（`release` への push。OCI のアカウントは要らない） |
| 要るもの | ローカルのプロジェクトのディレクトリ（git でなくてよい） | GitHub のリポジトリと `build_spec.yaml` |
| バージョン名 | UTC の時刻（`TAG=` で指定もできる） | `release` の先頭のコミットの `v` で始まるタグ |
| イメージのビルド | ローカルで、VM の CPU の種類向けに | VM の上で |

### 3.1 ローカルからのデプロイ

```mermaid
sequenceDiagram
  autonumber
  actor A as 基盤の管理者
  participant R as OCIR
  participant OS as bucket-afp-deploy
  participant VM as VM の afp
  participant DU as bucket-afp-dumps
  A->>A: make deploy PROJECT=app-a DIR=<ディレクトリ>
  A->>A: バージョン名（UTC の時刻か TAG=）を決め、イメージをビルド
  A->>R: イメージを push
  A->>OS: compose.afp.yaml を releases/app-a/<バージョン>/ に置く
  A->>VM: Run Command で afp deploy app-a <バージョン>
  VM->>DU: DB のダンプ（デプロイの直前）
  VM->>VM: コンテナを入れ替えて起動する
  VM-->>A: 成否（起動できたか。healthcheck を書いたものは healthy か）
```

### 3.2 自動のデプロイ

```mermaid
sequenceDiagram
  autonumber
  actor Dev as プロジェクトの管理者
  participant GH as GitHub
  participant B as DevOps のビルド
  participant OS as bucket-afp-deploy
  participant D as DevOps のデプロイ
  participant VM as VM の afp
  participant R as OCIR
  participant DU as bucket-afp-dumps
  Dev->>GH: git push --atomic origin HEAD:release v1.2.3
  GH->>B: webhook（release への push の通知）
  B->>B: build_spec.yaml の自分の手順（テストなど）
  B->>OS: そのバージョンのソースと compose.afp.yaml を releases/app-a/v1.2.3/ に置く
  B->>D: バージョン名（v1.2.3）を渡す
  D->>VM: Run Command で afp deploy app-a v1.2.3
  VM->>OS: ソースを取る
  VM->>VM: イメージを VM の CPU 向けにビルド
  VM->>R: イメージを push
  VM->>DU: DB のダンプ（デプロイの直前）
  VM->>VM: コンテナを入れ替えて起動する
  D-->>Dev: 成否のメール（基盤の通知先へ）
```

- ビルドが VM の上なのは、DevOps のビルドの実行環境が x86_64 だけで、VM が arm64 のことがあるため。
- ビルドに失敗したときは、VM の上は何も変わらない。

### 3.3 どちらにも共通のこと

- **`healthcheck` を書いたコンテナは healthy になるまで待ち（最大 5 分）、書いていないコンテナは起動できたら、デプロイは成功**（`docker compose up --wait`）。待つのはデプロイのときだけで、VM の再起動のあとの起動では待たない（ただし、`depends_on` に `condition: service_healthy` を書いたサービスは、Docker Compose が相手の healthy を待ってから起動する）。起動できない・unhealthy・時間切れなら失敗として知らせるだけで、前のバージョンには戻さない（新しいバージョンのまま残り、今のバージョンとして記録される。`make rollback` で、失敗する前のバージョンに戻る）。戻すかは人が決める（[プロジェクトをデプロイする](Project-Owner-Guide) の §8）。
- VM の上の操作（デプロイ・ロールバック・バックアップなど）は 1 つずつ行う。後のものは、前のものが終わるのを待つ。
- 前のバージョンへのロールバックと、VM を作り直したあとの起動では、ビルドし直さず OCIR からイメージを取る。

## 4. 値とシークレットの渡し方

```mermaid
flowchart LR
  tf["Terraform<br/>（make apply）"] -->|"プロジェクトの一覧（afp.json）"| os[("bucket-afp-deploy")]
  tf -->|"DB のパスワード・generate の値"| vault[("Vault")]
  human["基盤の管理者"] -->|"手で作るシークレット（secrets）"| vault
  os --> afp["VM の afp"]
  vault --> afp
  afp -->|"docker compose の変数<br/>AFP_* とシークレット"| compose["compose.afp.yaml の ${変数}"]
  compose -->|"environment: に書いたものだけ"| app["コンテナ"]
```

- 秘密でない設定値（`env`）は、プロジェクトの一覧（`afp.json`）に入って VM に届く。秘密の値は Vault から VM が読む。
- 値はファイルに書き出さず、`docker compose` を起動するプロセスの環境変数として渡す。
- コンテナから VM のメタデータ（`169.254.169.254`）へは届かないようにしてある。1 つのアプリが破られても、VM の権限で全プロジェクトのシークレットを読まれないようにするため。

## 5. 状態の保存先

VM の中には、失って困るものを置かない。

| 状態 | 保存先 |
|---|---|
| アプリのデータ | MySQL HeatWave |
| シークレット | OCI Vault |
| どのプロジェクトをどのドメインで動かすか | `bucket-afp-deploy` の `afp.json`（Terraform が書く） |
| 各プロジェクトの今のバージョンと前のバージョン | `bucket-afp-deploy` の `state/`（デプロイのたびに、コンテナを起動する前に `afp` が書く） |
| リリースのファイル | `bucket-afp-deploy` の `releases/<プロジェクト>/<バージョン>/` |
| DB のダンプ | `bucket-afp-dumps` の `<プロジェクト>/`（28 日で消える） |
| イメージ | OCIR |
| 基盤のコード | `bucket-afp-deploy` の `platform.tar.gz`（管理者のローカルのコードを、`make platform` がそのまま置く）。VM と自動のデプロイのビルドは、ここから取る |
| HTTPS の証明書 | VM の中。消えたら Caddy が取り直す |
| ログ | `afp` の操作のログは `bucket-afp-logs`（28 日で消える）。コンテナのログは OCI Logging の `log-afp-apps`（30 日）。VM の中にも少しだけ残る（消えてよい） |

VM が消えたときは、作り直すだけで戻る。新しい VM は、起動スクリプトで基盤のコードを取り、`bucket-afp-deploy` のプロジェクトの一覧と今のバージョンを読み、各プロジェクトのイメージを OCIR から取って起動する。外から見える IP はロードバランサーのものなので、VM を作り直しても変わらない。本体のスタックごと作り直して IP が変わったときも、`make apply` が DNS のレコードを新しい IP に向ける。

## 6. バックアップとログ

```mermaid
flowchart LR
  t["afp-backup.timer<br/>毎週月曜 3:00（日本時間）"] --> backup["afp backup<br/>全プロジェクトの DB"]
  backup -- "ダンプ" --> dumps[("bucket-afp-dumps<br/>28 日で消える")]
  backup -- "操作のログ" --> logs[("bucket-afp-logs<br/>28 日で消える")]
  backup -- "成功 1・失敗 0" --> mon["OCI Monitoring<br/>alarm-afp-backup"]
  mon -- "0 のとき" --> mail["メール<br/>（topic-afp-devops）"]
  apps["各プロジェクトのコンテナ<br/>標準出力・標準エラー"] --> agent["VM のエージェント"]
  agent --> lg[("OCI Logging<br/>log-afp-apps（30 日）")]
```

- **DB のダンプ**: VM の `afp-backup.timer` が、週 1 回（日本時間の毎週月曜 3:00。日曜 18:00 UTC）、全プロジェクトの DB のダンプを `bucket-afp-dumps` に取る。ダンプは 28 日で自動で消えるので、週 1 回の分が 4 世代残る。デプロイの直前のダンプと手で取ったダンプも、同じバケットに置かれ、28 日で消える。HeatWave の自動のバックアップは 1 日分しか残らないので、それより前に戻すときはこのダンプを使う。
  - VM が止まっていて時刻を過ぎたときは、VM が動き出したときに取る。
  - 1 つのプロジェクトで失敗しても、残りのプロジェクトのダンプは取る。
  - 結果（成功で 1、失敗で 0）を OCI Monitoring に送る。0 のとき、アラーム `alarm-afp-backup` が基盤の通知先にメールする。
  - timer が動かなかったとき（VM が止まったままなど）は、何も送られないので、メールも来ない。
- **`afp` の操作のログ**: デプロイ・ロールバック・バックアップなど、`afp` の操作 1 回ごとに 1 つのファイルを `bucket-afp-logs` に置く。28 日で自動で消える。
- **アプリのログ**: VM のエージェント（Oracle Cloud Agent）が、全プロジェクトのコンテナの標準出力と標準エラー（Docker のログのファイル）を読み、OCI Logging のログ `log-afp-apps`（ロググループ `loggroup-afp-apps`）に送る。30 日残る。
  - 全プロジェクトの分が 1 つのログに混ざる。各行には、どのプロジェクトのどのサービスかを示す compose のラベル（`com.docker.compose.project`・`com.docker.compose.service`）が付く。
  - アプリがファイルに書いたログは送られない。
- **基盤の監視**: OCI Monitoring のアラームが、次のときに基盤の通知先にメールする。各アプリが正しく答えるかは、各プロジェクトが自分で監視する。
  - 外からアプリに届かない：NLB が 80・443 番にしているヘルスチェックが、5 分続けて失敗した（VM が止まった、Caddy が落ちた）。TCP でつながるかだけを見るので、アプリが 502 を返しても分からない。
  - DB が答えない：VM の `afp-check-db.timer` が 1 時間ごとに `afp check-db` を動かし、DB に `SELECT 1` を送る。答えたら 1、答えなければ 0 を送る。
  - VM のメモリ：Oracle Cloud Agent が送るメモリの使用率が、5 分の平均で 90% を超え、5 分続いた。
  - VM のディスク：`afp-check-disk.timer` が 1 時間ごとに `afp check-disk` を動かし、`/` の使用率を送る。90% を超えた。
