# プロジェクトをデプロイする（プロジェクトの管理者向け）

自分のアプリを基盤にデプロイして動かすための、約束と手順。例では、プロジェクトの名前を `app-a`、基盤のゾーンを `afp.example.com` とする（ドメインは `app-a.afp.example.com` になる）。言葉の意味は [Home](Home) の用語。

動くサンプルは、リポジトリ [afp-example-hello](../../afp-example-hello) にある（DB に読み書きする小さな Python のアプリ）。迷ったらこれをコピーするのが早い。

基盤の管理者とプロジェクトの管理者は、ほぼ同じ人であることを前提にしている（[Home](Home) の「同じ人が両方を担う前提」）。このページで「基盤の管理者に頼む」と書いたことは、ふつうは自分で [基盤の運用](Admin-Operations) の手順を行う。

約束は、コンテナを動かしてもらうのに要る最小限だけにしてある。ここに書いていないこと（言語・フレームワーク・コンテナの数と構成・テスト・アプリの監視）は自由に決めてよい。

## 1. 流れ

1. 基盤の管理者に、プロジェクトの項目を伝える（§2）。受け入れられると、ドメインなどが届く。
2. アプリを約束に合わせ、`compose.afp.yaml` を置く（§3・§4）。
3. ローカルで、本番と同じバージョンの MySQL で動かす（§5）。
4. 新しいバージョンをデプロイする（§7）。DNS と証明書は基盤が用意するので、デプロイすれば届いたドメインで開ける（§6）。最初は基盤の管理者にローカルからデプロイしてもらい、望むなら途中から GitHub への push による自動のデプロイに切り替える。

## 2. 基盤の管理者に伝えること

基盤の管理者に伝え、基盤のプロジェクトの一覧に 1 項目足してもらう。あとで変える（設定値やシークレットを足す・自動のデプロイを始める）ときも、基盤の管理者に伝える。

| 項目 | 要るか | 決まり |
|---|---|---|
| 名前 | 要る | 英小文字・数字・ハイフン、1〜32 文字。先頭と末尾はハイフンにしない。`afp` で始まる名前と `caddy` は使えない。ドメインは `<名前>.<基盤のゾーン>` に決まる（`app-a` → `app-a.afp.example.com`）。DB の名前とユーザの名前は、ハイフンを `_` に変えたもの（`app-a` → `app_a`）。名前はあとから変えられない（変えると別のプロジェクトになる） |
| ポート | 任意 | アプリが HTTP を待ち受けるポート（§4）。省けば 8080 |
| 設定値・シークレット | 任意 | 下の「設定値とシークレット」 |
| リポジトリ | 任意 | 自動のデプロイを使うときだけ（§7.3）。`https://github.com/<owner>/<repo>` の形 |

### 設定値とシークレット（任意）

**アプリに環境で変わる値を渡したいときだけ使う**。要らなければ何も伝えなくてよい。

- 何のためか: アプリが使う値（設定値・外部のサービスの API キー・署名鍵など）をリポジトリや `compose.afp.yaml` に書くと、秘密なら漏れ、環境ごとに変えられない。そこで値は基盤の側に置き、基盤がデプロイのたびに環境変数としてコンテナに渡す。アプリは環境変数を読むだけでよい。
- DB のパスワードは、伝えなくても基盤が必ず作って渡す（§3 の `AFP_DB_PASSWORD`）。伝えるのは、それ以外の値。

使う値ごとに、名前と種類を伝える。名前は、アプリが読む環境変数の名前になる（英大文字で始め、英大文字・数字・`_` だけ。`AFP_` で始めない）。1 つの名前は、1 つの種類にだけ書く。

| 種類 | 値を決めるのは | 値の保存先 | 向く値 | 例の名前 |
|---|---|---|---|---|
| 設定値（`env`） | プロジェクト（値をそのまま伝える） | 基盤の非公開の設定 | 秘密でない値 | `EXAMPLE_SETTING` |
| 生成するシークレット（`generate`） | 基盤（ランダムに作る） | OCI Vault | 何でもよく、アプリの中だけで使う秘密の値 | `EXAMPLE_SIGNING_KEY`（署名鍵など） |
| 手で作るシークレット（`secrets`） | 外部のサービスなど（発行された値） | OCI Vault（基盤の管理者が手で作る） | 外部のサービスが決めた秘密の値 | `EXAMPLE_API_KEY`（API キーなど） |

- 生成するシークレットの値は、32 文字のランダムな文字列。英大文字・英小文字・数字・記号（`!@#$%&*()-_=+[]{}<>:?`）が、それぞれ 1 文字以上入る。記号が入るので、URL・シェル・設定ファイルに埋め込むときはエスケープする（§3 の `AFP_DB_PASSWORD` と同じ）。
- 長さや文字の種類は選べない。別の形が要るなら（決まった長さの鍵・16 進数など）、アプリの中でこの値から導く（例: SHA-256 にかける）か、手で作るシークレットにする。

例: 外部のサービスの API キーを `EXAMPLE_API_KEY` として使う。

