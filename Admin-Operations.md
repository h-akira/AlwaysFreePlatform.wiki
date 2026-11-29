# 基盤の運用（基盤の管理者向け）

基盤を立てたあとの作業。立て方は [基盤を立てる](Admin-Setup)。基盤の管理者とプロジェクトの管理者は、ほぼ同じ人であることを前提にしている（[Home](Home) の「同じ人が両方を担う前提」）。

## 1. `make` の一覧

設定のリポジトリの `platform/` の中で実行する。一覧は `make help` でも出る。

| `make` | すること |
|---|---|
| `make plan` / `make apply` | 本体のスタックの plan と apply。apply は、GitHub のトリガーを設定に合わせ、VM に起動スクリプトを送るところまで |
| `make destroy` | 本体のスタックのリソースをすべて消す（§11） |
| `make outputs` | 本体のスタックの出力（各プロジェクトのドメイン・VM の IP・バケットの名前（`bucket`・`dumps_bucket`・`logs_bucket`）・シークレットの OCID など） |
| `make base-plan` / `make base-apply` / `make base-outputs` | base のスタック（コンパートメント・Vault とそのキー・DNS のゾーン） |
| `make platform` | VM の基盤のコードを、ローカルのコード（そのまま）に入れ替える（終わるまで待つ） |
| `make deploy PROJECT=<名前> DIR=<ディレクトリ> [TAG=<バージョン名>]` | ローカルでビルドしてデプロイする（終わるまで待つ）。バージョン名は、省くと UTC の時刻 |
| `make rollback PROJECT=<名前>` | 前のバージョンをもう一度デプロイする（DB は戻らない） |
| `make backup [PROJECT=<名前>]` | DB のダンプを `bucket-afp-dumps` に取る。`PROJECT` を省くと全プロジェクト（週 1 回のダンプと同じ） |
| `make command-result ID=<ID>` | 待たずに送った Run Command の結果を、終わるまで待って表示する |
| `make db-tunnel` | Bastion を通して、ローカルから DB へのトンネルを開く |
| `make ssh [CMD='...']` | Bastion を通して VM に ssh で入る。`CMD` で 1 つのコマンドだけ実行する |
| `make lint` / `make test` など | 基盤のコードを直すときの検査とテスト（`make help` を見る） |

- VM で何かをする `make`（`platform`・`deploy`・`rollback`・`backup`）は、Run Command を使うので、短い操作でも始まるまで数分かかる（[仕組み](How-It-Works) の §2）。
- VM の上の操作は 1 つずつ行う。ほかの操作が動いていれば、終わるのを最大 15 分待つ。
- `deploy`・`rollback`・`backup` が失敗したときは、その操作のログ（`bucket-afp-logs`）の終わりを表示する。

## 2. プロジェクトを足す・変える・外す

プロジェクトの項目（[プロジェクトをデプロイする](Project-Owner-Guide) の §2）を決め、`terraform.tfvars.json` の `projects` を直して `make plan`・`make apply`。

`make apply` で、DNS のレコード・DB とユーザ・シークレット・入口の振り分け・（`repository` があれば）パイプラインとトリガーがそろう。何度実行しても同じ結果になる。

### 足すとき

1. `projects` に 1 項目足し、`make plan`。plan の終わり（足す・変える・消すリソースの一覧）を読む。例は `app-a` を足すとき。
   - 足されるもの: `oci_dns_rrset.project["app-a"]`・`module.secrets.random_password.project_db["app-a"]`・`module.secrets.random_id.project["app-a"]`・`module.secrets.oci_vault_secret.project["app-a"]`。`generate` があれば、名前ごとに `module.secrets.random_password.generated["app-a/<名前>"]`。`repository` があれば、`module.devops` の DevOps のパイプラインとステージの 6 つ（名前に `["app-a"]` が付く）。
   - 変わるもの: `module.storage.oci_objectstorage_object.afp_json`（プロジェクトの一覧のファイル。作り直しになる）と、それに続く `module.vm.terraform_data.ready`。
   - **止めるもの**: VM（`oci_core_instance`）・DB システム（`oci_mysql_mysql_db_system`）・ほかのプロジェクトの `["<名前>"]` のリソースに、作り直し（`must be replaced`）か削除（`destroy`）が出たとき。apply せずに、`terraform.tfvars.json` を見直す。
