---
title: "共有の証憑"
description: "申請内のすべての費用明細に適用される契約書、見積書、支払通知書を添付したい。"
id: add-documents
sidebar_label: 共有の証憑
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 共有の証憑

申請内のすべての費用明細に適用される契約書、見積書、支払通知書を添付したい。

**利用する場面:**

- 契約書や見積書を申請全体に添付したい。
- すべての費用明細に適用する書類がある。

共有の証憑はすべての費用明細に添付され、各行の照合に使用されます。

## 始める前に

- **[ステップの入力チェック](create-draft.md#ステップの入力チェック)** — 作成フローの各ステップには必須項目があります。未入力の項目があると、Continue をクリックしたときに「Please correct the highlighted fields」と表示されます。
- **申請の下書きが開いている** まだの場合は、[申請を開始する](create-draft.md#申請を開始する) を参照してください。

## 手順

1. **2 Expense Details** で **Shared documents** をクリックします (ダイアログに「Attach to all N expense lines and use when reconciling each line」と表示されます)。
2. 「Unclassified documents」エリアにファイルをドラッグ アンド ドロップするか (その他の書類や、複数の書類を含むファイル向け。照合時に適切な書類タイプへ自動的に振り分けられます)、書類タイプごとに **Attach** をクリックします (例: 「Quotation」「Payment notification / Notice from supplier」)。新しいファイルには「Upload on confirmation」と表示されます。
3. ファイルのセクションが間違っている場合は、ファイルの **Change document type** アイコンをクリックし、**Move to** で移動先を選択します (「Save on confirmation」と表示されます)。ファイルを削除するには **Remove document** をクリックします。
4. **Accept** をクリックして保存します。**Cancel** をクリックすると変更は破棄され、ファイルはアップロードされません。

## トラブルシューティング

- 請求書は共有の証憑として使用できません (サーバーが保存を拒否します)。**Attach invoice** または [請求書からの費用追加](add-invoice-expense.md) で、行ごとに請求書を添付してください。