1. 外部のサービスの画面でキーを発行する。
2. 基盤の管理者に、名前 `EXAMPLE_API_KEY`（手で作るシークレット）と、キーの値を渡す（渡し方は管理者と決める）。管理者が Vault にシークレットを作り、一覧に足す。
3. `compose.afp.yaml` の `environment:` に `EXAMPLE_API_KEY: ${EXAMPLE_API_KEY}` と書く（§4）。次のデプロイから、アプリは環境変数 `EXAMPLE_API_KEY` でキーを読める。

値は、基盤に入ったあとの **次のデプロイから** 届く。生成するシークレットと DB のパスワードは、基盤の管理者が基盤を作り直したとき（まれ）だけ変わる。手で作るシークレットは、基盤を作り直しても変わらない。

### 受け入れのあとで基盤の管理者から届くもの

- プロジェクトのドメイン（`app-a.afp.example.com`）
- 一般に公開されているか。既定では公開されず、基盤の管理者が決めた IP からだけ届く。公開したいときは基盤の管理者に頼む（入口（ロードバランサー）で、全プロジェクトに一律に効く）
- デプロイの成否の通知方法。自動のデプロイの成否のメールは、基盤の通知先のアドレス（`notification_email`）に届く

## 3. 基盤が渡す値

デプロイのたびに、基盤は次の値を `docker compose` の変数として渡す。`compose.afp.yaml` の中で `${変数}` として使える。**コンテナの中で使うには、`environment:` に書いて渡す**（書いたものだけが届く）。

| 変数 | 中身 |
|---|---|
| `AFP_IMAGE_PREFIX` | イメージの名前のプレフィックス。基盤が決めるので、そのまま使う |
| `AFP_TAG` | デプロイするバージョン名（例: `v1.2.3`） |
| `AFP_PROJECT` | プロジェクトの名前 |
| `AFP_DOMAIN` | プロジェクトのドメイン（`app-a.afp.example.com`） |
| `AFP_DB_HOST`・`AFP_DB_PORT` | DB の接続先 |
| `AFP_DB_NAME`・`AFP_DB_USER` | プロジェクトのデータベースとユーザ |
| `AFP_DB_PASSWORD` | プロジェクトの DB のパスワード。`$`・`#`・`&`・`@` などの記号が入るので、接続の URL やシェルに埋め込むときはエスケープする（例: Python なら `urllib.parse.quote`） |
| 設定値・シークレットの名前（例: `EXAMPLE_API_KEY`） | 伝えた設定値・シークレットの値 |

DB を使わないアプリなら、`AFP_DB_*` は書かなくてよい。

## 4. アプリと `compose.afp.yaml`

### アプリ

- **HTTP を、§2 のポート（省けば 8080）で待ち受ける**。`127.0.0.1` でなく `0.0.0.0` で待ち受ける。HTTPS は基盤の入口（Caddy）が受けるので、アプリは HTTP だけでよい。
- **入口の Caddy がするのは、HTTPS を受けて（証明書を含む）、ドメインでアプリに送ることだけ**。入口の設定はプロジェクトごとには変えられない。次のことが要るなら、プロジェクトの側でする（アプリの中か、要求を受けるサービスを nginx などにして、その中）。Caddy の既定に任せない。
  - リクエストの大きさの上限
  - パスごとの回数の制限（ログインの試行など）
  - セキュリティのヘッダ（`Strict-Transport-Security` など）
- **利用者の IP は、ヘッダ `X-Forwarded-For` で受ける**。アプリへの接続の相手は入口の Caddy なので、接続の送信元の IP は Caddy のもの。Caddy は `X-Forwarded-For`（利用者の IP）・`X-Forwarded-Proto`（`https`）・`X-Forwarded-Host`（`app-a.afp.example.com`）を付ける。Caddy には信頼するプロキシを設定していないので、外から来た同じ名前のヘッダは捨てて付け直す。だから、ブラウザからは偽れない。
  - フレームワークの「プロキシの後ろにいる」設定は、プロキシを 1 段として使う（書き方はフレームワークの文書を見る）。
  - `afp` ネットワーク（下）のアドレスの範囲と Caddy の IP は決まっていない（Docker が選ぶ）。送り元の IP で Caddy を見分けることはできないので、「どの送り元も 1 段のプロキシとして信じる」設定にする。
  - `afp` ネットワークの上のほかのコンテナ（ほかのプロジェクトの要求を受けるサービス）は、Caddy を通らずにアプリに要求を送れ、そのときはヘッダを偽れる。
- **環境で変わる値は、すべて環境変数で受ける**（§3）。
- **テーブルはアプリが作る**（起動時のマイグレーションなど）。基盤はマイグレーションに関わらない。
- **イメージは amd64 と arm64 のどちらでもビルドできるように作る**。基盤の VM の CPU の種類は、取れる VM によって替わる（今の既定は arm64）。

### `compose.afp.yaml`

リポジトリの一番上に置く、Docker Compose の形式のファイル。基盤はこれでイメージをビルドし、コンテナを動かす。

最小の形（サービスが 1 つ）:

