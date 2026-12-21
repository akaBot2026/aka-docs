---
title: "申請の承認"
description: "承認者が、Tasks to Do で自分に割り当てられたタスクを処理したい。"
id: approve-task
sidebar_label: 申請の承認
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 申請の承認

承認者が、Tasks to Do で自分に割り当てられたタスクを処理したい。

**利用する場面:**

- 「A request needs my approval」という通知を受け取り、承認したい。
- 承認待ちのステップがあり、承認したい。

自分に承認ステップが割り当てられており、申請を承認したい。

## 始める前に

- **[承認操作のルール](overview.md#承認操作のルール)** — 差し戻しには理由が、委任には委任先の選択が必要です。却下の理由は任意です。承認には署名が必要な場合があります。

## 手順

1. サイドバーで **Tasks to Process** を開きます。「My Tasks」ページが **Pending** タブ (1) で開きます。

   ![My Tasks ページ: (1) Pending タブ、(2) Search ボックス、(3) 行末の Approve ボタン](/static/img/approve-task-list-payment-module.webp)

2. **Search** ボックス (2) でタスクを探します。必要に応じて **All Tasks**、**All Departments**、**All Due Dates** フィルターを使います。

3. 行末の **Approve** (3) をクリックするか、申請をクリックして詳細ページを開き、「Your Tasks」カードの **Approve** をクリックします (一覧ではダイアログに「Approve `{code}`?」と表示されます)。

4. ステップに必須のカスタム項目がある場合は、先に入力します (すべて入力するまで Approve ボタンは無効です)。ステップで予算配分の調整が許可されており、予算項目やコストセンターを変更する必要がある場合は、承認する前に [承認時の配分調整](adjust-allocation.md) の手順を行います。

5. **Sign Approval** ダイアログが表示されたら、**Signing Password** (必要な場合は **Reason** も) を入力し、**Sign and Approve** をクリックします。「Complete your signing profile first.」と表示された場合は、**Go to Profile** をクリックして署名を設定してから戻ります。

6. 署名ダイアログが表示されない場合は、ダイアログで承認を確定します (**Reason** は任意)。一覧から開いたダイアログでは **Accept** (6)、詳細ページでは **Confirm** をクリックします。

   ![一覧から開いた「Approve \{code\}?」ダイアログ: 任意の Reason 欄と (6) Accept ボタン](/static/img/approve-task-dialog.webp)

## トラブルシューティング

- 理由が必要な場合、委任が必要な場合、署名がロックされている場合は、[承認操作のルール](overview.md#承認操作のルール) を参照してください。
- 承認せずに差し戻し、却下、委任を行う場合は、[申請を差し戻す](return-or-reject.md#申請を差し戻す)、[申請を却下する](return-or-reject.md#申請を却下する)、[タスクの委任](delegate-task.md) を参照してください。

## 関連ページ

- [承認用の署名](../profile/set-signature.md#結果) — 署名が必要な承認ステップでは、プロフィールに署名画像と署名用パスワードが設定されている必要があります。
