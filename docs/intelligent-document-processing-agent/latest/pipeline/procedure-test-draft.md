---
title: "Test a draft pipeline"
description: "Run a sample document against the current draft without publishing it."
sidebar_position: 207
---

:::note Required permissions

`pipeline.manage`

:::

## Steps

1. Open the pipeline and select its draft version.
2. Go to the **Review** step, then open **More Pipeline Actions** (…) and choose **Test Pipeline**. The menu offers it only on the Review step of a draft.

   ![Draft pipeline on the Review step with the More Pipeline Actions menu open and Test Pipeline highlighted (2)](/static/img/scale-xtract/pipeline/test-menu.webp)

3. Wait for "Checking configuration..." to finish. If it reports "Fix the configuration issues before testing.", fix the draft first.

   ![Test Pipeline page with "Configuration is ready to test." highlighted (3), the Test Document picker and the "Test pages: 0/20 used, 20 left" notice highlighted (4), and Run Test highlighted (5)](/static/img/scale-xtract/pipeline/test-page.webp)

4. Under **Test Document**, choose a sample document. Check the test pages left ("Test pages: used/limit used, N left"); the document must not have more pages than are left. See [Pipeline test page allowance](./constraint-test-quota.md).
5. Click **Run Test** and review the **Extraction Result**, including **Signatures and seals** when the draft extracts them. Click **Run Another Test** to try more files.

Test runs never send Pipeline webhooks and are only available for drafts.

## Related

**Rules**

- [Pipeline test page allowance](./constraint-test-quota.md)
