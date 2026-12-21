---
title: "配分のインポート"
description: "Excel ファイルから予算配分を一括でインポートしたい。"
id: import-allocations
sidebar_label: 配分のインポート
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 配分のインポート

Excel ファイルから予算配分を一括でインポートしたい。

**利用する場面:**

- 期間全体の配分が入った Excel シートがある。

期間、予算項目、部門ごとの配分を、複数行まとめて行います。

## 始める前に

- **[配分のインポートルール](overview.md#配分のインポートルール)** — 金額は 0 以上にします。同じ組み合わせは 1 回の処理につき 1 度だけ使用できます。1 回の処理は最大 5,000 行、メモは最大 1,024 文字です。

## 手順

1. サイドバーの **Budget Management** で **Budget Allocation** を開きます。
2. **Allocate** の横の矢印をクリックし、**Download template** を選択します。
3. Excel でテンプレートに入力して保存します (期間の形式: MM-YYYY)。
4. **Allocate** の横の矢印をクリックし、**Import from Excel** を選択して .xlsx または .csv ファイルを選択します (読み取れない場合は「This file can't be read as Excel or CSV.」と表示されます)。
5. ファイルがテンプレートと一致しない場合は、「File doesn't match the template. Select the corresponding column for each field.」と表示されます。項目ごとに列を選択し、**Preview** をクリックします。
6. プレビューで「N new · N updated · N errors」と各行の状態 (New、Updated、Error) を確認します。**Show errors only** をオンにするか **Download error list** をクリックして、ファイルを修正します。対応付けを変更するには **Back** をクリックします。
7. **Apply N rows** をクリックします。エラーがある場合、行がない場合、1 回のインポートの上限行数を超える場合、ボタンは無効になります。

## トラブルシューティング

- 行ごとのエラー: 必須項目が未入力、期間が MM-YYYY 形式ではない、その名前の有効な予算項目がない、そのコードまたは名前の部門がない、その名前の有効なプロジェクトがない、金額が 0 未満、メモが 1024 文字を超えている、同じ名前のレコードが複数ある、上の行と組み合わせが重複している。[配分のインポートルール](overview.md#配分のインポートルール) も参照してください。

## 関連ページ

- [予算配分](allocate.md) — Budget Management → Budget Allocation で年、月、部門 (およびプロジェクト) を選択し、Allocate をクリックして予算項目と部門ごとに金額を入力します。
