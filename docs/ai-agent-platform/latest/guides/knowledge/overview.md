---
title: "Knowledge bases"
description: "Guides for Knowledge bases."
id: overview
sidebar_label: "Overview"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Knowledge bases

Guides for Knowledge bases.

## Create a knowledge base for an agent

Create a knowledge base, load documents and let an agent use it to answer from your company's data.

**When to use:**

- User wants an agent to answer from company documents, policies or FAQs
- User has a set of documents and needs to turn them into data an agent can look up

After creating it, [add data](overview.md) to the knowledge base and
[attach it to an agent](attach-to-agent.md).

- [Create a knowledge base](create.md) — Create a knowledge base with a document-processing pipeline (Parser → Chunker → Transformer → Indexer).

## Add data to a knowledge base

Load documents into a knowledge base by uploading files, from Google Drive or by crawling the web, then sync.

**When to use:**

- User wants to add PDF, Word, Excel… files to a knowledge base
- The documents are on Google Drive or a website and need regular updates
- Documents in the knowledge base failed or are outdated and need to be synced again

Uploading files suits documents that are already on your computer. Google Drive and web crawl sources suit data that
changes and needs to be synced again.

- [Upload documents to a knowledge base](upload-documents.md) — Upload files from your computer to a knowledge base; the system processes them through the pipeline automatically.
- [Add a data source to a knowledge base](add-source.md) — Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl.
- [Sync a knowledge base](sync.md) — Fetch new data from the sources or reprocess all documents of a knowledge base.

## Test a knowledge base's answers

Ask the knowledge base a test question to see whether it finds the right content before an agent uses it.

**When to use:**

- An agent answers incorrectly and the user suspects the knowledge base is missing data
- User has just loaded documents and wants to check the search results

Testing runs a RAG query directly on the knowledge base, without going through an agent.

- [Test a knowledge base's answers](test.md) — Ask the knowledge base a test question and see the answer along with the content it found.

## Let an agent use a knowledge base

Attach a knowledge base to an agent so it answers from the documents in the knowledge base.

**When to use:**

- The knowledge base has documents and the user wants an agent to use it
- User wants to change the knowledge base an agent uses

An agent uses a knowledge base through a Knowledge Base parameter: the Developer declares the parameter in Studio, and
the IT Operator chooses the knowledge base for that parameter in Control Room.

- [Choose a knowledge base for a deployed agent](attach-to-agent.md) — Assign a knowledge base to the agent's Knowledge Base parameter, during deployment or in the Configurations tab.

## Other tasks

- [Add a Knowledge Base parameter to an agent](add-parameter.md) — In Studio, declare a Knowledge Base parameter so whoever deploys the agent can choose its knowledge base.
- [Use a Google Drive folder as the source](source-google-drive.md) — Configure a Google Drive source with a linked Google account and the folder to sync.
- [Crawl web pages as the source](source-web-crawl.md) — Configure a web crawl source with a list of URLs and a maximum number of pages.