2. `make apply`。
   - 終わりに表示される起動スクリプトの ID で `make command-result ID=<ID>` を実行し、成功して、結果の `projects: ...` に足したプロジェクトが入っていることを確かめる。プロジェクトの DB とユーザ・入口の振り分けは、この起動スクリプトが作る。終わる前にデプロイすると、DB に入れない。
   - `repository` があれば、webhook の値が表示される（[基盤を立てる](Admin-Setup) の §3.6）。
3. 外部のサービスの API キーなどの秘密の値があれば、先に Vault に手で作り、OCID を `secrets` に書いておく（[基盤を立てる](Admin-Setup) の §3.5）。
4. ドメイン（`make outputs` の `domains`）と、443 番を公開しているかを知らせる。
5. 2 の起動スクリプトが終わってから、最初のバージョンをデプロイする（§3。自動のデプロイなら `release` に push する）。

### 変えるとき

| 変えること | すること |
|---|---|
| ドメイン | 名前から決まる（`<名前>.<dns_zone>`）ので、ドメインだけは変えられない。名前を変えるのは、別のプロジェクトとして足して移すのと同じ（DB とシークレットも新しくなる） |
| ポート | 直して `make apply`。apply が VM に送る起動スクリプトが入口の設定を書き直し、数分のうちに振り分けが変わる（終わりを待つなら `make command-result ID=<ID>`）。アプリの待ち受けのポートを変えたバージョンのデプロイと、時を合わせる |
| シークレットを足す・消す | 直して `make apply`。新しい値は、そのプロジェクトの次のデプロイから届く |
| 自動のデプロイを始める | `repository` を足して `make apply`。GitHub のトークンの対象にそのリポジトリを足し（トークンを編集する。値は変わらない）、webhook を登録する（[基盤を立てる](Admin-Setup) の §3.6） |
| 自動のデプロイをやめる | `repository` を外して `make apply`。パイプラインとトリガーが消える。GitHub の側の webhook を消し、トークンの対象からリポジトリを外す |

### 外すとき

- `projects` から消して `make apply`。VM の上のコンテナは止まり、DNS のレコード・入口の振り分け・シークレット・パイプラインは消える。
- **DB とユーザは消えない**。要らなければ、`make db-tunnel` で入って `DROP DATABASE`・`DROP USER` する。
- OCIR のイメージ（`repo-afp-<プロジェクト>/<サービス>`）も消えない。要らなければコンソールで消す。
- 自動のデプロイを使っていたなら、webhook を消し、トークンの対象からリポジトリを外す。

## 3. ローカルからデプロイする

```sh
make deploy PROJECT=app-a DIR=../app-a              # version name: the UTC time, e.g. 20261124T012345Z
make deploy PROJECT=app-a DIR=../app-a TAG=v1.2.3   # version name: v1.2.3
```

- `DIR` は、`compose.afp.yaml` のあるプロジェクトのディレクトリ（`platform/` からの相対パスか、絶対パス）。設定のディレクトリに並べて置いていれば `../<プロジェクト>`（[基盤を立てる](Admin-Setup) の §2）。中身をそのまま使う。git のリポジトリでなくてよく、コミットしていない変更があってもよい。
- バージョン名は、`TAG=` を省くと UTC の時刻（`YYYYMMDDTHHMMSSZ`）。`TAG=` で付ければその名前。使える文字は英数字と `_`・`.`・`-`（先頭は英数字か `_`。128 文字まで）。前に出した名前を付けると、上書きする。
- `build:` のあるサービスを、VM の CPU の種類（`make outputs` の `vm_arch`）向けにローカルでビルドし、OCIR に push し、`compose.afp.yaml` をバケットに置いてから、VM で `afp deploy` を実行させる。
- ローカルと VM の CPU の種類が違うと、エミュレーションでビルドするので遅い。
- 自動のデプロイを使うプロジェクトでも使える（DevOps が使えないときなど）。

## 4. 戻す

```sh
make rollback PROJECT=app-a
```

- 振る舞いは [プロジェクトをデプロイする](Project-Owner-Guide) の §8。DB も戻すなら §5.2。

## 5. バックアップと復元

### 5.1 バックアップ

