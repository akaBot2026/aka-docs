---
title: "Model API key rules"
description: "A model API key must pass a connection test, have a unique name, and cannot be deleted while a pipeline uses it."
sidebar_position: 400
---

- Supported providers: Google Gemini, OpenAI, DeepSeek, Anthropic, FPT AI and OpenRouter.
- The key is at least 8 characters. The name is 1–200 characters and must be unique in your organization, ignoring case ('API Key with name "X" already exists').
- The key must pass **Test Connection** before it can be saved, and it is tested again on save. Invalid keys are rejected ("API Key Is Invalid"). FPT AI keys can be saved without the test.
- A key that is still used by a pipeline cannot be deleted: 'Cannot delete "X": still used by pipeline(s) … Switch those pipelines to a different credential first.'
