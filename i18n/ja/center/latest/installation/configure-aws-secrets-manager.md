---
id: configure-aws-secrets-manager
title: "AWS Secrets Manager を使用するように akaBot Center を構成する"
sidebar_label: "AWS Secrets Manager の構成"
sidebar_position: 24
description: "オンプレミス環境および AWS インスタンス（EC2、ECS、EKS）で akaBot Center の AWS Secrets Manager 連携を構成する手順。"
displayed_sidebar: centerSidebar
---

# AWS Secrets Manager を使用するように akaBot Center を構成する

本ガイドでは、システム管理者および DevOps エンジニア向けに、**オンプレミス**環境および **AWS インスタンス（EC2 / ECS / EKS）**環境で **akaBot Center**（`v5.x`）と **AWS Secrets Manager** を連携するための構成手順を説明します。

akaBot Center UI 上での操作手順（Agent、Asset、`Get Asset`、`Set Asset`）については、[AWS Secrets Manager ユーザーガイド](../user-guide/aws-secrets-manager.md) を参照してください。

---

## 1. 前提条件とアーキテクチャ概要

- **akaBot Center:** `spring-cloud-aws-starter-secrets-manager` を備えた `v5.x`。
- **AWS アカウント:** AWS Secrets Manager でのシークレット作成および IAM ポリシー / ロール / ユーザーの作成権限。
- **読み取り専用モデル:** akaBot Center に必要なのは読み取り権限（`secretsmanager:ListSecrets` および `secretsmanager:GetSecretValue`）のみです。シークレットの作成・更新・ローテーションは AWS コンソール上で一元管理します。

---

## 2. AWS コンソールでのシークレット作成と命名規約

### 2.1. 推奨命名規約

一貫した形式 **`<env>/akabot/<種別>/<名称>`**（小文字、先頭の `/` なし、かつ Agent フォームの検証を通過するよう 50 文字以下）を使用してください。

| 用途 | 命名パターン | シークレット名の例 | フラット JSON 値の例 |
| :--- | :--- | :--- | :--- |
| **Agent 資格情報** | `` `<env>/akabot/credential/<bot>` `` | `prod/akabot/credential/bot-01` | `` `{"username": "DOMAIN\\bot-01", "password": "YourPassword!123"}` `` |
| **Asset（`AWS_SECRET`）** | `` `<env>/akabot/asset/<asset>` `` | `prod/akabot/asset/erp-api` | `` `{"apiUrl": "https://api.example.com", "apiKey": "sk-example"}` `` |

### 2.2. シークレット値の必須ルール

- **フラットな JSON キー・バリュー形式のみ:** akaBot Center で使用するシークレットは、すべての値が文字列（`string`）であるフラットな JSON オブジェクトである必要があります。プレーンテキストやネストされた JSON オブジェクト・配列は解析できず、`Get Asset` が `{}` を返します。
- **Agent 資格情報の必須キー:** `username` と `password`（または `user-mapping` / `pass-mapping` で指定したカスタムキー）の両方が空でない値で存在する必要があります。
  - `username` が欠落または空の場合、AWS からの資格情報取得がスキップされます。
  - `password` が欠落または `null` の場合、Agent のハートビート時に暗号化エラーが発生します。
- **先頭に `/` を付けない:** `/prod/...` と `prod/...` を混在させると、AWS のプレフィックス検索（`ListSecrets`）や IAM ARN マッチングで別パスとして扱われます。

### 2.3. AWS コンソールでの作成手順

1. **AWS コンソール**にサインインし、対象 **リージョン**（例: `ap-southeast-1`）を選択して **Secrets Manager** を開きます。
2. **新しいシークレットを保存する**をクリックし、**その他のシークレットのタイプ**を選択します。
3. 上記ルールに従い **キー/値のペア** を入力します。
4. 暗号化キーはデフォルト（`aws/secretsmanager`）のままにするか、カスタマーマネージド KMS キーを選択します *(カスタム KMS キーを使用する場合は、以下の IAM ポリシーにそのキー ARN に対する `kms:Decrypt` 権限を追加してください)*。
5. **次へ**をクリックして **シークレット名**（例: `prod/akabot/credential/bot-01`）を入力し、必要に応じて自動ローテーションを設定して **保存** をクリックします。

