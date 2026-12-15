---
title: "Data retention policy"
description: "Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline."
sidebar_position: 401
---

- Data retention is set by the company's plan (the Intelligent Document Processing Agent license in ScaleX), not per pipeline. Every pipeline uses the same number of days.
- See the current value under **Data retention** on **Settings → Plan & Usage**. Pipelines no longer have a Data Retention setting.
- The countdown starts when a job finishes (Completed, Failed, Cancelled, Timed Out or Upload Failed). After that, the job's documents, extracted fields, signature and seal images and execution data are permanently deleted and cannot be recovered.
- To keep data longer, ask the company's ScaleX administrator to change the plan (**Change plan** on Plan & Usage, when shown).
- Export or download anything you need to keep before the retention period ends.
