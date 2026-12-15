---
title: "Custom model rules"
description: "Custom model IDs must match the provider's ID, cannot duplicate a system model, and each organization can add up to 500."
id: custom-model-rules
sidebar_label: "Custom model rules"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Custom model rules

**Requirement level:** Required

- **Model ID** is required, at most 200 characters, and cannot contain "..", "\", control characters or empty path segments. Enter it exactly as the provider API expects it.
- It cannot duplicate a model that is already in the system catalog, and it cannot be changed after creation (create a new one instead).
- Up to 500 custom models per organization.
- Custom models are visible only to your organization. System models (badge "System") cannot be edited or deleted.
- Deleting a custom model removes it from the model list. Pipelines that already use it keep their configuration.

## Used in these guides

- [Add a custom model](../../guides/models/how-to/add-custom-model.md) — Add a model that a provider released after the built-in catalog so pipelines can use it right away.
