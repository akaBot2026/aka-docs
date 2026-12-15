---
title: "予算チェック"
description: "下書き中の申請が配分された予算を超えていないか知りたい。"
id: check-budget
sidebar_label: 予算チェック
sidebar_position: 7
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 予算チェック

下書き中の申請が配分された予算を超えていないか知りたい。

**利用する場面:**

- 申請を提出する前に、費用が予算を超えないか確認したい。
- 下書きの費用明細について、予算の残額を確認したい。

予算項目とコストセンターごとに確認します。

## 始める前に

- **[ステップの入力チェック](create-draft.md#ステップの入力チェック)** — 作成フローの各ステップには必須項目があります。未入力の項目があると、Continue をクリックしたときに「Please fix the highlighted fields.」と表示されます。
- **申請の下書きが開いている** まだの場合は、[申請を開始する](create-draft.md#申請を開始する) を参照してください。

## 手順

1. ステップ **2 Expense Report** で **Add expense** の横の矢印 (モバイルでは ⋯ メニュー) をクリックし、**Check budget** を選択します。このオプションは、申請タイプで予算チェックが有効な場合のみ表示されます。
2. 「Budget check results」ダイアログを確認します。Category と Unit (予算がプロジェクト別の場合は Project も) ごとに、Allocation、Used、This request、Over amount と「Over budget」ラベルが表示されます。
3. 申請が予算を超えている場合は、下の「N expense lines」を展開し (「Change category for expense line」の提案から予算項目を変更できます)、超過を許容する場合はそのままにします。
4. **Close** をクリックします。

## 予算超過のルール

Budget Check は申請タイプごとに Off、Warning、Block のいずれかに設定します。既定は Warning で、Payment タイプも現在 Warning に設定されています。

レベルは **Off**、**Warning** (既定)、**Block** の 3 つです。 **Warning** では、「Budget Check Result」ダイアログに「The expense exceeds the allocated budget. You can submit it, but should consider the overrun.」と表示されます。 **Block** では申請を提出できません (API エラーコード `BUDGET_OVERRUN`。[提出の条件](submit.md#提出の条件) を参照)。承認者が配分を調整する場合 ([承認時の配分調整](../approvals/adjust-allocation.md)) にも同じルールが適用されます。**Block** では保存できず (「Can't save because the allocation exceeds the remaining budget.」)、**Warning** では「Save Anyway」ボタン付きの確認が表示されます。このレベルは Settings → Request Types → Setup → Behavior → Budget Check で設定します。
