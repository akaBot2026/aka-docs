---
title: "Import documents automatically from email or other apps"
description: "Connect Gmail, a CRM or another ScaleConnect connector to a pipeline so incoming documents are processed automatically."
id: connect
sidebar_label: "Import documents automatically from email or other apps"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Import documents automatically from email or other apps

**When to use:**

- User wants email attachments or app documents extracted without manual upload

ScaleConnect turns events from connected services into jobs on a pipeline.

## Ways to do this

- [Connect a ScaleConnect connector](how-to/connect.md) — Link a ScaleConnect connector such as Gmail or a CRM to a pipeline so its documents are processed automatically.

## Steps

1. Check that [Pipeline has a published version](../../troubleshooting/pipeline/published.md) (optional).
   Open Settings → Pipelines. The pipeline shows a Published badge or a Published Version number. Unpublished pipelines are not offered in the Upload Document dialog.
   If this requirement is not met: follow [Generate a pipeline from sample documents](../pipeline/how-to/create-with-ai.md) or [Create a pipeline with the wizard](../pipeline/how-to/create-manual.md) or [Create, edit and publish a new version](../pipeline/how-to/update-version.md).
2. [Connect a ScaleConnect connector](how-to/connect.md)
   1. Allow pop-ups for Intelligent Document Processing Agent in your browser.
   2. Open **Settings → Pipelines**, click the pipeline and open the **ScaleConnect** tab.
   3. Click **Connect Service**. A ScaleConnect window opens.

      ![ScaleConnect tab of a pipeline with no connections yet and the Connect Service button highlighted](/static/img/scale-xtract/scaleconnect/scaleconnect-tab.webp)

   4. Complete the connection in the ScaleConnect window. When it shows "Connection established. Closing window...", the window closes.
   5. Back in Intelligent Document Processing Agent, the toast "ScaleConnect connection registered and subscribed." appears and the connection card is listed.

## Troubleshooting

### [Connect a ScaleConnect connector](how-to/connect.md)

- "Popup was blocked by the browser. Please allow popups for this site.": allow pop-ups and try again.
- "Connection was not completed or cancelled.": start again with Connect Service.
- The connection is already linked to another pipeline: disconnect it there first.
