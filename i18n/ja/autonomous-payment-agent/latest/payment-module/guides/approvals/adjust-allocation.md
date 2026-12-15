---
title: "承認時の配分調整"
description: "承認する前に、申請の費用を別の予算項目、部門、プロジェクトに付け替えたい。"
id: adjust-allocation
sidebar_label: 承認時の配分調整
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 承認時の配分調整

承認する前に、申請の費用を別の予算項目、部門、プロジェクトに付け替えたい。

**利用する場面:**

- 費用が誤った予算項目またはコストセンターに割り当てられていることに気づいた。
- 申請を差し戻さずに、費用の計上先を変更したい。

承認者は、作成者に差し戻さずに、申請上で費用の配分を直接変更できます。この機能は、承認ステップでこの権限が有効な場合にのみ利用できます。

## 手順

1. **Tasks** → **Pending** タブを開き、申請をクリックして詳細ページを開きます。
2. **Expense Report** で、編集する費用明細を開いて詳細を表示します。
3. **Edit Allocation** をクリックします。
4. **Budget Item**、**Cost Center** (予算がプロジェクト別の場合は **Project** も) を変更します。申請タイプで複数の配分行が許可されている場合は、合計が費用の金額と一致するように行を編集します (各行の金額は 0 より大きく、予算項目とコストセンターの組み合わせは重複できません)。それ以外の場合、金額は変わりません。
5. **Save** をクリックします (変更を破棄する場合は **Cancel**)。配分が予算を超えており、レベルが警告の場合は、**Save Anyway** をクリックして確定します。
6. [申請の承認](approve-task.md) の手順で、通常どおり承認を続けます。配分が実際に変わった場合、履歴に「budget allocation adjusted」と変更前後の配分が記録され、申請書は新しい配分で再度封印されます (署名は変わりません)。作成者には通知が届きます (自分が作成者の場合を除く)。

## トラブルシューティング

- 「Cannot save when the allocation exceeds the remaining budget.」: 申請タイプの Budget Check が Block に設定されています。**Edit Allocation** で別の予算項目を選択するか、金額を減らしてください。[予算超過のルール](../requests/check-budget.md#予算超過のルール) を参照してください。
- **Edit Allocation** が表示されない: このボタンは、自分が現在のステップに割り当てられており、申請が進行中で、申請タイプに配分セクションがあり、そのステップで **Adjust Budget Allocation** が有効な場合にのみ表示されます。ステップにこの権限がない場合、管理者は [申請タイプを公開する](../config/publish-request-type.md#申請タイプを公開する) の手順で有効にし (**Approval Flow** → ステップを選択 → **Advanced Settings**)、申請タイプを公開します。権限は提出時の申請タイプのバージョンに基づくため、古いバージョンで進行中の申請には引き続きこのボタンが表示されません。

## 注意事項

- **[予算超過のルール](../requests/check-budget.md#予算超過のルール)** — Budget Check は申請タイプごとに Off、Warn、Block のいずれかに設定します。既定は Warn で、Payment 申請も現在 Warn に設定されています。
