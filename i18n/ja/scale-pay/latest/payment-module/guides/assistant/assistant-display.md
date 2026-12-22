---
title: "アシスタントの表示"
description: "アシスタントは Right panel (上部バーのボタンから) または移動できる Floating bubble で開きます。管理者が組織全体の既定を設定し、各ユーザーは自分のブラウザーで変更できます。モバイルでは、常に Right panel で開きます。"
id: assistant-display
sidebar_label: アシスタントの表示
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# アシスタントの表示

アシスタントは **Right panel** (上部バーのボタンから) または移動できる **Floating bubble** で開きます。管理者が組織全体の既定を設定し、各ユーザーは自分のブラウザーで変更できます。モバイルでは、常に Right panel で開きます。

**利用する場面:**

- アシスタントを Right Panel ではなく Floating Bubble として全員に表示したい。
- 会社全体でのアシスタントの開き方を設定したい。
- アシスタントのパネルが内容に重なるため、Floating bubble を使いたい。
- 自分のデバイスで、アシスタントを Right panel に戻したい。

**このページの内容:**

- [既定の表示を設定する](#既定の表示を設定する)
- [自分のアシスタントの表示を設定する](#自分のアシスタントの表示を設定する)

## 既定の表示を設定する

管理者は、組織全体でのアシスタントの開き方を、Right Panel または移動できる Floating Bubble から選択できます。

これは既定の設定で、各ユーザーは別のオプションを選択できます。

### 手順

1. サイドバーの **Administration** で **AI Settings** (管理者のみ、デスクトップのみ) を開き、**Assistant** タブを選択します。

2. **Assistant display** (2) を展開します。

   ![展開した Assistant display セクション: (2) セクションの見出し、(3) Right panel と Floating bubble のオプション、(4) Save ボタン](/static/img/set-assistant-display.webp)

3. **Right panel** (3) (上部バーのボタンから開く) または **Floating bubble** (3) (どこにでも移動でき、すぐ横にフローティングチャットパネルが開くバブル) を選択します。

4. **Save** (4) をクリックします。これは組織の既定です。各ユーザーは **Personal profile** → **Preferences** で変更できます ([自分のアシスタントの表示を設定する](#自分のアシスタントの表示を設定する))。モバイルでは、アシスタントは常に **Right panel** で開きます。

## 自分のアシスタントの表示を設定する

組織の既定に代えて、自分のブラウザーではアシスタントを Right panel または Floating bubble で開きたい。

設定は現在のブラウザーにのみ保存されます。モバイルデバイスでは、アシスタントは常に Right panel で開きます。

### 始める前に

- **AI Assistant が自分のロールで有効である** まだの場合は、[AI アシスタントの利用権限](../admin/enable-assistant-tools.md) を参照してください。

### 手順

1. サイドバー下部のユーザーカード → **Personal Profile** をクリックします。
2. **Preferences** タブを選択します (「Applies only to this browser and is not saved to your account.」)。
3. **AI Assistant** で **By organization (…)** (管理者の既定を使用)、**Right panel**、**Floating bubble** のいずれかを選択します。選択はすぐに反映されます。

### トラブルシューティング

- **AI Assistant** の設定が表示されない: アシスタントが有効になっていないか、スマートフォンなど画面の幅が狭くなっています (768 px 未満。この場合、アシスタントは常に **Right panel** で開きます)。
- 別のブラウザーやデバイスに切り替えると、設定は **By organization** に戻ります。
