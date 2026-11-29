# 基盤を立てる（基盤の管理者向け）

何もないところから基盤を立て、最初のプロジェクトを受け入れるまで。立てたあとの作業は [基盤の運用](Admin-Operations)、中のしくみは [仕組み](How-It-Works)、言葉の意味は [Home](Home) の用語。

## 1. 前提

### アカウントと権限

| もの | 要るか | 理由 |
|---|---|---|
| **OCI のテナンシ**（OCI のアカウント） | 要る | リソースはすべて **ホームリージョン**（アカウントを作ったときのリージョン）に作る。Always Free の VM と DB は、ホームリージョンにしか無料で作れない |
| **PAYG**（従量課金）への切り替え | 要る | 基盤のほとんどは無料枠に収まるが、無料枠の外の少額のリソースも使う（自動のデプロイのビルド・DNS の問い合わせなど）。費用は予算のアラートで監視する（§3.9） |
| **OCI のユーザの権限** | 要る | 基盤はテナンシの直下にコンパートメント・dynamic group（VM などをまとめて権限を与える仕組み）・ポリシーを作る。テナンシの管理者（`Administrators` グループ）のユーザで実行する |
| **GitHub のアカウント** | 自動のデプロイを使うときだけ | プロジェクトのリポジトリを GitHub に置き、OCI DevOps に読ませる |
| **自分のドメイン** | 要る | 基盤は、その下のサブドメイン（例: `example.com` の下の `afp.example.com`）をゾーンとして持ち、各プロジェクトに `<名前>.afp.example.com` を払い出す。親のドメインの DNS に NS レコードを 1 度だけ足せること（DNS のサービスは問わない） |

### 基盤のリポジトリ

基盤のコードは、この wiki の本体のリポジトリにある。ローカルに置いて使う。

- `make` は、ローカルの基盤のコードを **そのまま** 使う。git で管理していなくても、コミットしていない変更があってもよい。タグも要らない（タグは、管理のために付けたければ付ける）。
- VM へは、`make platform` がローカルのコードをアーカイブしてバケット経由で届ける（§3.4）。VM は GitHub を見ない。
- MySQL のバージョンが上がったときの `mysql/VERSION` の更新など、基盤を直すときもローカルのコードを直す。

### ローカルのツール

| ツール | 要るとき |
|---|---|
| OCI CLI（[入れ方](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm)） | いつも |
| git・make・python3・bash | いつも |
| ssh・ssh-keygen | いつも（`make ssh`・`make db-tunnel`） |
| Docker（compose と buildx） | ローカルからデプロイするとき（`make deploy`） |
| Terraform | 基盤のコードを直すときだけ（`make lint`）。plan と apply は OCI の Resource Manager が行う |

OCI CLI の認証は、セッションのトークンが使いやすい。

```sh
oci session authenticate --region <ホームリージョン> --profile-name afp
export OCI_CLI_PROFILE=afp OCI_CLI_AUTH=security_token
```

- `<ホームリージョン>` は `ap-tokyo-1` のような識別子。コンソールの右上のリージョンの一覧で分かる。
- セッションは約 1 時間で切れる。切れたら `oci session refresh`、だめなら `oci session authenticate` をやり直す。長いジョブの間は `make` が自分で延ばす。

## 2. 設定のディレクトリ

**基盤のコードがしくみ、設定のディレクトリが環境ごとの値**（自分のテナンシ・ゾーン・通知のアドレス・プロジェクトの一覧）を持つ。設定は、基盤のコードの 1 つ上のディレクトリに置くのが既定。各プロジェクトのコードも、基盤のコードに並べて置く（基盤の管理者とプロジェクトの管理者は、たいてい同じ人なので、1 か所にまとまっているほうが分かりやすい）。

```
afp-config/                  # settings (keep them private)
  platform/                  # the platform code
  hello/                     # a project's code (here: the sample)
  app-a/                     # another project's code
  terraform.tfvars.json      # values of this environment and the project list
```

