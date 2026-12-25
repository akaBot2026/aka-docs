---
title: "承認用の署名"
description: "申請を承認するときに使う個人の署名が必要である。"
id: set-signature
sidebar_label: 承認用の署名
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# 承認用の署名

申請を承認するときに使う個人の署名が必要である。

**利用する場面:**

- まだ署名を設定していないが、申請タイプで署名が必要である。
- 承認する前に署名を保存しておきたい。

手書きの署名または画像をプロフィールに保存します。

## 手順

1. サイドバー下部のユーザーカード (1) → **Personal Profile** をクリックします。

   ![Personal Profile ページ: (1) サイドバー下部のユーザーカード、(2) Notifications と Preferences の横の Signature タブ](/static/img/set-signature-open-payment-module.webp)

2. **Signature** タブ (2) (「This image is used when you approve」) を選択します。

3. **Draw signature** (3) をクリックし、マウス、トラックパッド、または指で枠内に署名して (**Clear drawing** でやり直し)、**Use this signature** をクリックします。または **Upload signature** (設定済みの場合は **Change image**) をクリックし、256 KB 以下の PNG、JPEG、WEBP 画像を選択します。削除するには **Remove signature** をクリックします。

   ![署名が未設定の Signature カード: (3) Draw signature ボタンと横の Upload signature、「No signing password set.」のメッセージ](/static/img/set-signature-draw.webp)

4. 署名用パスワードがない場合は、署名を保存すると **Signing password** ダイアログが自動的に開きます。6 文字以上のパスワードを入力し、確認のためもう一度入力します。後で変更するには、カードの隅にある鍵アイコンをクリックします (**Change signing password** ダイアログでは現在のパスワードも必要です)。設定済みの場合は「Signing password set.」と表示されます。

## 結果

**署名が設定済み** — 個人プロフィールに、署名が必要な承認ステップで使う署名画像と署名用パスワードが設定されています。

**確認方法:** Personal Profile → 「Signature」タブで、署名画像と「Signing password has been set.」が表示されていることを確認します。

これは、申請タイプまたは承認ステップで「Require approval signature」が有効な場合にのみ必要です。どちらかがない場合、申請を承認できません ([承認操作のルール](../approvals/overview.md#承認操作のルール) を参照)。

## トラブルシューティング

- 「Signature image is too large.」または「Use a PNG, JPEG, or WEBP image.」: 別の画像を選択してください。「Current signing password is incorrect.」: もう一度お試しください。パスワードを忘れた場合は、**Administration** → **Users** の **Reset signing password** でリセットするよう管理者に依頼してください。
