---
title: "One draft per pipeline"
description: "Published versions are read-only and a pipeline can have only one draft version at a time."
id: single-draft
sidebar_label: "One draft per pipeline"
sidebar_position: 4
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# One draft per pipeline

**Requirement level:** Required

- A published version cannot be edited: "This published version is read-only. Create a Draft to make changes."
- Only one draft can exist per pipeline. Creating a second draft is rejected because the pipeline "already has a draft version". Open the existing draft instead, or publish it first.
- Publishing a draft turns it into a new version that cannot be changed.

## Used in these guides

- [Create, edit and publish a new version](../../guides/pipeline/how-to/update-version.md) — Create a draft from a published version, change its configuration, and publish it as a new version.
