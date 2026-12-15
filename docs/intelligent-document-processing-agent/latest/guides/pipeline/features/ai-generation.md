---
title: "AI pipeline generation"
description: "Drafts a pipeline's classification and extraction prompts and JSON Schemas from sample documents using the AI model you choose."
id: ai-generation
sidebar_label: "AI pipeline generation"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# AI pipeline generation

Create Pipeline → Create Auto lets the AI model read sample documents and draft the Classification and Extraction Mapping prompts and JSON Schemas. You review and edit the result before saving it.

Limits:

- Sample Documents must be non-empty PDF, PNG, JPG or XML files with a combined size below 25 MB.
- The combined page count must not exceed the limit shown on the form ("Total page limit across all Sample Documents"). Each image or XML file counts as one page. The limit is configured per environment. PDF pages are counted before generation starts: "The Sample Documents have N pages in total, more than the limit of M. Remove a file or choose shorter ones."
- All samples are deleted from storage after generation, including failed generations.
- Generation can take a few minutes.

## Available in these guides

- [Generate a pipeline from sample documents](../how-to/create-with-ai.md) — Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish.
