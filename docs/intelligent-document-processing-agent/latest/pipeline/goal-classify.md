---
title: "Classify documents by type"
description: "Define document types in a pipeline, choose whether to split a file into several documents, and configure extraction for each type."
sidebar_position: 100
---

Under **Classification**, define the types the pipeline handles. With classification off, a single-type pipeline extracts the entire file as that type.

- Turn on **One file can contain several documents** to extract multiple recognised documents from one file. With it off, only the first matching document is extracted, including its pages.
- Under **Pages that match no type**, choose **Send to Human Review** or **Skip these pages**. Unrecognised pages are not extracted in either case.
- The wizard generates the classification prompt and schema from the document types. If you edit them under **Advanced settings: prompt & JSON schema**, later type changes do not update them. Use **Regenerate from document types** to resume automatic updates; this replaces your custom prompt and schema.

## How To

- [Create, edit and publish a new version](./procedure-update-version.md)
- [Create a pipeline with the wizard](./procedure-create-manual.md)
