---
title: "電子インボイスポータル"
description: "税番号に届いた請求書を、税務総局 (GDT) の電子インボイスポータルからスケジュールに従って自動的にダウンロードしたい。"
id: connect-tax-portal
sidebar_label: 電子インボイスポータル
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 電子インボイスポータル

税番号に届いた請求書を、税務総局 (GDT) の電子インボイスポータルからスケジュールに従って自動的にダウンロードしたい。

**利用する場面:**

- 仕入先からの送付を待たずに、電子インボイスポータル上のすべての仕入請求書をシステムに自動的に取り込みたい。
- 税番号の請求書を電子インボイスポータルから定期的にダウンロードしたい。

**必要な権限:** 管理者

電子インボイスポータルのアカウントは、それぞれ 1 つの税番号の照会用アカウントです。受領部門は追加時に選択します。

## 手順

1. **Administration** → **Invoice configuration** → **Incoming invoices** を開きます。
2. **Scheduled download from GDT** カードで、切り替えが **Disabled** の場合はオンにします。
3. **Download schedule** (Daily、Twice daily、Weekly (Monday)) と **at** 欄の時刻、**Scope per download** (当日のみ、過去 3、7、30 日)、**Invoice type** (Tax authority-coded、Uncoded、Generated from a POS)、**Invoice template symbol** (1 ～ 9) を設定します。**Save changes** をクリックします。
4. **Tax e-Invoice Portal accounts** で **Add account** をクリックします。**Add Tax e-Invoice Portal account** ダイアログが開きます (hoadondientu.gdt.gov.vn で請求書を照会するためのアカウントです)。
5. **Receiving unit** で、この税番号を持つ部門を選択します。
   - 空のまま (**All units**) にする: 請求書は **Unallocated** に入り、手動で部門に割り当てます。[請求書の割り当て](../invoices/allocate-unit.md) を参照してください。
   - 1 つの部門を選択する: この接続で受領した請求書は、自動的にその部門に入ります。
6. **Unit name** (税務登録上の名称、任意)、**Portal username** (通常は税番号)、**Password** を入力します。
7. **Test connection** をクリックし、「Connection successful」と表示されたら **Add** をクリックします。アカウントが一覧に表示され、状態は Not downloaded、Downloading、Downloaded、Partially downloaded、Authentication error、Unable to connect のいずれかになります (最後のダウンロード日時と、ある場合は直近のエラーも表示されます)。
8. スケジュールを待たずにすぐにダウンロードするには、**Invoice management** で **Scheduled download from GDT** ソースの **Sync now** をクリックします (このボタンは管理者とオペレーターにのみ表示され、ダウンロード中でない、組織のすべての Tax e-Invoice Portal アカウントが対象です)。

## トラブルシューティング

- 「Authentication error」または「Account locked」: hoadondientu.gdt.gov.vn でユーザー名とパスワードを確認してください。「Unable to connect」: 電子インボイスポータルが応答していません。後でもう一度お試しください。
- 「This portal username has already been added.」: アカウントはすでに存在します。パスワードを変更するには **Edit** を使います (現在のパスワードを維持する場合は空白のままにします)。
- **Sync now** は、**Authentication error** のアカウントをスキップします (すべてのアカウントがエラーの場合、ボタンは無効になります)。先にパスワードを更新してください。「Unable to start sync」: ソースがオフになっているか、一時的な問題が発生しています。

## 注意事項

- **[ソース設定の適用範囲](overview.md#ソース設定の適用範囲)** — ソースの設定は組織全体に適用されます。受領部門は、メールボックス、接続、アカウントごとに選択します。

## 関連ページ

- [ソースの設定](configure.md) — Administration → Invoice configuration → Incoming invoices で各ソースを有効または無効にし、形式、ファイルサイズ、Check on the e-Invoice Portal、頻度を調整して、Save changes をクリックします。
