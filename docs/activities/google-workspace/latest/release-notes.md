---
id: release-notes
title: Release Notes
sidebar_label: Release Notes
sidebar_position: 2
description: New features, improvements, and fixes in the Google Workspace activity package.
displayed_sidebar: activitiesSidebar
---

# Release Notes

## v1.0.0

Build date: Nov 30, 2026

- Initial Integration Service package for Gmail, Google Calendar, Google Drive, and Google Sheets.
- Added email and calendar operations, Drive file/folder/permission/label operations, and spreadsheet/sheet/range operations.
- Added expression editors, localized names and validation, and workflow test coverage.
- Drive files transfer in raw chunks instead of base64, and connector inputs are validated against their schemas.
- **Add connection** opens the correct connector pre-authorization page using the Agent tenant and organization unit.

## **How to install activity?**

- In **Studio > Package Manager > Settings > User package sources,** add this repository: https://gitlab.com/api/v4/projects/75840319/packages/nuget/index.json

- Search and install this activity from the list.
