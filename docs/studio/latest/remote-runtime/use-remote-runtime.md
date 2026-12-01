---
id: use-remote-runtime
title: Use Remote Runtime
sidebar_label: Use Remote Runtime
sidebar_position: 2
description: Connect Studio to a Remote Desktop or Citrix session, indicate remote targets, validate selectors, and troubleshoot the connection.
displayed_sidebar: studioSidebar
---

# Use Remote Runtime

## Before you begin

- Install the Remote Desktop or Citrix client extension on the Studio computer.
- Install Remote Runtime on the remote host or Citrix VDA.
- Sign out and open a new Remote Desktop or Citrix session after installation.
- Open the target application inside that session. For web automation, open Chrome or Edge inside the remote session and confirm that the Akabot extension is enabled.

## Indicate a remote element

1. In Studio, add **Use Application/Browser** or another UI Automation activity.
2. Select **Indicate on screen**.
3. Move the pointer into the Remote Desktop or Citrix window. Studio detects the remote session and connects to Remote Runtime.
4. Select the target element. Press **F9** to switch hover selection on or off when menus or hover-only controls must remain open.
5. In **Selection Options**, choose the UI framework, add anchors if needed, and select **Validate**.
6. Save the target. For browser targets, Studio also records the remote browser URL when the activity supports it.

The target is stored as a remote selector. At runtime, the same client extension sends the request to the runtime in the active remote session.

## Use UI Explorer

Open **UI Explorer** from Studio or from the selector dialog to inspect the remote element tree. You can edit the selector, validate it, and highlight the matching element in the remote session. Prefer stable attributes and add an anchor when several controls have similar selectors.

## Run the workflow

Keep the Remote Desktop or Citrix session connected while testing from Studio. For unattended execution, configure the Agent session according to your environment and make sure the remote session can be created before the first remote activity runs.

**Use Application/Browser** can open or attach to a remote application or browser tab. When its close option is enabled, it closes the remote window or tab and terminates the application if it remains open after the close timeout.

## Troubleshoot

| Symptom | Check |
|---|---|
| Studio does not recognize the remote window | Confirm that the matching client extension is installed under **Options > Extensions**, then reconnect the session. |
| Remote Runtime is not available | Run `AkaBot.RemoteRuntime.Setup.exe runtime validate` as described in the installation guide. |
| Chrome or Edge targets cannot be indicated | Validate the browser extension on the remote host and restart the browser. |
| Citrix connection is rejected | Confirm that the Citrix policy allows the `AKABOT` virtual channel and that Citrix Workspace is installed on the client. |
| Highlight is offset | Reconnect after changing display scaling; use a supported client scaling/smart-sizing configuration. |
| Selector validates locally but not remotely | Re-indicate the target inside the remote window and inspect it in UI Explorer; do not reuse a local selector for a remote element. |

See the setup logs and Remote Runtime rolling logs for registration or connection errors.
