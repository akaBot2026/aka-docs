---
title: "Manage learned corrections"
description: "View, edit, disable or delete the correction guidance a pipeline has learned."
id: manage
sidebar_label: "Manage learned corrections"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Manage learned corrections

**When to use:**

- User wants to see what the AI learned
- A saved guidance makes extraction worse

Each pipeline's Memory Groups tab lists its saved guidance.

## Ways to do this

- [Edit, disable or delete memory entries](how-to/manage-entries.md) — Review the pipeline's saved correction guidance and edit, disable, enable or delete entries.

## Steps

[Edit, disable or delete memory entries](how-to/manage-entries.md)

1. Open **Settings → Pipelines**, click the pipeline and open the **Memory Groups** tab.

   ![Memory Groups tab: (1) the tab, (2) Search Fields or Guidance box; the table lists Field Key, Guidance for Future Extractions, Status and an Actions menu per entry](/static/img/scale-xtract/memory/memory-tab.webp)

2. Find the entry by **Field Key** or guidance text (**Search Fields or Guidance...**).
3. Use the row actions:
   - **Edit** to change the guidance text.
   - **Disable** to stop using it (you can **Enable** it again later).
   - **Delete** to remove it permanently.

Changes apply to new jobs only. Jobs already sent to the AI keep their snapshot.
