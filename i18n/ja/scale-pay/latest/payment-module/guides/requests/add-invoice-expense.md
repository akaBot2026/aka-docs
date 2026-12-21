---
title: "請求書からの費用追加"
description: "請求書ファイル (XML、PDF、画像) または Invoice Management に登録済みの請求書があり、それぞれを入力済みの費用明細に変換したい。"
id: add-invoice-expense
sidebar_label: 請求書からの費用追加
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 請求書からの費用追加

請求書ファイル (XML、PDF、画像) または Invoice Management に登録済みの請求書があり、それぞれを入力済みの費用明細に変換したい。

**利用する場面:**

- 電子請求書のファイルがあり、内容を手入力したくない。
- 申請の下書き中に、Invoice Management で処理済みの請求書を使いたい。
- 請求書を費用明細に変換したい。

アップロードした請求書、または Invoice Management から選択した請求書は、それぞれ下書き中の申請の費用明細になります。

## 始める前に

- **[ステップの入力チェック](create-draft.md#ステップの入力チェック)** — 作成フローの各ステップには必須項目があります。未入力の項目があると、Continue を選択したときに「Please correct the highlighted fields.」と表示されます。
- **[アップロードの上限](overview.md#アップロードの上限)** — 請求書からの追加は一度に最大 50 件、証憑一式のインポートは最大 50 ファイル、合計 100 MB、アシスタントへのアップロードは 1 ファイル最大 10 MB です。
- **申請の下書きが開いている** まだの場合は、[申請を開始する](create-draft.md#申請を開始する) を参照してください。

## 手順

1. ステップ **2 Expense Breakdown** で **Add expense** の横の矢印をクリックし、**Add from invoices** を選択します (請求書を使う申請タイプでのみ表示されます)。**Add invoices** ダイアログに「Each invoice becomes an expense line.」と表示されます。
2. **Upload** タブで、請求書ファイルをドラッグ アンド ドロップするか選択します (電子請求書の XML、PDF、.docx、画像。複数ファイルを一度に、最大 50 件)。
3. または **Select from list** タブで、処理が完了し、まだ申請に含まれていない Invoice Management の請求書を選択します (「N unused invoices」)。一覧には Invoice No.、Supplier、日付、合計金額、 **GDT** 列 (電子インボイスポータルの照会結果: Valid、Invalid、Needs review) が表示されます。請求書番号、仕入先、税番号で検索し、追加する請求書を選択します (一度に最大 50 件。この下書きに含まれている請求書は表示されません)。一覧が空の場合は「No invoices available」と表示されます ([Invoice Management に請求書をアップロード](../invoices/upload.md) すると、ここで選択できるようになります)。
4. **Add N expense lines** をクリックします。ダイアログに「Uploading x/y…」または「Adding x/y…」と表示され、完了すると自動的に閉じます。アップロードしたファイルはその後に処理されます (行に「Reading…」と表示され、PDF は数十秒かかります)。一覧から選択した請求書には、抽出済みのデータが入ります。
5. 行頭の矢印をクリックして行を展開すると、「Extracted from invoice」ラベルとファイル名が表示されます。**Invoice**、**Supplier**、**Allocation** の各セクションでは、自動入力された項目に AI アイコン (「AI-extracted information」) が付きます。費用の説明と金額も入力されますが、すでに入力した値は上書きされません。
6. 項目を確認して編集します。「The invoice shows a tax rate of …, which doesn't match any tax type」と表示された場合は **Tax type** を選択します。「The invoice lists the supplier as: …」と表示された場合は **Supplier** を選択します (設定権限のあるユーザーには **Add new supplier** リンクも表示されます)。**Budget item** と **Cost center** は、最初の行と Approving unit、または [配分の一括適用](apply-expense-defaults.md) の設定に基づいて入力されています。
7. 申請タイプで照合が有効な場合、請求書の処理が終わると自動的に再照合されます。[費用の照合](../reconciliation/check-expense.md) を参照してください。

## トラブルシューティング

- 「Failed to upload …」「Failed to read …」「Failed to add invoice …」と表示される: 行は残ります。内容を手入力するか、**Attach invoice** をクリックしてもう一度添付してください。ファイルの上限については [アップロードの上限](overview.md#アップロードの上限) を参照してください。
- 一覧から選択した請求書が申請に紐付くのは、申請を提出した時点です。それまでは「unused」のままで (この下書きで非表示になるだけです)、行を削除すると請求書は自動的に未使用の一覧に戻ります。

## 関連ページ

- [共有の証憑](add-documents.md) — Expense Breakdown ステップで Shared documents をクリックし、すべての費用明細に適用するファイルを添付します。