```yaml
services:
  web:                                           # 名前は自由
    build: .                                     # 必須: 自分で作るイメージ
    image: ${AFP_IMAGE_PREFIX}/web:${AFP_TAG}    # 必須: この形のまま（web の部分は自由）
    environment:                                 # アプリに渡す値（§3）
      AFP_DB_HOST: ${AFP_DB_HOST}
      AFP_DB_PORT: ${AFP_DB_PORT}
      AFP_DB_NAME: ${AFP_DB_NAME}
      AFP_DB_USER: ${AFP_DB_USER}
      AFP_DB_PASSWORD: ${AFP_DB_PASSWORD}
    mem_limit: 128m                              # 必須: メモリの上限
    restart: unless-stopped                      # 勧める: 落ちたら起動し直す
    networks:                                    # 必須: 入口から届くようにする
      afp:
        aliases: ["${AFP_PROJECT}"]
networks:                                        # 必須: この形のまま
  afp:
    external: true
```

守ること:

1. **ブラウザからの要求を受けるサービスを 1 つ決め、そのサービスだけを `afp` ネットワークに入れ、プロジェクトの名前（`${AFP_PROJECT}`）をエイリアスにする**。`afp` ネットワークは基盤が用意する Docker のネットワークで、入口の Caddy はここを通して `<プロジェクトの名前>:<ポート>` に要求を送る。
   - `afp` ネットワークには全プロジェクトの要求を受けるサービスが集まる。ほかのサービス（`redis` など）まで入れると、名前がぶつかって別のプロジェクトのコンテナにつながりうる。
   - **`afp` に入れたサービスから内部のサービスを引くときは、サービスの名前ではなく、`default` の上に付けたプロジェクト固有のエイリアス（例: `app-a-redis`）を使う**（下の「足してよいもの」の例）。Docker Compose は、サービスが入るすべてのネットワークで、サービスの名前を引ける名前にする。だから `afp` に入れたサービスから `redis` を引くと、ほかのプロジェクトが `afp` に入れた `redis` という名前のサービスも候補になり、どれが返るかは決まらない（自分の `redis` が止まっている間は、そちらにつながる）。パスワードやトークンが、ほかのプロジェクトのコンテナへ流れうる。
   - **ほかのプロジェクトの名前や `caddy` を、`afp` の上の名前にしない**。`afp` の上の名前は、`afp` に入れたサービスの名前・エイリアス・`container_name`（どれも Docker の DNS で引ける）。入口の Caddy の行き先に混ざる。
   - 基盤は、デプロイのときに次を断る。
     - `afp` に入るサービスが 2 つ以上: `<project>: only one service may join the afp network, not: <names>`
     - `afp` の上の名前が、ほかのプロジェクトの名前か `caddy`: `<project>: service <service> may not be called <name> on the afp network (taken by project <other>)`（`caddy` のときは `(taken by the entrance caddy)`）
2. **自分で作るイメージは、`build:` と `image: ${AFP_IMAGE_PREFIX}/<名前>:${AFP_TAG}` を書く**。基盤は `build:` のあるサービスだけを、VM の CPU の種類向けにビルドし、OCIR に置く。`build:` のサービスが 1 つも無ければ、デプロイは断られる。
3. **各サービスに `mem_limit` を書く**。VM のメモリは全プロジェクトで分け合う。
4. **環境で変わる値は `${変数}` で受け、ファイルに書かない**。だから `compose.afp.yaml` は公開してもよい。

足してよいもの:

- **`healthcheck`（任意）**: 書かなくてもよい。**書いてあれば、基盤はデプロイのときに、そのコンテナが healthy になるまで待つ**（最大 5 分。§7.5）。アプリが起動して答えられるようになったら成功するように書く（例：サンプルの `/health`）。

  間隔は、**起動している間は短く、起動した後は長くする**のを勧める。

  ```yaml
      healthcheck:
        test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3)"]
        interval: 5m          # after startup
        timeout: 5s
        retries: 3
        start_period: 5m      # same as the platform's deploy wait limit
        start_interval: 10s   # during startup
  ```

  - `start_interval` には、Docker Engine 25 以上と Docker Compose 2.20.2 以上が要る（基盤の VM は満たしている。ローカルから `make deploy` する人の手元も）。
  - 基盤が結果を使うのは、デプロイで待つときだけ。起動した後に何度確かめても、基盤は何もしない。ただし、`depends_on` に `condition: service_healthy` を書くと、Docker Compose は起動のたびに（VM の起動のあとも）、相手が healthy になるまで待ってから起動する。
  - ヘルスチェックのたびにアプリや Web サーバがアクセスログを出すと、そのログも基盤に送られる。10 秒間隔のままだと、サービス 1 つで 1 日に約 8,600 行になり、見たいログが埋もれる（5 分間隔なら約 290 行）。
  - **`start_period` は 5 分にする**。起動が `start_period` より長くかかると、次の確認は `interval`（5 分）後になり、アプリが正しくてもデプロイが時間切れで失敗することがある。`start_period` を書かないと、最初の確認が 5 分後になる。
  - デプロイが失敗と分かるまでの時間は、壊れ方による。コンテナが落ちれば、すぐ失敗になる。動いたまま答えないときは、`start_period` の間の失敗を `retries` に数えないので、5 分の待ちが終わってから失敗になる。
