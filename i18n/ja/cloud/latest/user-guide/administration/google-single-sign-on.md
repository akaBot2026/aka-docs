---
id: google-single-sign-on
title: "Google Workspace でのシングルサインオンの設定"
sidebar_label: "Google シングルサインオン"
sidebar_position: 9.5
description: "会社のユーザーが Google Workspace アカウントで Akabot Cloud にサインインできるように、ドメインの検証から初回サインインまでを設定します。"
displayed_sidebar: cloudSidebar
---

# Google Workspace でのシングルサインオンの設定

設定が完了すると、会社のユーザーは Google Workspace アカウントで Akabot Cloud にサインインできます。Akabot 専用のパスワードは不要です。

作業は次の 3 か所で行います。

| ステップ | 作業内容 | 場所 |
| --- | --- | --- |
| 1 | メールドメインを検証する | Akabot Cloud と DNS プロバイダー |
| 2 | リダイレクト URI をコピーする | Akabot Cloud |
| 3 | Google Auth Platform を構成する | Google Cloud コンソール |
| 4 | OAuth クライアントを作成する | Google Cloud コンソール |
| 5 | Google の情報を入力してサインインを有効にする | Akabot Cloud |
| 6 | テストユーザーを招待し、サインインをテストする | Akabot Cloud |
| 7 | 任意: シングルサインオンを必須にする | Akabot Cloud |

:::note
このページの画像は英語の画面です。Akabot Cloud のメニュー名とボタン名は日本語で記載し、英語名をかっこ内に示します。Google の画面の項目名は英語のまま記載します。
:::

## 始める前に \{#before-you-start}

- **Akabot Cloud:** システム管理者 (System Administrator) であること。
- **DNS:** 会社のドメイン（例: **company.com**）に TXT レコードを追加できること。DNS プロバイダーは問いません。
- **Google Cloud:** 会社の Google Cloud **組織 (organization)** 内でプロジェクトを作成できること、または既存のプロジェクトを使用できること。個人の Gmail アカウントは使用しないでください。
- **テスト用アカウント:** そのドメインの Google Workspace アカウントがあること。

個人の Google アカウント（gmail.com と googlemail.com）ではシングルサインオンを使用できません。

:::important
会社の Google アカウントを持っているだけでは、Akabot Cloud 上の会社にアクセスできません。**先に招待してください。** 1 人、数人、または多数のユーザーを一度に招待できます。[メールでユーザーを招待する](./invite-users-by-email) と [リンクでユーザーを招待する](./invite-users-with-links) を参照してください。招待された人は、招待メールの **会社に参加** (Join company) をクリックした後（リンクで招待した場合は、参加リンク (Join link) を開いた後）、Google でサインインできます。同じドメインのユーザーでも、招待されていない人は会社にアクセスできません。すでに会社に参加しているユーザーを招待し直す必要はありません。
:::

## ステップ 1: メールドメインを検証する \{#step-1-verify-your-email-domain}

シングルサインオンでサインインできるのは、検証済みドメインのメールアドレスを持つアカウントのみです。DNS の TXT レコードによって、会社がそのドメインを所有していることを証明します。

### ドメインを追加する \{#add-the-domain}

1. **管理** (Administration) で **セキュリティ** (Security) をクリックし、**シングルサインオン** (Single sign-on) タブ ① をクリックします。
2. **ドメインを追加** (Add domain) ⑤ をクリックします。

   ![プロバイダー一覧と Add domain ボタンがある Single sign-on タブ](/static/img/cloud/user-guide/2-9-sso.webp)

3. **ドメイン** (Domain) ① に、メールアドレスの @ より後の部分（例: **company.com**）を入力します。
4. **追加** (Add) ② をクリックします。

   ![Domain フィールドと Add ボタンがある Add domain ダイアログ](/static/img/cloud/user-guide/2-9-add-domain.webp)

5. TXT レコードの **名前（ホスト）** (Name) ① と **値** (Value) ② をコピーします。このダイアログは開いたままにするか、**後で検証** (Verify later) をクリックして後で戻ります。

   ![TXT レコードの名前と値、Verify ボタンがあるドメイン検証ダイアログ](/static/img/cloud/user-guide/2-9-google-sso-dns-record.png)

### DNS に TXT レコードを追加する \{#add-the-txt-record-to-your-dns}

DNS プロバイダーで次のレコードを作成します。

