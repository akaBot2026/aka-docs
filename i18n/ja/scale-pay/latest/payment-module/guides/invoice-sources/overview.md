---
title: "請求書ソース"
description: "請求書の受領元を選択し、各チャネルを接続します。"
id: overview
sidebar_label: 請求書ソース
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 請求書ソース

請求書の受領元を選択し、各チャネルを接続します。

## このセクションのページ

- [ソースの設定](configure.md) — 管理者は、Invoice Management に請求書を送るソース (アップロード、メール、電子インボイスポータル、AkaConnect、Autonomous Payment Agent) を選択し、形式、同期頻度、電子インボイスポータルでの確認を設定できます。
- [メール](connect-mailbox.md) — 管理者が 1 つ以上の請求書用メールボックスを接続すると、受信メールに添付された請求書が自動的に読み取られます。各メールボックスは IMAP で読み取られ、Google または Microsoft アカウントでサインインします。
- [AkaConnect](connect-akaconnect.md) — Email ソースにメールボックスを追加せずに、AkaConnect で接続した Gmail または Outlook のメールボックスから請求書の添付ファイルを受領したい。
- [電子インボイスポータル](connect-tax-portal.md) — 税番号に届いた請求書を、税務総局 (GDT) の電子インボイスポータルからスケジュールに従って自動的にダウンロードしたい。
- [APA パイプライン](connect-apa.md) — API キーを使って Autonomous Payment Agent のパイプラインから請求書を Invoice Management に取り込み、Autonomous Payment Agent のステータスで絞り込みたい。

## ソース設定の適用範囲

ソースの設定は組織全体に適用されます。受領部門は、メールボックス、接続、アカウントごとに選択します。

- **組織全体**: 各ソースの切り替え、**Accepted formats**、**Maximum file size**、**Check on the e-Invoice Portal**、**Sync frequency**、Scheduled download from GDT のダウンロードスケジュール。このページに **Unit** 欄はなく、すべての設定が組織全体に保存されます。
- **メールボックス、接続、アカウントごと**: メールボックス、AkaConnect の接続、電子インボイスポータルのアカウント、AkaPay アカウントを追加するときに、ダイアログで **Receiving unit** を選択します。受領した請求書はその部門に入ります。空のまま (**All units**) にすると請求書は **Unallocated** に入り、手動で割り当てます。[請求書の割り当て](../invoices/allocate-unit.md) を参照してください。
- アップロードした請求書は、常にアップロードした人の部門に入ります。
