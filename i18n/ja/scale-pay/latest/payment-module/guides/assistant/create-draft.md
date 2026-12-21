---
title: "アシスタントでの申請作成"
description: "アシスタントに請求書や明細書を読み取らせ (ファイルがない場合は質問に答えて入力し)、申請の下書きを準備したい。"
id: create-draft
sidebar_label: アシスタントでの申請作成
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# アシスタントでの申請作成

アシスタントに請求書や明細書を読み取らせ (ファイルがない場合は質問に答えて入力し)、申請の下書きを準備したい。

**利用する場面:**

- 複数の請求書または明細書があり、AI に申請を準備させたい。
- フォームに自分で入力する代わりに、チャットでいくつかの質問に答えたい。
- 既存のファイルから、AI アシスタントに申請の下書きを準備させたい。

手動で入力する代わりに、チャットウィンドウと /hoa-don、/ban-ke、/nhap-tay スキルを使って下書きを作成します。

## 始める前に

- **[アップロードの上限](../requests/overview.md#アップロードの上限)** — 請求書からの追加: 一度に最大 50 件。証憑一式のインポート: 最大 50 ファイル、合計 100 MB。アシスタントへのアップロード: 1 ファイル最大 10 MB。
- **AI Assistant が自分のロールで有効である** — ページ上部に ✨ 「AI Assistant」ボタン (または画面の隅にフローティングバブル) が表示されます。どちらもない場合、アシスタントは有効になっていません。その場合は、[AI アシスタントの利用権限](../admin/enable-assistant-tools.md) を参照してください。

## 手順

1. ページ上部の ✨ **AI Assistant** ボタン (レイアウトによってはフローティングバブル) をクリックし、「What can I help you with?」チャットパネルを開きます。
2. 提案から **Create a request from invoices** (/hoa-don)、**Create a request from a statement and invoices** (/ban-ke)、**Create a request using Q&A** (/nhap-tay、ファイルがない場合) のいずれかを選択します。 **+** → **Skills** をクリックするか、チャットパネルの入力欄に / を入力して選択することもできます。コマンドが入力欄に追加されるので、必要に応じて依頼内容を加えて送信します。
3. **+** → **Attach files** を使うか、チャットパネルにドラッグ アンド ドロップしてファイルを添付します (1 ファイル最大 10 MB。ファイルは 24 時間だけ一時的に保存されます)。
4. チャットパネルに表示されるアシスタントのカードに従います。ファイルが分類され (ファイル名で判断し、不明な場合は内容で判断)、各請求書が読み取られます。/ban-ke では明細書が読み取られ、各請求書が行と突き合わされます。アシスタントが申請タイプを尋ねたとき、どの行とも一致しない請求書があるとき、**Fill in missing information** フォームが表示されたときは、回答します (**Send** または **Skip** をクリック)。申請者、組織、申請日、予算期間、金額は、ページから申請を作成する場合と同じように、既定で入力されています。
5. 「Confirmation: Create draft request」カードで、申請タイプ、費用明細 (最大 50 件)、「Information from the application (not the assistant)」セクション、「Unmatched」の値 (空白のままになり、後で選択し直します) を確認します。ボタンに **Waiting for invoice processing** と表示されている場合は、処理が終わるまで待ちます。**Agree** をクリックするとアシスタントが下書きを作成します。中止する場合は **Cancel** をクリックします。
6. **Open request** をクリックして下書きを開き、提出する前に確認します。アシスタントが同意なしに提出することはなく、署名することもありません。個々の請求書カードには **Create a request from this invoice** ボタンもあります。

## トラブルシューティング

- 「Couldn't create the request. The file may have expired」と表示される、または 24 時間が過ぎてファイルが使えない: ファイルをチャットパネルにもう一度ドロップしてください。「The request was created, but the invoice file couldn't be attached」: 請求書を申請にアップロードしてください。1 つのチャットパネルに未処理のファイルが 50 件を超える場合は、一部を申請に添付するか、**New conversation** を開始してください。[アップロードの上限](../requests/overview.md#アップロードの上限) を参照してください。
- 明細書が 50 行を超える場合、アシスタントは複数の申請に分けるよう求めます。
- 「AI model not configured」または「This AI model can't run the assistant」: 管理者に連絡してください ([アシスタントのモデルを選択する](../admin/ai-models.md#アシスタントのモデルを選択する))。

## 関連ページ

- [申請を開始する](../requests/create-draft.md#申請を開始する) — 新しい支払申請を作成し、下書きとして保存したい。
- [アシスタントのスキル](skills.md) — 自然言語で書かれた手順からなる、定義済みのレシピです。ユーザーはチャットパネルでスラッシュコマンドを使って呼び出し、管理者が管理します。
