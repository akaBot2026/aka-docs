---
title: "予算と支払いのレポート"
description: "Reports メニューには、閲覧専用のレポートが 4 つあります。配分された予算と実際の支出を比較し、月ごとの支払いを確認できます。"
id: budget-and-payment-reports
sidebar_label: レポート
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 予算と支払いのレポート

**Reports** メニューには、閲覧専用のレポートが 4 つあります。配分された予算と実際の支出を比較し、月ごとの支払いを確認できます。

**利用する場面:**

- 予算に対してどれだけ支出したか知りたい。
- 年間で、計画した予算を超えた月や使い残した月を確認したい。
- 月ごとに、計画と実績の金額を並べて比較したい。
- 年間の各月に配分された予算額を知りたい。
- 月ごとの支払いの統計が必要である。

**このページの内容:**

- [予算計画と実績のレポートを開く](#予算計画と実績のレポートを開く)
- [月別の予算計画と実績のレポートを開く](#月別の予算計画と実績のレポートを開く)
- [月別の予算計画レポートを開く](#月別の予算計画レポートを開く)
- [月別の支払いレポートを開く](#月別の支払いレポートを開く)

## 予算計画と実績のレポートを開く

予算計画と実際の支出を比較したい。

Budget Plan vs. Actual レポートです。

### 手順

1. サイドバーで **Reports** (1) を開きます。

   ![Budget Plan vs. Actual レポート: (1) サイドバーの Reports グループ、(2) Budget Plan vs. Actual 項目、(3) By Cost Center タブ (横に By Budget Item と Detailed Report)、(4) Budget Item 欄の横の月セレクター。列は Opening Balance、Spent、In Progress、Total Budget、Cumulative Total Budget、Usage %](/static/img/budget-vs-actual-payment-module.webp)

2. **Budget Plan vs. Actual** (2) (「Budget Plan vs. Actual report」ページ) を選択します。

3. **By Cost Center** (3)、**By Budget Item**、**Detailed Report** タブを切り替えます。

4. 月セレクター (4) で期間を選択します (既定は当月、最大 24 か月。期間が無効な場合は「Select a range of up to 24 months, with the start month no later than the end month.」と表示されます)。必要に応じて **Budget Item** (By Cost Center タブと Detailed Report タブ) または **Organization Unit** (By Budget Item タブと Detailed Report タブ) で絞り込みます。

5. Opening Balance、Spent、In Progress、Total Budget、Cumulative Total Budget、Usage % の各列を確認します。ダウンロードアイコン (**Export to Excel**) でエクスポート、更新アイコンで再読み込みできます。このレポートはデスクトップでのみ利用できます。

## 月別の予算計画と実績のレポートを開く

年間の各月について、計画した予算と支出額を並べて確認したい。

Monthly Budget Plan and Actual レポートでは、月ごとに Planned 列と Spent 列が表示されます。

### 手順

1. サイドバーで **Reports** を開きます (デスクトップのみ)。

2. **Monthly Budget Plan and Actual** (2) (「Monthly Budget Plan and Actual Report」ページ) を選択します。

   ![Monthly Budget Plan and Actual Report: (2) サイドバーの Monthly Budget Plan and Actual 項目、(3) By Cost Center タブと、Budget Item 欄の横の Year 欄。各月に Plan と Spent の 2 列があり、Total も表示](/static/img/plan-vs-actual-monthly-payment-module.webp)

3. **By Cost Center** タブ (3) (予算をコストセンター別に配分している場合のみ) または **By Budget Item** を選択し、**Year** (3) を選択します。

4. 必要に応じて **Budget Item** (Cost Center タブ) または **Organization Unit** (Budget Item タブ) で絞り込みます。

5. 各月の **Plan** (配分額) 列、**Spent** (承認済みまたは支払済みの申請) 列と Total を確認します。ダウンロードアイコン (**Export Excel**) でレポートをエクスポートできます。

### トラブルシューティング

- 「No data for this period.」: 選択した年またはフィルターに、計画額も支出額もありません。別の年を選択するか、フィルターを解除してください。
- 月ごとではなく、任意の期間を「Opening Balance」と使用率で比較するには、[予算計画と実績のレポートを開く](#予算計画と実績のレポートを開く) を使います。

## 月別の予算計画レポートを開く

部門別または予算項目別に、年間の各月に配分された予算を確認したい。

Monthly Budget Plan レポートには計画額 (配分額) だけが表示され、支出との比較は表示されません。

### 手順

1. サイドバーで **Reports** を開きます (デスクトップでのみ利用できます)。

2. **Monthly Budget Plan** (2) を選択します (「Monthly Budget Plan Report」ページに、予算項目別または部門別の予算計画が月ごとに集計されます)。

   ![Monthly Budget Plan Report: (2) サイドバーの Monthly Budget Plan、(3) By Cost Center タブと、Budget Item 欄の横の Year 欄。1 月から 12 月までと Total を示す表](/static/img/plan-monthly-payment-module.webp)

3. **By Cost Center** タブ (3) (予算を部門別に配分している場合のみ) または **By Budget Item** を選択し、**Year** (3) を選択します (既定は当年)。

4. 必要に応じて **Budget Item** (Cost Center タブ) または **Organizational Unit** (Budget Item タブ) で絞り込みます。

5. 1 月から 12 月までの列と Total 列 (配分額) を確認します。ダウンロードアイコン (**Export to Excel**) でエクスポート、更新アイコンで再読み込みできます。

### トラブルシューティング

- 「No data for this period.」: 選択した年に、フィルターと一致する配分がありません。別の年を選択するかフィルターを解除してください。または [予算配分](../budget/allocate.md) の手順で予算を配分してください。

## 月別の支払いレポートを開く

月ごとの支払いの集計を確認したい。

Monthly Payments レポートです。

### 手順

1. サイドバーで **Reports** を開きます。

2. **Monthly Payments** (2) (承認済みの支払いを部門別または予算項目別に月ごとに集計) を選択します。

   ![Monthly Payment Report: (2) サイドバーの Monthly Payments、(3) By Cost Center タブと、Budget Item 欄の横の Year 欄。1 月から 12 月までと Total を示す表、ダウンロードアイコンと更新アイコン](/static/img/payments-monthly-payment-module.webp)

3. **By Cost Center** (3) または **By Budget Item** タブ (Budget Item タブは、予算を部門別に管理していない場合のみ) を選択し、**Year** (3) を選択します。必要に応じて **Budget Item** (By Cost Center タブ) または **Organizational Unit** (By Budget Item タブ) で絞り込みます。

4. 1 月から 12 月までと Total の表を確認します。ダウンロードアイコン (**Export Excel**) でレポートをエクスポート、更新アイコンで再読み込みできます。
