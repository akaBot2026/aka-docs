---
id: overview
title: About Remote Runtime
sidebar_label: About Remote Runtime
sidebar_position: 1
description: Understand the Akabot Remote Runtime architecture, supported session types, and required components.
displayed_sidebar: studioSidebar
---

# About Akabot Remote Runtime

Akabot Remote Runtime lets a workflow designed or run on one Windows computer automate applications inside a **Microsoft Remote Desktop** or **Citrix** session.

## Architecture

| Component | Install on | Purpose |
|---|---|---|
| Remote Desktop or Citrix client extension | The computer that runs Studio or Agent and opens the remote session | Carries indication and automation requests into the session. |
| Remote Runtime | The Remote Desktop host or Citrix VDA | Finds and automates applications in the user's remote session. |
| Browser extension | The remote host or VDA | Enables Chrome and Edge automation inside the session. |

Both sides are required. Installing Remote Runtime on the remote host does not install the client extension on the Studio/Agent computer.

## Supported targets

Remote Runtime 3.3 supports Windows UIA and MSAA applications, Internet Explorer, Chrome, and Edge. It supports indicating elements, editing selectors, validating and highlighting targets, and running UI automation activities.

## Install the components

1. On the Studio or Agent computer, install the client extensions. See [Install Akabot Platform from the command line](../installation/install-akabot-platform-from-command-line.md#remote-desktop-and-citrix-extensions-remoteext).
2. On every Remote Desktop host or Citrix VDA, install Remote Runtime. See [Install Remote Runtime from the command line](../installation/install-remote-runtime-from-command-line.md).
3. For Citrix 7 2109 or later, make sure the `AKABOT` virtual channel is allowed by the applicable Citrix policy.
4. Open a new remote session after installation, then follow [Use Remote Runtime](./use-remote-runtime.md).

## Security and operations

- The client and server communicate through the Akabot Remote Desktop or Citrix virtual channel.
- Browser policy mode installs the extension for all users. Offline policy mode is limited to domain-joined or MDM-enrolled computers.
- Runtime logs are stored under the Akabot Remote Runtime installation/data locations and roll automatically. Administrators can configure the server log level through the Remote Runtime HKLM setting.
- Keep the Platform client extensions and Remote Runtime on the same release line when possible.
