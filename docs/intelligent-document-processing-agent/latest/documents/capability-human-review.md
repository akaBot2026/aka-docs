---
title: "Human review"
description: "Lets reviewers check, correct, confirm or reject extracted data before results are delivered."
sidebar_position: 300
---

:::note Required permissions

`jobs.review`

:::

Documents that are not auto-approved wait in status To Review. A reviewer opens the Document Review page, sees the original document next to the extracted fields (with confidence scores and low-confidence warnings), edits values, and confirms or rejects the document.

A successful result is delivered to the pipeline webhook only after automatic approval or a Confirm in review. Rejected documents are not delivered.

## Related

**Rules**

- [Review claim and decision rules](./constraint-review-rules.md)