- **内部用のサービス**（`redis` など、公開のイメージをそのまま使うもの）: `build:` を書かずに `image: redis:7-alpine` のように書く。`afp` ネットワークには入れず、compose の既定のネットワーク（`default`）でやり取りする。この場合、要求を受けるサービスの `networks:` には `default: {}` も書く。内部のサービスには、`default` の上で `<プロジェクトの名前>-<役割>` のエイリアスを付け、要求を受けるサービスからはその名前で引く（上の「守ること」の 1）。エイリアスは `${AFP_PROJECT}-redis` とも書けるが、アプリに渡す接続先の文字列と揃えやすいので、名前をそのまま書く（`app-a-redis`）のを勧める。

  ```yaml
  services:
    web:
      build: .
      image: ${AFP_IMAGE_PREFIX}/web:${AFP_TAG}
      environment:
        CACHE_URL: redis://app-a-redis:6379   # not redis://redis:6379
      mem_limit: 128m
      networks:
        afp:
          aliases: ["${AFP_PROJECT}"]
        default: {}
    redis:
      image: redis:7-alpine
      mem_limit: 64m
      networks:
        default:
          aliases: ["app-a-redis"]
  networks:
    afp:
      external: true
  ```
- アプリが独自に使う環境変数（`BASE_URL: https://${AFP_DOMAIN}`・`APP_VERSION: ${AFP_TAG}` など）。

気を付けること:

- `ports:` は要らない。外からは入口の Caddy を通って届く。
- `restart:` を書かなければ、落ちたコンテナはそのまま止まる（VM の再起動のあとは基盤が起動し直す）。
- ボリュームやコンテナの中のファイルは、VM を作り直すと消える。残すデータは DB に、ファイルは自分で用意した Object Storage などに置く。
- **ログは標準出力か標準エラーに出す**。基盤が全プロジェクトの分を OCI Logging のログ `log-afp-apps` に送り、30 日残す（見方は [基盤の運用](Admin-Operations) の §9）。
  - ファイルに書いたログは送られない。
  - **秘密の値（パスワード・API キー・トークンなど）をログに出さない**。ログは全プロジェクトで 1 つにまとまっている。
  - 1 行に 1 件の JSON で出すと、項目で検索しやすい（任意）。

## 5. ローカルでの開発

本番と同じイメージを、本番と同じバージョン・同じ設定の MySQL で動かして確かめる。本番の DB は MySQL HeatWave（§9）。

- ローカル用の compose のファイル（`compose.yaml`）を、`compose.afp.yaml` とは別に置く。サンプルは `afp-example-hello` の `compose.yaml`（アプリと MySQL を一緒に動かし、`AFP_*` の値をローカルで決めて渡す）。
- MySQL のバージョンは、本体のリポジトリの `mysql/VERSION`（例: `26.10.0`）。この値をそのまま、公式の `mysql` のイメージのタグにする（`image: mysql:26.10.0`）。
- 本番に揃える設定は `mysql/heatwave.cnf`（タイムゾーン・既定の照合順序など、振る舞いが変わる設定）。自分のリポジトリにコピーし、MySQL のコンテナに読ませる。
- **DB の名前に `_` があると**（プロジェクトの名前の `-` は `_` になる。`app-a` → `app_a`）、公式の `mysql` のイメージが `MYSQL_DATABASE`・`MYSQL_USER` で作るユーザは、その DB を使えない（`ERROR 1044 (42000): Access denied for user 'app_a'@'%' to database 'app_a'`）。イメージは `_` を `\_` にして権限を付けるが、`heatwave.cnf` の `partial_revokes = ON` では `\` もそのままの文字になり、別の名前（`app\_a`）への権限になるため。
  - サンプルは、初期化の SQL `mysql/init/01-grant.sql`（`` GRANT ALL PRIVILEGES ON `hello`.* TO 'hello'@'%'; ``）を置き、`compose.yaml` の MySQL のサービスの `volumes:` で `./mysql/init:/docker-entrypoint-initdb.d:ro` として読ませ、完全な名前で権限を付け直している。写すときは、SQL の DB とユーザの名前を自分のもの（`app_a`）に変える。
  - 初期化の SQL は、データのボリュームが空のとき（最初の起動）だけ流れる。すでに起動したことがあるなら、`docker compose down -v` でデータを消してから起動し直す。
  - 本番では起きない（基盤が、エスケープしない完全な名前で権限を付ける）。

```sh
docker compose up --build    # reads compose.yaml, not compose.afp.yaml
```

- 本番の HeatWave はパスワードの強さを検査する。ローカルでも、記号を含むパスワードにしておく。

## 6. ドメイン

ドメイン（`app-a.afp.example.com`）の DNS と HTTPS の証明書は、基盤が用意する。プロジェクトの側ですることは無い。

- 受け入れられた直後や、初めてのデプロイの直後は、証明書が取れるまで少しかかる（数分〜十数分）。
- 基盤のゾーンの外のドメイン（自分で持っている `example.net` など）では受けられない。
- `http://app-a.afp.example.com/`（80 番）は、Caddy が自動で `https://`（443 番）へ転送する。アプリで転送しなくてよい。

