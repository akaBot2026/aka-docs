---
id: invite-users-with-links
title: "リンクでユーザーを招待する"
sidebar_label: "リンクでユーザーを招待"
sidebar_position: 1.3
description: "ユーザーが会社の外部からメールを受信できない場合に、1 人、数人、または多数のユーザーを Akabot Cloud に招待します。システムが各ユーザーのリンクを作成します。"
displayed_sidebar: cloudSidebar
---

# リンクでユーザーを招待する

ユーザーが会社の外部からメールを受信できない場合に、このガイドを使用します。システムが各ユーザーのリンクを作成します。管理者が、各リンクを社内チャットなどでユーザーに送ります。

ユーザーが会社の外部からメールを受信できる場合は、[メールでユーザーを招待する](./invite-users-by-email) を参照してください。

:::note
このページの画像は英語の画面です。Akabot Cloud のメニュー名とボタン名は日本語で記載し、英語名をかっこ内に示します。
:::

## 始める前に \{#before-you-start}

- システム管理者 (System Administrator) のロールを持つアカウントであること。
- 各ユーザーの会社のメールアドレスがわかっていること。
- 各ユーザーの組織単位があらかじめ作成されていること。[組織単位](./organizational-units) を参照してください。
- ユーザーのメールドメインのステータスが **検証済み** (VERIFIED) であること。**検証済み** (VERIFIED) とは、そのドメインを会社が所有していることが証明されている状態です。確認方法:

  1. **管理** (Administration) → **セキュリティ** (Security) ① に移動し、**シングルサインオン** (Single sign-on) タブ ② をクリックします。
  2. **検証済みドメイン** (Verified domains) の一覧でメールドメインを見つけ、**ステータス** (Status) 列 ④ を確認します。
  3. ステータスが **検証済み** (VERIFIED) でない場合は、[Google Workspace でのシングルサインオンの設定](./google-single-sign-on) の [ステップ 1: メールドメインを検証する](./google-single-sign-on#step-1-verify-your-email-domain) を参照してください。完了するのはステップ 1 のみです。シングルサインオン (SSO) を設定する必要はありません。

     ![検証済みドメインの一覧](/static/img/cloud/user-guide/2-1-users-sso-status.webp)

### ロールとグループのどちらにするかを決める \{#decide-between-role-and-group}

各ユーザーは、**ロール** (Role) または **グループ** (Group) を通じてアクセス権を受け取ります。招待する前に決めてください。迷う場合は **ロール** を使用します。

- 1 人または数人のユーザーを招待する場合は、**アクセス** (Access) ステップで **ロール** (Roles) または **グループ** (Groups) を選択します。
- 多数のユーザーを招待する場合は、Excel ファイルの **アクセスタイプ** (Access Type) 列に **Role** または **Group** を入力します。

| | ロール | グループ |
| --- | --- | --- |
| ユーザーが受け取るもの | 選択したロール | 選択したグループのすべてのロール |
| 使用する場面 | ユーザーに個別のアクセス権が必要な場合 | 多数のユーザーが同じ作業を行う場合 |
| 適用範囲 | 選択した（またはファイルに入力した）組織単位のみ | グループがロールを持つすべての組織単位 |
| 条件 | なし | その組織単位にグループが存在すること。グループがない場合は **ロール** を使用します |

選択できるロール:

| ロール | ユーザーができること |
| --- | --- |
| 組織単位管理者 (Organizational Unit Administrator) | ユーザー、グループ、下位の組織単位、サービスへのアクセスを管理します。このロールはすべての下位の組織単位にも適用されます |
| Automation Developer | オートメーションの作成、公開、テストを行います |
| Automation Operator | オートメーションの実行、スケジュール設定、監視を行います |
| Automation User | 割り当てられたプロセスを実行します |
| Viewer | 運用データを閲覧します。変更はできません |

## 1 人または数人のユーザーを招待する \{#invite-one-user-or-a-few-users}

### ステップ 1: メールアドレスを入力する \{#step-1-enter-the-email-address}

1. **管理** (Administration) → **アカウントとグループ** (Accounts & groups) に移動し、**ユーザー** (Users) タブをクリックします。
2. 一覧の上にある赤いボタン **ユーザーを招待** (Invite user) をクリックします。
3. **メール** (Email) ① に、ユーザーのメールアドレスを入力します。複数のユーザーを招待する場合は、アドレスをカンマで区切ります。
4. **招待方法** (How to invite) で **招待リンクを生成** (Generate invitation links) ③ を選択します。
5. **次へ** (Next) ④ をクリックします。

   ![ステップ 1: メールアドレスと招待方法](/static/img/cloud/user-guide/2-1-users-invite-email.webp)

**表示される内容:** **ユーザーを招待** (Invite user) ウィンドウが **アクセス** (Access) ステップに切り替わります。このステップで、組織単位とロールを選択します。

### ステップ 2: ユーザーができる操作を選択する \{#step-2-select-what-the-user-can-do}

1. **組織単位** (Organizational unit) ① で、ユーザーの組織単位を選択します。
2. **ロール** (Roles) ② を選択するとユーザーに直接ロールを付与でき、**グループ** (Groups) を選択すると組織単位のグループにユーザーを追加できます。迷う場合は **ロール** を選択します。[ロールとグループのどちらにするかを決める](#decide-between-role-and-group) を参照してください。
3. 一覧 ③ で、ロールまたはグループを選択します。デフォルトのロールは **Automation User** です。
4. 任意: ユーザーがもう 1 つの組織単位でも作業する場合は、**単位を追加** (Add unit) ④ をクリックし、その単位について操作 1 から 3 を繰り返します。
5. **次へ** (Next) ⑤ をクリックします。

   ![ステップ 2: 組織単位とロール](/static/img/cloud/user-guide/2-1-users-invite-access.webp)

**表示される内容:** ウィンドウが **確認** (Review) ステップに切り替わります。このステップで、招待する前にアクセス権を確認します。

### ステップ 3: 確認して招待する \{#step-3-check-and-invite}

1. 概要 ① を確認します。**サービスロール** (Service roles) 列に、ユーザーが各サービスで受け取る内容が表示されます。誤りがある場合は、**戻る** (Back) をクリックします。
2. **招待** (Invite) ② をクリックします。

   ![ステップ 3: 確認](/static/img/cloud/user-guide/2-1-users-invite-review.webp)

**表示される内容:** ユーザーのリンクが表示されたウィンドウ。ウィンドウを開いたまま、ステップ 4 に進みます。

:::note
「already exists in this company」というメッセージが表示された場合、そのユーザーはすでに **ユーザー** (Users) の一覧にいます。ユーザーに別のロールを付与するには、**ユーザーを表示** (View user) をクリックし、[既存のユーザーにロールを付与する](./users#give-a-role-to-an-existing-user) の手順に従います。
:::

### ステップ 4: リンクをコピーしてユーザーに送る \{#step-4-copy-the-link-and-send-it-to-the-user}

:::important
リンクは 1 回しか表示されません。ウィンドウを閉じる前に、必ずコピーしてください。
:::

1. **リンクをコピー** (Copy link) ② をクリックして、リンク ① をコピーします。
2. 社内チャットなどで、リンクをユーザーに送ります。有効期限 ③ もユーザーに伝えてください。リンクの有効期間は 3 日間です。
3. **閉じる** (Close) ④ をクリックします。

ウィンドウのタイトルは、次の 2 種類のどちらかです。タイトルはシステムが自動的に決めます。どちらの場合も、手順は同じです。

| ウィンドウのタイトル | 表示される場面 | ユーザーがリンクで行うこと |
| --- | --- | --- |
| **参加リンク** (Join link) | ユーザーのメールドメインでシングルサインオン (SSO) が有効 | 会社に参加し、Google または Microsoft でサインインする |
| **アクティベーションリンク** (Activation link) | ユーザーのメールドメインで SSO が有効でない | パスワードを設定する |

**参加リンク (Join link) のウィンドウ**

![ステップ 4: 参加リンクのウィンドウ。この図ではリンクを非表示にしています](/static/img/cloud/user-guide/2-1-users-join-link.webp)

**アクティベーションリンク (Activation link) のウィンドウ**

![ステップ 4: アクティベーションリンクのウィンドウ。この図ではリンクを非表示にしています](/static/img/cloud/user-guide/2-1-users-activation-link.webp)

:::important
各リンクは、ウィンドウに表示されたメールアドレスのユーザーにのみ送ってください。グループチャットにリンクを投稿しないでください。アクティベーションリンクを開いた人は、そのアカウントのパスワードを設定できます。
:::

**表示される内容:** **ユーザー** (Users) の一覧にユーザー ① が表示され、ステータスは **サインイン待ち** (Pending sign-in) で、リンクの有効期限 ② が表示されます。

![ユーザーの一覧に表示された招待済みユーザー](/static/img/cloud/user-guide/2-1-users-invited-list.webp)

ユーザーはこの後、リンクを開きます。[ユーザーの初回サインイン](#the-user-signs-in-for-the-first-time) に進んでください。

## 多数のユーザーを招待する \{#invite-many-users}

Excel ファイルを使用すると、多数のユーザーを一度に招待できます。ファイルは **.xlsx** 形式で、最大 1,000 行までです。

### ステップ 1: インポートを開いてテンプレートをダウンロードする \{#step-1-open-import-and-download-the-template}

1. **管理** (Administration) → **アカウントとグループ** (Accounts & groups) ① に移動し、**ユーザー** (Users) タブ ② をクリックします。
2. **⋮** ③ をクリックし、**インポート** (Import) ④ をクリックします。

   ![ステップ 1: インポートを開く](/static/img/cloud/user-guide/2-1-import-open-import.webp)

   **表示される内容:** **ユーザーを招待** (Invite users) ウィンドウ。

3. **ユーザーを招待** (Invite users) ウィンドウで、**テンプレートをダウンロード** (Download template) ① をクリックします。

   ![ステップ 1: テンプレートのダウンロード](/static/img/cloud/user-guide/2-1-import-download-template.webp)

**表示される内容:** ブラウザーのダウンロードフォルダーに **users-import-template.xlsx** ファイルが保存されます。このファイルはステップ 2 で使用します。

### ステップ 2: テンプレートにユーザーを入力する \{#step-2-enter-the-users-in-the-template}

#### 2-1. 組織単位のコードを確認する \{#2-1-find-the-codes-of-the-organizational-units}

各組織単位にはコードがあります。ウィンドウに、すべての組織単位のコードが表示されます。

1. **ユーザーを招待** (Invite users) ウィンドウで、**フルコード、グループ、ロールを検索** (Find full codes, groups and roles) ① をクリックします。
2. ユーザーの組織単位を見つけ、**フルコード** (Full code) 列 ② の値を控えます（例: **AKABOT.SALES**）。
3. 使用するグループまたはロール ③ を控えます。

   ![ステップ 2-1: 各組織単位のコード、グループ、ロール](/static/img/cloud/user-guide/2-1-import-lookup.webp)

:::note
**ロール** (Roles) 列には、その組織単位ですでに使用されているロールのみが表示されます。表示されていなくても、[ロールとグループのどちらにするかを決める](#decide-between-role-and-group) に記載の 5 つのロールはいずれも入力できます。
:::

#### 2-2. ユーザーを入力する \{#2-2-enter-the-users}

1. **users-import-template.xlsx** ファイルを開きます。Excel に **保護ビュー** (PROTECTED VIEW) と表示された場合は、**編集を有効にする** (Enable Editing) をクリックします。
2. ヘッダー行 ① は変更しないでください。
3. 2 行のサンプル行 ② を、実際のユーザーに置き換えます。ユーザーが 1 人だけの場合は、もう一方のサンプル行を削除します。

   ![ステップ 2-2: ヘッダー行とサンプル行があるテンプレート](/static/img/cloud/user-guide/2-1-import-template.webp)

4. 次の表に従って、1 人のユーザーを 1 行に入力します。
5. ファイルを **.xlsx** 形式で保存します。

| 列 | 入力する内容 | 例 |
| --- | --- | --- |
| Email | ユーザーの会社のメールアドレス | nathan@akabot.cloud |
| First Name | 名 | Nathan |
| Last Name | 姓 | Lee |
| Full code | [2-1](#2-1-find-the-codes-of-the-organizational-units) で確認したコード | AKABOT.SALES |
| Access Type | **Role** または **Group**。1 人のユーザーにはどちらか一方のみ使用します | Role |
| Role or Group Names | ロール名またはグループ名。複数の名前を入力する場合は、名前の間にセミコロン (;) を入れます | Automation Developer;Automation Operator |

次の図は、入力済みのファイルの例です。ヘッダー行 ① は変更されていません。Nam Ngo は 2 つの組織単位で作業するため、同じメールアドレスの行が 2 行あります ②。それでも Nam Ngo が受け取る招待は 1 件のみです。

![ステップ 2-2: 入力済みファイルの例](/static/img/cloud/user-guide/2-1-import-completed-file.webp)

### ステップ 3: ファイルをアップロードする \{#step-3-upload-the-file}

1. **ユーザーを招待** (Invite users) ウィンドウで、アップロード領域 ① をクリックし、ファイルを選択します。ファイルを領域にドラッグすることもできます。ウィンドウを閉じた場合は、[ステップ 1](#step-1-open-import-and-download-the-template) の手順でもう一度開きます。
2. アップロード領域にファイル名が表示されていることを確認します。
3. **次へ** (Next) ② をクリックします。

   ![ステップ 3: 選択したファイル](/static/img/cloud/user-guide/2-1-import-upload.webp)

**表示される内容:** ウィンドウが **確認** (Review) ステップに切り替わり、ユーザーの一覧が表示されます。

### ステップ 4: データを確認してリンクを作成する \{#step-4-check-the-data-and-create-the-links}

1. **招待可能** (Ready to invite) タブ ① で、各ユーザーのメールアドレス、組織単位、ロールまたはグループを確認します。
2. **無効なレコード** (Invalid records) タブ ② が (0) になっていることを確認します。別の数字が表示されている場合は、[ファイルのエラーを修正する](#correct-errors-in-the-file) を参照してください。
3. **招待方法** (How to invite) で **招待リンクを生成** (Generate invitation links) ④ を選択します。
4. **ユーザーを招待** (Invite … users) ⑤ をクリックします。ボタンにユーザー数が表示されます。

   ![確認ステップ](/static/img/cloud/user-guide/2-1-import-review.webp)

**表示される内容:** ブラウザーが **activation-links.xlsx** ファイルをダウンロードします。成功メッセージ ① が表示され、新しいユーザーが **ユーザー** (Users) の一覧に **サインイン待ち** (Pending sign-in) のステータス ② で表示されます。各リンクの有効期限は、ステータスの下に表示されます。

![リンク作成後の結果](/static/img/cloud/user-guide/2-1-import-result.webp)

:::important
システムはリンクを保存しません。続行する前に、**activation-links.xlsx** ファイルを安全な場所に保存してください。
:::

:::note
1 人のユーザーが複数の組織単位で作業する場合は行が複数になるため、行数とユーザー数が異なることがあります。ユーザーがすでに Akabot Cloud にいる場合は、システムは新しいアクセス権のみを追加し、リンクは作成しません。
:::

### ステップ 5: ユーザーにリンクを送る \{#step-5-send-the-links-to-the-users}

1. **activation-links.xlsx** ファイルを開きます。
2. ユーザーのメールアドレス ① を見つけ、同じ行のリンク ② をコピーします。
3. 社内チャットなどで、リンクをユーザーに送ります。リンクの有効期間は 3 日間であることもユーザーに伝えてください。

   ![リンクのファイル。この図ではリンクを非表示にしています](/static/img/cloud/user-guide/2-1-import-links-file.webp)

**Link type** 列 ③ には、**Join link** または **Activation link** が表示されます。種類はシステムが自動的に決めます。選択する必要はありません。

:::important
各リンクは、同じ行のユーザーにのみ送ってください。ファイル全体をユーザーに送らないでください。グループチャットにリンクを投稿しないでください。アクティベーションリンクを開いた人は、そのアカウントのパスワードを設定できます。
:::

### ファイルのエラーを修正する \{#correct-errors-in-the-file}

**確認** (Review) ステップに、ファイルのエラーが表示されます。

1. **無効なレコード** (Invalid records) タブ ① をクリックします。
2. **ステータス** (Status) 列 ② で、各エラーの原因を確認します。**行** (Row) 列には、Excel ファイルの行番号が表示されます。
3. Excel ファイルの該当行を修正し、ファイルを保存します。
4. **戻る** (Back) をクリックし、ファイルをもう一度アップロードします（[ステップ 3](#step-3-upload-the-file)）。

   ![エラーのある行](/static/img/cloud/user-guide/2-1-import-invalid.webp)

| メッセージ | 原因 | 対処方法 |
| --- | --- | --- |
| No organizational unit has this code | コードが間違っている、またはコードの最初の部分がありません。例: AKABOT.SALES ではなく SALES | **フルコード** (Full code) 列のコードをコピーします（[ステップ 2-1](#2-1-find-the-codes-of-the-organizational-units)） |
| This organizational unit has no group with this name | グループ名が間違っている、またはそのグループがこの組織単位に属していません | この組織単位のグループを入力するか、**Access Type** を **Role** に変更します |
| There is no role with this name | ロール名が間違っています。例: Automation Developer ではなく Developer | [ロールとグループのどちらにするかを決める](#decide-between-role-and-group) に記載のロールのいずれかを入力します |
| The file has no column: … | ヘッダー行が変更された、または列が不足しています | テンプレートをもう一度ダウンロードし、データを入力し直します |
| A link cannot be used for this email domain | メールドメインが検証されていません | ドメインを検証するか（[始める前に](#before-you-start) を参照）、[メールでユーザーを招待する](./invite-users-by-email) を使用します |

:::note
システムは 1 行につき 1 つのエラーを表示します。エラーを修正した後に、同じ行で別のエラーが表示されることがあります。エラーを修正する前に **ユーザーを招待** (Invite … users) をクリックすると、システムは **招待可能** (Ready to invite) タブのユーザーのみを招待します。
:::

## ユーザーの初回サインイン \{#the-user-signs-in-for-the-first-time}

この手順を行うのはユーザー本人です。システム管理者ではありません。手順をコピーして、リンクと一緒にユーザーに送ることができます。

表示されるページは、ユーザーのメールドメインで SSO が有効かどうかによって異なります。SSO とは、会社の Google アカウントまたは Microsoft アカウントで Akabot Cloud にサインインする仕組みです。選択する必要はありません。システムが正しいページを表示します。

| ユーザーに表示されるページ | 条件 | ユーザーが最初に行うこと | 以降のサインイン方法 |
| --- | --- | --- | --- |
| **会社への参加** (Join a company) | SSO が有効 | 招待を承諾し、Google または Microsoft でサインインする | 会社の Google アカウントまたは Microsoft アカウント |
| **アカウントを有効化** (Activate your account) | SSO が有効でない | パスワードを設定し、サインインする | 会社のメールアドレスとパスワード |

**ページが「会社への参加」(Join a company) の場合**

1. 別のアカウントで Akabot Cloud にサインインしている場合は、サインアウトします。
2. 受け取ったリンクを開きます。**会社への参加** (Join a company) ページが開きます。
3. **招待を承諾** (Accept invitation) ① をクリックします。Akabot Cloud のサインインページが開きます。

   ![会社に参加ページ](/static/img/cloud/user-guide/2-1-users-join-company.webp)

4. **Google でサインイン** (Sign in with Google) ① をクリックします。Google のページが開きます。

   ![Akabot Cloud のサインインページ](/static/img/cloud/user-guide/2-1-users-signin-page.webp)

5. 会社の Google アカウントでサインインします。招待されたメールアドレスと同じアドレスを使用してください。
6. Google から、Akabot Cloud に名前とメールアドレスへのアクセスを許可するよう求められた場合は、**続行** (Continue) ① をクリックします。

   ![Google のページ](/static/img/cloud/user-guide/2-1-users-google-page.webp)

**表示される内容:** サービスが表示された Akabot Cloud のホームページ。サインインが完了し、ユーザーは作業を始められます。

![初回サインイン後のホームページ](/static/img/cloud/user-guide/2-1-users-home-after-signin.webp)

:::note
会社が SSO に Microsoft を使用している場合は、サインインページに Microsoft のボタンが表示されます。そのボタンをクリックしてください。
:::

**ページが「アカウントを有効化」(Activate your account) の場合**

1. 別のアカウントで Akabot Cloud にサインインしている場合は、サインアウトします。
2. 受け取ったリンクを開きます。**アカウントを有効化** (Activate your account) ページが開きます。
3. **続行** (Continue) ① をクリックします。
4. パスワードを設定します。
5. 会社のメールアドレスと新しいパスワードでサインインします。

   ![アカウントを有効化ページ](/static/img/cloud/user-guide/2-1-users-activate-account.webp)

**表示される内容:** Akabot Cloud のホームページ。ユーザーは作業を始められます。

:::note
「You are already authenticated as different user」というメッセージが表示された場合は、同じブラウザーで別のアカウントが Akabot Cloud にサインインしています。システム管理者がユーザーのリンクを開いたときによく起こります。Akabot Cloud からサインアウトし、もう一度リンクを開きます。ブラウザーのプライベートウィンドウでリンクを開くこともできます。
:::

## 結果を確認する \{#check-the-result}

システム管理者が、次の手順でユーザーにアクセス権があることを確認します。

1. **管理** (Administration) → **アカウントとグループ** (Accounts & groups) に移動し、**ユーザー** (Users) タブをクリックします。
2. ユーザーをクリックします。詳細ページが開きます。
3. 名前の横のステータスが **有効** (Active) ① であることを確認します。
4. リンクのステータスが **使用済み** (Used) ② であることを確認します。
5. **サインイン元** (Sign-in source) ③ を確認します。ユーザーが Google でサインインした場合の値は **Google アカウント（シングルサインオン）** (Google account (single sign-on)) です。SSO が有効でない場合は **Akabot アカウント** (Akabot account) です。SSO が有効でない場合、ページには **参加リンク** (Join link) の代わりに **アクティベーションリンク** (Activation link) が表示されます。
6. **アクセス** (Access) タブで、ロールと組織単位 ④ を確認します。

   ![Google でサインインしたユーザー](/static/img/cloud/user-guide/2-1-users-user-details-google.webp)

**表示される内容:** すべての値が図のとおりです。招待は完了しています。

ステータスが **サインイン待ち** (Pending sign-in) のままの場合は、ユーザーがまだサインインしていません。ユーザーに [ユーザーの初回サインイン](#the-user-signs-in-for-the-first-time) を完了するよう依頼するか、[リンクの問題を解決する](#fix-a-problem-with-a-link) を参照してください。

## リンクの問題を解決する \{#fix-a-problem-with-a-link}

1. **ユーザー** (Users) の一覧でユーザーをクリックします。詳細ページが開きます。
2. リンクの項目を確認します。項目名は **参加リンク** (Join link) または **アクティベーションリンク** (Activation link) です。次の表で、この名前の列を使用します。
3. **戻る** (Back) の横の **⋯** をクリックし、操作をクリックします。

| 問題 | 参加リンク (Join link) | アクティベーションリンク (Activation link) |
| --- | --- | --- |
| リンクの有効期限が切れた、またはリンクを紛失した。リンクのステータスが **取り消し済み** (Revoked) の場合もあります | **参加リンクを作成** (Create join link) をクリックします。新しいリンクをユーザーに送ります。古いリンクは使用できなくなります | **削除** (Delete) をクリックします。その後、ユーザーをもう一度招待します |
| リンクを間違った人に送った | すぐに対応してください。**リンクを取り消す** (Revoke link) をクリックします。リンクは使用できなくなります。その後、**参加リンクを作成** (Create join link) をクリックし、新しいリンクを正しい人に送ります | すぐに対応してください。**リンクを取り消す** (Revoke link) をクリックします。リンクは使用できなくなります。その後、**削除** (Delete) をクリックし、ユーザーをもう一度招待します |
| リンクのステータスが **使用済み** (Used) だが、ユーザーが **サインイン待ち** (Pending sign-in) のまま。ユーザーはリンクを開きましたが、サインインを完了していません | **削除** (Delete) をクリックします。その後、ユーザーをもう一度招待します | **削除** (Delete) をクリックします。その後、ユーザーをもう一度招待します |
| 招待を取り消したい | **削除** (Delete) をクリックします | **削除** (Delete) をクリックします |

:::important
SSO を無効にすると、システムは未使用のすべての参加リンクを取り消します。SSO をもう一度有効にしても、リンクは取り消されたままです。まだサインインしていないユーザーごとに **参加リンクを作成** (Create join link) をクリックし、新しいリンクを送ります。
:::

:::note
**削除** (Delete) を実行すると、招待とユーザーのすべてのロールが削除されます。ユーザーをもう一度招待するときは、ロールを選択し直します。削除した 1 人のユーザーだけをもう一度招待する場合は、[1 人または数人のユーザーを招待する](#invite-one-user-or-a-few-users) を使用できます。
:::

## サポート \{#support}

問題を解決できない場合は、support@akabot.com にお問い合わせください。スクリーンショット、エラーが発生した時刻、ユーザーのメールアドレスを送ってください。招待リンクは送らないでください。

## 関連トピック \{#related-topics}

- [メールでユーザーを招待する](./invite-users-by-email)
- [ユーザー](./users)
- [グループ](./groups)
- [組織単位](./organizational-units)
- [Google Workspace でのシングルサインオンの設定](./google-single-sign-on)
