---
id: license
title: "ライセンス"
sidebar_label: "ライセンス"
sidebar_position: 5
description: "ライセンスのドキュメント。"
displayed_sidebar: centerSidebar
---
# ライセンス

Agent/Studio ライセンスは、センターのライセンス ページに基づいて組織単位でアクセスできます。これにより、展開を加速し、単一の場所からアクティベーションを管理できるようになります。ボタンを押すだけで、ライセンスをアクティブ化、更新、またはキャンセルできます。年間を通じてライセンスの使用状況を追跡することもできます。

**License** タブを選択すると、次のページが表示されます。

![センターのライセンス ページ](/static/img/center-license-overview.png)

* [ライセンスの追加](/i18n/ja/center/latest/installation/license-activation.md)

* [ライセンスを更新する](/i18n/ja/center/latest/installation/license-renewal.md)

* [センターで Studio と Agent のライセンスを非アクティブ化する](#deactivate-studio-and-agent-license-on-center)

## センターで Studio と Agent のライセンスを非アクティブ化する \{#deactivate-studio-and-agent-license-on-center}

この機能を使用すると、センターの **License** ページにある **Activated Agents** 一覧から、akaBot Studio または akaBot Agent のライセンスを非アクティブ化できます。

### 始める前に

対象の Studio または Agent が、**Activated Agents** 一覧で **Active** ステータスになっていることを確認してください。

### 手順

1. 左側のメニューで **Administration** を選択します。

2. **License** タブを選択します。

   **License** ページに、組織単位のライセンス概要が表示されます。**Total Licensed Agents**、**Total Licensed Studios**、**License key**、**Center URL**、**Expires on** を確認できます。

3. **Network License** の横にある矢印 (**>**) をクリックして展開します。

   **Activated Agents** 一覧が表示され、アクティブ化済みの各 Studio と Agent の詳細を確認できます。

4. **Activated Agents** セクションで、非アクティブ化する Studio または Agent を探します。

   **Search** ボックスに名前を入力して検索できます。**Component** 列には、その行が **Studio** か **Agent** かが表示されます。**Machine Name** 列と **User Name** 列には、ライセンスをアクティブ化したマシンとユーザーが表示されます。

5. 対象の行の **Action** 列にある、赤い非アクティブ化アイコン (斜線入りの円) をクリックします。

   ![センターの Activated Agents 一覧](/static/img/center-license-activated-agents.png)

6. **Confirm deactivate operation** ダイアログで、「Are you sure you want to deactivate this component?」というメッセージを確認し、**Deactivate** をクリックします。ライセンスをアクティブなままにする場合は、**Cancel** をクリックします。

   ![Confirm deactivate operation ダイアログ](/static/img/center-license-confirm-deactivate.png)

:::note

* 非アクティブ化アイコンは、**Active** ステータスの行にのみ表示されます。**Inactive** ステータスの行には表示されません。
* 手順は Studio と Agent で共通です。Studio のライセンスを非アクティブ化するには **Component** が **Studio** の行を、Agent のライセンスを非アクティブ化するには **Component** が **Agent** の行を選択します。
* Studio または Agent のマシン側から非アクティブ化する場合は、[Studio のライセンスの無効化](/i18n/ja/studio/latest/installation/deactivation.md)と [Agent のライセンスの無効化](/i18n/ja/agent/latest/installation/license-deactivation.md)を参照してください。

:::