## 7. 新しいバージョンをデプロイする

デプロイの方法は 2 つある。

| 方法 | 誰が出すか | 要るもの | `release` ブランチとタグ |
|---|---|---|---|
| ローカルからのデプロイ（§7.2） | **基盤の管理者だけ**（OCI の権限が要る） | プロジェクトのディレクトリ（git でなくてよい） | 要らない |
| 自動のデプロイ（§7.3） | プロジェクトの管理者が自分で（`release` への push） | GitHub のリポジトリ。OCI のアカウントは要らない | 要る |

プロジェクトの管理者が自分で出したいときは、自動のデプロイを使う。ふつうは基盤の管理者とプロジェクトの管理者が同じ人なので、どちらでもよい（[Home](Home) の「同じ人が両方を担う前提」）。

### 7.1 バージョン名

バージョンごとに名前が付く。イメージのタグ・今のバージョンと前のバージョンの記録・`make rollback` で使う。

| 方法 | バージョン名 |
|---|---|
| ローカルからのデプロイ | 既定は UTC の時刻（例: `20261124T012345Z`）。`TAG=` で好きな名前を付けられる |
| 自動のデプロイ | `release` の先頭のコミットに付けた、`v` で始まる git のタグ（例: `v1.2.3`）。ちょうど 1 つ付いていること |

- 使える文字は、英数字と `_`・`.`・`-`（Docker のタグとして使えること。先頭は英数字か `_`。128 文字まで）。
- 前に出した名前でもう一度出すと、上書きする。

### 7.2 ローカルからのデプロイ

自動のデプロイを使わないとき（開発中など）は、基盤の管理者がローカルからデプロイする。GitHub のリポジトリも、コミットもタグも要らない。

1. 基盤の管理者にデプロイを頼む。管理者は、プロジェクトのディレクトリをローカルに用意して `make deploy` を実行する（[基盤の運用](Admin-Operations) の §3）。同じ人なら、自分のディレクトリをそのまま使う。
2. 結果は、管理者の画面に出る。

### 7.3 自動のデプロイ（任意）

`release` ブランチに push すると、ビルドからデプロイまでが自動で進む。使うには GitHub のリポジトリが要る（非公開でよい）。OCI DevOps のパイプラインが、push を受けて動く。

**使い始める**:

1. 基盤の管理者に、リポジトリ（§2）を伝える。管理者は、パイプラインを作り、GitHub の webhook（push を OCI に知らせる設定）をリポジトリに登録する。
2. `build_spec.yaml` をリポジトリの一番上に置く（下）。
3. `release` に push する（下の「出し方」）。

**`build_spec.yaml`**: OCI DevOps のビルドの手順のファイル。サンプルの `afp-example-hello` の `build_spec.yaml` をコピーする。中身は次のとおり。

```yaml
version: 0.1
component: build
timeoutInSeconds: 1200
shell: bash
env:
  exportedVariables:
    - AFP_TAG
steps:
  # - type: Command
  #   name: my own step
  #   command: |
  #     ...
  - type: Command
    name: release with the platform
    command: |
      set -euo pipefail
      # The platform's code that the VM runs (put by make platform).
      oci os object get -bn "$AFP_BUCKET" --name platform.tar.gz --file /tmp/platform.tar.gz
      mkdir -p /tmp/afp-platform
      tar -xzf /tmp/platform.tar.gz -C /tmp/afp-platform
      AFP_TAG="$(/tmp/afp-platform/scripts/devops-release.sh)"
```

- 手順「release with the platform」がすること:
  1. 基盤のバケットから、VM が動かしている基盤のコード（`platform.tar.gz`）を取る。
  2. その中の `devops-release.sh` を実行する。
  3. `devops-release.sh` は、ビルドしているコミットの `v` で始まるタグを 1 つ決め、そのコミットのソースと `compose.afp.yaml` を基盤のバケットに置く。
  4. バージョン名を `AFP_TAG` として、次のデプロイに渡す（`exportedVariables`）。デプロイでは、VM がそのソースからイメージをビルドして入れ替える（[仕組み](How-It-Works) の §3.2）。
- **変えない部分**: `env.exportedVariables` と、手順「release with the platform」。
- **足してよい部分**: 「release with the platform」の **前** に、自分の手順（テスト・生成するファイルなど）を足せる。失敗すれば、そのバージョンはデプロイされない。
- ビルドの実行環境は x86_64 の Oracle Linux 8 のコンテナ（Git・Python・OCI CLI が入っている。`sudo` は無い）。イメージのビルドは VM の上で行うので、ここでビルドする必要は無い。
- ビルド全体の時間の上限は `timeoutInSeconds`（1200 秒）。

**出し方**:

```sh
git tag v1.2.3
git push --atomic origin HEAD:release v1.2.3
```

