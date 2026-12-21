---
title: "Connect a connector"
description: "ScaleConnect turns events from connected services into jobs on a pipeline."
id: connect
sidebar_label: "Connect a connector"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Connect a connector

ScaleConnect turns events from connected services into jobs on a pipeline.

**When to use:**

- User wants email attachments or app documents extracted without manual upload

## Before you start

- **[Pipeline has a published version](../pipeline/create.md#result)** — The pipeline has at least one published version, so documents can be uploaded to it. (optional)

## Steps

1. Allow pop-ups for Intelligent Document Processing Agent in your browser.
2. Open **Settings → Pipelines**, click the pipeline and open the **ScaleConnect** tab.
3. Click **Connect Service**. A ScaleConnect window opens.  ![ScaleConnect tab of a pipeline with no connections yet and the Connect Service button highlighted](/static/img/scale-xtract/scaleconnect/scaleconnect-tab.webp)
4. Complete the connection in the ScaleConnect window. When it shows "Connection established. Closing window...", the window closes.
5. Back in Intelligent Document Processing Agent, the toast "ScaleConnect connection registered and subscribed." appears and the connection card is listed.

## Result

**Connector is connected to the pipeline** — **Check:** Open the pipeline's ScaleConnect tab and check that the connection card is listed and Active.

## Troubleshooting

- "Popup was blocked by the browser. Please allow popups for this site.": allow pop-ups and try again.
- "Connection was not completed or cancelled.": start again with Connect Service.
- The connection is already linked to another pipeline: disconnect it there first.

## Available connectors

Each pipeline has a **ScaleConnect** tab. A connection subscribes the pipeline to a ScaleConnect connector. Events and attachments from that connector are turned into jobs on the pipeline.

- A connection can belong to only one pipeline.
- Connection statuses: Pending, Active, Failed, Disconnecting, Disconnected.
- Each connection card shows its Connection ID, Subscription ID, Last Event and Connected At.
