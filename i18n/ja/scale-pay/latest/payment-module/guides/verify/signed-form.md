---
title: "署名の検証"
description: "PDF の支払申請書を受け取り、電子署名を検証したい。"
id: signed-form
sidebar_label: 検証
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 署名の検証

PDF の支払申請書を受け取り、電子署名を検証したい。

**利用する場面:**

- 受け取った PDF の支払申請書が改変されていないか確認したい。

検証はブラウザー内で行われ、ファイルはサーバーにアップロードされません。

## 手順

1. サイドバーの **Support** で **Verify signed document** をクリックします。ページは新しいタブで開き、サインインは不要です (パス `/verify`)。
2. Autonomous Payment Agent - Payment module からダウンロードした PDF の支払申請書をドラッグ アンド ドロップするか、**select a file** で選択します (PDF ファイルのみ)。ファイルがデバイスの外に出ることはありません。ブラウザーは、検証用に Autonomous Payment Agent - Payment module の公開ルート証明書をダウンロードするだけです。
3. 「Checking signature…」の表示が終わるまで待ちます。技術的なエラーが発生すると、「Could not verify the file. Please try again.」と表示されます。
4. 申請書が有効な場合、「Valid form, unchanged」と次の詳細が表示されます: Payment form (Request ID、Document number、Document version、Creation date)、Signature (Format、Signed at、Trusted timestamp、Hash、Algorithm)、Signer certificate (テスト環境でよく使われる自己署名証明書には「Self-signed」ラベル)、複数の証明書がある場合は Certificate chain。
5. それ以外の場合は、「Could not verify」と次のいずれかの理由が表示されます: ファイルに電子署名がない、署名後に内容が追加された、署名後にファイルが変更されたか署名が破損している、署名は正常だが署名者の証明書が Autonomous Payment Agent - Payment module の信頼済みリストにない、署名時に証明書が有効でなかった。

## トラブルシューティング

- 有効な結果を得るには、署名済みの申請書が必要です。提出済みの申請の詳細ページで **Download signed form** (または **My Requests** の行の **Export file**) を使ってダウンロードしてください。未提出の申請書には署名がありません。