設定のディレクトリを git のリポジトリにするなら、基盤のコードと各プロジェクトのリポジトリは、サブモジュールにする。

```sh
cd afp-config
git submodule add <基盤のリポジトリの URL> platform
git submodule add <プロジェクトのリポジトリの URL> app-a
```

- `make` は、いつも `platform/` の中で実行する（ローカルで。VM の中ではない）。値は、`platform/` の親のディレクトリの `terraform.tfvars.json` から読む。別の場所にするなら、環境変数 `AFP_CONFIG_DIR` でディレクトリを指す。
- 設定のディレクトリを git で管理するか（非公開のリポジトリにするか）は自由。管理するなら、公開しない。
- **パスワードや API キーなどの秘密の値は、設定にも書かない**。OCI Vault に手で作り、設定にはその OCID だけを書く（§3.5）。秘密でない値（通知のメールのアドレス・プロジェクトの設定値など）は、設定に書いてよい。

### `terraform.tfvars.json`

```json
{
  "tenancy_ocid": "ocid1.tenancy.oc1..xxxx",
  "region": "<ホームリージョン>",
  "home_cidrs": ["192.0.2.10/32"],
  "https_public": false,
  "dns_zone": "afp.example.com",
  "notification_email": "ops@example.com",
  "projects": [
    {"name": "app-a", "vm": "main"}
  ]
}
```

| 変数 | 中身 | 取り方 |
|---|---|---|
| `tenancy_ocid` | テナンシの OCID（OCI のリソースの ID） | `oci session authenticate` のあとの `~/.oci/config` の `tenancy=` の行 |
| `region` | ホームリージョン | §1 |
| `home_cidrs` | 管理者のローカルのネットワーク。DB と VM への保守用の接続口（Bastion）と、公開しないときのアプリは、ここからだけ届く | `curl -s https://ifconfig.me` などでローカルの IP を調べ、`/32` を付ける。家庭の回線で IP が変わったら、直して `make plan`・`make apply` |
| `https_public` | アプリを一般に公開するか。`false`（既定）なら `home_cidrs` からだけ届く | 入口（ロードバランサー）で、全プロジェクトに一律に効く |
| `dns_zone` | 基盤のゾーン。各プロジェクトのドメインは `<名前>.<dns_zone>` になる | 自分のドメインの下のサブドメインを 1 つ決める（例: `afp.example.com`）。ほかで使っていない名前にする |
| `notification_email` | 通知のメールを受けるアドレス（自動のデプロイのビルドとデプロイの成否・週 1 回の DB のダンプの失敗・基盤の監視のアラーム・予算のアラート（§3.9）） | 基盤の管理者のアドレス。最初の `make apply` で確認のメールが届く（§3.3） |
| `projects` | 基盤にデプロイするプロジェクトの一覧。1 つのプロジェクトに 1 項目。最初は空（`[]`）でもよい | プロジェクトの管理者から伝えられたもの |
| `github_token_secret_id` | 自動のデプロイで GitHub を読むトークンの、Vault のシークレットの OCID。`repository` のあるプロジェクトがあるときだけ要る | §3.6 で手で作る |

`projects` の 1 項目は、上の例の 2 つ（名前・デプロイ先の VM）だけでデプロイできる。ドメインは名前から決まる（`app-a` なら `app-a.afp.example.com`）。`vm` は基盤が作る VM の名前で、今は `main` だけ。プロジェクトが必要とするときだけ、次を足す。

