---
id: users
title: "ユーザー"
sidebar_label: "ユーザー"
sidebar_position: 1
description: "ユーザーを検索し、Akabot Cloud に招待し、既存ユーザーのロールを変更します。"
displayed_sidebar: cloudSidebar
---

# ユーザー

このページでは、ユーザーの検索方法、Akabot Cloud へのユーザーの招待方法、各ユーザーができる操作の変更方法を説明します。

:::note
このページの画像は英語の画面です。Akabot Cloud のメニュー名とボタン名は日本語で記載し、英語名をかっこ内に示します。
:::

## 目的から探す \{#what-do-you-want-to-do}

| 作業 | 参照先 |
| --- | --- |
| ユーザーを検索する、またはユーザーのステータスを確認する | [ユーザーを検索する](#find-a-user) |
| メールでユーザーを招待する | [メールでユーザーを招待する](./invite-users-by-email) |
| リンクでユーザーを招待する | [リンクでユーザーを招待する](./invite-users-with-links) |
| Excel ファイルで多数のユーザーを招待する | [メールで招待する場合](./invite-users-by-email#invite-many-users)、または [リンクで招待する場合](./invite-users-with-links#invite-many-users) |
| 新しいリンクを送る、または招待を取り消す | [招待の問題を解決する](#fix-a-problem-with-an-invitation) |
| ユーザーにロールを 1 つ追加する | [既存のユーザーにロールを付与する](#give-a-role-to-an-existing-user) |
| ユーザーからロールを外す | [ユーザーのロールを外す](#remove-a-role-from-a-user) |

## 始める前に \{#before-you-start}

- システム管理者 (System Administrator) のロールを持つアカウントであること。
- ユーザーの組織単位があらかじめ作成されていること。[組織単位](./organizational-units) を参照してください。

## ユーザーページを開く \{#open-the-users-page}

1. **管理** (Administration) の **アカウントとグループ** (Accounts & groups) ① をクリックします。
2. **ユーザー** (Users) タブ ② をクリックします。

   ![ユーザーページ](/static/img/cloud/user-guide/2-1-users-users-page.webp)

**表示される内容:** すべてのユーザーの一覧。

## ユーザーを検索する \{#find-a-user}

1. **検索** (Search) ① に、名前またはメールアドレスを入力します。
2. 任意: フィルター ② で表示するユーザーを絞り込みます。
3. **検索** (Search) ③ をクリックします。

   ![検索とフィルター](/static/img/cloud/user-guide/2-1-users-search-filters.webp)

**ステータス** (Status) 列に、ユーザーがサインインしたかどうかが表示されます。

| ステータス | 意味 |
| --- | --- |
| サインイン待ち (Pending sign-in) | ユーザーは招待されていますが、まだサインインしていません。リンクを作成した場合は、ステータスの下に有効期限が表示されます |
| 有効 (Active) | ユーザーはサインイン済みで、Akabot Cloud を使用できます |

## ユーザーを招待する \{#invite-a-user}

ユーザーが招待を受け取る方法を選びます。どちらのガイドも、1 人、数人、多数のユーザーの招待を扱います。

| 状況 | 選択する方法 | 参照先 |
| --- | --- | --- |
| ユーザーが会社の外部からメールを受信できる | **招待メールを送信** (Send invitation emails) | [メールでユーザーを招待する](./invite-users-by-email) |
| ユーザーが会社の外部からメールを受信できない | **招待リンクを生成** (Generate invitation links) | [リンクでユーザーを招待する](./invite-users-with-links) |

## 招待の問題を解決する \{#fix-a-problem-with-an-invitation}

操作は、ユーザーを招待した方法によって異なります。

| ユーザーを招待した方法 | 参照先 |
| --- | --- |
| メール | [メールでユーザーを招待する](./invite-users-by-email) の [招待の問題を解決する](./invite-users-by-email#fix-a-problem-with-an-invitation) |
| リンク | [リンクでユーザーを招待する](./invite-users-with-links) の [リンクの問題を解決する](./invite-users-with-links#fix-a-problem-with-a-link) |

## 既存のユーザーにロールを付与する \{#give-a-role-to-an-existing-user}

ユーザーが別の組織単位に異動した場合や、より多くの作業が必要になった場合に、次の手順を実行します。ユーザーの現在のロールは変わりません。

### ステップ 1: ユーザーのロールを開く \{#step-1-open-the-roles-of-the-user}

1. **ユーザー** (Users) の一覧でユーザーをクリックします。詳細ページが開きます。
2. **アクセス** (Access) タブ ① で、ユーザーがすでに持っているロールを確認します。
3. **アクセスを付与** (Grant access) ② をクリックします。

   ![ユーザーの Access タブ](/static/img/cloud/user-guide/2-1-users-access-tab.webp)

### ステップ 2: 組織単位を選択する \{#step-2-select-the-organizational-unit}

1. **特定の組織単位** (Specific organizational units) を選択したままにします ①。
2. 組織単位 ② を選択します（例: **Customer Support**）。
3. **次へ** (Next) ③ をクリックします。

   ![新しいロールの組織単位](/static/img/cloud/user-guide/2-1-users-grant-unit.webp)

### ステップ 3: ロールを選択する \{#step-3-select-the-role}

1. ロール ① を選択します（例: **Automation Operator**）。**説明** (Description) 列に各ロールの説明が表示されます。
2. 表 ② を確認します。各サービスでユーザーが受け取る内容が表示されます。
3. **次へ** (Next) ③ をクリックします。

   ![新しいロール](/static/img/cloud/user-guide/2-1-users-grant-role.webp)

### ステップ 4: 確認して付与する \{#step-4-check-and-grant}

1. ユーザー、ロール、組織単位 ① を確認します。
2. **1 件の割り当てを付与** (Grant 1 assignment) ② をクリックします。数字は付与するロールの数を示します。

   ![新しいロールの確認](/static/img/cloud/user-guide/2-1-users-grant-review.webp)

**表示される内容:** ユーザーの **アクセス** (Access) タブに新しいロールが表示されます。

:::note
**組織単位管理者** (Organizational Unit Administrator) ロールだけが、すべての下位の組織単位にも適用されます。その他のロールは、選択した組織単位にのみ適用されます。
:::

## ユーザーのロールを外す \{#remove-a-role-from-a-user}

1. **ユーザー** (Users) の一覧でユーザーをクリックします。詳細ページが開きます。
2. **アクセス** (Access) タブでロールを見つけ、**付与元** (Granted through) 列を確認します。
3. 値が **直接** (Direct) の場合は、**⋯** ① をクリックし、**取り消し** (Revoke) ② をクリックします。
4. 値がグループ名の場合は、グループ側でロールを変更します。変更はグループのすべてのメンバーに適用されます。[グループ](./groups) を参照してください。

   ![ロールの取り消し](/static/img/cloud/user-guide/2-1-users-revoke-role.webp)

## このページで使う用語 \{#terms-used-on-this-page}

| 用語 | 意味 |
| --- | --- |
| 組織単位 (Organizational unit) | Akabot Cloud 内の会社または部門（例: 営業部） |
| ロール (Role) | 組織単位内でユーザーができる操作（例: Automation User） |
| グループ (Group) | 同じロールを受け取るユーザーの集まり |
| シングルサインオン (SSO) | 会社の Google アカウントまたは Microsoft アカウントで Akabot Cloud にサインインする仕組み |
| 参加リンク (Join link) | SSO が有効な場合にユーザーに送るリンク |
| アクティベーションリンク (Activation link) | SSO が有効でない場合にユーザーに送るリンク |

## サポート \{#support}

問題を解決できない場合は、support@akabot.com にお問い合わせください。スクリーンショット、エラーが発生した時刻、ユーザーのメールアドレスを送ってください。招待リンクは送らないでください。

## 関連トピック \{#related-topics}

- [メールでユーザーを招待する](./invite-users-by-email)
- [リンクでユーザーを招待する](./invite-users-with-links)
- [グループ](./groups)
- [組織単位](./organizational-units)
- [アクセスとロールの管理](./manage-access-and-roles)
- [Google Workspace でのシングルサインオンの設定](./google-single-sign-on)
