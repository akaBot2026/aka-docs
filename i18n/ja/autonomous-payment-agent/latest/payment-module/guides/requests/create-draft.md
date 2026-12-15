---
title: "申請の作成"
description: "新しい支払申請を作成し、下書きとして保存したい。"
id: create-draft
sidebar_label: 申請の作成
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 申請の作成

新しい支払申請を作成し、下書きとして保存したい。

**利用する場面:**

- 費用の支払いが必要で、申請を作成したい。

**このページの内容:**

- [申請を開始する](#申請を開始する)
- [申請に入力する](#申請に入力する)

## 申請を開始する

Create Payment Request をクリックして Overview ステップを入力し、Continue をクリックして Expense Breakdown に進みます。

申請を一から作成し、申請情報、費用、支払方法を入力します。Invoice Management で請求書を選択して [Create Payment Request](../invoices/create-request.md) をクリックする方法 (請求書ごとに入力済みの費用が作成されます) や、AI アシスタントに依頼する方法 ([アシスタントでの申請作成](../assistant/create-draft.md)) もあります。

### 手順

1. ページ上部の **Create Payment Request** をクリックすると、既定の申請タイプが開きます。横の矢印をクリックすると、有効な申請タイプの一覧から検索して選択できます (サンプルデータ: Payment、Advance、Reimbursement、Prepayment、Other Payment。実際の一覧は管理者が設定します)。下書きはすぐに作成されます。

   ![My Requests ページの上部: (1) Create Payment Request ボタンと、横の矢印から開いた申請タイプの一覧 (Payment、Advance、Reimbursement、Prepayment、Other Payment)](/static/img/start-draft-button-payment-module.webp)

2. **1 Overview** ステップで **Request Purpose** (2) を入力します。**Requester** (自分)、**Approval Unit** (自分の部門)、**Payee** (入力済み) と、Request Date、Document Number、Company、Budget Period、Payment Deadline、Request Description などの項目を確認します。Approval Unit は、費用明細の既定の Cost Center にもなります。

   ![下書きのステップ 1 Overview: (2) Request Purpose 欄。Requester、Approval Unit、Budget Period、Payee は入力済み。(3) Continue ボタン](/static/img/start-draft-overview-payment-module.webp)

3. **Continue** (3) をクリックして **2 Expense Breakdown** ステップに進みます。

### 結果

**申請の下書きが作成済み** — 申請は作成フロー内で Draft ステータスになっており、文書番号が付いています。

**確認方法:** 「Create Payment Request」ページに文書番号 (例: TT.19102026.00001) が表示され、Creation Flow バーの右上に「Draft」ラベルが表示されます。

Create Payment Request ページを開くと、すぐに申請の下書きが作成されます。提出するまでは Draft ステータスのままです。

## 申請に入力する

新しい申請を開いたら、Expense Details で費用を追加し、支払情報を入力して Review ステップに進みます。

### 手順

1. ステップ **2 Expense Details** で **Add expense** をクリックして行を手動で追加するか、横の矢印をクリックして [請求書から費用を追加](add-invoice-expense.md)、[証憑一式を費用行としてインポート](import-bundle.md)、[すべての費用に配分を適用](apply-expense-defaults.md) のいずれかを選択します。[Attach shared docs](add-documents.md) を使うと、申請全体に書類を添付することもできます。

   ![ステップ 2 Expense Details: (1) Add expense ボタンと、横の矢印メニュー (Add from invoice、Import document bundle、Bulk reconciliation、Apply to all expenses、Check budget)](/static/img/create-draft-expenses-payment-module.webp)

2. 手動で追加した行には、**Expense description** と **Total amount** を入力します。行を展開して **Allocation** セクションを確認します。**Budget item** (最初の行の項目、または最初の有効な項目が入力済み)、**Cost center** (Approving unit に基づいて入力済み)、**Project** (予算をプロジェクト別に管理している場合のみ)、Employee があります。請求書は **Attach invoice** で添付します。

3. **Continue** をクリックします。下書きは変更のたびに自動保存されます (申請タイプの横のラベルが「Saving...」から「Saved」に変わります)。

4. ステップ **3 Payment** で、申請タイプで許可されている方法から **Payment method** (4) を選択します (Bank transfer、Cash、Offset。既定は Bank transfer)。

   ![ステップ 3 Payment: (4) Payment method 欄、(5) Beneficiaries 表の Fill from expense details ボタン、(6) Beneficiaries の合計行と Continue ボタン](/static/img/create-draft-payment-payment-module.webp)

5. **Beneficiaries** 表を入力します。**Fill from expense details** (5) をクリックすると、費用に記載された受取人ごとに行が自動作成されます。**Add beneficiary** で追加することもできます。行の先頭にある本のアイコンをクリックすると、支払連絡先に保存済みの口座を選択できます。銀行振込では Account number、Recipient name、Bank name、Amount が必須です。Cash と Offset では Recipient name、ID/citizen ID number、Amount が必須です。

6. **Beneficiaries total** が **Total expenses** と一致していることを確認し、**Continue** (6) をクリックします。

7. ステップ **4 Review** (ラベルは「Ready to submit」) で、**Checks** セクション (費用ごとの必須証憑)、「Payment request form」のプレビュー、**Document package** を確認します。申請タイプが照合に対応している場合、このステップで、未照合または変更後のファイルがある費用が自動的に照合されます。申請タイプで Excel レポートを使う場合は、**Generate report** または **Upload revised version** を利用できます。提出の手順は [申請の提出](submit.md) を参照してください。

### 結果

**提出可能** — Review ステップで、申請に「Ready to submit」ステータスが表示され、提出を妨げるチェックが残っていない状態です。

**確認方法:** 申請を **Review** ステップ (ステップ 4) で開きます。Creation Workflow バーの右上のラベルが「Ready to submit」になり、「Submit Request」ボタンが有効になっています (「Some checks are still unresolved.」は表示されません)。

![ステップ 4 Review の Creation Workflow バー: 4 つのステップがすべて完了し、Ready to submit ラベルが表示されている](/static/img/draft-ready.webp)

すべてのステップが有効であることが条件です。申請に費用があり、受取人の合計が費用の合計と一致し、必須の証憑がすべて添付され、照合が必要な申請では照合が完了している必要があります。

### トラブルシューティング

- 「Please fix the highlighted fields before continuing.」と表示される: [申請作成の各ステップに進むための条件](#ステップの入力チェック) を参照してください。
- 行に「This invoice is already on row …」と表示される: 1 つの請求書は一度しか支払えません。重複している請求書を削除してください。

## ステップの入力チェック

作成フローの各ステップには必須項目があります。未入力の項目があると、Continue をクリックしたときに「Please fix the fields marked below.」と表示されます。

必須項目は申請タイプの設定によって異なります。以下は、サンプルデータの「Payment」申請タイプの例です。

- **ステップ 1: Overview**: Purpose、Requester、Approver、Payee が必須です。
- **ステップ 2: Expense report**: 費用明細が 1 行以上必要です。各行には Expense description、Total amount、Budget item、Cost center が必須で、予算がプロジェクト別の場合は Project も必須です。請求書がある行では、Invoice type、Invoice number、Tax type、Total amount payable も必須です。同じ請求書を 2 つの行に含めることはできません (「This invoice is already on line …」)。必須の証憑が不足している場合 (「Missing required documents: …」) や、必須の照合ルールを満たしていない場合も、次に進めません。照合の実行中は、このステップの Continue は可能ですが、提出はできません。1 つの費用を複数の配分行に分ける申請タイプでは、各配分行に予算項目とコストセンター (必要な場合はプロジェクト)、0 より大きい金額、重複しない項目の組み合わせが必要です。配分行の合計は費用の金額と一致させてください。
- **ステップ 3: Payment**: Payment method と 1 件以上の受取人が必須です。銀行振込では Account number、Recipient name、Bank name、Amount が必須です。銀行口座を使わない方法 (Cash、Accounts payable offset) では Recipient name、ID number、Amount が必須です。受取人の合計は費用の合計と一致させてください。一致しない場合、ステップ 3 に「The total beneficiary amount must equal the total expenses.」と表示され、同じ理由でステップ 4 の **Submit request** ボタンも無効になります。
- **ステップ 4: Review** は、ステップ 3 が有効な場合のみ開けます。すべての条件を満たすと、ステータスラベルに「Ready to submit」と表示されます。提出の条件については [提出の条件](submit.md#提出の条件) を参照してください。

## 関連ページ

- [申請の複製](clone-request.md) — My Requests で行のコピーアイコン (Duplicate) をクリックすると、既存の申請、特に却下された申請から新しい下書きを作成できます。