| 項目 | 足すとき | 例 |
|---|---|---|
| `port` | アプリが 8080 番以外で待ち受けるとき | `"port": 3000` |
| `repository` | GitHub への push で自動でデプロイしたいとき（§3.6） | `"repository": "https://github.com/<owner>/app-a"` |
| `env` | アプリに秘密でない設定値を渡すとき | `"env": {"EXAMPLE_SETTING": "on"}` |
| `generate` | アプリが、値は何でもよい秘密の値（署名鍵など）を使うとき。基盤が生成する | `"generate": ["EXAMPLE_SIGNING_KEY"]` |
| `secrets` | アプリが外部のサービスの API キーなどの秘密の値を使うとき。値は Vault に手で作り、OCID を書く（§3.5） | `"secrets": {"EXAMPLE_API_KEY": "ocid1.vaultsecret.oc1..xxxx"}` |

それぞれの意味と決まりは [プロジェクトをデプロイする](Project-Owner-Guide) の §2。

ほかの変数（どれも省ける）: VM のシェイプ（`vm_shape`。既定は A1。Arm の VM で、Always Free で合計 2 OCPU・12 GB まで）・VM や DB を作る可用性ドメイン（`vm_availability_domain_index`・`availability_domain_index`）・VM だけを作り直すための数（`vm_generation`）など。すべての変数と意味は、基盤のリポジトリの `terraform/main/variables.tf` の `description` にある。予算の額（`budget_amount`）は base のスタックの変数で、§3.9 と `terraform/base/variables.tf` にある。

### SSH 鍵

用意しなくてよい。`make ssh` と `make db-tunnel` は、そのたびに使い捨ての SSH 鍵を作り、終わったら消す。ローカルに要るのは `ssh` と `ssh-keygen` のコマンドだけ。

## 3. 立てる順番

```mermaid
flowchart TB
  a["1. make base-plan → make base-apply<br/>コンパートメント・Vault とそのキー・DNS のゾーン<br/>親のドメインから委任する"] --> b["2. make plan → make apply<br/>それ以外のすべて"]
  a -.-> g["5・6. 要るときだけ: 秘密の値と GitHub のトークンを<br/>Vault に手で作り、OCID を設定に書く"]
  g -.-> b
  b --> c["3. 確認のメールのリンクを開く"]
  b --> d["4. make platform<br/>VM に基盤のコードを入れる"]
  b -.-> e["6. 自動のデプロイを使うなら<br/>webhook を登録する"]
  d --> h["7. ドメインをプロジェクトに知らせる"]
  h --> i["8. 最初のバージョンをデプロイする"]
  e -.-> i
```

### 3.1 base のスタック

基盤の Terraform は、Resource Manager の 2 つのスタックに分かれる。スタックは、初めての `make base-plan`・`make plan` が自分で作る（コンソールで作らなくてよい）。

| スタック | 中身 | 消すか |
|---|---|---|
| base（`stack-afp-base`） | コンパートメント・Vault・Vault のキー・DNS のゾーン・予算（`budget_amount` を書いたとき。§3.9） | 消さない（Vault は消しても 7〜30 日残り、その間コンパートメントを消せなくする。ゾーンは作り直すと委任をやり直すことになる） |
| 本体（`stack-afp-main`） | それ以外のすべて（ネットワーク・ロードバランサー・Bastion・DB・シークレット・バケット・DNS のレコード・VM・DevOps など） | `make destroy` で消して作り直せる |

```sh
cd afp-config/platform
make base-plan     # shows the plan
make base-apply    # applies it
```

- `make base-plan`・`make plan` は、ローカルの `terraform/` をそのまま送り、Terraform の plan の結果を画面に出す。何が作られ・変わり・消えるかを読んでから、apply する。
- `make base-apply`・`make apply` は、plan のあとに `terraform/` を直していたら断る（plan を見たものと違うものを apply しないため）。そのときは plan からやり直す。

**ゾーンを委任する**（最初の 1 回だけ）: 親のドメイン（例: `example.com`）の DNS に、基盤のゾーンのネームサーバーを NS レコードとして足す。足すまで、プロジェクトのドメインは外から引けず、証明書も取れない。