- **トリガーは `release` ブランチへの push**。`main` などへの push ではデプロイされない。
- **バージョン名は、`release` の先頭のコミットに付いた `v` で始まるタグ**。無い、または 2 つ以上あると、ビルドは失敗する。
- **`release` とタグは 1 回の push で送る**（`--atomic`）。別々に送ると、タグが届く前にビルドが始まり、バージョン名が見つからないことがある。タグをあとから送っても、ビルドはやり直されない。
- **1 つずつリリースする**。前のデプロイの成否が分かるまで、次をリリースしない。続けてリリースすると、どちらのバージョンが本番に残るかは決まらない。
- OCI のコンソールからビルドのパイプラインを手で実行したとき（Start manual run）は、その時点の `release` の先頭のコミットを、そこに付いた `v` で始まるタグのバージョンとしてビルドし直し、デプロイする。
  - 手で実行する画面の **Show advanced options** では、ほかのブランチやコミットも選べる（OCI の文書）。選ぶと、基盤はそのコミットに付いた `v` で始まるタグのバージョンとしてビルドし、デプロイする（`release` の先頭かは見ない）。出すのは `release` の先頭だけにするので、ここは選ばずに実行する。
- 出してから入れ替わるまで、数分〜十数分かかる。

**同じバージョンを出し直す**: ビルドやデプロイが一時的な理由（ネットワーク・基盤の保守など）で失敗し、コードを変えずにもう一度出したいとき。`release` が同じコミットのままでは push しても何も起きず（`Everything up-to-date`）、タグだけを push してもビルドは始まらない。同じコミットに 2 つ目の `v` で始まるタグを付けると、ビルドは `has several tags v*` で失敗する。次のどれかを使う。

| 方法 | 誰が | すること | バージョン名 | 気を付けること |
|---|---|---|---|---|
| ビルドのパイプラインを手で実行する（**ふつうはこれ**） | 基盤の管理者 | OCI のコンソールで、プロジェクトのビルドのパイプラインを開き、Start manual run（詳しい設定は変えない） | `release` の先頭のコミットに付いたタグ（同じ名前で上書き） | 先頭のコミットに `v` で始まるタグがちょうど 1 つ付いていること |
| 空のコミットで出し直す | プロジェクトの管理者 | `git commit --allow-empty -m "release v1.2.4"`、`git tag v1.2.4`、`git push --atomic origin HEAD:release v1.2.4` | 新しい名前（`v1.2.4`） | 前の名前（`v1.2.3`）は、もう使えない |
| ローカルからデプロイする（§7.2） | 基盤の管理者 | そのコミットを手元に取り出し、`make deploy PROJECT=app-a DIR=../app-a TAG=v1.2.3` | 同じ名前で上書き | ビルドするのは手元のディレクトリの中身。コミットしていない変更も入るので、きれいな状態で出す |

- 同じバージョン名で出し直しても、§8 の `make rollback` の戻り先（前のバージョン）は変わらない。
- `make rollback` は「前のバージョン」を出すもので、同じバージョンを出し直すものではない。2 回続ければ今のバージョンに戻るが、その間は前のバージョンが動き、DB のダンプも 2 回取られるので、出し直しには使わない。

### 7.4 切り替える

| 切り替え | すること |
|---|---|
| ローカルから → 自動 | §7.3 の「使い始める」 |
| 自動 → ローカルから | 基盤の管理者に、リポジトリを一覧から外してもらう。`release` への push では何も起きなくなる。`build_spec.yaml` は残っていても害は無い |

どちらに切り替えても、今動いているバージョン・DB・シークレットはそのまま。

### 7.5 デプロイの中で起きること

デプロイの直前に自分の DB のダンプが取られ、新しいバージョンのコンテナが起動する。

- **`healthcheck` を書いたコンテナは、healthy になったら成功**。書いていないコンテナは、起動できたら成功。デプロイのあとで動き続けているかは、基盤は見ない。自分で確かめる（ブラウザで開く・アプリの監視）。
- コンテナは、起動したら動き続けるもの（Web サーバーなど）。起動のときにコマンド（マイグレーションなど）を流してからサーバーになるのはよい。1 回だけ動いて終わるコンテナは置かない（デプロイの成否がたまたまで決まる）。
- **起動できない・unhealthy になる・5 分たっても healthy にならないときは失敗**として知らせる（自動のデプロイなら失敗のメール、ローカルからなら `make deploy` のエラー）。**前のバージョンには自動で戻さない**。新しいバージョンのコンテナはそのまま残る。戻すかは自分で決める（§8）。
- 詳しくは [仕組み](How-It-Works) の §3.3。

バージョン名を画面やレスポンスに出しておくと（`APP_VERSION: ${AFP_TAG}` など）、どのバージョンが動いているかがすぐ分かる。

## 8. 前のバージョンに戻す

| 方法 | すること | 使うとき |
|---|---|---|
| 直したバージョンをデプロイする | `git revert` などで直して、新しいバージョンとしてデプロイする | ふだんはこれ |
| `make rollback` | 基盤の管理者が、1 つ前のバージョンをもう一度デプロイする。ビルドし直さないので速い。続けて 2 回すると、もとのバージョンに戻る | 急いで戻すとき |

- 基盤は自動では戻さない。デプロイが失敗したときや、デプロイしたバージョンに不具合があったときに、どれを使うかを自分で決める。

