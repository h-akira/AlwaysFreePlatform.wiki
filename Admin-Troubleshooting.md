# 管理者の困ったとき（基盤の管理者向け）

プロジェクトの側でよく起きることは [プロジェクトの困ったとき](Project-Owner-Troubleshooting)。ログの場所は [基盤の運用](Admin-Operations) の §9。

## `make` が断る・失敗する

| エラーメッセージ | 原因と直し方 |
|---|---|
| `The config file at ~/.oci/config is invalid`（`fingerprint`・`key_file`・`user` などが `missing`）のあとに、`cannot list stacks ...` など | `OCI_CLI_PROFILE`・`OCI_CLI_AUTH` を、このターミナルで設定していない（新しいターミナルを開いたときなど）。OCI CLI は `[DEFAULT]` のプロファイルを、API キーの認証で読もうとする。`export OCI_CLI_PROFILE=afp OCI_CLI_AUTH=security_token`（[基盤を立てる](Admin-Setup) の §1）。`oci session refresh` では直らない |
| `cannot list stacks (is the OCI CLI session valid?)` など、CLI のエラー | 上の行に当たらなければ、OCI CLI のセッションが切れた。`oci session refresh`、だめなら `oci session authenticate` |
| `latest plan (...) is not of terraform/ as it is now` / `latest job is not a successful plan` | plan のあとに `terraform/` が変わった、または最新のジョブが成功した plan でない。`make plan` からやり直す |
| `DNS zone "..." not found` | base のスタックにゾーンがまだ無い、または `dns_zone` の値が base を作ったときと違う。`make base-plan`・`make base-apply` を実行する |
| `terraform.tfvars.json not found` | `platform/` の親に設定のファイルが無い。場所が違うなら `AFP_CONFIG_DIR` で指す |
| `stack output ... is missing; run 'make apply' first` | 本体のスタックがまだ無い・作りかけ。`make plan`・`make apply` を実行する |
| `the stack is applied but the triggers are not` | Terraform は通ったが、トリガーを作れなかった。`make plan`・`make apply` をもう一度 |
| `invalid TAG ...`（`make deploy`） | `TAG=` の名前に使えない文字がある。英数字と `_`・`.`・`-` だけにする |
| `Projects with a repository need github_token_secret_id` | `repository` のあるプロジェクトがあるのに、GitHub のトークンのシークレットの OCID が設定に無い（[基盤を立てる](Admin-Setup) の §3.6） |
| `another afp operation holds ...` | VM の上で別の操作が 15 分以上続いている。終わってから実行する |

- `make` が Run Command の結果を待つ間にローカルの接続が切れても、VM の上の操作は続く。表示された ID で `make command-result ID=<ID>` を実行すれば、あとから結果が見られる。

## 入れない

### `make db-tunnel`・`make ssh` がつながらない

ローカルの IP が変わって、`home_cidrs` から外れたことが多い（家庭の回線ではよく変わる）。`curl -s https://ifconfig.me` で今の IP を調べ、`terraform.tfvars.json` の `home_cidrs` を直して `make plan`・`make apply`。一般に公開していないアプリにも届かなくなっているはず。

## 作れない

- **`OutOfHostCapacity`**: その可用性ドメイン（データセンターの区画）に空きが無い。DB なら `availability_domain_index`、VM なら `vm_availability_domain_index` を替えて再実行する。A1 の VM が作れなければ、時間をおくか E2.1.Micro にする（[基盤の運用](Admin-Operations) の §11.3）。

## デプロイ

### デプロイが始まるまで遅い

Run Command は、送ってから始まるまで最大約 5 分かかる（[仕組み](How-It-Works) の §2）。さらに、VM の上で別の操作が動いていれば、それを待つ。

### デプロイのログを見たい

バケット `bucket-afp-logs` の `<時刻>-deploy-<プロジェクト>.log`（28 日で消える）。`make deploy`・`make rollback` なら、失敗したときにログの終わりが表示される。

### 続けてデプロイした 2 つのバージョンのうち、古いほうが残った

VM で実行される順は、push した順とは限らない。残したいバージョンをデプロイし直してもらう（`make rollback` で前のバージョンに替えてもよい）。

## 自動のデプロイ

### push してもビルドが始まらない

- GitHub の webhook の **Recent Deliveries** を見る。
  - 届いていない: webhook が無い・止まっている。登録し直す（[基盤を立てる](Admin-Setup) の §3.6）。
  - `400`（`Unable to parse message body`）: **Content type** が `application/json` になっていない。
  - 署名の失敗: Secret が違う。Vault の webhook の Secret をコピーし直して貼る。トリガーを作り直す必要は無い。
- 本体を作り直したあとは、トリガーの URL と Secret が新しい。webhook を直す。
- push が `release` ブランチへのものか（タグだけの push では始まらない）。
- そのプロジェクトに `repository` を書いて `make apply` したか。

### ビルドが、手順に入る前に失敗する

`Internal Error fetching build spec file`、ソースを取れない、など。GitHub のトークンの問題であることが多い。