```sh
make base-outputs    # dns_nameservers=["ns1.p201.dns.oraclecloud.net", ...]
```

1. 親のドメインの DNS のサービスで、名前 `afp`（`dns_zone` の、親のドメインを除いた部分）の NS レコードを作り、`dns_nameservers` の値をすべて入れる。
2. 委任が効いたかを確かめる（DNS のサービスによって、数分〜数時間かかる）。

   ```sh
   dig +short NS afp.example.com    # shows the name servers of dns_nameservers
   ```

### 3.2 本体のスタック

```sh
make plan
make apply
```

- `make apply` は、プロジェクトごとの DNS のレコード（`<名前>.<dns_zone>` → ロードバランサーの公開 IP）も作る。各プロジェクトのドメインは `make outputs` の `domains` に出る。

- `make apply` は、Terraform のあとに次も行う。
  - `repository` のあるプロジェクトの、GitHub のトリガー（GitHub からの通知を受けるエンドポイント）と、その webhook の Secret（Vault）を作る。新しく作ったものは、webhook の登録に使う値を表示する（§3.6）。
  - VM に起動スクリプト（VM の上で、基盤のコードを取ってプロジェクトの状態を揃えるもの）を送る。待たずに終わり、結果は表示された ID で `make command-result ID=<ID>` で見られる。
- DB や VM が `OutOfHostCapacity`（空きが無い）で作れないときは、[管理者の困ったとき](Admin-Troubleshooting)。

### 3.3 通知のサブスクリプションを確かめる

`notification_email` のアドレスに、トピック `topic-afp-devops` のサブスクリプションを確かめるメールとして、OCI から確認のメール（「OCI Notifications Service Subscription Confirmation」）が届く。本文の **Confirm subscription** を開く。開かないと、どの通知も届かない。迷惑メールのフォルダに入ることがある。

### 3.4 基盤のコードを VM に入れる

VM は、バケット `bucket-afp-deploy` の `platform.tar.gz`（基盤のコード）を取って動く。最初は無いので、VM は待っている。

```sh
make platform
```

- ローカルの `platform/` のコード（VM と自動のデプロイのビルドが使う部分）を、そのまま tar.gz にまとめてバケットに置く。コミットもタグも要らない。
- VM にコードが入り、DB のユーザ・入口の設定・timer（週 1 回の DB のダンプと、1 時間ごとの DB とディスクの確かめ）・プロジェクトの起動までを済ませ、終わるまで待つ。Run Command で送るので、始まるまで最大約 5 分かかる。

### 3.5 秘密の値を Vault に手で作る

**何のためか**: プロジェクトのアプリが、外部のサービスの API キーのような秘密の値を使うことがある。その値は設定にも書けないので、Vault に置き、基盤がデプロイのたびに環境変数としてコンテナに渡す（しくみは [プロジェクトをデプロイする](Project-Owner-Guide) の §2）。外部のサービスが発行した値は基盤には作れないので、管理者が Vault に **手で** 作る。Terraform は作らない。

**要るとき**: プロジェクトの項目に `secrets` を書くときと、GitHub のトークン（§3.6）。無ければ飛ばす。

例: プロジェクト `app-a` のアプリが、外部のサービスの API キーを環境変数 `EXAMPLE_API_KEY` で読む。

1. 外部のサービスで発行された値を用意する（プロジェクトの管理者が別の人なら、受け取る）。
2. base のスタックの出力（コンパートメント・Vault・キー）を使って、シークレットを作る。名前は自由（ほかと重ならないこと）。

   ```sh
   eval "$(make -s base-outputs | grep -E '^(compartment_id|vault_id|key_id)=')"
   read -rs VALUE    # paste the value and press Enter; nothing is shown
   oci vault secret create-base64 --compartment-id "$compartment_id" --vault-id "$vault_id" --key-id "$key_id" \
     --secret-name app-a-example-api-key \
     --secret-content-content "$(printf '%s' "$VALUE" | base64 | tr -d '\n')" \
     --query data.id --raw-output    # prints the OCID
   unset VALUE
   ```

