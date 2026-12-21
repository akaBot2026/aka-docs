---
title: "請求書のチェック"
description: "請求書が Ready にならない理由と、再試行、手入力、チェック結果の上書きによる対応方法を説明します。"
id: review-check
sidebar_label: 請求書のチェック
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 請求書のチェック

請求書が Ready にならない理由と、再試行、手入力、チェック結果の上書きによる対応方法を説明します。

**利用する場面:**

- 請求書が「請求書ではない」または「税務ポータルで無効」と判定されたが、有効であることがわかっている。
- 請求書が Interrupted または Manual input required で止まっており、申請の作成に選択できない。
- ファイルの分類、データの抽出、電子インボイスポータルの検証で失敗した請求書を修正または上書きしたい。

**このページの内容:**

- [止まった請求書に対応する](#止まった請求書に対応する)
- [チェック結果を上書きする](#チェック結果を上書きする)

## 請求書が Ready の状態

チェックに合格した (または上書き・手入力された) 請求書は Ready ステータスになり、支払申請の作成に選択できます。

**確認方法:** Invoice Management で、請求書の Status 列に「Ready」と表示され、行のチェックボックスが有効になっています。

![Ready ステータスラベルが強調表示された請求書詳細ページの上部](/static/img/invoice-ready.webp)

請求書は、Received → Classifying → Reading → Lookup (ソースで Check on E-invoice Portal が有効な場合のみ) → Ready の順に自動的に進み、操作は不要です。「Manual Entry Required」「Interrupted」「Rejected」で処理が止まった場合は、手動で対応 (手入力、Retry、Override) しないと Ready になりません。

## 止まった請求書に対応する

請求書を開き、どのチェックで止まったかを確認します。中断の場合は Retry をクリックし、手入力が必要な場合は請求書情報を入力して Save をクリックします。

請求書は Is an invoice、Read invoice、Tax portal lookup の 3 つのチェックを順に受けます。途中で止まった場合は、対応しないと Ready になりません。

### 始める前に

- **[請求書の閲覧範囲](find-invoice.md#請求書の閲覧範囲)** — アップロードした請求書は、アップロードした人の部門に属します。メール、AkaConnect、電子インボイスポータル、APA パイプラインからの請求書は、そのメールボックスまたはアカウントで選択した部門に属します。受領部門が選択されていない場合 (**All units**) は **Unallocated** で待機します ([請求書の割り当て](allocate-unit.md) を参照)。その部門と上位部門のメンバーが閲覧でき、管理者とオペレーターはすべての部門を閲覧できます。

### 手順

1. **Invoice Management** で請求書番号にカーソルを合わせ、**Checks** セクション (1) を確認します。**Is an invoice**、**Read invoice** に続いて、**Tax portal lookup** (結果がまだない場合、照会中の場合、このステップで止まった場合) または電子インボイスポータルの結果が行ごとに表示されます。各項目の結果は次のいずれかです。

   - 対応が必要: Manual entry required、Mismatch、Unable to check、Not checked。
   - 実行中: Waiting、Running。
   - 完了: Passed、Partially matched、Overridden、Not checked。

   ![請求書番号にカーソルを合わせたときに表示されるクイックビューカード: Type、File、Source information、(1) Checks セクション (Is an invoice: Passed、Read invoice: Passed、Tax portal lookup: Not checked)](/static/img/review-check-hover.webp)

2. 行をクリックして請求書を開きます。チェックパネルに、処理が止まった理由 (「Not an invoice」「Invalid on the tax portal」「Stopped at the file classification / invoice reading / tax portal lookup step」) と **Tax portal lookup result** が表示されます。

3. **Interrupted** ステータス: **Retry** をクリックして、止まったステップを再実行します。

4. **Manual entry required** ステータス (または情報が誤って読み取られた Ready ステータス): **Invoice information** カードの項目を編集し、必要に応じて **Add row** で品目を追加して、**Save** をクリックします。請求書のソースで **Check on e-Invoice Portal** が有効な場合 (かつ受領元で検証済みでない場合) は、**Looking up** に変わって再照会されます。それ以外の場合は、すぐに **Ready** になります。

5. **Rejected** ステータス、または請求書が有効だと考えられる場合: [チェック結果を上書きする](#チェック結果を上書きする) の手順で上書きします。

### トラブルシューティング

- 「The invoice status has just changed. Reloaded.」: 表示中に請求書が別のステップに進みました。新しいステータスを確認して、もう一度お試しください。
- 保存できず、必須項目が赤く強調表示される: 電子インボイスポータルでの照会が必要な請求書では、売り手の Tax identification number、Invoice template、Invoice series、Invoice number、Total payment amount が必須です (項目名は Invoice 書類タイプのカタログに従います)。
- 支払申請に含まれている請求書は編集できません。[申請作成のルール](create-request.md#申請作成のルール) を参照してください。

## チェック結果を上書きする

Rejected または Interrupted の請求書で Override をクリックし、任意で理由を入力して確定します。請求書の処理が進み、上書きした人と理由が記録されます。

### 手順

1. **Invoice Management** で、ステータスが **Rejected** または **Interrupted** の請求書を開きます。
2. チェックパネルで **Override** をクリックします。**Override check results** ダイアログが開きます。
3. **Reason (optional)** を 500 文字以内で入力します。
4. **Override** をクリックします。チェックパネルに **Overridden** ラベルと「by … at …」、理由が表示されます。一覧にも Overridden ラベルが表示されます。
5. 新しいステータスを確認します。理由が「Not an invoice」の場合、または分類のステップで止まっていた場合は、処理が続行されます (Reading)。理由が「Invalid on the tax portal」の場合、または照会のステップで止まっていた場合は **Ready** になります。読み取りのステップで止まっていた場合は **Requires manual entry** になるので、[止まった請求書に対応する](#止まった請求書に対応する) の手順で情報を手入力します。
6. 「Not an invoice」を上書きすると、ファイルは請求書として読み取られます。情報を読み取れなかった場合でも、**Invoice Information** が空白のまま **Ready** になることがあります。支払申請を作成する前にこのセクションを確認し、項目を入力して **Save** をクリックしてください。

### トラブルシューティング

- 閲覧できる請求書はすべて上書きでき、別の権限は必要ありません。[請求書の閲覧範囲](find-invoice.md#請求書の閲覧範囲) を参照してください。
- Override ボタンは、請求書が Rejected または Interrupted の場合にのみ表示されます。それ以外のステータスでは操作が拒否され、ページが再読み込みされます (「The invoice status just changed. The page has been reloaded.」)。

## 関連ページ

- [請求書のアップロード](upload.md) — Invoice Management で User uploads カードの Upload をクリックし、XML、PDF、画像、または zip ファイルを選択して Upload をクリックします。各請求書は自動的に読み取られます。
