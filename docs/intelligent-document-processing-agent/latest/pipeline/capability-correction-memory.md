---
title: "Correction memory"
description: "Saves reviewer guidance per field so future extractions on the same pipeline follow the corrections."
sidebar_position: 301
---

:::note Required permissions

`pipeline.memory.view`, `pipeline.memory.manage`

:::

When a pipeline has Learn from Reviewed Corrections turned on, reviewers can attach guidance to corrected fields ("Teach AI by Field"). The guidance is saved when the document is confirmed and is used for later extractions on that pipeline.

- Viewing the Memory Groups tab needs pipeline.memory.view. Teaching, editing, disabling and deleting entries need pipeline.memory.manage.
- Clone and import copy a pipeline's configuration but not its memory entries.
- Deleting a document also deletes the memory entries created from it.

## Related

**Rules**

- [Correction memory limits](../memory/constraint-limits.md)
