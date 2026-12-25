---
title: "予算配分"
description: "期間、予算項目、部門 (プロジェクト別の配分が有効な場合はプロジェクトも) ごとに上限を設定したい。"
id: allocate
sidebar_label: 予算配分
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 予算配分

期間、予算項目、部門 (プロジェクト別の配分が有効な場合はプロジェクトも) ごとに上限を設定したい。

**利用する場面:**

- 期間の初めに、予算項目ごとに予算を設定する必要がある。
- 期間の予算額を配分したい。

この上限は、申請の Remaining amount と Budget Check の基準になります。

## 始める前に

- **[配分のインポートルール](overview.md#配分のインポートルール)** — 金額は 0 以上にします。同じ組み合わせは 1 回の処理につき 1 度だけ使用できます。1 回の処理は最大 5,000 行、メモは最大 1,024 文字です。

## 手順

1. サイドバーの **Budget Management** で **Budget Allocation** (1) を開きます (「Budget」ページ。オペレーターと管理者のみ、デスクトップのみ)。

   ![Budget ページ: (1) サイドバーの Budget Allocation、(2) Unit 欄の横の Year 欄と Month 欄、(3) Allocate ボタン](/static/img/allocate-filters-payment-module.webp)

2. **Year**、**Month** (2)、**Unit** を選択し、予算をプロジェクト別に配分している場合は **Project** も選択します。

3. **Allocate** (3) をクリックし、選択した期間の「New allocation」表を開きます。行は予算項目、列は部門です。空白のセルは値が変わりません。0 を配分するには 0 を入力します。プロジェクト別の配分では、先に **Project** を選択します (「Select a project to get started.」)。

4. 金額 (4) を入力し、**Save N changes** (4) をクリックします (または **Cancel**)。

   ![期間 11-2026 の New allocation 表: 行は予算項目、列は部門。(4) 金額欄と Save N changes ボタン](/static/img/allocate-new.webp)

5. 既存の行を編集または削除するには、その行の **Edit allocation** または **Delete allocation** を使います (削除は取り消せません)。

6. プロジェクト別の配分を有効または無効にするには、**Allocate** の横の矢印 → **Budget allocation dimensions** をクリックします (Budget Item と Unit は常に有効です)。Excel で複数の行を入力する方法は、[配分のインポート](import-allocations.md) を参照してください。

## トラブルシューティング

- 負の金額、重複した組み合わせ、プロジェクトの未入力については、[配分のインポートルール](overview.md#配分のインポートルール) を参照してください。予算項目またはプロジェクトがない場合 (「There are no active budget items.」) は、[マスターデータのレコード](../master-data/manage-list.md) の手順で追加してください。

## 関連ページ

- [月別の予算計画レポートを開く](../reports/budget-and-payment-reports.md#月別の予算計画レポートを開く) — サイドバーで Reports → Monthly Budget Plan を開き、年を選択して、部門別または予算項目別に各月の配分額を確認します。
