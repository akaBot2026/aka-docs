---
title: "Pipeline test page allowance"
description: "Pipeline test runs share a free allowance of 20 pages per company in a 24-hour window. A test that needs more pages than are left cannot start."
id: test-quota
sidebar_label: "Pipeline test page allowance"
sidebar_position: 5
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Pipeline test page allowance

**Requirement level:** Required

- Test runs do not use the extraction quota. They share a separate allowance of free pages per company: 20 pages in a 24-hour window by default. Both values are set per deployment.
- The window starts with the first counted test run after the previous window ended. Before that, the Test Pipeline page says "The 24-hour window starts with your first counted test."
- The Test Pipeline page shows "Test pages: used/limit used, N left" and "Resets at …".
- A test cannot start when no pages are left: "All 20 test pages of this 24-hour window are used. Try again after …". It also cannot start when the chosen document has more pages than are left: "This document has N pages; only M test pages are left." The API answers HTTP 429 with the code PIPELINE_TEST_QUOTA_EXCEEDED.
- Pages are counted when a test result arrives. If a result does not fit in what is left, the test run fails.

## Used in these guides

- [Test a draft pipeline](../../guides/pipeline/how-to/test-draft.md) — Run a sample document against the current draft without publishing it.