| 種類 | いつ | 保存先 | 残る期間 |
|---|---|---|---|
| HeatWave の自動のバックアップ | 毎日（OCI が取る） | DB システムの中 | 1 日分だけ（Always Free では変えられない） |
| 週 1 回のダンプ | 日本時間の毎週月曜 3:00（日曜 18:00 UTC）。VM の `afp-backup.timer` が全プロジェクトの分を取る | `bucket-afp-dumps` の `<プロジェクト>/<UTC の時刻>.sql.gz` | 28 日（4 世代） |
| デプロイの直前のダンプ | デプロイのたび（`make rollback` も含む） | `bucket-afp-dumps` の `<プロジェクト>/<UTC の時刻>-before-<バージョン>.sql.gz` | 28 日 |
| 手で取るダンプ | `make backup [PROJECT=<名前>]` | `bucket-afp-dumps` の `<プロジェクト>/<UTC の時刻>.sql.gz` | 28 日 |

- ダンプは、プロジェクトのデータベースごとの `mysqldump`（テーブル・データと、MySQL のルーチンとトリガー）を gzip したもの。
- `bucket-afp-dumps` と `bucket-afp-logs` の中身は、置いてから 28 日で自動で消える（ライフサイクル・ポリシー）。28 日より長く残したいダンプは、ローカルに取っておく。
- 週 1 回のダンプは、1 つのプロジェクトで失敗しても残りのプロジェクトの分を取る。失敗したときはメールが届く（§9）。VM が止まっていて時刻を過ぎたときは、VM が動き出したときに取る。
- **`make destroy` はバケットを空にするので、ダンプもすべて消える**。残すものは先にローカルに取る。

```sh
oci os object list -bn bucket-afp-dumps --prefix app-a/ --query 'data[].name'
oci os object get -bn bucket-afp-dumps --name app-a/20261122T010203Z.sql.gz --file app-a.sql.gz
```

### 5.2 復元

戻すかどうかと、どの時点に戻すかは、そのプロジェクトの都合で決める。決まったダンプを、DB へのトンネルを通してリストアする。

1. 戻すダンプをローカルに取る（§5.1 の `oci os object list` で名前を探し、`oci os object get` で取る）。
2. 要れば、今の DB も残しておく（あとで戻し直せるように）: `make backup PROJECT=app-a`。
3. DB へのトンネルを開く（開いたままにする）: `make db-tunnel`。接続のコマンドが表示される。
4. 別のターミナルで、表示された接続のコマンドの前に `gunzip -c app-a.sql.gz |` を付けて実行する。ダンプに `USE <データベース>` が入っているので、データベースの名前は指定しない。

- ダンプにあるテーブルを、消して作り直す（ダンプのあとで足したテーブルは残る）。アプリは動いたまま。
- 戻すのは DB だけで、イメージのバージョンは変わらない。バージョンも戻すなら `make rollback`。

## 6. 基盤のコードを入れ替える

ローカルの `platform/` のコードを新しくしたら（取ってきた・直した）、そのまま実行する。コミットもタグも要らない。

```sh
make plan            # when terraform/ changed; read the plan
make apply
make platform
```

- `make platform` で、VM がローカルのコードに入れ替わり、入口とプロジェクトの状態を設定に合わせる。表示されるハッシュ（`platform.tar.gz: <12 桁>`）が、VM で動いているコードの識別子になる。
- 動いているプロジェクトのコンテナは、入れ替えで止まらない。
- 自動のデプロイのビルドも、VM と同じコード（`bucket-afp-deploy` の `platform.tar.gz`）を使う。
- VM の起動スクリプト（`terraform/modules/compute/afp-bootstrap.sh`）を変えたときは、VM を作り直したときに入る（§11.1）。

## 7. DB に入る

```sh
make db-tunnel
```

- Bastion のセッションを作り、ローカルの `127.0.0.1:13306` から DB に届くトンネルを開いたままにする（Ctrl-C で閉じる）。
- 接続のコマンド（DB の管理者のパスワードを Vault から読む形）が表示される。別のターミナルで実行する。
- プロジェクトのユーザで入るときは、パスワードがプロジェクトのシークレット `secret-afp-<プロジェクト>-<サフィックス>`（JSON）の `AFP_DB_PASSWORD` にある。

  ```sh
  ID=$(oci os object get -bn bucket-afp-deploy --name afp.json --file - \
    | python3 -c 'import json, sys; print([p["secret_id"] for p in json.load(sys.stdin)["projects"] if p["name"] == "app-a"][0])')
  oci secrets secret-bundle get --secret-id "$ID" --query 'data."secret-bundle-content".content' --raw-output \
    | base64 -d | python3 -c 'import json, sys; print(json.load(sys.stdin)["AFP_DB_PASSWORD"])'
  ```
