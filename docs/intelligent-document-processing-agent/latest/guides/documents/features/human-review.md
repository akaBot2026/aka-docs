---
title: "Human review"
description: "Lets reviewers check, correct, confirm or reject extracted data before results are delivered."
id: human-review
sidebar_label: "Human review"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Human review

Documents that are not auto-approved wait in status To Review. A reviewer opens the Document Review page, sees the original document next to the extracted fields (with confidence scores and low-confidence warnings), edits values, and confirms or rejects the document.

A successful result is delivered to the pipeline webhook only after automatic approval or a Confirm in review. Rejected documents are not delivered.

## Available in these guides

- [Review and confirm extracted data](../how-to/review.md) — Open a document waiting for review, correct the extracted fields, and confirm or reject it.
