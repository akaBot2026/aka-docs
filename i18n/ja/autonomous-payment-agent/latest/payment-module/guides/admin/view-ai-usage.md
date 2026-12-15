---
title: "AI トークン使用量"
description: "管理者は、書類処理とアシスタントについて、AI のトークン使用量を日別、ユーザー別に確認できます。"
id: view-ai-usage
sidebar_label: AI トークン使用量
sidebar_position: 10
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AI トークン使用量

管理者は、書類処理とアシスタントについて、AI のトークン使用量を日別、ユーザー別に確認できます。

**利用する場面:**

- AI のコストが増えており、トークンを最も多く使っている人を知りたい。
- 書類処理またはアシスタントの、日別のトークン合計を確認したい。

AI Settings の各タブに、それぞれの Usage セクションがあります。データの更新には約 5 分かかることがあります。

## 手順

1. サイドバーの **Administration** で **AI Settings** (管理者のみ、デスクトップのみ) を開き、**Document Processing** タブ (請求書の読み取り、書類の分割、照合) または **Assistant** タブ (チャットパネル) を選択します。

2. タブの一番下までスクロールし、**Usage** セクション (2) を開きます (見出しに、期間内のトークンの合計が表示されています)。

   ![展開した Usage セクション: (2) トークンの合計を示す見出し、(3) 期間の欄、(4) Total tokens と Input、Output、Model calls、Active users。Tokens per day グラフと、Share 列のある Users 表](/static/img/view-ai-usage.webp)

3. セクション上部の日付欄 (3) で期間を選択します (既定は過去 30 日間。日付は組織のタイムゾーンに基づきます)。

4. **Total tokens** (4)、**Input**、**Output**、**Model calls**、**Active users**、日別トークンのグラフ、**Share** 列のある **Users** 表を確認します。行の矢印をクリックすると、そのユーザーの日別の使用量が表示されます。

## トラブルシューティング

- 直近の使用量が表示されない: 新しい使用量は約 5 分後に表示されます。 **Other** 行には、Autonomous Payment Agent - Payment module のユーザーに紐付けられなかった使用量がまとめられます。
- 366 日を超える期間は拒否されます。短い期間を選択してください。
