---
title: "Crawl web pages as the source"
description: "Configure a web crawl source with a list of URLs and a maximum number of pages."
id: source-web-crawl
sidebar_label: "Crawl web pages as the source"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Crawl web pages as the source

Configure a web crawl source with a list of URLs and a maximum number of pages.

## Steps

1. For the source type, choose **Web crawl**.

   ![Create source dialog with type Web crawl: Name, URLs field and Add URL button, Crawl Type, Crawl Mode, Advanced Settings section; Cancel and Create buttons](/static/img/ai-agent-platform/control-room/knowledge-source-web.webp)
2. Enter the **URLs** (click **Add URL** to add several addresses).
3. Choose the **Crawl Type** (default **Smart**):
   - **Smart**: tries a fast HTTP fetch and switches to a browser automatically if the page relies on JavaScript. Suits
     most websites.
   - **Classic**: HTTP only; fast for static HTML pages such as documentation and blogs.
   - **Advanced**: always uses a browser; for pages with dynamically loaded content (SPA) or that need interaction.
   - **AI Crawl**: in development.
4. Optional: choose the **Crawl Mode**. **Stateless** (default) fetches pages in parallel and is faster;
   **Stateful** fetches them one by one in the same browser session, for pages that depend on a previous step (for example signing in).
5. Optional: open **Advanced Settings** to fine-tune:

   ![Advanced Settings section expanded: Include URL regex, Exclude URL regex, Max Pages 100, Init Script, Max Retries 3, Retry Delay 1000 ms, Timeout 30000 ms, Wait Page Condition](/static/img/ai-agent-platform/control-room/knowledge-source-web-advanced.webp)

   - **Include URL regex** / **Exclude URL regex**: only fetch or skip URLs that match a pattern, one pattern per line.
   - **Max Pages** (default 100): pages beyond this are skipped.
   - **Max Retries** (default 3), **Retry Delay** (default 1000 ms), **Timeout** (default 30000 ms):
     handling for slow or failing pages.
   - **Init Script** (Smart/Advanced only): JavaScript that runs before the page loads, for example to close a cookie popup.
   - **Wait Page Condition** (Smart/Advanced only): wait until the page has the expected element, text or content
     length before fetching its content.

## Failure handling

- "Please enter a URL": at least one URL is needed.

## Used in these guides

- [Add a data source to a knowledge base](add-source.md) — Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl.