3. 表示された OCID を、プロジェクトの項目に書く: `"secrets": {"EXAMPLE_API_KEY": "ocid1.vaultsecret.oc1..xxxx"}`。`make plan`・`make apply`。
4. 値は、そのプロジェクトの **次のデプロイから** アプリに届く。

- **base64 に改行を入れない**（`| tr -d '\n'`）。GNU の `base64` は 76 文字ごとに改行を入れ、改行も値の一部になってしまう。
- 必ず base のスタックの Vault と、基盤のコンパートメント（`compartment-afp-main`）に作る。VM が読めるのはそこだけ。
- 手で作ったシークレットは Terraform の外なので、本体のスタックを作り直しても残る。プロジェクトを外しても残るので、要らなくなったら手で消す（`oci vault secret schedule-secret-deletion --secret-id <OCID>`）。
- 値を変えるときは、同じシークレットに新しいバージョンを入れる（`oci vault secret update-base64 --secret-id <OCID> --secret-content-content ...`）。次のデプロイから届く。

### 3.6 自動のデプロイを使うとき: GitHub のトークンと webhook

**何のためか**: 自動のデプロイでは、OCI DevOps が、GitHub への push の通知（webhook）を受けてビルドを始め、プロジェクトのリポジトリ（非公開でよい）を読む。そのために、リポジトリを読むトークンと、webhook の登録が要る。

**要るとき**: `repository` を書いたプロジェクトがあるときだけ。

**GitHub のトークン**（基盤で 1 本。最初の 1 回と、期限が来たとき）:

1. GitHub の **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**。
   - **Repository access**: **Only select repositories** で、自動のデプロイを使うプロジェクトのリポジトリを選ぶ。
   - **Permissions**: **Contents** を **Read-only**（Metadata の読み取りは自動で付く）。
   - **Expiration**: 期限を決める。切れると、ビルドがソースを取れなくなる。
2. 値を Vault に手で作り（§3.5 と同じ作り方。名前は例えば `github-token`）、表示された OCID を設定の `github_token_secret_id` に書いて、`make plan`・`make apply`。
   - base64 に改行があると、DevOps はトークンを使えない。
   - 期限が来て作り直したときは、同じシークレットに新しいバージョンを入れる（`oci vault secret update-base64`）。OCID は変わらない。

**webhook**（プロジェクトごとに 1 回）: `make apply` がトリガーを作ったときに、次のように表示する。

```
Created trigger trigger-afp-app-b. Register a webhook in the GitHub repository of app-b:
  Payload URL: https://...
  Secret:      in Vault secret ocid1.vaultsecret.oc1..xxxx; copy it with:
    oci secrets secret-bundle get --region <リージョン> --secret-id ocid1.vaultsecret.oc1..xxxx --query 'data."secret-bundle-content".content' --raw-output | base64 -d | pbcopy
  Content type: application/json; events: Just the push event.
```

1. 表示されたコマンドを実行し、webhook の Secret の値をクリップボードにコピーする（画面には出ない。`pbcopy` は macOS のもの。Linux なら `xclip -selection clipboard` など）。
2. プロジェクトのリポジトリの **Settings → Webhooks → Add webhook** を開き（リポジトリの管理の権限が要る）、次のように入れる。
   - **Payload URL**: 表示された URL
   - **Content type**: **`application/json`**（既定のままだと受け付けられない）
   - **Secret**: 1 でコピーした値
   - **SSL verification**: Enable のまま
   - **Which events**: **Just the push event.**
3. 登録したら、webhook の **Recent Deliveries** の最初（ping）が緑になっているかを見る。

**値をもう一度見る**（表示を見逃したとき）: 表示は、トリガーを新しく作ったときだけ出る。2 回目からの `make apply` では出ず、出し直す `make` も無い。OCI CLI で取り出す（例は `app-a`）。

