---
title: "Guardrail rules"
description: "Guardrail names must be unique, each feature type can be added only once, and a guardrail must be enabled to take effect."
id: rules
sidebar_label: "Guardrail rules"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Guardrail rules

Guardrail names must be unique, each feature type can be added only once, and a guardrail must be enabled to take effect.

**Requirement level:** Required

- **Name** is required and unique ("Guardrail with name … already exists"). **Next** is disabled while the name is empty.
- Each feature type (**Denied Topics**, **Content Filter**, **Word Filter**, **Sensitive Information**) can be added only
  once per guardrail ("Feature of type … already exists for this guardrail").
- A disabled guardrail blocks nothing ("Guardrail … is disabled").
- Guardrails apply only to conversational agents.

## Used in these guides

- [Create a guardrail](../../guides/guardrail/create.md) — Create a guardrail that blocks denied topics, harmful content, words and sensitive information for conversational agents.
