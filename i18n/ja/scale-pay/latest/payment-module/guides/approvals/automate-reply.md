---
title: "タスクの自動化"
description: "指定した条件に一致するタスクを、システムに自動で承認、却下、委任させたい。"
id: automate-reply
sidebar_label: タスクの自動化
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# タスクの自動化

指定した条件に一致するタスクを、システムに自動で承認、却下、委任させたい。

**利用する場面:**

- 少額の申請を自動的に承認したい。
- 自分に割り当てられたタスクを自動処理するルールを設定したい。

個人用のルールは、ステップが自分に割り当てられたときに実行され、その操作は自分の決定として記録されます。

## 手順

1. **To Do** で **Automation** をクリックします (**Rules** タブと **History** タブがあります)。
2. **Create automation** をクリックします。ページにフォームが表示され、**Enabled** の切り替えがあります。
3. **When** の行で申請タイプを選択します (既定は「All request types」)。必要に応じて **Add condition** をクリックして絞り込みます (各条件には比較値が必要です)。条件がない場合、ルールは対象範囲のすべてのタスクに適用されます。
4. **Then** の行で **approve request**、**reject request**、**delegate to** (ルールを有効にする前に委任先の選択が必要) のいずれかを選択し、**Reason** (任意) を入力します。操作は自分の決定として記録されます。
5. **Save** をクリックします (または **Cancel**)。一覧では、Enabled / Disabled の切り替え、**Move up** / **Move down** による順序の変更 (条件を満たす最初のルールが適用されます)、**Delete automation** による削除ができます。
6. **History** タブで結果 (Time、Request、Action、Result: Executed、Skipped、Rejected) を確認します。自動化ごとに絞り込めます。

## トラブルシューティング

- 本人が直接署名する必要があるステップ、委任先が指定されていないルール、自分が作成した申請では、ルールはスキップされます (自分の申請が自動承認されることはありません)。2 つのルールが互いに委任し続けないように、自動委任の連鎖は数回で停止します。
