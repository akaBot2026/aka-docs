---
title: "共有の照合ルール"
description: "管理者は、証憑の照合ルールを一度作成または編集すれば、複数の申請タイプで使用できます。"
id: manage-reconciliation-rule
sidebar_label: 共有の照合ルール
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 共有の照合ルール

管理者は、証憑の照合ルールを一度作成または編集すれば、複数の申請タイプで使用できます。

**利用する場面:**

- すべての申請タイプで、証憑の確認方法を一度に変更したい。
- 1 つの照合ルールを複数の申請タイプで再利用したい。

共有ルールはライブラリに保存されます。ルールを一度編集すれば、リンクしているすべての申請タイプに反映されます。

## 手順

1. サイドバーの **Settings** で **Shared rules** (1) を開きます (オペレーターと管理者のみ、デスクトップのみ。表には Code、Name、In use = 使用中の申請タイプの数、Status が表示されます)。**Search** 欄で検索でき、アーカイブ済みのルールも表示するには **Show archived rules** をオンにします。

   ![Shared rules ページ: (1) サイドバーの Shared rules、Search 欄、Show archived rules の切り替え、(2) Add shared rule ボタン。表の列は Code、Name、In use、Status](/static/img/reconciliation-rule-list-payment-module.webp)

2. **Add shared rule** (2) をクリックするか、ルールの行で **Edit shared rule** をクリックします。

3. **Code** (新規作成時のみ。候補が表示されます)、**Name**、**Check instructions** (3) を入力します。指示の欄で `@` を入力すると、証憑または申請の変数を挿入できます (例: 「売り手の税番号 `{{doc.invoice.sellerTaxCode}}` は、仕入先の税番号 `{{input.supplierTaxCode}}` と一致していること。」)。

   ![Add shared rule ダイアログ: (3) Code (候補値 rule-01)、Name、Check instructions の各欄と @ の入力を促すヒント、(4) Save ボタン](/static/img/reconciliation-rule-dialog.webp)

4. **Save** (4) をクリックします。使用中のルールの場合は、影響を受ける申請タイプがダイアログに表示されるので、**Save and apply** をクリックします。

5. ルールの使用をやめるには、行の **Archive** をクリックします (使用中の場合は確認が表示されます)。再び使用するには **Restore** をクリックします。**Add shared rule** の横のメニューには、環境間でルールを移すための **Export JSON** と **Import JSON** があります。

6. 申請タイプでルールを使用するには、[申請タイプを公開する](publish-request-type.md#申請タイプを公開する) の手順でタイプを開き、**Request workflow** タブ → Expense report ステップ → **Reconciliation** セクション (**Enable reconciliation** がオフの場合はオンにする) → **Add shared rule** を選択します。ルールを選択して **Add N rules** をクリックし、公開します。個別のルールは、**Convert to shared** をクリックして Shared rules の一覧に移せます。

## トラブルシューティング

- 保存が拒否された場合 (コードまたは名前の重複、無効な変数、別のユーザーによる直前の編集) は、[共有ルールの保存条件](#共有ルールの保存条件) を参照してください。

## 共有ルールの保存条件

Code は 1 ～ 32 文字 (英字、数字、_、.、-) で、作成後は変更できません。コードと名前は重複できません。指示には既存の変数を使う必要があります。編集内容は、リンクしているすべての申請タイプにすぐに反映されます。

- 共有ルールを管理できるのは、オペレーターと管理者だけです。
- **Code**: 1 ～ 32 文字で、使用できるのは英字、数字、`_`、`.`、`-` のみです。次のコードが自動的に提案されます。作成後は変更できません。アーカイブ済みのルールのコードも使用済みとみなされます (「Rule code … has already been used.」)。
- **Name** は、アーカイブ済みを含む他の共有ルールと重複できません (「Rule name … has already been used.」)。名前を変更する場合、リンクしている申請タイプ固有のルールと同じ名前は使えません (「Name … matches a rule specific to: …」)。
- **Name** と **Validation instructions** は必須です。指示には `{{input.…}}` または `{{doc.…}}` の変数が 1 つ以上必要です。指示で使う書類タイプと項目は、Document Types の一覧に存在している必要があります。
- 2 人が同じルールを編集した場合、後から行った保存は失敗します (「Rule … was edited by someone else. Reload and try again.」)。
- 使用中のルールの変更は、リンクしているすべての申請タイプにすぐに反映されます (確認ダイアログに「Save and apply」と表示されます)。使用中のルールをアーカイブしても、それらの申請タイプではルールに基づく照合が続きますが、リンクを解除するまで公開できません ([公開の条件](publish-request-type.md#公開の条件) を参照)。
- JSON ファイルをインポートすると、ルールはコードで照合されます (アーカイブ済みを含む既存のルールは更新され、新しいコードのルールは作成されます)。コードまたは名前が同じルールが 2 つある場合、名前がライブラリ内の別のコードですでに使われている場合 (「Rule name … is already used by code …」)、指示が無効な場合、有効なエクスポートファイルではない場合 (「The file is not a valid shared rule export.」) は、ファイル全体が拒否されます。