- ローカルのポートは `AFP_DB_LOCAL_PORT`、セッションの長さは `AFP_SESSION_TTL`（秒）で変えられる。

## 8. VM に入る

保守のときだけ使う。デプロイなどの操作に ssh は要らない。

```sh
make ssh
make ssh CMD='sudo docker ps'
make ssh CMD='sudo docker compose -p app-a logs --tail 200'
make ssh CMD='sudo journalctl -u afp-bootstrap --no-pager -n 100'
```

- 22 番は外に開いていない。Bastion のセッションを作って入り、出るときに消す。
- SSH 鍵は、そのたびに使い捨てのものを作り、終わったら消す。自分の SSH 鍵を用意しなくてよい。入れるかどうかは、OCI の権限（Bastion のセッションを作れるか）で決まる。
- VM を作り直すとホストキーが変わるが、そのままで入れる。

## 9. ログと通知

| ログ | 場所 |
|---|---|
| `afp` の操作（デプロイ・ロールバック・バックアップなど） | バケット `bucket-afp-logs` の `<UTC の時刻>-<操作>[-<プロジェクト>].log`（28 日で消える） |
| アプリ（コンテナの標準出力と標準エラー） | OCI Logging のログ `log-afp-apps`（ロググループ `loggroup-afp-apps`。30 日）。全プロジェクトの分が混ざる。VM の中にも少しだけ残る（`make ssh CMD='sudo docker compose -p <プロジェクト> logs'`。VM を作り直すと消える） |
| 自動のデプロイのビルドとデプロイ | OCI のコンソールの **Developer Services → DevOps → プロジェクト `devops-afp-main`** の各パイプラインの履歴。ログは Logging のログ `log-afp-devops`（30 日） |
| VM の起動スクリプト | VM の中（`make ssh CMD='sudo journalctl -u afp-bootstrap'`） |

`afp` の操作のログを見る:

```sh
oci os object list -bn bucket-afp-logs --query 'data[].name'
oci os object get -bn bucket-afp-logs --name <名前>.log --file -
```

### 9.1 アプリのログを見る

- **コンソール**: ナビゲーション・メニューの **Observability & Management** → **Logging** の **Search**。**Selected logs** でコンパートメント `compartment-afp-main`・ロググループ `loggroup-afp-apps`・ログ `log-afp-apps` を選び、時間の範囲を選ぶ。一度に検索できるのは 14 日の範囲まで。
- 各行の `data` には、次の項目が入る。
  - `msg`: コンテナが出した 1 行。
  - `stream`: `stdout` か `stderr`。
  - `attrs.com.docker.compose.project`: プロジェクトの名前。
  - `attrs.com.docker.compose.service`: サービスの名前。
  - `tailed_path`: VM の中のログのファイル。
  - 行の時刻は、コンテナがその行を出した時刻。
- 1 つのプロジェクトに絞るには、プロジェクトの名前の項目で絞る: `where data."attrs.com.docker.compose.project" = 'app-a'`。
  - 項目の名前に点が入っているので、二重引用符で囲む。一重引用符で囲むと構文エラーになり、囲まないと 1 件も当たらない。
- **CLI**: `oci logging-search search-logs` で検索できる。`--search-query`・`--time-start`・`--time-end`（RFC 3339。例: `2026-11-26T00:00:00Z`）が要る。検索の範囲は、クエリの中に `search "<コンパートメントの OCID>/<ロググループの OCID>/<ログの OCID>"` の形で書く（名前でもよい）。

  ```sh
  oci logging-search search-logs \
    --search-query 'search "ocid1.compartment.oc1..xxxx/ocid1.loggroup.oc1..xxxx/ocid1.log.oc1..xxxx" | sort by datetime desc' \
    --time-start 2026-11-26T00:00:00Z --time-end 2026-11-26T12:00:00Z --limit 50
  ```

  プロジェクトで絞るときは、クエリの中に一重引用符と二重引用符の両方が入るので、全体を二重引用符で囲み、中の二重引用符を `\"` にする:

  ```sh
  oci logging-search search-logs \
    --search-query "search \"ocid1.compartment.oc1..xxxx/ocid1.loggroup.oc1..xxxx/ocid1.log.oc1..xxxx\" | where data.\"attrs.com.docker.compose.project\" = 'app-a' | sort by datetime desc" \
    --time-start 2026-11-26T00:00:00Z --time-end 2026-11-26T12:00:00Z --limit 50
  ```