| 項目 | 値 |
| --- | --- |
| 種類 (Type) | `TXT` |
| 名前またはホスト (Name / Host) | `_akabot-verification.company.com` |
| 値 (Value) | `akabot-verification=<発行されたコード>` |
| TTL | 既定値のまま |

- 名前にドメインを自動で付加するプロバイダーもあります。その場合は `_akabot-verification` のみを入力します。
- `akabot-verification=` を含む値全体をコピーします。
- 新しいレコードとして追加します。SPF や DKIM などの既存のレコードは変更しないでください。
- `_akabot-verification` という名前のレコードがすでにある場合は、それとは別に新しいレコードを追加します。1 つの名前に複数の TXT レコードを設定できます。

### レコードを確認して検証する \{#check-the-record-and-verify}

1. レコードが参照できることを確認します。

   Windows の場合:

   ```powershell
   nslookup -type=TXT _akabot-verification.company.com
   ```

   macOS または Linux の場合:

   ```bash
   dig +short TXT _akabot-verification.company.com
   ```

2. 結果に正しい値が表示されたら、ダイアログに戻って **検証** (Verify) ③ をクリックします。ダイアログを閉じた場合は、ドメインの行の **⋯** をクリックし、**検証** をクリックします。
3. ドメインの状態が **検証済み** (Verified) ① になったことを確認します。

   ![検証済みのドメインが表示された一覧](/static/img/cloud/user-guide/2-9-google-sso-domain-verified.png)

DNS の変更が反映されるまで時間がかかることがあります。検証に失敗した場合は、数分待ってからもう一度お試しください。

:::note
会社のメールドメインごとにこのステップを繰り返します。**jp.company.com** のようなサブドメインは別のドメインとして扱われます。
:::

## ステップ 2: リダイレクト URI をコピーする \{#step-2-copy-the-redirect-uri}

1. **シングルサインオン** タブの **Google** の行で **⋯** をクリックし、**設定** (Set up) をクリックします。
2. **リダイレクト URI** (Redirect URI) ① をコピーします。

   ![上部に Redirect URI が表示された Sign in with Google ダイアログ](/static/img/cloud/user-guide/2-9-sso-google.webp)

3. このブラウザータブは開いたままにして、別のタブで Google Cloud コンソールを開きます。

アドレスは次の形式です。

```text
https://<akabot-address>/identity/realms/<realm>/broker/<company-id>-google/endpoint
```

アドレスは必ずダイアログからコピーしてください。リダイレクト URI は会社ごとに異なります。

## ステップ 3: Google Auth Platform を構成する \{#step-3-configure-google-auth-platform}

