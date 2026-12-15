---
id: aws-secrets-manager
title: "AWS Secrets Manager ユーザーガイド"
sidebar_label: "AWS Secrets Manager"
sidebar_position: 4
description: "akaBot Center で Agent 資格情報および Asset に AWS Secrets Manager を使用する手順。"
displayed_sidebar: centerSidebar
---

# AWS Secrets Manager ユーザーガイド

**AWS Secrets Manager** 連携を使用すると、**Agent** の Windows ログイン資格情報や **Asset** の機密設定値を AWS 上で安全に一元管理でき、akaBot Center に平文のパスワードを保存する必要がなくなります。

:::tip
**基本原則:** 実際のパスワードや機密値は常に **AWS Secrets Manager** に保存されます。akaBot Center には **Secret Name**（参照キー）のみが保存され、Agent や Workflow の実行時に自動で実際の値が取得されます。
:::

> **前提条件:** 事前にシステム管理者が AWS Secrets Manager 連携を有効化している必要があります。画面に **AWS Secrets Manager** が表示されない場合は、[AWS Secrets Manager を使用するように akaBot Center を構成する](../installation/configure-aws-secrets-manager.md) を参照してください。

---

## 1. 概要

akaBot Center では次の 2 つの領域で AWS Secrets Manager を利用できます。

| 対象領域 | Center での設定内容 | 実行時の動作 |
| :--- | :--- | :--- |
| **Agent 資格情報** | **AWS Secrets Manager** を選択し、**Secret Name** を指定します（パスワード入力不要）。 | Agent がハートビートを送信してジョブを受信する際、Center が AWS から実際のユーザー名とパスワードを取得し、暗号化して Agent に送信します。 |
| **Asset（`AWS_SECRET`）** | Type に **`AWS_SECRET`** を選択し、**Secret Name** を指定します（**Common Value** または **Value Per Agent**）。 | Workflow が **Get Asset** を呼び出すと、Center が AWS からすべてのキー・バリューを取得し、JSON 文字列として返却します。 |

![AWS Secrets Manager 連携概要フロー](/static/img/center-aws-secrets-flow-overview-ja.png)

---

## 2. Agent 資格情報での AWS Secrets Manager の使用

AWS Secrets Manager に保存した資格情報を使って Agent を Windows マシンに自動ログインさせる手順です。

![AWS Secrets Manager を使用した Agent 構成](/static/img/center-aws-secrets-agent.png)

### 手順
1. 左側ナビゲーションメニューから **Agent** **`(1)`** を開き、**+ Create New** をクリックします（または既存 Agent を編集します）。
2. 基本情報（**Name**、**Machine name**、**Agent Group**、必要に応じて **Description**）を入力します。
3. **Secrets Manager** ドロップダウン **`(2)`** で **`AWS Secrets Manager`** を選択します。
   - パスワード入力欄が自動的に非表示になります。
   - ユーザー名欄のラベルが **Secret key \*** に切り替わります。
4. **`Choose secret key`** **`(3)`** をクリックして **Choose path** ダイアログを開きます。
   - 設定済みのルートフォルダ（例: `prod/akabot/credential/`）を選択します **`(1)`**。

   ![Choose path ダイアログ - ルートフォルダ](/static/img/center-aws-secrets-choose-path-root.png)

   - 対象の **Secret Name**（例: `prod/akabot/credential/bot-01`）をクリックします **`(1)`**。

   ![Choose path ダイアログ - シークレット選択](/static/img/center-aws-secrets-choose-path-secret.png)

5. 選択したパスが **Secret key \*** **`(4)`** に自動入力されたことを確認します（直接入力も可能です）。
6. **Save** **`(5)`** をクリックして保存します。

:::note
**Choose path** ダイアログにはシークレットの **名前** のみが表示され、パスワードや機密値が表示されることはありません。
:::

---

## 3. `AWS_SECRET` Asset の作成と使用

### 3.1. `AWS_SECRET` Asset の作成

![AWS_SECRET タイプの Asset 作成](/static/img/center-aws-secrets-asset.png)

1. 左側ナビゲーションメニューから **Asset** **`(1)`** を開き、**+ Create New** をクリックします。
2. 一意の **Name** を入力し、**Type \*** **`(2)`** に **`AWS_SECRET`** を選択します。
3. 適用範囲 **`(3)`** を選択します。
   - **Common Value:** すべての Agent で共通の Secret Name を使用します。
   - **Value Per Agent:** Agent ごとに個別の Secret Name を割り当てます。
4. **`Choose secret key`** **`(4)`** をクリックして AWS から Secret Name を選択します（**Value \*** **`(5)`** へ直接入力も可能です）。
5. **Save** **`(6)`** をクリックします。

