---
title: "Connect a ScaleConnect connector"
description: "Link a ScaleConnect connector such as Gmail or a CRM to a pipeline so its documents are processed automatically."
id: connect
sidebar_label: "Connect a ScaleConnect connector"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Connect a ScaleConnect connector

**Required permissions:** `integration.scaleconnect.manage`

## Steps

1. Allow pop-ups for Intelligent Document Processing Agent in your browser.
2. Open **Settings → Pipelines**, click the pipeline and open the **ScaleConnect** tab.
3. Click **Connect Service**. A ScaleConnect window opens.

   ![ScaleConnect tab of a pipeline with no connections yet and the Connect Service button highlighted](/static/img/scale-xtract/scaleconnect/scaleconnect-tab.webp)

4. Complete the connection in the ScaleConnect window. When it shows "Connection established. Closing window...", the window closes.
5. Back in Intelligent Document Processing Agent, the toast "ScaleConnect connection registered and subscribed." appears and the connection card is listed.

## Troubleshooting

- "Popup was blocked by the browser. Please allow popups for this site.": allow pop-ups and try again.
- "Connection was not completed or cancelled.": start again with Connect Service.
- The connection is already linked to another pipeline: disconnect it there first.

## Prerequisites to check

- [Pipeline has a published version](../../../troubleshooting/pipeline/published.md) — The pipeline has at least one published version, so documents can be uploaded to it. (optional)

## Features used

- [ScaleConnect connectors](../features/connectors.md) — Links external connectors such as Gmail or a CRM to a pipeline so their incoming documents become extraction jobs automatically.

## Result

- [Connector is connected to the pipeline](../../../troubleshooting/scaleconnect/connected.md) — The pipeline's ScaleConnect tab shows an Active connection for the connector.

## Used in these guides

- [Import documents automatically from email or other apps](../connect.md) — Connect Gmail, a CRM or another ScaleConnect connector to a pipeline so incoming documents are processed automatically.
