---
title: "Dashboard date range limits"
description: "Dashboard ranges can span up to 31 days when grouped by hour and up to 366 days when grouped by day or month."
id: dashboard-range
sidebar_label: "Dashboard date range limits"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Dashboard date range limits

**Requirement level:** Note

- Group by Hour: up to 31 days. Group by Day or Month: up to 12 months (366 days). Otherwise: "Choose a valid range: up to 31 days for Hour, or 12 months (366 days) for Day/Month."
- The Date Range runs from its start day to its end day, and the end day is included.
- Statistics are updated in the background and can lag slightly behind the live document list. History before tracking started is not available.
- Review Pending always shows the current backlog and ignores the date range.

## Used in these guides

- [View processing metrics](../../guides/monitoring/how-to/view-dashboard.md) — Open the dashboard to see imported, pending, processed documents, processing time and quota usage for a date range.
