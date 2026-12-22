---
title: "AI モデル"
description: "AI Settings には、独立した 2 つのモデルがあります。 Document processing model (請求書の読み取り、証憑一式の分割、照合ルールの確認) と Assistant model (アシスタントのチャットでの回答) です。"
id: ai-models
sidebar_label: AI モデル
sidebar_position: 9
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AI モデル

AI Settings には、独立した 2 つのモデルがあります。 **Document processing model** (請求書の読み取り、証憑一式の分割、照合ルールの確認) と **Assistant model** (アシスタントのチャットでの回答) です。それぞれ、Autonomous Payment Agent - Payment module AI (推奨、キー不要) または組織独自の AI プロバイダーを使用でき、2 つを別々に設定できます。

**利用する場面:**

- 契約している AI プロバイダーにのみ書類を送信したい。
- キーまたは独自の AI モデルが使えなくなり、請求書の読み取りや照合が失敗する。
- 請求書の読み取りと照合に、会社の OpenAI、Anthropic、Gemini のアカウントを使いたい。
- チャットの内容を、会社の AI プロバイダーにのみ送信したい。
- AI モデルが動作していない、または設定されていないとアシスタントが報告している。
- アシスタントに、複雑な質問をより慎重に考えさせたい、またはより速く低コストで回答させたい。

**このページの内容:**

- [書類処理モデルを選択する](#書類処理モデルを選択する)
- [アシスタントのモデルを選択する](#アシスタントのモデルを選択する)

## 書類処理モデルを選択する

管理者は、請求書の読み取り、証憑一式の分割、照合ルールの確認に使う AI モデルを、Autonomous Payment Agent - Payment module AI または会社の AI アカウントから選択できます。

このモデルは、書類に関するすべての AI 処理 (請求書の読み取り、証憑一式の分割、照合) を担当します。チャットアシスタントは別のモデルを使います。

### 手順

1. サイドバーの **Administration** で **AI Settings** (管理者のみ、デスクトップのみ) を開き、**Document Processing** タブ (1) を選択します。

   ![AI Settings ページ: (1) サイドバーの AI Settings と Document Processing タブ。Document Processing Model カードの (2) 2 つのオプション (Autonomous Payment Agent - Payment module AI (Recommended) と Your AI Provider) と Save ボタン](/static/img/set-document-model-payment-module.webp)

2. **Document Processing Model** カードで、**Autonomous Payment Agent - Payment module AI** (推奨、キー不要) または **Your AI Provider** (2) を選択します。

3. 独自のプロバイダーを選択した場合は、**Provider** (OpenAI、Anthropic、Google Gemini、DeepSeek、Alibaba Qwen) を選択し、**Model** 欄でモデル ID を選択または入力し (画像を読み取れるモデルが必要です)、**API key** を入力します。 **Advanced** → **Base URL** は、OpenAI 互換のサーバーまたはプロキシの場合にのみ使います。

4. **Save** をクリックします。独自のプロバイダーの場合は、「Checking … This may take a minute or two.」と表示されます。検証に成功すると、モデルが適用されます (「Model applied.」)。

### トラブルシューティング

- 「… did not pass validation. The current model is still in use.」: **Connection**、**Image Reading**、**Structured Response** (検証が完了しなかった場合は **Test**) の各項目に表示された理由を確認します。キー、モデル ID、Base URL を更新し、もう一度 **Save** をクリックします (キーを再入力する必要はありません)。[独自の AI モデル](#独自の-ai-モデル) を参照してください。

## アシスタントのモデルを選択する

管理者は、アシスタントのチャットウィンドウで回答する AI モデルと、思考の深さを選択できます。

アシスタントのモデルは、書類処理モデルとは独立しています。独自のモデルは、ツール呼び出しに対応している必要があります。

### 手順

1. サイドバーの **Administration** で **AI Settings** (管理者のみ、デスクトップのみ) を開き、**Assistant** タブ (1) を選択します。

   ![AI Settings ページ: (1) サイドバーの AI Settings と Assistant タブ。Assistant model カードの (2) 2 つのオプション (Autonomous Payment Agent - Payment module AI (Recommended) と Your AI provider) と Save ボタン。下に Assistant instructions と Assistant display のセクション](/static/img/set-assistant-model-payment-module.webp)

2. **Assistant model** カードで (書類処理に使う AI と異なるものを選べます)、**Autonomous Payment Agent - Payment module AI** (推奨) または **Your AI provider** (2) を選択します。

3. 独自のプロバイダーを選択した場合は、**Provider** を選択し、**Model** を選択または入力し (ツール呼び出しに対応している必要があります)、**API key** を入力します。**Reasoning effort** (Default (provider)、Low、Medium、High) を変更するには **Advanced** を開きます。この設定は、OpenAI (Base URL なし)、Anthropic、Google Gemini でのみ使用できます。

4. **Save** をクリックします。独自のプロバイダーの場合は、ボタンに「Checking model…」と表示され、確認に合格した場合にのみモデルが保存されます。

### トラブルシューティング

- カードの下部の赤枠のボックスに理由が表示されます (例: 「This model does not support tool calling…」「API key was rejected…」)。問題を修正し、もう一度 **Save** をクリックしてください。[独自の AI モデル](#独自の-ai-モデル) を参照してください。

## 独自の AI モデル

独自のモデルは、検証に合格しないと適用できません。API キーは再表示されません。プロバイダーに障害が発生すると AI 機能は停止し、Autonomous Payment Agent - Payment module AI に自動的に切り替わることはありません。

**Document processing model** と **Assistant model** (AI Settings) の両方の「Your AI provider」に適用されます。2 つのモデルは別々に設定され、異なるものを使用できます。

- **Autonomous Payment Agent - Payment module AI への自動切り替えはありません**: プロバイダーに問題が発生するかキーが拒否されると、解決するまで AI 機能 (請求書の読み取り、証憑一式の分割、照合、アシスタントのチャットウィンドウ) は停止します。
- **適用前の検証**: **Save** をクリックすると検証が実行されます。書類処理モデルは **Connection**、**Image reading**、**Structured response** のチェックに合格する必要があります (1 ～ 2 分かかることがあります)。アシスタントモデルは、ツールを呼び出せる必要があります。検証に失敗した場合は、現在のモデルが引き続き使用され、理由 (キーの拒否、存在しないモデル ID、クォータの超過、接続不可など) が表示されます。
- **API キー**: 保存前に暗号化され、管理者を含め誰も再び読み取ることはできません。保存後は「A key is saved」とだけ表示されます。既存のキーを維持する場合はキー欄を空のままにし、置き換える場合にのみ入力してください。
- **Base URL** (Advanced 内): OpenAI 互換のエンドポイントまたはプロキシサーバー専用で、HTTPS が必須です。PDF は、ページごとの画像として送信されます。
- アシスタントの **Thinking level** は、OpenAI (Base URL なし)、Anthropic、Google Gemini でのみ使用できます。

## 関連ページ

- [アシスタントでの申請作成](../assistant/create-draft.md) — AI Assistant を開き、/hoa-don、/ban-ke、/nhap-tay のいずれかのスキルを選択します。請求書または明細書をドロップし、フォームに回答して、確認カードの Agree をクリックします。
