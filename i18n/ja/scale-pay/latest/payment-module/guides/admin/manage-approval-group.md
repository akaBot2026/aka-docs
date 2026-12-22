---
title: "承認グループ"
description: "グループのメンバーを編集して、承認フローのステップの承認者を変更したい。"
id: manage-approval-group
sidebar_label: 承認グループ
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 承認グループ

グループのメンバーを編集して、承認フローのステップの承認者を変更したい。

**利用する場面:**

- 新しい経理責任者に承認を引き継ぐ必要がある。
- 承認グループのメンバーを変更したい。

承認グループのメンバーは、申請タイプの承認ステップでタスクを受け取ります。

## 始める前に

- **[削除の制限](overview.md#削除の制限)** — メンバーがいるグループや、申請タイプの承認ステップに割り当てられているグループは削除できません。

## 手順

1. サイドバーの **Administration** で **Approval Groups** (1) を開きます。

   ![Approval Groups ページ: (1) サイドバーの Approval Groups、グループ一覧と (2) + Add Approval Group ボタン。右側に、選択したグループのメンバーと Add Users ボタン](/static/img/manage-approval-group-payment-module.webp)

2. **Add Approval Group** (+ ボタン、2) をクリックし、**Name** と **Description** を入力して **Save** をクリックします。または、グループの **Actions** メニューから **Add Users**、**Edit Approval Group**、**Delete Approval Group** を選択します。

3. グループを選択し、**Add Users** をクリックしてメンバーを追加します。グループから外すには、メンバーの行のごみ箱アイコンをクリックします。

4. 申請タイプの **Approval Flow** タブで、グループをステップに割り当てます ([申請タイプを公開する](../config/publish-request-type.md#申請タイプを公開する))。

## トラブルシューティング

- グループを削除できない: [削除の制限](overview.md#削除の制限) を参照してください。
