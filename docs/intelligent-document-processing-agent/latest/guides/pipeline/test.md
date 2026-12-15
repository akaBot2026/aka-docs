---
title: "Test a pipeline before publishing"
description: "Check a draft pipeline's extraction result on a sample document without publishing it."
id: test
sidebar_label: "Test a pipeline before publishing"
sidebar_position: 7
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Test a pipeline before publishing

**When to use:**

- User wants to see extraction results before publishing a draft

Test runs process a sample document with the draft configuration and never send webhooks. They use a free test allowance (20 pages per 24 hours by default), not the extraction quota.

## Ways to do this

- [Test a draft pipeline](how-to/test-draft.md) — Run a sample document against the current draft without publishing it.

## Before you start

- **[Pipeline test page allowance](../../reference/pipeline/test-quota.md)**\
  Pipeline test runs share a free allowance of 20 pages per company in a 24-hour window. A test that needs more pages than are left cannot start.

## Steps

[Test a draft pipeline](how-to/test-draft.md)

1. Open the pipeline and select its draft version.
2. Go to the **Review** step, then open **More Pipeline Actions** (…) and choose **Test Pipeline**. The menu offers it only on the Review step of a draft.

   ![Draft pipeline on the Review step with the More Pipeline Actions menu open and Test Pipeline highlighted (2)](/static/img/scale-xtract/pipeline/test-menu.webp)

3. Wait for "Checking configuration..." to finish. If it reports "Fix the configuration issues before testing.", fix the draft first.

   ![Test Pipeline page with "Configuration is ready to test." highlighted (3), the Test Document picker and the "Test pages: 0/20 used, 20 left" notice highlighted (4), and Run Test highlighted (5)](/static/img/scale-xtract/pipeline/test-page.webp)

4. Under **Test Document**, choose a sample document. Check the test pages left ("Test pages: used/limit used, N left"); the document must not have more pages than are left. See [Pipeline test page allowance](../../reference/pipeline/test-quota.md).
5. Click **Run Test** and review the **Extraction Result**, including **Signatures and seals** when the draft extracts them. Click **Run Another Test** to try more files.

Test runs never send Pipeline webhooks and are only available for drafts.
