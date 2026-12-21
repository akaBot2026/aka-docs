---
title: "Test a draft"
description: "Test runs process a sample document with the draft configuration and never send webhooks. They use a free test allowance (20 pages per 24 hours by default), not the extraction quota."
id: test
sidebar_label: "Test a draft"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Test a draft

Test runs process a sample document with the draft configuration and never send webhooks. They use a free test allowance (20 pages per 24 hours by default), not the extraction quota.

**When to use:**

- User wants to see extraction results before publishing a draft

## Steps

1. Open the pipeline and select its draft version.
2. Go to the **Review** step, then open **More Pipeline Actions** (…) and choose **Test Pipeline**. The menu offers it only on the Review step of a draft.  ![Draft pipeline on the Review step with the More Pipeline Actions menu open and Test Pipeline highlighted (2)](/static/img/scale-xtract/pipeline/test-menu.webp)
3. Wait for "Checking configuration..." to finish. If it reports "Fix the configuration issues before testing.", fix the draft first.  ![Test Pipeline page with "Configuration is ready to test." highlighted (3), the Test Document picker and the "Test pages: 0/20 used, 20 left" notice highlighted (4), and Run Test highlighted (5)](/static/img/scale-xtract/pipeline/test-page.webp)
4. Under **Test Document**, choose a sample document. Check the test pages left ("Test pages: used/limit used, N left"); the document must not have more pages than are left. See [Pipeline test page allowance](#test-quota).
5. Click **Run Test** and review the **Extraction Result**, including **Signatures and seals** when the draft extracts them. Click **Run Another Test** to try more files.

Test runs never send Pipeline webhooks and are only available for drafts.

## Test quota

- Test runs do not use the extraction quota. They share a separate allowance of free pages per company: 20 pages in a 24-hour window by default. Both values are set per deployment.
- The window starts with the first counted test run after the previous window ended. Before that, the Test Pipeline page says "The 24-hour window starts with your first counted test."
- The Test Pipeline page shows "Test pages: used/limit used, N left" and "Resets at …".
- A test cannot start when no pages are left: "All 20 test pages of this 24-hour window are used. Try again after …". It also cannot start when the chosen document has more pages than are left: "This document has N pages; only M test pages are left." The API answers HTTP 429 with the code PIPELINE_TEST_QUOTA_EXCEEDED.
- Pages are counted when a test result arrives. If a result does not fit in what is left, the test run fails.

## Related

- [Create, edit and publish a new version](./update.md) — Create a draft from a published version, change its configuration, and publish it as a new version.
