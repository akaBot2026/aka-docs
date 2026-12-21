---
title: "APA パイプライン"
description: "API キーを使って Autonomous Payment Agent のパイプラインから請求書を Invoice Management に取り込み、Autonomous Payment Agent のステータスで絞り込みたい。"
id: connect-apa
sidebar_label: APA パイプライン
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# APA パイプライン

API キーを使って Autonomous Payment Agent のパイプラインから請求書を Invoice Management に取り込み、Autonomous Payment Agent のステータスで絞り込みたい。

**利用する場面:**

- Autonomous Payment Agent で処理済みの請求書を使って、支払申請を作成したい。
- Autonomous Payment Agent のパイプラインから請求書を Invoice Management に取り込みたい。

**必要な権限:** 管理者

Autonomous Payment Agent のアカウントは、それぞれ 1 つのパイプラインを読み取る API キーです。システムは定期的に確認し、選択したステータスに一致する請求書を受領します。

## 手順

1. Autonomous Payment Agent の **Organization** → **Integration Access** で API キーを作成します。
2. **Administration** → **Invoice configuration** → **Incoming invoices** を開きます。
3. **AkaPay account** カードで、切り替えが **Disabled** の場合はオンにします。**Sync frequency** (5/15/30 分ごと、または 1 時間ごと。リアルタイムは選択できません) と **Check on e-Invoice Portal** (すべての Autonomous Payment Agent の請求書を電子インボイスポータルで確認するかどうかを決める切り替え) を設定し、ページ上部の **Save changes** をクリックします。
4. **AkaPay account** で **Add account** をクリックします。**Connect AkaPay** ダイアログが開きます。**Receiving unit** で、このパイプラインからの請求書の受領先を選択します。
   - 空のまま (**All units**) にする: 請求書は **Unallocated** に入り、手動で部門に割り当てます。[請求書の割り当て](../invoices/allocate-unit.md) を参照してください。
   - 1 つの部門を選択する: この接続で受領した請求書は、自動的にその部門に入ります。
5. **Connect using API key** ステップで **API key** を貼り付けて **Load pipelines** をクリックし、「This key can read N pipelines.」と表示されるまで待ちます。
6. **Select pipeline** ステップで **Pipeline** を選択します (キーで読み取れるパイプラインが 1 つだけの場合は、自動的に選択されます)。
7. **Select invoices to receive** ステップで、Extraction、Validation、Reconciliation、Approval、Accounting の各グループのステータスを選択します。既定では Extraction の **Passed** が選択されています。請求書は、選択したすべてのグループの条件に一致する必要があります (グループ内ではいずれかの値に一致すれば対象になります)。すべての選択を解除すると、パイプライン内のすべての請求書を受領します。
8. **Name account** ステップで、既定の **Account name** (パイプライン名) をそのまま使うか、区別しやすい名前に変更して、**Add** をクリックします (このダイアログに個別の接続テストのステップはありません)。

## トラブルシューティング

- 「Autonomous Payment Agent rejected this API key.」: Autonomous Payment Agent で新しいキーを作成してください。「This API key can't read any pipelines.」: キーに、パイプラインを読み取る権限がありません。
- 「Could not load pipelines」/「Could not add account」: 後でもう一度お試しください。
- Autonomous Payment Agent で抽出に成功している請求書は、その抽出結果が使用され、再度読み取られることはありません。Autonomous Payment Agent の Validation ステータスは、電子インボイスポータルでの確認の代わりにはなりません。
- Autonomous Payment Agent のアカウントは追加後に編集できません (行には **Remove** ボタンだけがあります)。キー、パイプライン、ステータスを変更するには、アカウントを削除してから追加し直します。アカウントを削除すると、そのアカウントからの請求書の受領は停止しますが、受領済みの請求書は残ります。

## 注意事項

- **[ソース設定の適用範囲](overview.md#ソース設定の適用範囲)** — ソースの設定は組織全体に適用されます。受領部門は、メールボックス、接続、アカウントごとに選択します。

## 関連ページ

- [ソースの設定](configure.md) — Administration → Invoice configuration → Incoming invoices で各ソースを有効または無効にし、形式、ファイルサイズ、電子インボイスポータルでの確認、同期頻度を設定して、Save changes をクリックします。