- コンテナのラベルは、`afp install`（`make platform` と VM の起動のときに動く）が Docker の設定を直したあとに作ったコンテナにだけ付く。それより前に作ったコンテナには付かない（Docker のドキュメントによる。ログの設定は、変えたあとに作ったコンテナにだけ効く）。新しいバージョンをデプロイして作り直すと付く。

### 9.2 通知のメール

通知のメールは、トピック `topic-afp-devops` から `notification_email` に届く。

| メール | いつ |
|---|---|
| ビルドの成否 | 自動のデプロイのビルドが終わったとき |
| デプロイの成否 | 自動のデプロイで、VM の `afp deploy` が終わったとき（成功はコンテナが起動できたこと。`healthcheck` を書いたコンテナは healthy になったこと。失敗しても前のバージョンには戻さない） |
| 週 1 回のダンプの失敗（アラーム `alarm-afp-backup`） | 全プロジェクトのダンプ（週 1 回の分と、`PROJECT` を省いた `make backup`）で、1 つでも失敗したとき |
| 外からアプリに届かない（アラーム `alarm-afp-nlb-unhealthy`） | NLB の 80・443 番のヘルスチェックが 5 分続けて失敗したとき（VM が止まった、Caddy が落ちた） |
| DB が答えない（アラーム `alarm-afp-check-db`） | 1 時間ごとの `afp check-db` で、DB が `SELECT 1` に答えなかったとき |
| VM のメモリが足りない（アラーム `alarm-afp-vm-memory`） | VM のメモリの使用率が、5 分の平均で 90% を超え、5 分続いたとき |
| VM のディスクが足りない（アラーム `alarm-afp-vm-disk`） | 1 時間ごとの `afp check-disk` で、`/` の使用率が 90% を超えたとき |

- ローカルからのデプロイの成否は、`make deploy` の画面に出る（メールは届かない）。
- アラームのメールが届いたときは、[管理者の困ったとき](Admin-Troubleshooting) の「アラームのメールが届いた」。
- アラームは、鳴ったときと、元に戻ったとき（OK）の両方でメールする。
- 分からないこと：アプリが正しく答えるか（各プロジェクトが見る）、証明書が切れたこと、1 時間ごとの timer だけが止まったこと。

## 10. ときどきすること

| いつ | すること |
|---|---|
| GitHub のトークンの期限の前 | GitHub でトークンを作り直し（または期限を延ばし）、手で作ったシークレットに新しいバージョンとして入れる（[基盤を立てる](Admin-Setup) の §3.6）。OCID は変わらない |
| HeatWave の保守のあと（保守の時間帯は、コンソールの DB システムの「保守」で見られる） | `make db-tunnel` で入り `SELECT VERSION();`。MySQL のバージョンが上がっていたら、基盤のリポジトリの `mysql/VERSION`（と、要れば `mysql/heatwave.cnf`）を直してコミット・push し、`make platform` で VM に入れる（VM はダンプにこのバージョンの `mysql` のイメージを使う）。サンプル（`afp-example-hello`）の `compose.yaml` の `image:` と `mysql/heatwave.cnf` も合わせる。各プロジェクトのローカルの MySQL も合わせる |
| OCIR が大きくなったら | 古いイメージをコンソールで消す。各プロジェクトの今のバージョンと前のバージョン（`bucket-afp-deploy` の `state/<プロジェクト>.json`）のイメージは残す |
| 費用 | 予算のアラートと、コンソールの **Cost Analysis** を見る |

### 設定を変える

| 変えたいこと | 変数 | 注意 |
|---|---|---|
| 443 番を全体に開く・閉じる | `https_public` | 入口（ロードバランサー）で、全プロジェクトに一律。80 番はいつも開いている（証明書の取得に使う） |
| 管理者のローカルのネットワーク | `home_cidrs` | Bastion と、閉じているときの 443 番に効く |
| VM のシェイプ | `vm_shape`（と `vm_ocpus`・`vm_memory_in_gbs`） | CPU の種類が替わると、全プロジェクトのデプロイし直しが要る（§11.3） |
| 通知のアドレス | `notification_email` | 新しいアドレスに確認のメールが届く。リンクを開く。`budget_amount` を書いているなら、`make base-plan`・`make base-apply` もする（予算のアラートの宛先が変わる） |

どれも、直して `make plan`・`make apply`。

## 11. 作り直しと削除

