---
title: "費用の照合"
description: "提出する前に、請求書と証憑をシステムに突き合わせてもらいたい。"
id: check-expense
sidebar_label: 照合
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 費用の照合

提出する前に、請求書と証憑をシステムに突き合わせてもらいたい。

**利用する場面:**

- 請求書が見積書と一致しているか確認したい。
- 提出する前に証憑を照合したい。

申請タイプのルールに基づいて、費用ごとの証憑を確認します。

## 始める前に

- **[ステップの入力チェック](../requests/create-draft.md#ステップの入力チェック)** — 作成フローの各ステップには必須項目があります。未入力の項目があると、Continue をクリックしたときに「Please fix the highlighted fields.」と表示されます。
- **申請の下書きが開いている** まだの場合は、[申請を開始する](../requests/create-draft.md#申請を開始する) を参照してください。

## 手順

1. この操作は、申請タイプで照合が有効な場合にのみ行います (Settings → Request Types → **Request Flow** タブ → Expense List ステップ → Reconciliation セクション → **Enable reconciliation**)。無効な場合、費用の表に **Reconciliation result** 列は表示されません。サンプルデータの Payment タイプでは、照合が有効で、電子インボイスポータルで請求書を照会します。
2. 費用行に証憑を添付します (行にファイルがない場合、ボタンは無効で「Attach a file to reconcile」と表示されます)。
3. **Reconciliation result** 列で、その行の **Reconcile** をクリックします。
   - 複数の行を照合するには、**Add Expense** の横の矢印 (モバイルでは ⋯ メニュー) をクリックし、**Reconcile in Bulk** を選択します。未照合またはデータが変更された費用だけが処理されます (対象がない場合は「All expenses have been reconciled using the latest data.」と表示されます)。
   - 注: 請求書の処理が完了して行に追加されたときと、ステップ **4 Review** を開いたとき (未照合またはデータが変更されたファイル付きの費用が対象) にも、照合が自動的に実行されます。

4. 「Reconciling…」の表示が終わるまで待ちます。ページを再読み込みしたり別のデバイスで開いたりしても、結果が出ると表は自動的に更新されます。結果は「Passed」「N items to review」「N items to resolve」「Failed」「Error」のいずれかです。照合前は「Not reconciled」と表示されます。
5. 結果をクリックすると **Reconciliation results** ダイアログが開き、**Overview**、**Documents**、**Reconciliation** タブが表示されます (請求書の照会が有効な場合は **Invoice** タブも表示: 「Taxpayer is active」「Invoice issuance has been announced」「Verify the seller's digital signature」)。証憑を編集した後に再実行するには、**Reconcile again** をクリックします。

## トラブルシューティング

- 照合を実行できない: 「Unable to reconcile — please try again.」未照合、処理中、エラー、または最後の照合後に編集された費用があると提出できません (Review に「Not eligible」と表示されます)。[提出の条件](../requests/submit.md#提出の条件) を参照してください。必須ルールを満たしていない場合は、Expense List の **Continue** ボタンも使用できません。[ステップの入力チェック](../requests/create-draft.md#ステップの入力チェック) を参照してください。

## 関連ページ

- [請求書からの費用追加](../requests/add-invoice-expense.md) — Expense List ステップで Add from Invoice を選択し、請求書をアップロードするか Invoice Management の一覧から選択します。請求書ごとに費用行が作成されます。
