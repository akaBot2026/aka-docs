---
title: "AkaConnect"
description: "Email ソースにメールボックスを追加せずに、AkaConnect で接続した Gmail または Outlook のメールボックスから請求書の添付ファイルを受領したい。"
id: connect-akaconnect
sidebar_label: AkaConnect
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AkaConnect

Email ソースにメールボックスを追加せずに、AkaConnect で接続した Gmail または Outlook のメールボックスから請求書の添付ファイルを受領したい。

**利用する場面:**

- 会社で AkaConnect を使っており、Gmail または Outlook の請求書を Invoice Management に自動的に追加したい。
- Email ソースにメールボックスを追加せずに、接続済みの Gmail または Outlook アカウントから添付ファイルを取得したい。

**必要な権限:** 管理者

AkaConnect は別の連携製品です。Autonomous Payment Agent - Payment module は、AkaConnect の接続ページをポップアップウィンドウで開き、選択した **Sync frequency** に従ってメールを取得します (管理ページでは、このソースに Real-time は選択できません)。

## 手順

1. **Administration** → **Invoice configuration** → **Incoming invoices** を開きます。
2. **AkaConnect connection** カードで、切り替えが **Off** の場合はオンにします。必要に応じて **Sync frequency** (5/15/30 分ごと、または 1 時間ごと)、**Accepted formats**、**Maximum file size**、**Check on e-Invoice Portal** を設定し、ページ上部の **Save changes** をクリックします。
3. **Mail connections** で **Add connection** をクリックします。**Add connection** ダイアログで **Receiving unit** を選択します。
   - 空のまま (**All units**) にする: 請求書は **Unallocated** に入り、手動で部門に割り当てます。[請求書の割り当て](../invoices/allocate-unit.md) を参照してください。
   - 1 つの部門を選択する: この接続で受領した請求書は、自動的にその部門に入ります。

   続行します。AkaConnect のウィンドウが開き、ページに「Waiting for connection to complete...」と表示されます。
4. AkaConnect のウィンドウで (AkaConnect へのサインインが必要です)、Gmail または Outlook のコネクターだけを使い、AkaConnect での通常の操作と同じように接続を作成します。名前を入力し、認証方法を選択し、請求書を受信するメールボックスにサインインして権限を付与し、**Test and Create** をクリックします。詳細は、AkaConnect のドキュメント (scaleconnect) の接続の作成を参照してください。
5. AkaConnect が完了を通知するかウィンドウが閉じると、**Mail connections** の一覧が更新されます。新しい接続には既定の名前 Gmail または Outlook が付き、状態と最後の同期日時が表示されます。行末には次のボタンがあります。鉛筆ボタン (**Edit**) は **Edit connection** ダイアログを開き、**Connection name** を変更できます。目のボタン (**Open in AkaConnect**。システムで AkaConnect が設定されている場合のみ表示) は、AkaConnect で接続を開きます。ごみ箱ボタン (**Remove**) は請求書の取得を停止し、AkaConnect の接続も削除します。

## トラブルシューティング

- 「Your browser blocked the connection window.」: **Open connection page** をクリックするか、ポップアップウィンドウを許可してください。
- 「This connection type is not supported. Only Gmail and Outlook are supported.」: Gmail または Outlook を選択し直してください。
- 「This connection has already been added.」: メールボックスはすでに一覧にあります。
- 「The connection session has expired. Please try again.」(セッションの有効期間は 10 分です) または「You canceled the connection.」: もう一度 **Add connection** をクリックしてください。
- 「Unable to connect. Please try again later.」: システムで AkaConnect が設定されていない可能性があります。システム運用チームに連絡してください。
- 接続に **Sign-in failed** と表示される: AkaConnect で接続を再認証してください (目のボタンで接続を直接開けます)。AkaConnect のドキュメント (scaleconnect) の接続の再認証を参照してください。

## 注意事項

- **[ソース設定の適用範囲](overview.md#ソース設定の適用範囲)** — ソースの設定は組織全体に適用されます。受領部門は、メールボックス、接続、アカウントごとに選択します。

## 関連ページ

- [メール](connect-mailbox.md) — 請求書用のメールボックスを Email ソースに接続し、Google または Microsoft でサインインします。
- [ソースの設定](configure.md) — Administration → Invoice configuration → Incoming invoices で各ソースを有効または無効にし、形式、ファイルサイズ、電子インボイスポータルでの確認、同期頻度を設定して、Save changes をクリックします。
