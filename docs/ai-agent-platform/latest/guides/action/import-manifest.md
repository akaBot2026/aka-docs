---
title: "Import actions from a manifest JSON"
description: "Import actions into a Native group from a manifest JSON file."
id: import-manifest
sidebar_label: "Import actions from a manifest JSON"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Import actions from a manifest JSON

Import actions into a Native group from a manifest JSON file.

## Steps

1. Click **Import Action**, then **Choose JSON File**.
2. Review the manifest details: **Name**, **Display Name**, **Version**, **Description**, **Category**.
3. Click **Import**. The system shows "Action created successfully!".

## Failure handling

- "Warning: Category Mismatch": the action's category differs from the group you are importing into; the action may
  not work correctly.
- An action with the same name in the group may be overwritten.

## Used in these guides

- [Add actions to a Native group](add-native-action.md) — Add actions to a Native group, by entering them manually or importing them from a manifest JSON file.
