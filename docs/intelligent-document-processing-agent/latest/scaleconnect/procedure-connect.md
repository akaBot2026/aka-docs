---
title: "Connect a ScaleConnect connector"
description: "Link a ScaleConnect connector such as Gmail or a CRM to a pipeline so its documents are processed automatically."
sidebar_position: 200
---

:::note Required permissions

`integration.scaleconnect.manage`

:::

## Before You Start

- [Pipeline has a published version](../pipeline/state-published.md) (optional)

## Steps

1. Allow pop-ups for Intelligent Document Processing Agent in your browser.
2. Open **Settings → Pipelines**, click the pipeline and open the **ScaleConnect** tab.
3. Click **Connect Service**. A ScaleConnect window opens.

   ![ScaleConnect tab of a pipeline with no connections yet and the Connect Service button highlighted](/static/img/scale-xtract/scaleconnect/scaleconnect-tab.webp)

4. Complete the connection in the ScaleConnect window. When it shows "Connection established. Closing window...", the window closes.
5. Back in Intelligent Document Processing Agent, the toast "ScaleConnect connection registered and subscribed." appears and the connection card is listed.

## Failure handling

- "Popup was blocked by the browser. Please allow popups for this site.": allow pop-ups and try again.
- "Connection was not completed or cancelled.": start again with Connect Service.
- The connection is already linked to another pipeline: disconnect it there first.

## Related

**Uses**

- [ScaleConnect connectors](./capability-connectors.md)

**Result**

- [Connector is connected to the pipeline](./state-connected.md)
