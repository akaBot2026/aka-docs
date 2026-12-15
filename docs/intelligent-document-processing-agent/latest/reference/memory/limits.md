---
title: "Correction memory limits"
description: "Up to 50 fields can be taught per confirmation and each guidance text is limited to 1,500 characters."
id: limits
sidebar_label: "Correction memory limits"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Correction memory limits

**Requirement level:** Note

- Select at most 50 fields to remember when confirming one document.
- Each guidance text can be up to 1,500 characters. Describe how to find the right value, not a fixed value to copy.
- Memory is saved only when you click Confirm and at least one field was actually corrected.
- Very large amounts of guidance per document type are trimmed for each job: the oldest entries are dropped first.
- Disabling or deleting guidance affects new jobs only. Jobs already sent to the AI keep their snapshot.

## Used in these guides

- [Teach the AI while reviewing](../../guides/memory/how-to/teach-during-review.md) — Save per-field guidance from your corrections so future extractions in the pipeline get those fields right.