```sh
make outputs    # devops_project_id=..., compartment_id=...
# Payload URL
TRIGGER_ID="$(oci devops trigger list --project-id <devops_project_id> --display-name trigger-afp-app-a --all \
  --query 'data.items[0].id' --raw-output)"
oci devops trigger get --trigger-id "$TRIGGER_ID" --query 'data."trigger-url"' --raw-output
# The OCID of the webhook secret (free-form tag afp-webhook=<project>)
oci vault secret list --compartment-id <compartment_id> --lifecycle-state ACTIVE --all \
  --query "data[?\"freeform-tags\".\"afp-webhook\"=='app-a'].id | [0]" --raw-output
```

Secret の値は、出てきた OCID を、上の表示の `oci secrets secret-bundle get ... | base64 -d | pbcopy` の `--secret-id` に入れてコピーする（Secret の値は、トリガーの側からは作ったときにしか取れない）。

### 3.7 プロジェクトに知らせる

- プロジェクトのドメイン（`make outputs` の `domains`。`<名前>.<dns_zone>`）。DNS は基盤が向けるので、プロジェクトの側ですることは無い。
- 一般に公開しているか（`https_public`）。
- 自動のデプロイの成否のメールは、`notification_email` に届くこと。
- アプリのログは、全プロジェクトの分が OCI Logging の 1 つのログに混ざって送られること（[基盤の運用](Admin-Operations) の §9）。

### 3.8 最初のバージョン

- ローカルからのデプロイ: プロジェクトのディレクトリを指して `make deploy`（[基盤の運用](Admin-Operations) の §3）。
- 自動のデプロイ: プロジェクトのリポジトリの `release` に push する。
- 一通りを確かめるなら、サンプルの [afp-example-hello](../../afp-example-hello) をデプロイする（設定のディレクトリに `hello/` として置く。§2）。`projects` に `hello` の項目を足して `make plan`・`make apply` し、起動スクリプトが終わったのを確かめてから（[基盤の運用](Admin-Operations) の §2「足すとき」）、`make deploy`。`https://hello.<dns_zone>/` で開ける。

### 3.9 費用の監視

費用は、予算（OCI の Budgets）のアラートで見る。

**基盤のコンパートメントの予算**: `terraform.tfvars.json` に `budget_amount`（月の予算の額）を書くと、base のスタックが、基盤のコンパートメント（`compartment-afp-main`）の予算 `budget-afp-main` と、アラートのルール `alertrule-afp-main` を作る。

```json
  "budget_amount": 1000
```

- 額は **テナンシの通貨**（請求の通貨）で、整数で書く。1 以上。
- その月の実際の費用が、予算の額（100%）に達したら、`notification_email` にメールが届く。
- 基盤のコンパートメントの費用だけを見る。テナンシのほかのリソースの費用は入らないので、基盤の分が増えたことが分かる。
- 書かなければ、予算は作らない。あとで消せば、`make base-plan`・`make base-apply` で予算も消える。
- 書いたり変えたりしたら、`make base-plan`・`make base-apply`（本体の `make plan`・`make apply` では変わらない）。
- 1 つのコンパートメントに作れる予算は 1 つだけ。基盤のコンパートメントに手で予算を作っていたら、先に消す。
- 予算はテナンシのルートに作られる。base を apply する人に、ルートで予算を扱う権限が要る（テナンシの管理者なら足りる）。

**テナンシ全体の予算**: 基盤は作らない。要るなら、OCI のコンソールの **Billing & Cost Management → Budgets** で手で作る。PAYG に切り替えたら、最初に作っておく。

- 無料枠の外でお金がかかるのは、主に自動のデプロイのビルドの時間と、DNS の問い合わせ（100 万回あたり 0.85 USD ほど）。個人の規模では、どちらも小さい。