どこまで作り直すかで、手間が大きく変わる。

| 作り直すもの | 消えるもの | 管理者の手作業 |
|---|---|---|
| VM だけ | 証明書・VM の中のコンテナのログ（OCI Logging に送った分は残る） | 無し |
| VM の CPU の種類を替える | 同上と、全プロジェクトのイメージ（使えなくなる） | 全プロジェクトのデプロイ |
| 本体のスタック全部 | DB のデータ・バケットの中身・シークレットの値・IP（DNS は apply が直す）・トリガー | 多い（§11.4） |

base のスタックは作り直さない。**削除を防ぐ仕組みは付いていない**。`make destroy` は、確かめの入力だけで DB ごと消す。

### 11.1 VM だけを作り直す

1. `terraform.tfvars.json` の `vm_generation` を 1 つ増やす（初めてなら `"vm_generation": 2` を足す）。
2. `make plan`・`make apply`。

- 新しい VM は、人の手なしで元に戻る（[仕組み](How-It-Works) の §5）。IP は変わらない。
- 戻るまでの間、全プロジェクトが止まる。
- Let's Encrypt には、同じ名前の証明書を 7 日に 5 枚までという制限がある。短い間に何度も作り直さない。

### 11.2 VM が消えた・止まった

- **止まった**: コンソールで VM を起動する。起動スクリプトが、止まっているプロジェクトを起動し直す。
- **消えた**（Always Free の使われない VM の回収など）: `make plan`・`make apply`。足りない VM が作られ、§11.1 と同じに戻る。

### 11.3 VM の CPU の種類を替える

1. `vm_shape` を替える（`VM.Standard.A1.Flex` か `VM.Standard.E2.1.Micro`）。`make plan`・`make apply`。
2. **全プロジェクトを、新しい CPU の種類でデプロイし直す**。OCIR にあるのは前の種類のイメージなので、それまでプロジェクトは起動できない（ローカルから `make deploy`、または自動のデプロイで新しいバージョンをデプロイする）。

- E2.1.Micro（1/8 OCPU・1 GB）は非力で、VM の上でのビルドが通らないことがある。そのときは `make deploy` でローカルからデプロイする。
- `OutOfHostCapacity` で A1 が作れないときは、`vm_availability_domain_index` を替えるか、時間をおいて再実行する。

### 11.4 本体のスタックを作り直す

すべてを消して作り直す。ふだんは要らない。

| 消えるもの | 作り直したあと |
|---|---|
| DB のデータ | 空の DB とユーザが作られる。データはダンプから戻す |
| 3 つのバケットの中身（ダンプ・各プロジェクトの今のバージョン・リリースのファイル・`platform.tar.gz`・`afp` の操作のログ） | 消える |
| アプリのログ（`log-afp-apps`） | 消える |
| シークレットの値 | 生成するものは、生成し直される。手で作ったシークレット（外部の API キー・GitHub のトークン）は Terraform の外なので **残る** |
| ロードバランサーの IP | 新しい IP になる。DNS のレコードは `make apply` が新しい IP で作り直すので、手ですることは無い |
| トリガー | 新しい URL と Secret になる。webhook を登録し直す |
| 通知のサブスクリプション | 確認のメールのリンクを開き直す |

OCIR のイメージは Terraform の外にあるので残る。

1. **残すデータのダンプをローカルに取る**（§5.1）。必要なら先に `make backup`。
2. 消す。確かめに、スタックの名前 `stack-afp-main` を打つ（打たずに実行するなら `AFP_CONFIRM_DESTROY=stack-afp-main`）。

   ```sh
   make destroy
   ```

   トリガーを消し、バケットを空にしてから、本体のリソースをすべて消す。スタックそのものは残る。消したシークレットは Vault の中で削除待ちになる。
3. 作る: `make plan`・`make apply`・`make platform`。
4. [基盤を立てる](Admin-Setup) の §3.3・§3.6 をやり直す（確認のメールのリンク・webhook の登録）。
5. データを戻す（§5.2）。
6. 各プロジェクトをデプロイし直す。今のバージョンの記録が消えているので、デプロイするまでプロジェクトは起動しない。

### 11.5 base のスタック

`make destroy` は base のスタックを消さない（スクリプトが断る）。Vault は消しても 7〜30 日の削除待ちとして残り、その間はコンパートメントを消せない。DNS のゾーンも base にあるので、本体を作り直しても委任はそのまま使える。