- トークンの期限が切れた → 作り直して Vault に入れる。
- Vault に入れた base64 に改行がある → `| tr -d '\n'` を付けて入れ直す。
- トークンの対象にそのリポジトリが入っていない（`RelatedResourceNotAuthorizedOrNotFound`）→ GitHub でトークンを編集し、リポジトリを足す。

## シークレット

### アプリに秘密の値が届かない・デプロイが secret の読み取りで失敗する

- `secrets` に書いた OCID が正しいか、そのシークレットが base のスタックの Vault の、基盤のコンパートメント（`compartment-afp-main`）にあるか。ほかの場所のシークレットは、VM が読めない。
- 値を変えたあとなら、そのプロジェクトをデプロイし直す（値は次のデプロイから届く）。

## VM の上

### 再起動や作り直しのあと、プロジェクトが起動しない

```sh
make ssh CMD='sudo systemctl status afp-bootstrap --no-pager'
make ssh CMD='sudo journalctl -u afp-bootstrap --no-pager -n 200'
```

- 起動スクリプトは、成功するまで 1 分ごとにやり直す。`platform.tar.gz` が無ければ待ち続ける（`make platform` を実行する）。
- CPU の種類を替えたあとなら、全プロジェクトのデプロイし直しが要る。

### 証明書が取れない

- ゾーンの委任が効いているか: `dig +short NS <dns_zone>` が `make base-outputs` の `dns_nameservers` を返すか（[基盤を立てる](Admin-Setup) の §3.1）。
- プロジェクトのドメインが入口の IP を返すか: `dig +short <名前>.<dns_zone>` と `make outputs` の `public_ip`。違えば `make plan`・`make apply`。
- DNS が向いた直後は、Caddy が証明書を取るまで少しかかる（数分〜十数分）。
- 80 番に外から届くか（証明書の取得に使う）。
- 同じ名前の証明書を短い間に何度も取ると、Let's Encrypt の制限にかかる。時間をおく。
- Caddy のログ: `make ssh CMD='sudo docker compose -p afp-caddy logs --tail 200'`。

### アラームのメールが届いた

メールの件名に、アラームの名前が入る。

| アラーム | すること |
|---|---|
| `alarm-afp-nlb-unhealthy`（外からアプリに届かない） | コンソールで VM の状態を見る。動いていれば `make ssh CMD='sudo docker ps'` で `afp-caddy-caddy-1` が動いているかを見る。止まっていれば `make platform` で Caddy とプロジェクトを起こし直す。VM が止まっていれば [基盤の運用](Admin-Operations) の §11.2 |
| `alarm-afp-check-db`（DB が答えない） | その回のログ（`bucket-afp-logs` の `<時刻>-check-db.log`）と、コンソールの DB システム（`mysql-afp-main`）の状態を見る。HeatWave の保守の時間帯なら、終われば直る。直ったあとの 1 時間ごとの確かめで、アラームは元に戻る |
| `alarm-afp-vm-memory`（VM のメモリが足りない） | `make ssh CMD='sudo docker stats --no-stream'` で、どのコンテナが使っているかを見る。そのプロジェクトに伝えるか、プロジェクトを減らす |
| `alarm-afp-vm-disk`（VM のディスクが足りない） | 下の「ディスクが足りない」 |
| `alarm-afp-backup`（ダンプの失敗） | 下の「ダンプの失敗のメールが届いた」 |

### ダンプの失敗のメールが届いた

アラーム `alarm-afp-backup` のメール。全プロジェクトのダンプ（週 1 回の分か、`PROJECT` を省いた `make backup`）で、1 つ以上のプロジェクトのダンプ、または操作の全体が失敗した。

1. その回のログを見る。バケット `bucket-afp-logs` の `<時刻>-backup.log`（[基盤の運用](Admin-Operations) の §9）。どのプロジェクトが、なぜ失敗したかが書いてある。取れたダンプは `bucket-afp-dumps` にある。
2. 原因を直して、`make backup` でやり直す（1 つだけなら `make backup PROJECT=<名前>`）。

- 結果をアラームに送るのは、`PROJECT` を省いたときだけ。`PROJECT=` を付けたやり直しでは、アラームは変わらない。
- アラームは「直近 1 時間に失敗（0）がある」で鳴るので、失敗から 1 時間たつと元に戻る（やり直しが成功しても、それまでは鳴ったまま）。

- よくある原因: DB が止まっている（コンソールの DB システムの状態。HeatWave の保守の時間帯なら、終われば直る）、ほかの操作が 15 分以上続いていた（`another afp operation holds ...`）。
- VM が止まっていて週 1 回のダンプが動かなかったときは、ダンプの失敗のメールは届かない。VM が止まったことは、`alarm-afp-nlb-unhealthy` のメールで分かる。

### ディスクが足りない

`make ssh CMD='df -h /'` で使用率を見る。アラーム `alarm-afp-vm-disk` は 90% を超えると鳴る。

VM の上でのビルドのレイヤーキャッシュは、1 週間より古いものがビルドのたびに消える。それでも足りなければ、使っていないイメージを消す。

```sh
make ssh CMD='sudo docker system df'
make ssh CMD='sudo docker image prune -a -f'
```

消したイメージは、次の起動やデプロイで OCIR から取り直される。
