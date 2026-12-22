---
title: "AkaConnect"
description: "Admins want to receive invoice attachments from Gmail or Outlook mailboxes connected through AkaConnect, without adding the mailbox to the Email source."
id: connect-akaconnect
sidebar_label: AkaConnect
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AkaConnect

Admins want to receive invoice attachments from Gmail or Outlook mailboxes connected through AkaConnect, without adding the mailbox to the Email source.

**When to use:**

- Your company uses AkaConnect and wants invoices in Gmail or Outlook to be automatically added to Invoice Management.
- Admins want to retrieve attachments from connected Gmail or Outlook accounts without adding the mailbox to the Email source.

**Required permission:** admin

AkaConnect is a separate integration product. Autonomous Payment Agent - Payment module opens the AkaConnect connection page in a pop-up window, then retrieves emails at the selected **Sync frequency** (the admin page does not offer Real-time for this source).

## Steps

1. Open **Administration** → **Invoice configuration** → **Incoming invoices**.
2. On the **AkaConnect connection** card, turn on the toggle if it is **Off**, select the **Sync frequency** (Every 5/15/30 minutes or Hourly), **Accepted formats**, **Maximum file size**, and **Check on e-Invoice Portal** if needed, then click **Save changes** at the top of the page.
3. Under **Mail connections**, click **Add connection**. In the **Add connection** dialog, choose the **Receiving unit**:
   - Leave it empty (**All units**): invoices go to **Unallocated** and are assigned to a unit manually; see [Invoice allocation](../invoices/allocate-unit.md).
   - Select one unit: invoices received through it go to that unit automatically.

   Continue. The AkaConnect window opens, and the page displays "Waiting for connection to complete...".
4. In the AkaConnect window (you must be signed in to AkaConnect), create a connection as you would in AkaConnect, using only the Gmail or Outlook connector: enter a name, select an authentication method, sign in to the mailbox that receives invoices, and grant permission, then click **Test and Create**. For details, see Create a connection in AkaConnect (scaleconnect).
5. When AkaConnect reports completion or the window closes, the **Mail connections** list refreshes. The new connection uses the default name Gmail or Outlook and shows its status and last sync time. At the end of the row: the pencil button (**Edit**) opens the **Edit connection** dialog to change the **Connection name**; the eye button (**Open in AkaConnect**, shown only when AkaConnect has been configured for the system) opens the connection in AkaConnect; the trash button (**Remove**) stops invoice retrieval and deletes the connection in AkaConnect as well.

## Troubleshooting

- "Your browser blocked the connection window.": click **Open connection page** or allow pop-up windows.
- "This connection type is not supported. Only Gmail and Outlook are supported.": select Gmail or Outlook again.
- "This connection has already been added.": the mailbox is already in the list.
- "The connection session has expired. Please try again." (sessions are kept for only 10 minutes) or "You canceled the connection.": click **Add connection** again.
- "Unable to connect. Please try again later.": AkaConnect may not have been configured for the system; contact the system operations team.
- The connection shows **Sign-in failed**: reauthorize the connection in AkaConnect (the eye button opens the connection directly); see Reauthorize a connection (scaleconnect).

## Notes

- **[Source scope](overview.md#source-scope)** — Source settings apply to the whole organization; the receiving unit is chosen for each mailbox, connection or account.

## Related

- [Email](connect-mailbox.md) — Connect invoice mailboxes to the Email source and sign in with Google or Microsoft.
- [Source settings](configure.md) — In Administration → Invoice configuration → Incoming invoices, enable/disable each source, configure formats, file size, e-Invoice Portal checks and sync frequency, then click Save changes.
