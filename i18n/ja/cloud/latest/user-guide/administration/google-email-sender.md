---
id: google-email-sender
title: "Google Workspace でのメール送信の設定"
sidebar_label: "Google でのメール送信"
sidebar_position: 11.5
description: "Akabot Cloud が会社の Gmail メールボックスから招待メールと通知メールを送信できるように、Google Cloud の設定から最初のテストメールまでを行います。"
displayed_sidebar: cloudSidebar
---

# Google Workspace でのメール送信の設定

設定が完了すると、Akabot Cloud は会社の Gmail メールボックス（例: **no-reply@company.com**）から招待メールと通知メールを送信します。メールボックスには Google でサインインするため、そのパスワードを Akabot Cloud に入力する必要はありません。

| ステップ | 作業内容 | 場所 |
| --- | --- | --- |
| 1 | リダイレクト URI をコピーする | Akabot Cloud |
| 2 | Gmail API を有効にする | Google Cloud コンソール |
| 3 | Google Auth Platform を構成する | Google Cloud コンソール |
| 4 | OAuth クライアントを作成する | Google Cloud コンソール |
| 5 | 送信用メールボックスでサインインする | Akabot Cloud |
| 6 | テストメールを送信して保存する | Akabot Cloud |

このページでは**メールの送信**について説明します。ユーザーが Google で Akabot Cloud にサインインできるようにするには、[Google Workspace でのシングルサインオンの設定](./google-single-sign-on.md) を参照してください。

:::note
このページの画像は英語の画面です。Akabot Cloud のメニュー名とボタン名は日本語で記載し、英語名をかっこ内に示します。Google の画面の項目名は英語のまま記載します。
:::

## 始める前に \{#before-you-start}

- **Akabot Cloud:** システム管理者 (System Administrator) であること。
- **Google Cloud:** 会社の Google Cloud **組織 (organization)** 内でプロジェクトを作成できること、または既存のプロジェクトを使用できること。
- **送信用メールボックス:** Gmail を利用できる Google Workspace アカウントがあり、サインインできること。グループではなくユーザーアカウントで、プロジェクトと同じ組織に属している必要があります。

**no-reply@company.com** のような、Akabot Cloud 専用のメールボックスを使用することをお勧めします。接続が特定の個人のアカウントに依存しなくなります。個人の gmail.com アカウントは使用できません。

:::note
Akabot Cloud が Google に要求するのは、このメールボックスからメールを**送信**する権限のみです。メールボックス内のメールを読むことはできません。
:::

## ステップ 1: リダイレクト URI をコピーする \{#step-1-copy-the-redirect-uri}

1. **管理** (Administration) で **メール** (Email) をクリックします。
2. **メールサーバー** (Mail server) が表示されている場合は、**独自のメールサーバーを使用する** (Use your own mail server) を選択します。
3. **送信方法** (Send through) で **OAuth 2.0** ① を選択します。
4. **プロバイダー** (Provider) ② で **Google** を選択します。
5. **リダイレクト URI** (Redirect URI) ③ をコピーします。

   ![OAuth 2.0、プロバイダー Google、Redirect URI が表示された Email ページ](/static/img/cloud/user-guide/2-11-google-email-redirect-uri.png)

6. このブラウザータブは開いたままにして、別のタブで Google Cloud コンソールを開きます。

アドレスは次の形式です。

```text
https://<akabot-address>/portal/google-mail-callback
```

アドレスは必ずこのページからコピーしてください。シングルサインオン用のリダイレクト URI とは異なります。

## ステップ 2: Gmail API を有効にする \{#step-2-turn-on-the-gmail-api}