---

## 3. 読み取り専用 IAM ポリシーの作成

1. **IAM → ポリシー → ポリシーを作成 → JSON** タブを開きます。
2. 以下のポリシーを貼り付けます（`<REGION>` と `<ACCOUNT_ID>` を置き換えてください）。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListSecretsForSelectKey",
      "Effect": "Allow",
      "Action": "secretsmanager:ListSecrets",
      "Resource": "*"
    },
    {
      "Sid": "ReadAllowedSecretsOnly",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:prod/akabot/*"
    }
  ]
}
```

:::note
AWS IAM では `secretsmanager:ListSecrets` に `"Resource": "*"` が必須です。`secretsmanager:GetSecretValue` は対象プレフィックス ARN（`prod/akabot/*`）に厳密に制限してください。
:::

3. ポリシー名（例: `AkaBotCenterSecretsReadOnly`）を入力し、**ポリシーを作成**をクリックします。

---

## 4. 2 つの構成オプションの違い

`application-prod.yml` と `application.yml` を編集する前に、**独立した 2 つの構成オプション**の違いを確認してください。

| オプション | 対象 | 実行タイミング | 必須か |
| :--- | :--- | :--- | :--- |
| **オプション 1: `spring.config.import`** | **akaBot Center サーバー本体**（`spring.datasource.username` / `password` などの DB・サーバー設定を AWS から読み込み） | **アプリケーション起動時に 1 回のみ** | **任意。** DB 設定を YAML に直接記述している場合はこのブロックを削除してください。 |
| **オプション 2: `spring.cloud.aws.secretsmanager` + `server.aws-secrets-manager`** | **Agent と Workflow**（UI で **AWS Secrets Manager** を有効化、**Choose secret key**、ハートビート時のログイン、`Get Asset`） | **稼働中に継続的に実行** | Agent・Asset で AWS Secrets Manager を使用する場合は**必須**。 |

### 任意: `spring.config.import` 用の DB 設定入力方法

akaBot Center 本体の DB 資格情報を AWS シークレット（例: `prod/akabot/db`）に保存する場合、次の 2 通りの方法があります。

- **方法 1（推奨 — Spring Boot プロパティ名をそのままキーにする）:**
  `prod/akabot/db` に以下を保存します。
  ```json
  {
    "spring.datasource.url": "jdbc:mysql://<db-host>:3306/aka_orchestrator?useUnicode=true&characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true",
    "spring.datasource.username": "akabot_user",
    "spring.datasource.password": "StrongDbPassword!123"
  }
  ```
  その後、`application-prod.yml` の `spring.datasource` 配下にある固定の `url`、`username`、`password` 行を削除またはコメントアウトします。

- **方法 2（AWS RDS 管理シークレットの `host`, `port`, `dbname`, `username`, `password` を参照する）:**
  `application-prod.yml` で `${...}` を使って参照します。
  ```yaml
  spring:
    config:
      import:
        - optional:aws-secretsmanager:prod/akabot/db
    datasource:
      url: jdbc:mysql://${host}:${port}/${dbname}?useUnicode=true&characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true
      username: ${username}
      password: ${password}
  ```

:::warning
`spring.config.import` には必ず `optional:` プレフィックスを付ける（例: `optional:aws-secretsmanager:prod/akabot/db`）か、DB 設定を AWS に保存しない場合はブロック自体を削除してください。`optional:` がない状態で該当シークレットが存在しないと、起動に失敗します。
:::

---

## 5. デプロイ環境別の構成手順

### 5.1. オンプレミス環境

オンプレミスサーバーには AWS IAM ロールがないため、専用の読み取り専用 IAM ユーザーで認証します。

1. **IAM ユーザーとアクセスキーの作成:**
   - **IAM → ユーザー → ユーザーを作成**（例: `akabot-center-onprem`）で `AkaBotCenterSecretsReadOnly` をアタッチします。
   - **セキュリティ認証情報 → アクセスキーを作成**（*AWS 外部で実行されるアプリケーション*）からキーを発行し、サーバーの OS 環境変数 `AWS_ACCESS_KEY_ID` と `AWS_SECRET_ACCESS_KEY` に設定します。
2. **アウトバウンドネットワークの許可:**
   - `https://secretsmanager.<region>.amazonaws.com` へのアウトバウンド **HTTPS（ポート 443）** を許可します。
   - 社内プロキシを経由する場合は、Tomcat の `setenv.bat`（Windows）または `setenv.sh`（Linux）に `-Dhttps.proxyHost=<proxy-host> -Dhttps.proxyPort=<proxy-port>` を追加します。
3. **`application-prod.yml` および `application.yml` の更新:**

```yaml
spring:
  # オプション 1（任意）: 起動時に AWS から DB 設定を読み込む場合のみコメント解除
  # config:
  #   import:
  #     - optional:aws-secretsmanager:prod/akabot/db
  cloud:
    aws:
      region:
        static: ap-southeast-1
      credentials:
        access-key: ${AWS_ACCESS_KEY_ID:}
        secret-key: ${AWS_SECRET_ACCESS_KEY:}
      secretsmanager:
        enabled: true

server:
  aws-secrets-manager:
    root-path-credential: prod/akabot/credential
    root-path-asset: prod/akabot/asset
    credential:
      user-mapping: username
      pass-mapping: password
    cache-refresh-interval: 3600000 # 1 時間 (ms)
```

---

### 5.2. AWS インスタンス環境（EC2 / ECS / EKS）

AWS 上で稼働する場合は、固定アクセスキーではなく **IAM ロール** を使用してください。

1. **IAM ロールのアタッチ:**
   - **EC2**、**ECS タスク**、または **EKS ServiceAccount（IRSA）** 用の **IAM ロール** を作成し、`AkaBotCenterSecretsReadOnly` をアタッチします。
   - EC2 インスタンス（**アクション → セキュリティ → IAM ロールを変更**）、ECS タスク定義（`taskRoleArn`）、または EKS ServiceAccount にロールを割り当てます。
2. **VPC ネットワーク構成:**
   - インターネットまたは NAT Gateway 経由で接続可能な場合、セキュリティグループでアウトバウンド HTTPS（`443`）を許可します。
   - 閉域プライベートサブネットの場合は、`com.amazonaws.<region>.secretsmanager` の **VPC インターフェースエンドポイント**（**プライベート DNS** 有効）を作成し、Center のセキュリティグループからのインバウンド HTTPS（`443`）を許可します。
3. **`application-prod.yml` および `application.yml` の更新**（インスタンスの IAM ロールを自動利用するため、`access-key` と `secret-key` は空欄にします）:

```yaml
spring:
  config:
    import:
      # オプション 1（任意）: DB 設定を YAML に直接記述する場合は削除
      - optional:aws-secretsmanager:prod/akabot/db
  cloud:
    aws:
      region:
        static: ap-southeast-1
      credentials:
        access-key:
        secret-key:
      secretsmanager:
        enabled: true

server:
  aws-secrets-manager:
    root-path-credential: prod/akabot/credential
    root-path-asset: prod/akabot/asset
    credential:
      user-mapping: username
      pass-mapping: password
    cache-refresh-interval: 3600000 # 1 時間 (ms)
```

---

## 6. 構成後の確認チェックリスト

1. **akaBot Center** を再起動します。
2. **Agent → + Create New** を開き、**Secrets Manager** ドロップダウンに **AWS Secrets Manager** が表示されることを確認します。
3. **Choose secret key** をクリックし、`root-path-credential` のフォルダとシークレット一覧が正しく読み込まれることを確認します。
4. **Asset → + Create New** を開き、**Type** ドロップダウンに **`AWS_SECRET`** が表示されることを確認します。
5. 日常の操作手順については、[AWS Secrets Manager ユーザーガイド](../user-guide/aws-secrets-manager.md) に進んでください。
