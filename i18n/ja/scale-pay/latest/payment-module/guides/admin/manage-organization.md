---
title: "組織構造"
description: "部門の追加、部門間の人の異動、部門長の設定を行いたい。"
id: manage-organization
sidebar_label: 組織構造
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 組織構造

部門の追加、部門間の人の異動、部門長の設定を行いたい。

**利用する場面:**

- 会社で新しい部門を作る、または部門長を変更する。
- 部門とメンバーを再編したい。

部門の構造によって、承認フローと申請の閲覧範囲が決まります。

## 始める前に

- **[削除の制限](overview.md#削除の制限)** — 下位部門、メンバー、申請、予算配分がある部門は削除できません。**Delete unit** ボタンが無効になり、理由が表示されます。

## 手順

1. サイドバーの **Administration** で **Organization Structure** (1) を開きます (左側に「Search units」ボックスのある部門ツリー、右側にメンバー)。

   ![Organization ページ: (1) サイドバーの Organization Structure、Search units ボックスのある部門ツリーと (2) + Add unit ボタン。右側に、選択した部門のメンバーと Add users ボタン](/static/img/manage-organization-payment-module.webp)

2. **Add unit** (+ ボタン、2) をクリックするか、部門の **Actions** メニューで **Add child unit** を選択します。変更するには **Edit unit** を選択します。

3. **Name**、**Code** (大文字、数字、ハイフン (-)、アンダースコアを使用)、**Description** を入力し、**Save** をクリックします。

4. 部門を選択し、**Add users** をクリックしてメンバーを追加します。部門長に割り当てられた承認ステップをその人に回すには、メンバーの行で **Set as department head** を使います。部門から外すには **Remove from unit** を選択します。

5. 不要になった部門は **Delete unit** で削除します。

## トラブルシューティング

- 部門を削除できない: [削除の制限](overview.md#削除の制限) を参照してください。