- **どの方法でも DB は戻らない**。戻るのはイメージと `compose.afp.yaml` だけ。新しいバージョンが DB を変えたなら、前のバージョンがその DB で動くようにしておく（列を消す・名前を変えるといった変更は、バージョンを分けて行う）。
- DB を前の状態に戻したいときは §9 の「バックアップと復元」。

## 9. DB

全プロジェクトで、MySQL HeatWave（OCI のマネージドの MySQL）を 1 つ共有する。プロジェクトごとにデータベースとユーザが分かれ、自分のデータベースには全権限がある。

- **接続の数を小さくする**（接続プールで数本まで）。接続の上限は全プロジェクトで共有している。
- **文字コードは `utf8mb4`、既定の照合順序は `utf8mb4_ja_0900_as_cs_ks`**。濁点・半濁点・ひらがなとカタカナ・大文字と小文字・小書きの文字（「ゃ」と「や」）を区別し、全角と半角だけを同じとみなす。並び順は日本語の順。テーブルや列ごとに替えるのは自由。
- **時刻の既定は UTC**。
- **接続は TLS で行う**。MySQL の既定の認証（`caching_sha2_password`）は、サーバがそのユーザのパスワードを覚えていないとき（DB の再起動の直後・パスワードを設定し直したあとなど）に、完全な認証をする。TLS なしでは、そのときドライバに追加のライブラリが要り（PyMySQL なら `cryptography`）、無いと接続に失敗する。TLS の上なら要らない。この失敗は、ローカルで最初に動かしたときには出ず、DB の再起動のあとに初めて出ることがある。
  - PyMySQL なら `ssl={"check_hostname": False}` を渡す（下の例）。PyMySQL 1.2.0 以降は何も渡さなくても TLS を試すが、版に頼らずに明示する。`ssl` を渡すと、TLS が使えないときは平文に戻らずに失敗する。ほかのドライバや ORM でも TLS を必須にする（書き方はその文書を見る）。
  - この書き方は、サーバの証明書を検証しない（DB は基盤のネットワークの中からしか届かず、基盤は検証のための CA を配っていない）。
- **MySQL のバージョンは、OCI の保守のたびに最新へ上がる**（HeatWave の Always Free の性質）。上がったときは基盤の管理者が知らせる。ローカルの MySQL のバージョンを合わせ、テストを再実行する。
- ほかの DB（PostgreSQL など）との違いは、本体のリポジトリの `docs/references/mysql-notes.md` にまとめてある。

### テーブルとマイグレーション

DB の作業は 2 つに分ける。基盤は、どちらのための仕組みも持たない。

| 作業 | 例 | やり方 |
|---|---|---|
| いつもやる作業 | テーブルを作る・列を足す | アプリが起動するときに流す（下の例） |
| めったにやらない作業 | 一回きりのデータの移行・データの直し | 基盤の管理者が、DB へのトンネルから手で流す（[基盤の運用](Admin-Operations) の §7） |

#### いつもやる作業：起動するときに流す

SQL のファイルに番号を付けて並べ、まだ流していないものだけを、アプリがリクエストを受ける前に順に流す。流したファイルは、表 `schema_migrations` に記録する。ツール（Alembic・Flyway など）を使ってもよい。下はツールを使わない例（Python、サンプルの afp-example-hello と同じ PyMySQL）。

```text
migrations/
  001_create_notes.sql   # v1
  002_add_created_at.sql # v2 で足した
migrate.py
```

```sql
-- migrations/001_create_notes.sql
CREATE TABLE notes (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  body TEXT NOT NULL
);
```

```sql
-- migrations/002_add_created_at.sql
ALTER TABLE notes ADD COLUMN created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP;
```

```python
# migrate.py: apply migrations/NNN_*.sql once each, in order.
import os
from pathlib import Path

import pymysql

DIR = Path(__file__).with_name("migrations")


def migrate() -> None:
    db = pymysql.connect(
        host=os.environ["AFP_DB_HOST"], port=int(os.environ.get("AFP_DB_PORT", "3306")),
        user=os.environ["AFP_DB_USER"], password=os.environ["AFP_DB_PASSWORD"],
        database=os.environ["AFP_DB_NAME"], autocommit=True,
        ssl={"check_hostname": False},  # always TLS; the certificate is not verified
    )
    with db, db.cursor() as cur:
        # Lock names are server-wide and the DB is shared: prefix the DB name.
        cur.execute("SELECT GET_LOCK(%s, 60)", (f"{os.environ['AFP_DB_NAME']}.migrate",))
        if cur.fetchone()[0] != 1:
            raise RuntimeError("another process holds the migration lock")
        cur.execute(
            "CREATE TABLE IF NOT EXISTS schema_migrations ("
            " version VARCHAR(255) PRIMARY KEY,"
            " applied_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP)"
        )
        cur.execute("SELECT version FROM schema_migrations")
        done = {row[0] for row in cur.fetchall()}
        for path in sorted(DIR.glob("[0-9][0-9][0-9]_*.sql")):
            if path.name in done:
                continue
            for stmt in path.read_text().split(";"):  # no ';' inside strings
                if stmt.strip():
                    cur.execute(stmt)
            cur.execute("INSERT INTO schema_migrations (version) VALUES (%s)", (path.name,))
```

