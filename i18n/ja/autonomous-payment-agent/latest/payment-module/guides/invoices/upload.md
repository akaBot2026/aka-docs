---
title: "請求書のアップロード"
description: "請求書ファイル (XML、PDF、画像、ZIP) を Invoice Management に追加し、申請を作成する前にシステムに自動で読み取り・検証させたい。"
id: upload
sidebar_label: 請求書のアップロード
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 請求書のアップロード

請求書ファイル (XML、PDF、画像、ZIP) を Invoice Management に追加し、申請を作成する前にシステムに自動で読み取り・検証させたい。

**利用する場面:**

- 仕入先の請求書ファイルがあり、すぐに申請を作成せず、まず Invoice Management に保存したい。
- 複数の請求書を含む ZIP ファイルをシステムに追加したい。
- PDF、XML、または画像形式の仕入先の請求書を、請求書一覧に追加したい。

アップロードした請求書は自分の部門に割り当てられ、自動的に読み取り・検証された後、Not Yet Added to Payment Request タブに保管されます。作成中の申請に請求書を直接読み込む方法は、[請求書からの費用追加](../requests/add-invoice-expense.md) を参照してください。

## 始める前に

- **[請求書の閲覧範囲](find-invoice.md#請求書の閲覧範囲)** — アップロードした請求書は、アップロードした人の部門に属します。メール、AkaConnect、電子インボイスポータル、APA パイプラインからの請求書は、そのメールボックスまたはアカウントで選択した部門に属します。受領部門が選択されていない場合 (**All units**) は **Unallocated** で待機します ([請求書の割り当て](allocate-unit.md) を参照)。その部門と上位部門のメンバーが閲覧でき、管理者とオペレーターはすべての部門を閲覧できます。
- **User Uploads ソースが有効である** — Invoice Management に「Upload source is disabled. Enable it again in Administration › Incoming Invoices」という警告が表示されず、Upload ボタンのある「User Uploads」ソースカードが表示されます。管理者の場合は、Administration → Invoice configuration → Incoming invoices の「User Uploads」カードに「Enabled」と表示されます。そうでない場合は、[ソースの設定](../invoice-sources/configure.md) を参照してください。

## 手順

1. サイドバーで **Invoice Management** (1) を開きます。

   ![Invoice Management ページ: (1) サイドバーの Invoice Management、(2) User uploads ソースカードの Upload ボタン](/static/img/upload-source-card-payment-module.webp)

2. **User uploads** ソースカード (「XML/PDF files uploaded by users」) で **Upload** (2) をクリックします。**Upload invoices** ダイアログが開きます。

3. ファイルをドラッグ アンド ドロップするか選択します (3)。XML、PDF、PNG/JPEG/HEIC/HEIF 画像、またはこれらの形式を含む ZIP ファイルを使用できます (最大 200 ファイル)。**Selected files** 一覧に各ファイルが表示されます。無効なファイルには理由が表示されるので、X をクリックして削除します。ファイルを追加するには、一覧の上にある **Add files** エリアにドラッグ アンド ドロップするか、もう一度 **select files** をクリックします。

   ![Upload invoices ダイアログ: (3) 「Drag files here, or select files」エリア、(4) Upload ボタン](/static/img/upload-dialog.webp)

4. **Upload** (4) をクリックします。「N invoices were submitted for reading.」と表示されます。すべてのファイルが受け付けられると、ダイアログは閉じます。重複ファイルがある場合はダイアログが開いたままになり、**Already in inbox** に一覧表示されます (他のファイルは送信されます)。**Cancel** をクリックするとダイアログが閉じます。

5. 一覧で新しい請求書の状況を確認します。ページを更新しなくても、ステータスは Received → Classifying → Reading → (Looking up) → **Ready** と自動的に変わります。XML の請求書は通常数秒で Ready になります。請求書ではないファイルは **Rejected** になります。

## トラブルシューティング

- 「Already in inbox」: 部門内の既存の請求書と重複しているため、追加されません。**View** をクリックすると既存の請求書が開きます。[請求書ファイルのルール](#請求書ファイルのルール) を参照してください。
- 「The upload source is turned off. Turn it on in Administration › Incoming invoices」: 管理者にソースを有効にするよう依頼してください ([ソースの設定](../invoice-sources/configure.md))。
- 請求書が Rejected、Interrupted、Requires manual entry で止まった場合は、[止まった請求書に対応する](review-check.md#止まった請求書に対応する) を参照してください。

## 請求書ファイルのルール

XML、PDF、PNG/JPEG/HEIC/HEIF 画像 (またはこれらを含む ZIP ファイル) に対応し、既定では 1 ファイル 10 MB、最大 200 ファイルです。組織内で重複するファイルはアップロードできません。

- **形式**: .xml、.pdf、.png、.jpg、.jpeg、.heic、.heif、またはこれらのファイルを含む .zip です (ZIP はダイアログ内で展開されます)。GIF と WebP には対応していません。管理者は、**User upload** ソースの **Accepted formats** (XML、PDF、Images) で形式を制限できます。対応していない形式の場合は「Unsupported format. Use XML, PDF, PNG, JPEG, HEIC, or HEIF.」と表示されます。
- **ファイルサイズ**: 既定は 1 ファイル 10 MB です。管理者は **Maximum file size per file** で 5、10、15 MB から選択できます。上限を超えると「File size exceeds N MB.」と表示されます。
- **ファイル数**: 1 回のアップロードにつき最大 200 ファイルです。超過すると「Exceeds the limit of 200 files.」と表示されます。
- **重複**: 組織内の既存の請求書と同一のファイルは追加できません。ダイアログに「Already in the inbox」と、既存の請求書を開く **View** ボタンが表示され、重複したアップロードは破棄されます。
- **ソースが無効**: **User upload** ソースが無効な場合はアップロードできず、「The upload source is disabled. Enable it again under Admin › Incoming Invoices.」と表示されます。

## 注意事項

- **[ソース設定の適用範囲](../invoice-sources/overview.md#ソース設定の適用範囲)** — ソースの設定は組織全体に適用されます。受領部門は、メールボックス、接続、アカウントごとに選択します。
