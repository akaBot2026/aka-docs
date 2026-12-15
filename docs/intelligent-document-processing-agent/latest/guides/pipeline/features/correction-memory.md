---
title: "Correction memory"
description: "Saves reviewer guidance per field so future extractions on the same pipeline follow the corrections."
id: correction-memory
sidebar_label: "Correction memory"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Correction memory

When a pipeline has Learn from Reviewed Corrections turned on, reviewers can attach guidance to corrected fields ("Teach AI by Field"). The guidance is saved when the document is confirmed and is used for later extractions on that pipeline.

- Viewing the Memory Groups tab needs pipeline.memory.view. Teaching, editing, disabling and deleting entries need pipeline.memory.manage.
- Clone and import copy a pipeline's configuration but not its memory entries.
- Deleting a document also deletes the memory entries created from it.

## Available in these guides

- [Edit, disable or delete memory entries](../../memory/how-to/manage-entries.md) — Review the pipeline's saved correction guidance and edit, disable, enable or delete entries.
- [Teach the AI while reviewing](../../memory/how-to/teach-during-review.md) — Save per-field guidance from your corrections so future extractions in the pipeline get those fields right.