アプリの起動の最初に `migrate()` を呼び、例外が出たらそのまま終了する（リクエストを受けない）。

- **1 つのファイルには、DDL（`CREATE`・`ALTER`・`DROP`）を 1 文だけ書く**。MySQL の DDL は 1 文ごとに確定し、取り消せない。2 文目で失敗すると 1 文目だけが残り、記録が無いので、次の起動でまた 1 文目から流して失敗する。
- **ツールを使うときは、ツールの単位に読み替える**。「1 つのファイル」は、ツールが 1 つとして記録する単位（Alembic ならリビジョン）。**1 つのリビジョンに DDL を 1 つだけ** 書く。
  - Alembic は、MySQL ではリビジョンごとに流し、終わってから `alembic_version` を書き換える。リビジョンの途中の DDL で失敗すると、それまでの DDL は残り、記録は前のリビジョンのまま。次の起動で同じリビジョンを頭から流し、残った DDL で失敗する。`transaction_per_migration` などの設定では防げない（MySQL の DDL は取り消せない）。
  - **同時に流さないためのロックは、ツールに組み込みが無ければ自分で取る**。Alembic には無い。ロックが無いと、2 つのコンテナが同時に起動したときに片方が失敗する。Alembic なら、`env.py` で上の例と同じ `GET_LOCK` を取る。

    ```python
    # env.py (online mode): take the same lock as migrate.py above.
    def run_migrations_online() -> None:
        connectable = engine_from_config(
            config.get_section(config.config_ini_section, {}),
            prefix="sqlalchemy.", poolclass=pool.NullPool,
        )
        with connectable.connect() as connection:
            # Lock names are server-wide and the DB is shared: prefix the DB name.
            # NullPool closes the connection on exit, which frees the lock too.
            lock = f"{connection.engine.url.database}.migrate"
            got = connection.exec_driver_sql("SELECT GET_LOCK(%s, 60)", (lock,)).scalar()
            connection.commit()  # Alembic must not see an open transaction
            if got != 1:
                raise RuntimeError("another process holds the migration lock")
            context.configure(connection=connection, target_metadata=target_metadata)
            with context.begin_transaction():
                context.run_migrations()
    ```

  - `connection.commit()` を省かない。省くと、Alembic は開いたままのトランザクションを外のものとみなして自分ではコミットせず、最後のリビジョンの記録が残らない。次の起動で同じリビジョンをまた流して失敗する。
- **流したファイルは書き換えない**。直すときは、番号の大きいファイルを足す。
- **列を消す・名前を変える変更は、バージョンを分ける**。ロールバックしても DB は戻らないので（§8）、前のバージョンが新しい DB でも動くようにする。例：新しい列を足して使い始めるバージョンを出し、古い列を消すのは次のバージョンにする。
- ローカルの MySQL（§5）で、一度流したあとにもう一度起動して何も起きないこと、番号を 1 つずつ足したときに足した分だけ流れることを確かめてからデプロイする。

**マイグレーションに失敗したとき**：アプリが落ちて、healthy にならない。`healthcheck` を書いていれば、デプロイは失敗として知らされる。書いていなければ、デプロイは成功と報告される（§7.5）。どちらでも、前のバージョンのコンテナはもう止まっている。`healthcheck` を書いていないときは、デプロイのあとに必ずアプリを開いて確かめる。失敗していたら、直したバージョンをデプロイするか、ロールバックする（§8）。DB はデプロイの直前のダンプから戻せる（下の「バックアップと復元」）。

#### めったにやらない作業：基盤の管理者が手で流す

一回きりの移行やデータの直しのために、アプリに仕組みを作り込まない。基盤の管理者が手で流す。

1. 先にダンプを取る：`make backup PROJECT=<名前>`。
2. DB へのトンネルを開き、プロジェクトのユーザで入る（[基盤の運用](Admin-Operations) の §7）。
3. SQL を流す。
   - 手で流すのは、データの移行・直し（`INSERT`・`UPDATE`・`DELETE`）だけにする。
   - テーブルの形（`CREATE`・`ALTER`・`DROP`）は手で変えず、`migrations/` にファイルを足してデプロイする。手で変えると、`schema_migrations` の記録と食い違い、次の起動で同じ変更を流そうとして失敗する。

### バックアップと復元

- 基盤は、**デプロイの直前ごと** に、自分の DB のダンプを取る。名前には取った時刻（UTC）とバージョン名が付く（例: `20261122T010203Z-before-v1.2.3`）。基盤の管理者が手で取ることもできる。
- 基盤は、**週 1 回**（日本時間の毎週月曜 3:00）も、全プロジェクトの DB のダンプを取る。
- ダンプは、どれも 28 日で自動で消える（週 1 回の分は 4 世代残る）。それより長く残したいダンプは、ローカルに取っておく。
- **戻すかどうかと、どの時点に戻すかは、プロジェクトが決める**。手順は [基盤の運用](Admin-Operations) の §5.2。戻すのは DB だけで、アプリは動いたまま。
- 本番の DB を直接見たいときは、基盤の管理者に見てもらう（DB へのトンネルは、基盤の管理者のローカルにだけ開く）。