1. 会社のアカウントで [Google Cloud コンソール](https://console.cloud.google.com/) を開きます。
2. プロジェクトを選択または作成します。プロジェクトが会社の組織に属していることを確認します。シングルサインオンと同じプロジェクトを使用できます。
3. メニューで **APIs & Services → Library** に移動します。
4. **Gmail API** を検索して開きます。
5. **Enable** をクリックします。API が有効になると、**API Enabled** ① と表示されます。

   ![API Enabled と表示された Google Cloud コンソールの Gmail API ページ](/static/img/cloud/user-guide/2-11-google-email-gmail-api.png)

## ステップ 3: Google Auth Platform を構成する \{#step-3-configure-google-auth-platform}

シングルサインオン用にこのプロジェクトを構成済みの場合は、手順 3 の確認のみ行います。

1. **Google Auth Platform** を開きます。プロジェクトが未構成の場合は、**Get started** をクリックして次の値を入力します。

   | 項目 | 値 |
   | --- | --- |
   | **App name** | 例: **Akabot Cloud** |
   | **User support email** | 会社のサポート用メールアドレス |
   | **Audience** | **Internal** |
   | **Contact information** | Google からのメールを確認する管理者のメールアドレス |

2. 残りの手順を完了して構成を作成します。
3. **Audience** ① をクリックし、**User type** が **Internal** ② になっていることを確認します。

   ![User type が Internal になっている Google Auth Platform の Audience ページ](/static/img/cloud/user-guide/2-9-google-sso-audience.png)

:::note
**Internal** が制限するのはアプリにサインインできる人であり、メールの受信者ではありません。Akabot Cloud は社外のアドレスにもメールを送信できます。
:::

**Internal** を選択できない場合、プロジェクトは組織に属していません。会社の組織内でプロジェクトを作成し直してください。

## ステップ 4: OAuth クライアントを作成する \{#step-4-create-the-oauth-client}

1. **Google Auth Platform** で **Clients** ① をクリックし、**Create client** ② をクリックします。

   ![Create client ボタンがある Google Auth Platform の Clients ページ](/static/img/cloud/user-guide/2-9-google-sso-clients.png)

2. **Application type** ① で **Web application** を選択します。
3. **Name** ② に名前を入力します（例: **Akabot Email**）。
4. **Authorized JavaScript origins** は空のままにします。
5. **Authorized redirect URIs** で **Add URI** をクリックし、ステップ 1 でコピーしたリダイレクト URI を貼り付けます ③。
6. **Create** ④ をクリックします。

   ![アプリケーションの種類、名前、リダイレクト URI を入力した Create OAuth client ID ページ](/static/img/cloud/user-guide/2-11-google-email-create-client.png)

7. **Client ID** ① と **Client secret** ② をコピーし、**OK** ③ をクリックします。

   ![クライアント ID とクライアントシークレットを隠した OAuth client created ダイアログ](/static/img/cloud/user-guide/2-9-google-sso-client-created.png)

:::important
Google がクライアントシークレット全体を表示するのは一度だけです。**OK** をクリックする前に、会社のパスワード管理ツールに保存してください。メールやチャットで送信しないでください。
:::

新しいリダイレクト URI が Google に反映されるまで、5 分から数時間かかることがあります。

## ステップ 5: 送信用メールボックスでサインインする \{#step-5-sign-in-with-the-sending-mailbox}

1. Akabot Cloud の **メール設定** ページに戻ります。
2. **クライアント ID** (Client ID) ① と **クライアント シークレット** (Client secret) ② に、ステップ 4 の値を貼り付けます。
3. **Google でサインイン** (Sign in with Google) ③ をクリックします。Google が別のウィンドウで開きます。

   ![Client ID、Client secret、Sign in with Google ボタン](/static/img/cloud/user-guide/2-11-google-email-sign-in.png)

4. ご自身のアカウントではなく、**送信用メールボックス**を選択するか、そのアカウントでサインインします。**You're signing back in** と表示された場合は、**Continue** をクリックします。
5. 送信用メールボックス ① が正しいこと、および要求されている権限が **Send email on your behalf**（ユーザーに代わってメールを送信）② のみであることを確認します。この権限にチェックボックスがある場合は選択します。
6. **Allow**（許可）③ をクリックします。

   ![送信用メールボックスに代わってメールを送信する権限を求める Google のページ](/static/img/cloud/user-guide/2-11-google-email-consent.png)

7. ウィンドウが閉じます。**メール設定** ページに、送信用メールボックスのアドレスと **サインイン済み** (Signed in as) が表示されていることを確認します。

保存する前に **メール設定** ページを再読み込みしないでください。再読み込みすると、値の入力とサインインをやり直す必要があります。

### 会社が Google アカウントへのアクセスを制限している場合 \{#if-your-company-restricts-access-to-google-accounts}

この手順は、管理者がアプリをブロックしているというメッセージが Google に表示された場合にのみ行います。Google Workspace 管理者がアプリを許可できます。

1. [Google 管理コンソール](https://admin.google.com/) を開きます。
2. **Security → Access and data control → API controls** に移動します。
3. **Manage App Access** をクリックし、クライアント ID でアプリを検索して許可します。

## ステップ 6: テストメールを送信して保存する \{#step-6-send-a-test-email-and-save}

1. 正しいメールボックスでサインインしていることを確認します ①。
2. **送信者名** (Sender name) ② に、受信者に表示される名前を入力します（例: **Akabot Cloud**）。
3. **送信者アドレス** (Sender address) ③ は、メールボックスのアドレスのままにします。サインイン後に自動で入力されます。
4. **テストメールの送信先** (Send a test to) ④ に、**社外の**アドレスを入力します。
5. **テストメールを送信** (Send test email) ⑤ をクリックします。保存前でも、ページ上の設定が使用されます。
6. 送信先のメールボックスを開き、受信トレイと迷惑メールフォルダーを確認します。
7. **保存** (Save) ⑥ をクリックします。

   ![サインイン後の Email ページ: 送信者、テストメール、Save ボタン](/static/img/cloud/user-guide/2-11-google-email-sender-test.png)

8. ページに **メールは有効です。** (Email is on.) ① と表示されていることを確認します。

   ![Email is on と表示された Email ページ](/static/img/cloud/user-guide/2-11-google-email-on.png)

:::important
**保存** をクリックするまで、Akabot Cloud は新しい設定を使用しません。
:::

**この設定で送信されたメールはまだありません。** (No email has been sent with these settings yet.) と表示されることがありますが、問題ありません。テストメールは件数に含まれません。

## メールが受信トレイに届くようにする \{#help-your-emails-reach-the-inbox}

送信用メールボックスのドメインに、次の 3 つのレコードを設定します。すでに Google Workspace でメールを送信している場合は、設定済みのことがあります。

| レコード | 設定場所 | Google のガイド |
| --- | --- | --- |
| **SPF** | DNS | [SPF を設定する](https://knowledge.workspace.google.com/admin/security/set-up-spf) |
| **DKIM** | Google 管理コンソールの **Apps → Google Workspace → Gmail → Authenticate email** と DNS | [DKIM を設定する](https://knowledge.workspace.google.com/admin/security/set-up-dkim) |
| **DMARC** | DNS（SPF または DKIM の設定後） | [DMARC を設定する](https://knowledge.workspace.google.com/admin/security/set-up-dmarc) |

## 制限事項 \{#know-the-limits}

- **1 日あたりの送信数:** Google は、1 つのメールボックスが 24 時間に送信できる数を制限しています。有料の Google Workspace アカウントは 2,000 通、試用アカウントは 500 通です。受信者数にも制限があり、Google が変更することがあります。[Gmail の送信制限](https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace) を参照してください。
- **一斉送信には使用しない:** この設定は招待メールと通知メール向けです。
- **会社のルール:** Google Workspace 管理者がユーザーの送信先アドレスを制限している場合、同じルールが Akabot Cloud からのメールにも適用されます。

## 接続の管理 \{#manage-the-connection}

### 再度サインインが必要な場合 \{#when-you-must-sign-in-again}

サインインは、次のいずれかが発生するまで有効です。

- メールボックスのパスワードが変更された。
- Google アカウントでアプリのアクセス権が削除された。
- 接続が 6 か月間使用されなかった。

この場合、**メール設定** ページに **メールを送信できていません。** (Emails are not being delivered.) と表示されます。**再度サインイン** (Sign in again) をクリックし、同じメールボックスでサインインしてから **保存** をクリックします。

### 別のメールボックスを使用する \{#use-another-mailbox}

**アカウントを変更** (Change account) をクリックし、新しいメールボックスでサインインします。送信者アドレスを確認し、**保存** をクリックします。

### クライアントシークレットを変更する \{#change-the-client-secret}

1. **Google Auth Platform → Clients** でクライアントを開き、**Add Secret** をクリックします。
2. **メール設定** ページで **アプリ設定を編集** (Edit app settings) をクリックし、新しいシークレットを **クライアント シークレット** に貼り付けます。
3. **アカウントを変更** (Change account) をクリックし、**同じ**メールボックスでサインインします。新しいシークレットは、このサインイン後に初めて使用されます。
4. テストメールを送信し、**保存** をクリックします。
5. Google で古いシークレットの **Disable** をクリックします。もう一度テストメールを送信してから、古いシークレットを削除します。削除は元に戻せません。

## トラブルシューティング \{#troubleshooting}

### Google でのサインイン \{#sign-in-with-google}

| 問題 | 主な原因 | 対処方法 |
| --- | --- | --- |
| Google に `redirect_uri_mismatch` と表示される。 | Google のリダイレクト URI が Akabot Cloud のものと完全には一致していない、または Google にまだ反映されていない。 | リダイレクト URI をコピーし直します。追加した直後の場合は、しばらく待ってからもう一度試します。 |
| Google に `org_internal` と表示される。 | メールボックスがプロジェクトの Google 組織に属していない。 | 会社のメールボックスを使用します。プロジェクトが正しい組織にあることを確認します。 |
| 管理者がアプリをブロックしていると Google に表示される。 | 会社が Google アカウントへのアクセスを制限している。 | [会社が Google アカウントへのアクセスを制限している場合](#if-your-company-restricts-access-to-google-accounts) を参照します。 |
| ブラウザーが Google のウィンドウをブロックした。 | ポップアップがブロックされている。 | このページのポップアップを許可し、もう一度試します。 |
| Google がクライアント ID またはクライアントシークレットを受け付けない。 | 値が誤っている、またはシークレットかクライアントが無効化または削除されている。 | Google でクライアントを確認し、両方の値を貼り付け直します。 |
| メールの送信が許可されなかった。 | メール送信の権限が選択されていない。 | 再度サインインして許可します。 |
| サインインに時間がかかりすぎた。 | Google のウィンドウを長時間開いたままにした。 | もう一度 **Google でサインイン** をクリックします。 |

### メールの送信 \{#send-email}

| メッセージ | 対処方法 |
| --- | --- |
| **Google がこのアカウントからのメール送信を許可していません** (Google does not let this account send email) | プロジェクトで Gmail API が有効か、アカウントで Gmail を利用できるかを確認し、再度サインインします。 |
| **この Google アカウントでは Gmail を利用できません** (This Google account has no Gmail) | Google 管理コンソールで、アカウントに Gmail を含むライセンスがあり、Gmail が有効になっているかを確認します。または、別のメールボックスでサインインします。 |
| **Google でのサインインが無効になりました** (The sign-in with Google is no longer valid) | 同じメールボックスで再度サインインし、**保存** をクリックします。 |
| **Google が OAuth クライアントを受け付けませんでした** (Google did not accept the OAuth client) | クライアント ID、クライアントシークレット、およびクライアントが Google Cloud に残っているかを確認します。 |

テストメールを送信したのに届かない場合:

1. 迷惑メールフォルダーと宛先アドレスを確認します。
2. [SPF、DKIM、DMARC](#help-your-emails-reach-the-inbox) を確認します。
3. **Restrict delivery** のルール（**Apps → Google Workspace → Gmail → Compliance**）が設定されていないか、Google Workspace 管理者に確認します。

Akabot サポートに連絡する際は、エラーの発生時刻、送信用メールボックス、メッセージのスクリーンショット、クライアント ID をお送りください。クライアントシークレットは絶対に送信しないでください。

## Google のドキュメント \{#google-documentation}

- [Google Workspace API を有効にする](https://developers.google.com/workspace/guides/enable-apis)
- [アプリの対象ユーザー (Audience) を管理する](https://support.google.com/cloud/answer/15549945)
- [OAuth クライアントを管理する](https://support.google.com/cloud/answer/15549257)
- [メールの送受信を承認済みのアドレスまたはドメインに制限する](https://knowledge.workspace.google.com/admin/gmail/advanced/restrict-email-messages-to-authorized-addresses-or-domains-only)

## 関連トピック \{#related-topics}

- [メール (SMTP)](./email-smtp)
- [Google Workspace でのシングルサインオンの設定](./google-single-sign-on.md)
- [ユーザー](./users)
