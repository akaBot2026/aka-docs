---
title: "配分の一括適用"
description: "明細ごとに選択せずに、申請内のすべての費用明細で同じ Budget Item と Cost Center (および Project) を使いたい。"
id: apply-expense-defaults
sidebar_label: 配分の一括適用
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 配分の一括適用

明細ごとに選択せずに、申請内のすべての費用明細で同じ Budget Item と Cost Center (および Project) を使いたい。

**利用する場面:**

- Budget Item と Cost Center が同じ費用明細が複数ある。
- 後から追加する行も含め、すべての費用明細に同じ配分を適用したい。

申請全体の配分を一度だけ入力します。既存の行と後から追加する行に適用され、各行は個別に編集できます。

## 始める前に

- **[ステップの入力チェック](create-draft.md#ステップの入力チェック)** — 作成フローの各ステップには必須項目があります。未入力の項目があると、Continue をクリックしたときに「Please fix the highlighted fields.」と表示されます。
- **申請の下書きが開いている** まだの場合は、[申請を開始する](create-draft.md#申請を開始する) を参照してください。

## 手順

1. **2 Expense list** で **Add expense** の横の矢印 (モバイルでは ⋯ メニュー) をクリックし、**Apply to all expenses** を選択します。このオプションは、配分 (Budget item) を含む申請タイプでのみ表示されます。
2. ダイアログで **Budget item**、**Cost center**、**Project** (予算をプロジェクト別に管理している場合のみ表示)、**Employee** などの配分の値を選択します。すべて任意で、空白のままにした項目は費用に反映されません。
3. **Apply** をクリックします。値はすべての費用行に適用されます。ただし、行で直接編集した項目と、今回 **Creation workflow** を開く前から値が入っていた項目は変更されません (空白の項目には値が入ります)。後から追加した行 (手動、請求書から、証憑一式のインポート) には、これらの値が初期値として入ります。
4. **Expense list** の見出しの下にある概要行 (項目ごとのアイコンと値) を確認します。行末の設定アイコンをクリックすると、ダイアログを再度開けます。

## トラブルシューティング

- 値が保持されるのは、現在の **Creation workflow** セッション中だけです。下書きを開き直すとダイアログは空になりますが、費用に適用済みの値は残ります。行は引き続き個別に編集でき、各行の必須項目はすべて入力する必要があります。[ステップの入力チェック](create-draft.md#ステップの入力チェック) を参照してください。

## 関連ページ

- [請求書からの費用追加](add-invoice-expense.md) — Expense list ステップで Add from invoice を選択し、請求書をアップロードするか Invoice Management から選択します。請求書ごとに費用行が作成されます。
- [証憑一式のインポート](import-bundle.md) — Expense list ステップで Import document bundle を選択し、複数のファイル、PDF、または zip ファイルをアップロードします。システムが費用行に分割します。