### 3.2. Workflow での値の読み取り（`Get Asset`）

Workflow が `AWS_SECRET` タイプの Asset に対して **Get Asset** を実行すると、次のように動作します。
1. Agent または Studio が akaBot Center に Asset を要求します。
2. Center が保存済みの **Secret Name**（**Common Value** または該当する **Value Per Agent**）を解決します。
3. Center が AWS Secrets Manager からすべてのキー・バリューを取得し、**JSON 文字列**（型: `STRING`）として返却します。例:
   ```json
   {"apiUrl": "https://api.example.com", "apiKey": "sk-example"}
   ```
4. Workflow 側では **Deserialize JSON** を使用して各フィールドを読み取ります。

### 3.3. `Set Asset` に関する重要な注意事項

:::warning
**Set Asset** アクティビティは AWS Secrets Manager へ値を書き込みません。
- `AWS_SECRET` タイプの Asset に対して **Set Asset** を呼び出すと、akaBot Center のデータベースに保存されている **Secret Name** 自体が上書きされます。
- 別の既存の AWS Secret Name へ参照先を切り替えたい場合のみ **Set Asset** を使用してください。
- 実際のパスワードや生データを **Set Asset** に渡さないでください。Center 内の Secret Name が上書きされ、以降の **Get Asset** が失敗する原因になります。
:::

---

## 4. 実行時の詳細インタラクションフロー

### 4.1. UI 設定フロー（`Choose secret key`）

![UI 設定フロー - Choose secret key](/static/img/center-aws-secrets-flow-ui-select-ja.png)

### 4.2. Agent ハートビートと資格情報取得フロー

![Agent ハートビートと資格情報取得フロー](/static/img/center-aws-secrets-flow-heartbeat-ja.png)

### 4.3. Workflow の `Get Asset` フロー

![Workflow Get Asset フロー](/static/img/center-aws-secrets-flow-get-asset-ja.png)

### 4.4. Workflow の `Set Asset` とシークレットローテーションフロー

![Workflow Set Asset とシークレットローテーションフロー](/static/img/center-aws-secrets-flow-set-asset-rotation-ja.png)

---

## 5. パスワードやシークレット値の更新（ローテーション）

実際の値は AWS 側で一元管理されるため、更新時は次の手順で行います。
1. **AWS Secrets Manager コンソール**上でパスワードやキー・バリューを直接更新します（または AWS の自動ローテーション機能を使用します）。
2. **Secret Name** が変わらない限り、akaBot Center 側の Agent や Asset を編集する必要はありません。
3. akaBot Center は定期的にローカルキャッシュを自動更新します（デフォルト: **1 時間**ごと）。即時反映が必要な場合は、システム管理者にキャッシュ更新（`POST /api/secrets-manager/cache/refresh?type=AWS_SECRET`）を依頼してください。

---

## 6. ユーザー向け規約とベストプラクティス

- **フラット JSON 形式:** AWS 上のシークレットは値が文字列であるフラットな JSON キー・バリュー形式で保存してください（プレーンテキストやネストされた JSON は避けてください）。
- **Agent 用の必須キー:** Agent 資格情報用シークレットには、空でない `username` および `password` の値（管理者のマッピング設定と一致するキー）が必須です。
- **シークレット名の長さ:** Agent フォームの検証を通過させるため、Secret Name は **50 文字以下**、先頭の `/` なしにしてください。
- **UI は読み取り専用:** akaBot Center UI からシークレットの実値を編集することはできません。値の変更は常に AWS Secrets Manager で行ってください。

---

## 7. よくある質問（FAQ）

### ドロップダウンに `AWS Secrets Manager` または `AWS_SECRET` が表示されないのはなぜですか？
AWS Secrets Manager 連携はデフォルトで無効です。システム管理者に依頼し、[構成ガイド](../installation/configure-aws-secrets-manager.md) に従って有効化してください。

### **Choose path** ダイアログが空になるのはなぜですか？
システム管理者に `root-path-credential` / `root-path-asset` の設定と、AWS IAM ポリシーに `secretsmanager:ListSecrets` 権限が含まれているか確認してください。

### `Get Asset` が `{}` を返すのはなぜですか？
Asset に保存された **Secret Name** が AWS 上の実在するシークレットと一致しているか、フラットな JSON 形式で保存されているか、および該当 ARN に対する `secretsmanager:GetSecretValue` 権限があるか確認してください。

### AWS でパスワードを変更した直後に Agent がログインに失敗するのはなぜですか？
akaBot Center はシークレットを一時キャッシュします（デフォルト: **1 時間**）。次回の自動更新を待つか、システム管理者に即時キャッシュ更新を依頼してください。
