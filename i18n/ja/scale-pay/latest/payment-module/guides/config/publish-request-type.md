---
title: "申請タイプの公開と復元"
description: "管理者は、申請タイプを作成または更新し、利用できるようにします。"
id: publish-request-type
sidebar_label: 申請タイプの公開と復元
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 申請タイプの公開と復元

管理者は、申請タイプを作成または更新し、利用できるようにします。

**利用する場面:**

- 申請タイプの承認フローを変更したい。
- 申請タイプを作成または更新したい。
- 公開した内容で承認フローに問題が発生し、以前のバージョンに戻す必要がある。
- 以前に公開したバージョンに戻したい。

**このページの内容:**

- [申請タイプを公開する](#申請タイプを公開する)
- [バージョンを復元する](#バージョンを復元する)

## 申請タイプを公開する

申請タイプを開いて各タブを編集し、Save、Publish の順にクリックします。公開に失敗すると、修正が必要な問題の一覧が表示されます。

申請タイプの名前、承認フロー、動作を設定し、新しいバージョンを公開します。

### 手順

1. サイドバーの **Configuration** で **Request Types** (1) を開きます。

   ![Request Types ページ: (1) サイドバーの Request Types、(2) Import from JSON の横の Add Request Type ボタン。Code、Name、Type、Step Count、Usage、Default、Version 列と編集用の鉛筆アイコンのある表](/static/img/request-type-list-payment-module.webp)

2. 申請タイプをクリックして編集するか、**Add Request Type** (2) (または **Import from JSON**) をクリックして作成します。既存の申請タイプをコピーするには **Duplicate** をクリックします。

3. **Settings** タブ (タブバー、3) で、Identity (Code と Name は必須)、Usage Scope、Behavior (支払方法、支払先、Budget Check、Require Approval Signature、Completion Commitment、Excel の Expense Breakdown テンプレート) を編集します。申請タイプで申請が作成された後は、**Type** 欄を変更できません (「The type cannot be changed after a request has been created.」)。

   ![申請タイプ TT · Payment の編集ページ: Published v1 ラベル、History ボタン、(8) Publish ボタン、(3) Settings、Request Flow、Approval Flow、Payment Request Form のタブバー。Settings タブの Identity が開いている](/static/img/request-type-editor-payment-module.webp)

4. **Request Flow** タブ (タブバー、3) で、申請者の各ステップ (Overview、Expense Breakdown、Payment、Review) を開いて編集します。Expense Breakdown ステップには、項目グループ、「Required Documents」セクション (書類タイプごとに **Required** チェックボックスがあり、照合ルールに必要な書類は常に必須です)、 **Reconciliation** セクションがあります。Reconciliation セクションには **Enable Reconciliation** の切り替えと、**Add Rule**、**Add Shared Rule**、**Copy from Request Type** ボタンがあります (共有ルール: [共有の照合ルール](manage-reconciliation-rule.md))。

5. **Approval Flow** タブ (タブバー、3) でステップを並べます (各ステップは承認グループに割り当て、名前を付ける必要があります)。**Copy from…** をクリックして別の申請タイプからコピーすることもできます。ステップの **Advanced Settings** で **Skip when the approver is the requester** または **Adjust Budget Allocation** を有効にできます (後者では、そのステップの承認者が配分を編集できます。[承認時の配分調整](../approvals/adjust-allocation.md) を参照)。

6. **Payment Request Form** タブ (タブバー、3) で、印刷用の申請書をデザインします。このタブには、レイアウト専用の **Save** ボタンがあります。

7. ページ上部の **Save** をクリックすると、現在の編集内容が下書きとして保存されます (下書きが公開済みのバージョンと異なる場合は「Unpublished changes」と表示されます)。**Discard Changes** をクリックすると、申請タイプは最後に公開されたバージョンに戻ります。この操作は取り消せません。

8. **Publish** (8) をクリックし、「Publish this request type?」で確定します。下書きが新しい申請に使われるバージョンになり、進行中の申請は以前のバージョンを使い続けます。成功すると「Published vN.」と表示されます。失敗すると「Unable to publish this request type.」と問題の一覧が表示され、修正が必要なタブがそれぞれ示されます。

### トラブルシューティング

- 公開が拒否された場合は、[公開の条件](#公開の条件) を参照してください。バージョンは保存されません。古いバージョンに戻すには、[バージョンを復元する](#バージョンを復元する) を参照してください。

## バージョンを復元する

以前に公開したバージョンから、申請タイプの設定を復元したい。

変更によって問題が発生した後に、設定を復元します。

### 手順

1. **Configuration** → **Request types** で、復元する申請タイプを開きます。

2. 右上の **History** をクリックします。「Version history」パネルに、公開済みのバージョン (v16、v15、…) と、公開した人、公開日時が表示されます。

   ![Version history パネル: 公開済みのバージョンごとに、バージョン番号、公開日時、公開した人と、(3) Restore ボタンを表示](/static/img/request-type-history.webp)

3. 戻したいバージョンの **Restore** (3) をクリックします。そのバージョンの内容が下書きに読み込まれ (未保存の編集は置き換えられます)、「Version N restored. Save and publish to apply.」と表示されます。この時点ではまだ新しいバージョンは作成されません。

4. 各タブを確認し、**Save**、**Publish** の順にクリックして確定します。復元した内容が新しいバージョンになり、以後に作成する申請に使われます。

### トラブルシューティング

- 「Could not load this version. Try again.」: バージョンを読み込めませんでした。下書きは変更されていません。
- 再公開する場合も、検証に合格する必要があります。[公開の条件](#公開の条件) を参照してください。未公開の編集だけを破棄するには、**Discard changes** を使います。

## 公開の条件

公開に失敗すると、問題の一覧がタブ (Settings、Request Flow、Approval Flow) ごとに表示されます。変更がない申請タイプを公開しても、新しいバージョンは作成されません。

検証は Publish をクリックしたときにのみ実行され、編集中にエラーは表示されません。公開に失敗すると「This request type cannot be published.」と表示され、バージョンは記録されません。主な問題は次のとおりです。

- **Settings**: Code と Name は必須です。コードは申請タイプ間で重複できません。Document Number Format には `{NNNNN}` が必要です (「The document number format must contain `{NNNNN}` so that each request has a unique number.」)。
- **Approval Flow**: ステップが 1 つ以上必要です。各ステップには名前と重複しないコードが必要です。グループまたは担当者の選択項目は、現在も存在している必要があります。ステップの追加項目には、名前と、選択肢またはリストが必要です。条件には、完全な条件句と 1 つ以上の分岐が必要です。終了ステップの後にステップを置くことはできません。
- **Request Flow**: 必須の証憑には名前が必要で、重複できず、書類タイプの選択が必要です。請求書の照会が有効な場合、書類一式に請求書を含める必要があります。照合ルールの名前は重複できず、指示には有効な変数が 1 つ以上必要です。ルールに必要な書類は必須の証憑である必要があります (公開時に自動的に必須になります)。アーカイブまたは削除された共有ルールは、リンクを解除する必要があります。システム項目は省略できず、項目コードは重複できません。依存項目は、既存の項目または予算設定を参照する必要があります。繰り返し項目には、予算項目の欄とコストセンターが必要です。

Autonomous Payment Agent で照合を実行する場合は、書類タイプが 2 ～ 6 種類、必須ルールが 1 つ以上、ルールが 20 個以下という制限も適用されます。最新バージョンから変更がない場合、公開しても新しいバージョンは作成されず、既存のバージョンが維持されます。

## 関連ページ

- [承認グループ](../admin/manage-approval-group.md) — Approval Groups で Add Approval Group をクリックし、メンバーを追加または削除します。