1. 会社のアカウントで [Google Cloud コンソール](https://console.cloud.google.com/) を開きます。
2. プロジェクトを選択または作成します（例: **akabot-sso**）。プロジェクトが会社の組織に属していることを確認します。
3. **Google Auth Platform** を開きます。プロジェクトが未構成の場合は、**Get started** をクリックして次の値を入力します。

   | 項目 | 値 |
   | --- | --- |
   | **App name** | 例: **Akabot Cloud** |
   | **User support email** | 会社のサポート用メールアドレス |
   | **Audience** | **Internal** |
   | **Contact information** | Google からのメールを確認する管理者のメールアドレス |

4. 残りの手順を完了して構成を作成します。
5. **Audience** ① をクリックし、**User type** が **Internal** ② になっていることを確認します。

   ![User type が Internal になっている Google Auth Platform の Audience ページ](/static/img/cloud/user-guide/2-9-google-sso-audience.png)

**Internal** の場合、サインインできるのは会社の Google 組織内のアカウントのみです。**Internal** を選択できない場合、プロジェクトは組織に属していません。会社の組織内でプロジェクトを作成し直してください。

Akabot Cloud が Google に要求するのは、基本的なスコープ `openid`、`profile`、`email` のみです。

## ステップ 4: OAuth クライアントを作成する \{#step-4-create-the-oauth-client}

1. **Google Auth Platform** で **Clients** ① をクリックし、**Create client** ② をクリックします。

   ![Create client ボタンがある Google Auth Platform の Clients ページ](/static/img/cloud/user-guide/2-9-google-sso-clients.png)

2. **Application type** ① で **Web application** を選択します。
3. **Name** ② に名前を入力します（例: **Akabot SSO**）。
4. **Authorized JavaScript origins** は空のままにします。
5. **Authorized redirect URIs** で **Add URI** をクリックし、ステップ 2 でコピーしたリダイレクト URI を貼り付けます ③。
6. **Create** ④ をクリックします。

   ![アプリケーションの種類、名前、リダイレクト URI を入力した Create OAuth client ID ページ](/static/img/cloud/user-guide/2-9-google-sso-create-client.png)

7. **Client ID** ① と **Client secret** ② をコピーし、**OK** ③ をクリックします。

   ![クライアント ID とクライアントシークレットを隠した OAuth client created ダイアログ](/static/img/cloud/user-guide/2-9-google-sso-client-created.png)

:::important
Google がクライアントシークレット全体を表示するのは一度だけです。**OK** をクリックする前に、会社のパスワード管理ツールに保存してください。メールやチャットで送信しないでください。
:::

新しいリダイレクト URI が Google に反映されるまで、5 分から数時間かかることがあります。

### 会社が Google アカウントへのアクセスを制限している場合 \{#if-your-company-restricts-access-to-google-accounts}

この手順は、管理者がアプリをブロックしているというメッセージが Google に表示された場合にのみ行います。Google Workspace 管理者がアプリを許可できます。

1. [Google 管理コンソール](https://admin.google.com/) を開きます。
2. **Security → Access and data control → API controls** に移動します。
3. **Manage App Access** をクリックし、クライアント ID でアプリを検索して許可します。

## ステップ 5: Google の情報を入力してサインインを有効にする \{#step-5-enter-the-google-details-and-turn-on-sign-in}

1. Akabot Cloud の **Google でサインイン** (Sign in with Google) ダイアログに戻ります。
2. **クライアント ID** (Client ID) ② と **クライアントシークレット** (Client secret) ③ に、ステップ 4 の値を貼り付けます。
3. **Google Workspace ドメイン** (Google Workspace domains) ④ で、検証済みドメインを 1 つ以上選択します。
4. 任意: **デフォルトグループ** (Default groups) ⑤ で、グループを選択します。招待したユーザーには適用されません（[新規ユーザーの最初のアクセス権](#how-new-users-get-their-first-access) を参照）。
5. **サインインページにボタンを表示する** (Show the button on the sign-in page) ⑥ は選択したままにします。
6. **保存** (Save) ⑦ をクリックします。

   ![Sign in with Google ダイアログ: リダイレクト URI、クライアント ID、クライアントシークレット、ドメイン、デフォルトグループ、Save](/static/img/cloud/user-guide/2-9-sso-google.webp)

7. **Google** の行の状態が **有効** (Active) ① になったことを確認します。

   ![Google が有効になっているプロバイダー一覧](/static/img/cloud/user-guide/2-9-google-sso-active.png)

### 新規ユーザーの最初のアクセス権 \{#how-new-users-get-their-first-access}

シングルサインオンは本人であることを確認するだけで、会社への追加は行いません。新規ユーザーは次の順序でアクセス権を取得します。

1. 管理者がユーザーを招待し、招待時にロールとグループを選択します。[ユーザー](./users) を参照してください。
2. 招待された人が、招待メールの **会社に参加** (Join company) をクリックします。
3. Google でサインインすると、招待時に選択されたロールとグループが適用されます。

**デフォルトグループ** と **初回サインイン時のデフォルトグループ** (First sign-in default group) は、招待したユーザーのアクセス権に影響しません。空のままでもかまいません。

:::note
招待は、Google の状態が **有効** になってから行ってください。招待メールで Google でのサインインが案内され、パスワードの作成は不要になります。
:::

## ステップ 6: サインインをテストする \{#step-6-test-the-sign-in}

管理者としてサインインしたまま、プライベートウィンドウでテストします。問題があっても設定を変更できます。

1. テスト用アカウントを招待します（[ユーザー](./users) を参照）。すでに会社のユーザーである場合は、手順 1 と 2 を省略します。
2. プライベートウィンドウでテスト用アカウントの招待メールを開き、**会社に参加** (Join company) をクリックします。
3. プライベートウィンドウで、会社の Akabot Cloud のアドレスを開きます。
4. **Google でサインイン** (Sign in with Google) ① をクリックします。

   ![Sign in with Google ボタンがある Akabot Cloud のサインインページ](/static/img/cloud/user-guide/2-9-google-sso-sign-in-page.png)

5. Google のページで、テスト用アカウントを使ってサインインします。

   ![Akabot Cloud から開いた Google のサインインページ](/static/img/cloud/user-guide/2-9-google-sso-google-page.png)

6. 管理者のウィンドウで **管理 → アカウントとグループ → ユーザー** (Administration → Accounts & groups → Users) に移動し、テストユーザーを開きます。名前、メールアドレス、サインイン元、ロール、グループを確認します。

次のケースもテストしてください。

| サインインする人 | 期待される結果 |
| --- | --- |
| 招待していない会社アカウント | 会社にアクセスできません。 |
| 同じメールアドレスですでに会社のユーザーになっている人 | そのユーザーとしてサインインし、ロールとグループは変わりません。 |
| 個人の gmail.com アカウント | サインインが拒否されます。 |
| 複数のドメインを選択した場合は、各ドメインの招待済みアカウント 1 つずつ | どのアカウントもサインインできます。 |

## ステップ 7: シングルサインオンを必須にする（任意） \{#step-7-require-single-sign-on-optional}

既定では、パスワードと Google のどちらでもサインインできます。このステップは、ステップ 6 のテストに成功してから行ってください。

1. **セキュリティ** (Security) で **サインインセキュリティ** (Sign-in security) タブをクリックします。
2. **会社アカウントのサインイン方法** (Sign-in options for company accounts) で **シングルサインオンのみ** (Single sign-on only) ② を選択します。
3. **保存** (Save) ③ をクリックし、確認します。

   ![Single sign-on only と Save ボタンが表示された会社アカウントのサインイン方法](/static/img/cloud/user-guide/2-9-signin-options.webp)

変更後の動作は次のとおりです。

- シングルサインオン対象ドメインのメールアドレスを持つユーザーは、パスワードでのサインインもパスワードの再設定もできなくなります。Akabot Cloud 上の他の会社を開く場合も同様です。
- **システム管理者** (System Administrators) グループのメンバーは、引き続きパスワードを使用できます。Google でサインインできない場合に備えて、有効なパスワードを持つシステム管理者を 1 人以上確保してください。
- ゲストやパートナーなど、他のドメインのメールアドレスを持つユーザーに影響はありません。
- パスワードはブロックされるだけで、削除されません。再び許可するには **すべての方法** (All available methods) を選択します。

## シングルサインオンの管理 \{#manage-single-sign-on}

### ユーザーへの影響 \{#what-changes-for-your-users}

- **名前とメールアドレス:** サインインのたびに Google の情報で更新されます。Akabot Cloud では変更できません。
- **多要素認証 (MFA):** Google でのサインイン後、Akabot Cloud は第 2 要素を求めません。Google Workspace で 2 段階認証プロセスを有効にしてください。
- **新しいユーザー:** 会社の Google アカウントを持っている場合でも、1 人ずつ招待する必要があります。招待された人は、メールの **会社に参加** をクリックし、Google でサインインします。パスワードの作成は不要です。
- **退職者:** Google アカウントを停止し、Akabot Cloud のユーザーも無効化してください。シングルサインオンを必須にしていない場合、Akabot のパスワードを持つ人は引き続きサインインできます。

### クライアントシークレットを変更する \{#change-the-client-secret}

1. **Google Auth Platform → Clients** でクライアントを開き、**Add Secret** をクリックします。
2. Akabot Cloud の **Google** の行で **⋯** をクリックし、**編集** (Edit) をクリックします。新しいシークレットを貼り付けて **保存** をクリックします。空のままにすると、以前のシークレットが維持されます。
3. プライベートウィンドウでサインインをテストします。
4. Google で古いシークレットの **Disable** をクリックします。もう一度テストしてから、古いシークレットを削除します。削除は元に戻せません。

:::note
Google は、6 か月間使用されていない OAuth クライアントを削除します。30 日前にメールで通知されるため、Google Auth Platform の **Contact information** を最新の状態に保ってください。削除されたクライアントは 30 日以内であれば復元できます。
:::

### Google でのサインインを無効化または削除する \{#turn-off-or-remove-google-sign-in}

シングルサインオンで作成されたユーザーは、Akabot のパスワードを持っていないことがあります。Google でのサインインを無効にする前に、**パスワードをお忘れですか？** (Forgot Password?) からパスワードを作成するよう案内してください。**シングルサインオンのみ** を選択している場合は、先に **すべての方法** に変更します。

**Google** の行で **⋯** をクリックし、次のいずれかを選択します。

| 操作 | 内容 |
| --- | --- |
| **無効化** (Deactivate) | ボタンを非表示にし、Google でのサインインを停止します。設定は残ります。 |
| **削除** (Delete) | 設定を削除します。ユーザーは Akabot Cloud に残りますが、Google ではサインインできません。 |

検証済みドメインを削除するには、先に Google でのサインインを無効にするか、Google の設定からそのドメインを外します。

## トラブルシューティング \{#troubleshooting}

### ドメインと設定 \{#domain-and-settings}

| 問題 | 主な原因 | 対処方法 |
| --- | --- | --- |
| TXT レコードが見つからない。 | DNS の変更がまだ反映されていない、値が誤っている、または `_akabot-verification.company.com.company.com` のように名前にドメインが二重に含まれている。 | [ステップ 1](#check-the-record-and-verify) のコマンドでレコードを確認し、修正してからもう一度試します。 |
| ドメインが別の組織ですでに使用されている。 | Akabot Cloud 上の別の会社がこのドメインを登録している。 | 自社が Akabot Cloud に別の会社を持っている場合は、そちらでドメインを削除します。それ以外の場合は Akabot サポートに連絡します。 |
| Akabot サポートが検証したドメインを、シングルサインオンに使用できない。 | サポートが検証したドメインは、コピー用リンクにのみ使用できる。 | TXT レコードを追加し、**検証** をクリックします。 |
| **Google Workspace ドメイン** に選択できるドメインがない。 | DNS レコードで検証されたドメインがない。 | [ステップ 1](#step-1-verify-your-email-domain) を完了します。 |
| **シングルサインオンのみ** を選択できない。 | Google でのサインインが有効でない、または検証済みドメインがない。 | [ステップ 5](#step-5-enter-the-google-details-and-turn-on-sign-in) を完了します。 |

### サインイン \{#sign-in}

| 問題 | 主な原因 | 対処方法 |
| --- | --- | --- |
| Google に `redirect_uri_mismatch` と表示される。 | Google のリダイレクト URI が Akabot Cloud のものと完全には一致していない。 | リダイレクト URI をコピーし直します。変更した直後の場合は、Google に反映されるまで待ちます。 |
| Google に `org_internal` と表示される。 | アカウントがプロジェクトの Google 組織に属していない。 | 会社のアカウントを使用します。プロジェクトが正しい組織にあることを確認します。 |
| Google に `invalid_client` と表示される、またはアカウントの選択後にサインインが失敗する。 | クライアント ID かシークレットが誤っている、またはシークレットかクライアントが無効化または削除されている。 | Google でクライアントを確認し、Akabot Cloud でシークレットを入力し直します。 |
| 管理者がアプリをブロックしていると Google に表示される。 | 会社が Google アカウントへのアクセスを制限している。 | [会社が Google アカウントへのアクセスを制限している場合](#if-your-company-restricts-access-to-google-accounts) を参照します。 |
| 会社がこのアカウントを許可していないと Akabot Cloud に表示される。 | メールアドレスが、選択した検証済みドメインに属していない。 | 会社のメールアドレスを使用するか、ドメインを検証して選択します。 |
| **Google でサインイン** ボタンが表示されない。 | Google でのサインインが無効になっている、アドレスが自社のものではない、または入力したメールアドレスが会社のドメインに属していない。 | **Google** の行の状態、アドレス、メールアドレスを確認します。 |
| Google ではアカウントが承認されるが、会社にアクセスできない。 | 招待されていない、または招待メールの **会社に参加** をクリックしていない。 | ユーザーを招待するか、招待を再送します。**会社に参加** をクリックしてから Google でサインインするよう案内します。 |
| サインインできるが、必要なサービスが表示されない。 | ユーザーのロールとグループのアクセス権が不足している。 | ユーザーに適切なロールまたはグループを付与します。 |

Akabot サポートに連絡する際は、エラーの発生時刻、ユーザーのメールアドレス、メッセージのスクリーンショット、クライアント ID をお送りください。クライアントシークレットは絶対に送信しないでください。

## Google のドキュメント \{#google-documentation}

- [Google Auth Platform の利用を開始する](https://support.google.com/cloud/answer/15544987)
- [アプリの対象ユーザー (Audience) を管理する](https://support.google.com/cloud/answer/15549945)
- [OAuth クライアントを管理する](https://support.google.com/cloud/answer/15549257)
- [Google Workspace データにアクセスするアプリを制御する](https://support.google.com/a/answer/7281227)

## 関連トピック \{#related-topics}

- [セキュリティ](./security)
- [ユーザー](./users)
- [グループ](./groups)
