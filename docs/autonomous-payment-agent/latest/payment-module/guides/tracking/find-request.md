---
title: "Request tracking"
description: "Users want to find a request and check its approval progress."
id: find-request
sidebar_label: Tracking
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Request tracking

Users want to find a request and check its approval progress.

**When to use:**

- Users want to know what stage their submitted request has reached.
- Users want to look up a request they created.
- Users want to track the progress of a request they didn't create.
- Users want to receive updates about a request.

**On this page:**

- [Find a request](#find-a-request)
- [Follow a request](#follow-a-request)

## Find a request

Open My Requests and use tabs, search, and filters, or use global search with Ctrl+K.

Look up requests you created by keyword, type, or date.

### Steps

1. In the sidebar, open **Payment Requests** → **My Requests** (1) (the requests you created).

   ![My Requests page: (1) My Requests in the sidebar, (2) All tab, (3) Search field next to the filters Past 30 days, All types, All statuses](/static/img/find-request-list-payment-module.webp)

2. Select the **In Progress**, **All** (2), or **Unreimbursed** tab (advances that haven't been reimbursed, showing the advanced, reimbursed, and remaining amounts).

3. Enter a search term in the **Search** field (3), or use the time filters (the **All** tab defaults to "Past 30 days"; the **In Progress** tab defaults to "Any time"), **All types**, and, on the **All** tab, **All statuses**.

4. Alternatively, click the search icon at the top of the page (Ctrl+K) and enter a keyword. Results include the "Requests" and "Your tasks" groups. Enter # followed by an ID to find requests that ended more than 365 days ago.

5. Click a result to open the request details (Progress, Documents, Discussion, History). To view requests from your unit, open **Payment Requests** → **Tracking** (the "Tracking" page) → the **Unit** tab. The **Mentioned** tab lists requests where someone mentioned you.

## Follow a request

Users want to receive updates and quickly find a request that isn't theirs.

Add the request to the Watching list.

### Steps

1. Open the details page for a submitted request (draft requests cannot be followed).
2. Click **Follow** in the upper-right corner (next to **Share**); the button changes to **Unfollow** when you’re following the request.
3. View the list under **Payment Requests** → **Following** (the "Following" page, **Following** tab; filter by time, type, and status).

## Request visibility

Administrators, operators, creators, assignees, approvers, watchers, people in the relevant organizational-unit tree, and people the request is shared with can view it; others cannot.

Viewing rules: administrators or operators; the creator; anyone currently or previously assigned to an approval step, or a watcher; anyone whose organizational unit is in the request's approval or cost-bearing unit tree (not applicable to drafts); and anyone the request is shared with. Others cannot open the request (403 error).
