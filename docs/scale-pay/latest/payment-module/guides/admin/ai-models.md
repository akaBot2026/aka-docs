---
title: "AI models"
description: "AI Settings has two independent models: the Document processing model (reads invoices, splits document bundles, checks reconciliation rules) and the Assistant model (answers in the assistant chat)."
id: ai-models
sidebar_label: AI models
sidebar_position: 9
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AI models

AI Settings has two independent models: the **Document processing model** (reads invoices, splits document bundles, checks reconciliation rules) and the **Assistant model** (answers in the assistant chat). Each can use Autonomous Payment Agent - Payment module AI (recommended, no key required) or your organization's own AI provider, and the two can be different.

**When to use:**

- Your company wants documents sent only to an AI provider it has a contract with.
- Invoice reading or reconciliation fails because a key or custom AI model is no longer available.
- Administrators want invoice reading and reconciliation to use the company's OpenAI, Anthropic, or Gemini account.
- Your company wants chat content to be sent only to its AI provider.
- The assistant reports that the AI model isn't running or hasn't been configured.
- Administrators want the assistant to think more carefully about complex questions, or respond faster and at a lower cost.

**On this page:**

- [Choose document model](#choose-document-model)
- [Choose assistant model](#choose-assistant-model)

## Choose document model

Administrators can choose the AI model used to read invoices, split document packages, and check reconciliation rules: Autonomous Payment Agent - Payment module AI or the company's AI account.

This model handles all AI tasks for documents (invoice reading, splitting document packages, and reconciliation); the chat assistant uses a separate model.

### Steps

1. In the sidebar, under **Administration**, open **AI Settings** (admins only, on desktop), then select the **Document Processing** tab (1).

   ![AI Settings page: (1) AI Settings in the sidebar and the Document Processing tab; the Document Processing Model card with (2) the two options, Autonomous Payment Agent - Payment module AI (Recommended) and Your AI Provider, and the Save button](/static/img/set-document-model-payment-module.webp)

2. In the **Document Processing Model** card, select **Autonomous Payment Agent - Payment module AI** (recommended; no key required) or **Your AI Provider** (2).

3. If you choose your own provider: select a **Provider** (OpenAI, Anthropic, Google Gemini, DeepSeek, Alibaba Qwen), select or enter a model ID in the **Model** field (the model must be able to read images), and enter your **API key**. Use **Advanced** → **Base URL** only for an OpenAI-compatible server or proxy.

4. Click **Save**. For your own provider, the page displays "Checking … This may take a minute or two." Once validation succeeds, the model is applied ("Model applied.").

### Troubleshooting

- "… did not pass validation. The current model is still in use.": Check the reason shown for each item: **Connection**, **Image Reading**, and **Structured Response** (or **Test** if validation did not complete). Update the key, model ID, or Base URL, then click **Save** again (you don't need to re-enter the key). See [When your organization uses its own AI model](#custom-ai-models).

## Choose assistant model

Administrators can choose which AI model responds in the assistant chat window and how much it thinks.

The assistant's model is independent of the document processing model; a custom model must support tool calling.

### Steps

1. In the sidebar, under **Administration**, open **AI Settings** (administrators only, on desktop) and select the **Assistant** tab (1).

   ![AI Settings page: (1) AI Settings in the sidebar and the Assistant tab; the Assistant model card with (2) the two options Autonomous Payment Agent - Payment module AI (Recommended) and Your AI provider, and the Save button; below are the Assistant instructions and Assistant display sections](/static/img/set-assistant-model-payment-module.webp)

2. In the **Assistant model** card (which may differ from the AI used to process documents), select **Autonomous Payment Agent - Payment module AI** (recommended) or **Your AI provider** (2).

3. If you select your own provider: select a **Provider**, select or enter a **Model** (it must support tool calling), and enter an **API key**. To change **Reasoning effort** (Default (provider), Low, Medium, High), open **Advanced**; this setting is available only for OpenAI without a Base URL, Anthropic, and Google Gemini.

4. Click **Save**. For your own provider, the button displays "Checking model…"; the model is saved only after it passes the check.

### Troubleshooting

- A red-bordered box at the bottom of the card explains the reason (for example, "This model does not support tool calling…" or "API key was rejected…"): fix the issue, then click **Save** again. See [When your organization uses its own AI model](#custom-ai-models).

## Custom AI models

Custom models must pass validation before they can be applied. API keys are not shown again. If the provider fails, AI features stop and do not automatically switch to Autonomous Payment Agent - Payment module AI.

Applies to "Your AI provider" for both **Document processing model** and **Assistant model** (AI Settings). These models are configured separately and can be different.

- **No automatic switch to Autonomous Payment Agent - Payment module AI**: if the provider has an issue or rejects the key, AI features stop until the issue is resolved (invoice reading, document packet splitting, reconciliation, or the assistant chat window).
- **Validate before applying**: clicking **Save** runs validation. The document processing model must pass **Connection**, **Image reading**, and **Structured response** checks (this can take one to two minutes); the assistant model must be able to call tools. If validation fails, the current model remains in use and the page shows the reason (key rejected, model ID does not exist, quota exceeded, unable to connect, etc.).
- **API key**: encrypted before it is saved and cannot be read again by anyone, including administrators. Once a key is saved, the page only shows "A key is saved"; leave the key field empty to keep the existing key, and enter a key only when you want to replace it.
- **Base URL** (under Advanced): only for OpenAI-compatible endpoints or proxy servers, and must use HTTPS; PDFs are sent there as images of individual pages.
- The assistant's **Thinking level** is available only for OpenAI (without a Base URL), Anthropic, and Google Gemini.

## Related

- [Requests via assistant](../assistant/create-draft.md) — Open the AI Assistant, select the /hoa-don, /ban-ke, or /nhap-tay skill, drop an invoice or statement, answer the form, and click Agree on the confirmation card.
