---
title: "メール"
description: "管理者が 1 つ以上の請求書用メールボックスを接続すると、受信メールに添付された請求書が自動的に読み取られます。各メールボックスは IMAP で読み取られ、Google または Microsoft アカウントでサインインします。"
id: connect-mailbox
sidebar_label: メール
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# メール

管理者が 1 つ以上の請求書用メールボックスを接続すると、受信メールに添付された請求書が自動的に読み取られます。各メールボックスは IMAP で読み取られ、Google または Microsoft アカウントでサインインします。

**利用する場面:**

- 仕入先が、会社の共有メールアドレスに電子請求書を送ってくる。
- メールで届いた請求書を、誰かがアップロードしなくても Invoice Management に自動的に表示したい。
- 1 つのメールボックスからの請求書を、特定の部門に直接入れたい。

**必要な権限:** 管理者

**このページの内容:**

- [Email ソース](#email-ソース)
- [メールボックスを追加する](#メールボックスを追加する)
- [サインイン方法を選択する](#サインイン方法を選択する)
- [Google でサインインする](#google-でサインインする)
- [Microsoft でサインインする](#microsoft-でサインインする)
- [その他のサインイン方法](#その他のサインイン方法)

## Email ソース

**Email** は、**Administration** → **Invoice configuration** → **Incoming invoices** にあるソースの 1 つです。カードには「Reads invoices attached to messages in invoice mailboxes over IMAP.」と、接続済みのメールボックスの数と最後の同期日時が表示されます (例: 「1 mailbox · Last synced 15/12/2026 13:11」)。

- メールから請求書を受領するには、カードの右側の切り替えをオンにします。有効なソースからの請求書は **Invoice Management** に入ります。
- カードの左の矢印をクリックして展開します。展開したカードには、接続済みのメールボックスとソースの設定が表示されます: **Sync frequency**、**Accepted formats** (XML、PDF、Image)、**Maximum file size**、**Check on the e-invoice portal**。[ソースの設定](configure.md) を参照してください。

読み取られるのは、メールボックスの最初のスキャン以降に受信したメールだけです。それ以前からメールボックスにあるメールは取り込まれません。

Gmail と Outlook のメールボックスは、ここでサインインする代わりに AkaConnect で接続することもできます。[AkaConnect](connect-akaconnect.md) を参照してください。

## メールボックスを追加する

Email カードを開いて **Add mailbox** をクリックし、受領部門を選択してメールアドレスを入力します。サインイン方法を選択して各項目を入力し、接続をテストしてから **Add** をクリックします。

### 手順

1. **Administration** → **Invoice configuration** → **Incoming invoices** を開きます (管理者のみ、デスクトップのみ)。
2. **Email** カードの切り替えがオフの場合はオンにし、カードを展開します。
3. **Add mailbox** をクリックします。**Add invoice mailbox** ダイアログが開きます。パスワードとシークレットキーは暗号化され、保存後は再表示されないという案内が表示されます。
4. **Receiving unit** で、このメールボックスからの請求書の受領先を選択します。
   - 空のまま (**All units**) にする: 請求書は **Unallocated** に入り、部門長、オペレーター、または管理者が部門に割り当てます。[請求書の割り当て](../invoices/allocate-unit.md) を参照してください。
   - 1 つの部門を選択する: このメールボックスからの請求書は、その部門に自動的に割り当てられます。
5. メールボックスの **Email address** を入力します (必須)。
6. **Sign-in method** で **Google** または **Microsoft** を選択します。リストの下に **Setup steps** ボックスが表示され、ダイアログの右側にその方法の入力項目が表示されます。[Google でサインインする](#google-でサインインする) または [Microsoft でサインインする](#microsoft-でサインインする) を参照してください。選択するまで、右側には「Choose a sign-in method on the left to continue…」と表示されます。
7. **\*** の付いた項目をすべて入力し、プロバイダーにサインインします。ダイアログには「Fill in all fields marked * to test the connection and save.」と表示されます。
8. 左下の **Test connection** をクリックし、結果を待ちます。
9. **Add** をクリックします (保存せずに閉じるには **Cancel**)。メールボックスが Email カードに状態とともに表示されます。編集は鉛筆アイコン、削除はごみ箱アイコンで行います。
10. システムは、ソースの **Sync frequency** に従ってメールボックスをスキャンします。最初のスキャンでは、メールボックスの現在の位置だけが記録されます。その後、受け付け可能な形式の添付ファイルはそれぞれ、受領元が **Email** の請求書として **Invoice Management** に追加され、手順 4 で選択した受領部門に入り、アップロードした請求書と同じチェックを受けます。すぐにスキャンするには、管理者またはオペレーターが **Invoice Management** の Email ソースで **Sync now** をクリックします。

## サインイン方法を選択する

| サインイン方法 | 対象 | IMAP サーバー |
| --- | --- | --- |
| **Google** | Gmail と Google Workspace のメールボックス | imap.gmail.com、ポート 993 (自動設定) |
| **Microsoft** | Microsoft 365 と Outlook のメールボックス | outlook.office365.com、ポート 993 (入力済み、変更可能) |

どちらの方法も OAuth を使います。プロバイダーでアプリを作成し、その情報をダイアログにコピーしてから、システムがメールを読み取れるようにメールボックスのアカウントでサインインします。メールボックスのパスワードを入力することはありません。

## Google でサインインする

### セットアップ手順

ダイアログの **Setup steps** ボックスに表示される手順は次のとおりです。

1. Google Cloud Console で、種類が **Web application** の OAuth クライアントを作成します (求められた場合は Gmail API を有効にします)。
2. ダイアログに表示される **Redirect URL** を、クライアントの承認済みリダイレクト URI に追加します。
3. クライアント ID とクライアント シークレットをフォームにコピーします。
4. **Sign in with Google** をクリックし、メールボックスへのアクセスを許可します (スコープは https://mail.google.com/ と、アカウントのアドレスを読み取るための openid および email)。
5. IMAP サーバーは imap.gmail.com、ポート 993 です。

### 入力項目

- **Client ID** (必須)。例: 123456789012-abc123.apps.googleusercontent.com。
- **Client secret**。
- **Import Google client JSON**: Google Cloud Console からダウンロードした JSON ファイルから、クライアント ID とシークレットを入力します。
- **Redirect URL**: 読み取り専用で、コピーボタンがあります。この URL をそのまま、OAuth クライアントの許可されたリダイレクト URI の一覧に追加します。
- **Sign in with Google**: 必須項目を入力すると使用できます。**Email address** と同じアカウントでサインインし、ポップアップウィンドウでアクセスを許可します。サインインするまで、**Test connection** と **Add** は使用できません。

## Microsoft でサインインする

### セットアップ手順

ダイアログの **Setup steps** ボックスに表示される手順は次のとおりです。

1. Microsoft Entra で、アカウントの種類に合わせて Web アプリを登録し、クライアント シークレットを作成します。
2. 委任されたアクセス許可 **IMAP.AccessAsUser.All**、**openid**、**profile**、**email**、**offline_access** を追加します。
3. ダイアログに表示される Web の **Redirect URL** を追加します。アプリのマニフェストをインポートし、シークレットだけを別に入力することもできます。
4. メールボックスのアドレスで **Sign in with Microsoft** をクリックし、アクセスを許可します。
5. 接続をテストしてから保存します。クライアント シークレットは、有効期限が切れる前に更新してください。

### 入力項目

- **IMAP server** (必須、outlook.office365.com が入力済み) と **Port** (必須、993)。
- **Microsoft account type**。例: **Work or school**。
- **Directory (tenant) ID** (必須)。
- **Client ID** (必須)。
- **Client secret** (必須)。
- **Import Microsoft app JSON or Entra manifest**: JSON ファイルからアプリの情報を入力します。シークレットは別に入力します。
- **Redirect URL**: 読み取り専用で、コピーボタンがあります。この URL をそのまま、アプリの許可されたリダイレクト URI の一覧に追加します。
- **Sign in with Microsoft**: 必須項目を入力すると使用できます。メールボックスのアドレスでサインインし、アクセスを許可します。

## その他のサインイン方法

以前のバージョンのダイアログには、**App password** と **OAuth - Other identity provider** もありました。現在のダイアログに表示されるのは **Google** と **Microsoft** だけです。**Sign-in method** の一覧に他のオプションが残っている場合は、次のように使用します。

- **App password**: **IMAP server** (例: imap.congty.vn) を入力し、**Port** (993) を確認します。メールアドレスと異なる場合は **Username** を入力し、メールボックスの **App password** を入力します。編集時にパスワードを空白のままにすると、保存済みのものが維持されます。ただし、サーバーを変更していない場合に限ります (「Enter password: the saved password cannot be kept when changing the server.」)。
- **OAuth - Other identity provider**: クライアント資格情報フローを使用し、IMAP でメールボックスを読み取れるクライアントを作成します。次に **Token URL** (https:// で始まる必要があります)、**Client ID**、**Client secret**、任意の **Scope**、**IMAP server**、**Port** を入力します。

## トラブルシューティング

- 「Authentication error」: クライアント ID、クライアント シークレット、またはパスワードが正しくありません。「Unable to connect」: IMAP サーバーまたはポートが正しくありません。「This IMAP server is not allowed.」: サーバーがシステムによってブロックされています (内部アドレスなど)。別のサーバーを使用してください。
- 「This mailbox has already been added.」: アドレスはすでに一覧にあります。
- 「Password encryption key is not configured. Contact your system administrator.」: システム運用チームによる設定が必要です。組織の管理者では解決できません。
- 「Your browser blocked the sign-in window.」: **Open sign-in page** をクリックするか、このサイトのポップアップを許可してください。
- 「The Google sign-in session was for a different email address.」: **Email address** と同じアカウントでもう一度サインインしてください。
- 「Google did not return a long-lived token…」: Google アカウントでこのアプリのアクセス権を削除してから、もう一度サインインしてください。
- 「Google rejected the Client ID or Client secret.」: Google Cloud Console でクライアントの情報を確認してください。
- 「This Token URL is not allowed.」: 別の HTTPS の Token URL を使用してください (Other identity provider のみ)。
- メールボックスの編集時: **Client secret** を空白のままにすると、保存済みのシークレットが維持されます。ただし、クライアント ID、Token URL、サーバーを変更した場合は維持されません。メールアドレスまたはクライアント ID を変更した場合は、Google または Microsoft にもう一度サインインしてください。

## 注意事項

- **[ソース設定の適用範囲](overview.md#ソース設定の適用範囲)** — ソースの設定は組織全体に適用されます。受領部門は、メールボックス、接続、アカウントごとに選択します。

## 関連ページ

- [ソースの設定](configure.md) — ソースのオンとオフを切り替え、形式、ファイルサイズ、同期頻度、電子インボイスポータルでの確認を設定します。
- [AkaConnect](connect-akaconnect.md) — 代わりに AkaConnect で Gmail または Outlook のメールボックスを接続します。
