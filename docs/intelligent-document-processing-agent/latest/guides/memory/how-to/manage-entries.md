---
title: "Edit, disable or delete memory entries"
description: "Review the pipeline's saved correction guidance and edit, disable, enable or delete entries."
id: manage-entries
sidebar_label: "Edit, disable or delete memory entries"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Edit, disable or delete memory entries

**Required permissions:** `pipeline.memory.view`, `pipeline.memory.manage`

## Steps

1. Open **Settings → Pipelines**, click the pipeline and open the **Memory Groups** tab.

   ![Memory Groups tab: (1) the tab, (2) Search Fields or Guidance box; the table lists Field Key, Guidance for Future Extractions, Status and an Actions menu per entry](/static/img/scale-xtract/memory/memory-tab.webp)

2. Find the entry by **Field Key** or guidance text (**Search Fields or Guidance...**).
3. Use the row actions:
   - **Edit** to change the guidance text.
   - **Disable** to stop using it (you can **Enable** it again later).
   - **Delete** to remove it permanently.

Changes apply to new jobs only. Jobs already sent to the AI keep their snapshot.

## Features used

- [Correction memory](../../pipeline/features/correction-memory.md) — Saves reviewer guidance per field so future extractions on the same pipeline follow the corrections.

## Used in these guides

- [Manage learned corrections](../manage.md) — View, edit, disable or delete the correction guidance a pipeline has learned.
