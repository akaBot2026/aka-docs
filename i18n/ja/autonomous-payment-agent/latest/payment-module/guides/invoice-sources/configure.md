---
title: "ソースの設定"
description: "管理者は、Invoice Management に請求書を送るソース (アップロード、メール、電子インボイスポータル、AkaConnect、Autonomous Payment Agent) を選択し、形式、同期頻度、電子インボイスポータルでの確認を設定できます。"
id: configure
sidebar_label: ソースの設定
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# ソースの設定

管理者は、Invoice Management に請求書を送るソース (アップロード、メール、電子インボイスポータル、AkaConnect、Autonomous Payment Agent) を選択し、形式、同期頻度、電子インボイスポータルでの確認を設定できます。

**利用する場面:**

- アップロードが無効で請求書をアップロードできないと、ユーザーから報告があった。
- 請求書を受領後すぐに電子インボイスポータルで確認したい。
- 請求書の受領チャネルと同期頻度を選択したい。

**必要な権限:** 管理者

Administration → Invoice configuration → Incoming invoices ページでは、有効にするソース、各ソースで受け付けるファイル、同期頻度を設定します。

Administration → Invoice configuration → Incoming invoices: ソースの有効化と無効化、メールボックスと電子インボイスポータルのアカウントの追加、AkaConnect と AkaPay の接続を行います。管理者のみ利用できます。

![Administration → Invoice configuration → Incoming invoices: User upload カード、メールボックスが 1 つある Email カード、オフの Scheduled download from GDT カード、展開した AkaConnect connection カード (接続済みのメールボックス、Sync frequency、Accepted formats、Maximum file size、Check on e-invoice portal)、オフの AkaPay account カード](/static/img/incoming-invoices-payment-module-2026-12-15.webp)

ソースは 5 つあります: **User upload**、**Email** (請求書用メールボックスのメールに添付された請求書を読み取ります。[メール](connect-mailbox.md) を参照)、**Scheduled download from GDT** (税務総局の電子インボイスポータルから定期的にダウンロード)、**AkaConnect connection** (Gmail、Outlook)、**AkaPay account** (APA パイプラインからの請求書)。有効なソースからの請求書は Invoice Management ページに表示されます。

このページ (**Administration** → **Invoice configuration** → **Incoming invoices**) を開いて設定を保存できるのは、管理者 (および組織の所有者) だけです。他のユーザーはページを開くことも設定を保存することもできません (403 エラー)。このページはデスクトップ専用で、スマートフォンでは開けません。オペレーターはこのページにアクセスできませんが、Invoice Management のソースカードで **Sync now** をクリックできます。

## 手順

1. **Administration** → **Invoice configuration** → **Incoming invoices** を開きます (デスクトップパソコンで)。
2. 各ソースはカードで表示されます。カードの左の矢印をクリックして展開すると、設定を確認できます。このページに **Unit** 欄はありません。設定は組織全体に適用され、受領部門は、メールボックス、接続、アカウントを追加するときに個別に選択します ([ソース設定の適用範囲](overview.md#ソース設定の適用範囲) を参照)。
3. 各ソースカードの切り替え (ラベルは **Enabled** / **Disabled**) で有効または無効にします: **User Upload**、**Email**、**Scheduled download from GDT**、**AkaConnect connection**、**AkaPay account**。
4. ファイルを受け取るソース (User Upload、Email、AkaConnect) では、**Accepted formats** (XML、PDF、Images) と **Maximum file size per file** (5、10、15 MB) を選択します。
5. 受領後すぐに請求書と売り手の情報を確認したいソースでは、**Check on the e-Invoice Portal** (「Automatically check after upload」/「after receipt」) を有効にします。
6. Email、AkaConnect、AkaPay では **Sync frequency** (5/15/30 分ごと、1 時間ごと) を選択し、 **Periodic download from GDT** では **Download schedule** を設定します。
7. **Save changes** をクリックします。「Invoice source configuration saved」と表示されます。

## 結果

**User Upload が有効** — User Upload ソースが有効で、ユーザーは Invoice Management ページに請求書ファイルをアップロードできます。

**確認方法:** Invoice Management に「Upload source is turned off. Turn it back on in Admin › Incoming Invoices」という警告が表示されず、Upload ボタンのある「User Upload」ソースカードが表示されます。管理者の場合は、Administration → Invoice configuration → Incoming invoices の「User Upload」カードに「Enabled」と表示されます。

このソースは既定で有効です。組織全体の設定で、部門ごとには設定できません。一般のユーザーは有効にできないため、管理者に依頼する必要があります。

## トラブルシューティング

- 請求書を受領する部門を選択する場所: [ソース設定の適用範囲](overview.md#ソース設定の適用範囲)。
- メール、電子インボイスポータル、AkaConnect、Autonomous Payment Agent から請求書を受領するには、ソースを有効にするだけでなく、メールボックスまたはアカウントの設定も必要です。[メールボックスを追加する](connect-mailbox.md#メールボックスを追加する)、[電子インボイスポータル](connect-tax-portal.md)、[AkaConnect](connect-akaconnect.md)、[APA パイプライン](connect-apa.md) を参照してください。

## 注意事項

- **[ソース設定の適用範囲](overview.md#ソース設定の適用範囲)** — ソースの設定は組織全体に適用されます。受領部門は、メールボックス、接続、アカウントごとに選択します。

## 関連ページ

- [請求書のアップロード](../invoices/upload.md) — Invoice Management で User Upload カードの Upload をクリックし、XML、PDF、画像、または ZIP ファイルを選択して Upload をクリックします。各請求書は自動的に読み取られます。
