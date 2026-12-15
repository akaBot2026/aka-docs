---
title: "Extraction quota"
description: "Jobs run only while the company's plan is in force with pages and storage left. Each processed page uses one unit, plus one per page with signatures or stamps."
sidebar_position: 400
---

- Quota is counted in pages: every extracted page uses 1 unit. With Extract Signatures and Stamps on, each page with a signature or stamp uses 1 extra unit.
- New jobs are rejected (HTTP 403) unless the quota is active: QUOTA_NOT_CONFIGURED, QUOTA_EXCEEDED ("Extraction quota exceeded"), QUOTA_EXPIRED, QUOTA_LICENSE_INACTIVE ("The company has no Intelligent Document Processing Agent license in force: renew it in the ScaleX portal").
- Uploads are rejected with QUOTA_STORAGE_EXCEEDED when the plan's data storage is full or the file does not fit: "Data storage is full (…): delete documents or upgrade the plan".
- If the quota runs out while a job is processing, the job fails with "Extraction quota exceeded" or "Extraction quota expired".
- Pages, storage, retention and expiry come from the company's Intelligent Document Processing Agent license in ScaleX, not from Intelligent Document Processing Agent settings.
