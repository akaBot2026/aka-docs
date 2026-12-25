---
id: google-workspace-connectors
title: "Google Workspace connectors"
sidebar_label: "Google Workspace connectors"
sidebar_position: 4
description: "Google permissions and activities for the Gmail, Calendar, Drive, Sheets and Docs connectors."
displayed_sidebar: cloudSidebar
---

# Google Workspace connectors

Integration Service is the integration platform of Akabot Cloud. It connects
Akabot robots and automations to other applications through ready-made
connectors. This page covers the Google Workspace connectors: what they do,
which Google permissions (OAuth scopes) they request, and why.

## How permissions work

Integration Service follows the principle of least privilege:

- **Each connector asks only for what its features need.** A Gmail connection
  does not get access to Drive files unless you turn on the feature that
  attaches Drive files to emails.
- **You choose optional permissions when you connect.** On the **Create
  Connection** page, required scopes are listed and locked; optional scopes are
  check boxes. Google then shows the same scopes on its consent screen.
- **An activity fails with a clear message if its permission is missing.** It
  never asks for more access in the background. To add a permission later,
  create the connection again and select it.
- **Each connection belongs to one Google account.** Robots and automations act
  only on that account's data, and only when a workflow that your company
  built runs an activity or a trigger.

Every Google connection also requests `openid` and `email`, to show which
Google account the connection belongs to.

## Connection types

| Type | Who owns the OAuth app | Consent screen | Scopes |
|---|---|---|---|
| **OAuth 2.0 Authorization Code** (default) | Akabot | The account's user sees Akabot's consent screen | Required scopes, plus the optional scopes you select |
| **Bring Your Own OAuth 2.0** | Your company, in your own Google Cloud project | The account's user sees your company's consent screen | Same choice as the default type; your app must allow them |
| **Google service account** | Your company | None; a Workspace administrator grants access for the whole domain | The scopes listed under [Google service accounts](#google-service-accounts) |

## Minimum scopes by feature

The required scopes are enough to create a connection. Add an optional scope
only for the features that need it.

| Connector | Feature | Minimum scopes |
|---|---|---|
| Gmail | Read, send, organize and delete email; email triggers | `https://mail.google.com/` |
| Gmail | Automatic replies | adds `gmail.settings.basic` |
| Gmail | Calendar events and calendar triggers | adds `calendar.events` and `calendar.calendarlist.readonly` |
| Gmail | Attach Google Drive files to emails | adds `drive.readonly` |
| Google Drive | Files, folders, sharing, file labels; Drive triggers | `drive` |
| Google Drive | Get Drive Labels | adds `drive.labels.readonly` |
| Google Sheets | Read and change spreadsheets; list them; all triggers | `spreadsheets` and `drive.metadata.readonly` |
| Google Sheets | Create Spreadsheet | adds `drive.file`, or `drive` to create it in a folder you choose |
| Google Docs | Create, read and edit documents | `documents` |
| Google Docs | List Documents and the document picker | adds `drive.metadata.readonly` |
| Google Docs | Export, copy or trash documents the app created | adds `drive.file` |
| Google Docs | Work in your own folders or with documents the app did not create | adds `drive` |

Scope names in this table drop the `https://www.googleapis.com/auth/` prefix.

## Gmail and Google Calendar

One Gmail connection covers both the mailbox and the calendar of the same
account.

| Scope | Required | Used by | Why a narrower scope is not enough |
|---|---|---|---|
| `https://mail.google.com/` | Yes | Every email activity and trigger (listed below) | **Delete Email** deletes a message permanently, which Google allows only with this scope. `gmail.modify` can only move messages to the trash. |
| `https://www.googleapis.com/auth/calendar.events` | Optional | Calendar event activities and triggers | Already the narrowest scope that can create, change and delete events. |
| `https://www.googleapis.com/auth/calendar.calendarlist.readonly` | Optional | **Get Calendars**, and the calendar picker | Read-only list of the calendars the account can see. |
| `https://www.googleapis.com/auth/gmail.settings.basic` | Optional | **Turn On Automatic Replies**, **Turn Off Automatic Replies** | The Gmail vacation responder can be changed only with this scope. |
| `https://www.googleapis.com/auth/drive.readonly` | Optional, off by default | Attaching Google Drive files to **Send Email**, **Reply to Email**, **Forward Email** and **Create Draft** | The robot attaches a Drive file by its ID, which usually comes from an earlier workflow step, not from a person picking the file. Read-only access is enough; the connector never changes Drive files. |

**Email activities:** Send Email, Reply to Email, Forward Email, Create Draft,
Get Email List, List all emails, Get Email by ID, Get Email Thread, Get Newest
Email, Download Email, List Email Attachments, Download Email Attachment by ID,
Download Email Attachment by Name, Mark Email as Read or Unread, Move Email,
Archive Email, Delete Email (to the trash or permanently), Get Gmail Labels,
Get Single Gmail Label, Apply Gmail Labels, Remove Gmail Labels, and Gmail HTTP
Request (calls a Gmail API endpoint that has no dedicated activity).

**Email triggers:** Email Received, Email Sent, Email Moved to Trash, New record
created, Existing record updated (labels changed), Existing record deleted.

**Calendar activities:** Get Calendars, Get Event List, Get Event by ID, Create
Event, Update Event, Delete Event, Forward Event, Respond to Event Invitation.

**Calendar triggers:** Calendar Event Created, Calendar Event Received,
Calendar Event Updated, Calendar Event Replied.

## Google Drive

| Scope | Required | Used by | Why a narrower scope is not enough |
|---|---|---|---|
| `https://www.googleapis.com/auth/drive` | Yes | Every Drive activity and trigger except Get Drive Labels | Robots work on files and folders that already exist in your Drive, found by ID, path or search, not only on files that Akabot created. `drive.file` sees only files the app created or that a person opened with the Google file picker, which an unattended robot cannot use. |
| `https://www.googleapis.com/auth/drive.labels.readonly` | Optional | **Get Drive Labels** | Read-only list of label definitions. Already the narrowest scope. |

**Activities:** Get File or Folder, Get File or Folder List, Create Folder,
Copy File, Move File or Folder, Move to Trash, Restore from Trash, Delete File
or Folder (permanently), Start File Upload, Start File Download, Get
Permissions, Share File or Folder, Update Permission, Delete Permission, Get
Drive Labels, Get File Labels, Apply File Labels, Clear File Label Fields,
Remove File Labels.

**Triggers:** File Created, File Updated, File Moved to Trash, Folder Created,
Folder Moved to Trash, New Record Created, Existing Record Updated, Existing
Record Deleted.

## Google Sheets

| Scope | Required | Used by | Why a narrower scope is not enough |
|---|---|---|---|
| `https://www.googleapis.com/auth/spreadsheets` | Yes | Every activity that reads or changes cells and sheets, and the sheet triggers | Robots read and write spreadsheets that people already use, opened by ID from an earlier step. `drive.file` cannot open spreadsheets that Akabot did not create. |
| `https://www.googleapis.com/auth/drive.metadata.readonly` | Yes | **List Spreadsheets**, the spreadsheet picker, and the Spreadsheet Created, Spreadsheet Updated and Spreadsheet Moved to Trash triggers | Reads file names and change times only, never file content. It is the narrowest scope that can list spreadsheets the app did not create. |
| `https://www.googleapis.com/auth/drive.file` | Optional, on by default | **Create Spreadsheet**, and **Delete Spreadsheet** for spreadsheets the app created | Access only to files the app creates. |
| `https://www.googleapis.com/auth/drive` | Optional, off by default | **Create Spreadsheet** in a folder you choose, and deleting spreadsheets the app did not create | Placing a file in an existing folder needs access to that folder, which `drive.file` does not give. |

**Activities:** Create Spreadsheet, Get Spreadsheet, List Spreadsheets, Delete
Spreadsheet, Add Sheet, Rename Sheet, Delete Sheet, Read Cell, Read Range, Get
Values, Write Cell, Write Row, Write Column, Write Range, Update Values, Append
Row, Insert Rows or Columns, Delete Rows, Delete Column, Delete Range, Auto
Fill, Copy and Paste Range, Format Cells, Batch Update Spreadsheet.

**Triggers:** Cell in Sheet Updated, Row Added to Bottom of Sheet, Sheet
Created, Spreadsheet Created, Spreadsheet Updated, Spreadsheet Moved to Trash.

## Google Docs

| Scope | Required | Used by | Why a narrower scope is not enough |
|---|---|---|---|
| `https://www.googleapis.com/auth/documents` | Yes | Every activity that creates, reads or edits document content | Robots fill in and update documents that already exist, such as templates and reports. |
| `https://www.googleapis.com/auth/drive.file` | Optional, on by default | **Export Document**, **Copy Document**, **Move Document to Trash** for documents the app created | Access only to files the app creates. |
| `https://www.googleapis.com/auth/drive.metadata.readonly` | Optional, on by default | **List Documents** and the document picker | Reads file names only, never content. |
| `https://www.googleapis.com/auth/drive` | Optional, off by default | Creating documents in a folder you choose, and copying, exporting or trashing documents the app did not create | `drive.file` gives no access to existing folders or to files the app did not create. |

**Activities:** Create Document, Get Document, List Documents, Copy Document,
Export Document, Move Document to Trash, Append Text, Insert Text, Replace
Text, Delete Text, Format Text, Set Paragraph Style, Insert Table, Insert
Image, Insert Page Break, Batch Update Document.

## Bring your own OAuth app

Use your own Google Cloud OAuth app when your company wants its own name on the
consent screen, or wants to control which scopes are allowed.

1. In the [Google Cloud console](https://console.cloud.google.com/), create a
   project, or choose an existing one.
2. Under **APIs & Services → Library**, enable the APIs of the connectors you
   use:

   | Connector | APIs |
   |---|---|
   | Gmail | Gmail API, Google Calendar API, plus Google Drive API to attach Drive files |
   | Google Drive | Google Drive API, Drive Labels API |
   | Google Sheets | Google Sheets API, Google Drive API |
   | Google Docs | Google Docs API, Google Drive API |

3. Set up **Google Auth Platform**:
   - **Audience:** choose **Internal** to allow only accounts in your
     Workspace organization.
   - **Data Access:** add the scopes from the tables above that you plan to
     select.
4. Under **Clients**, create an OAuth client of type **Web application**. In
   **Authorized redirect URIs**, paste the **Callback / Authorized Redirect
   URI** shown on the Integration Service **Create Connection** page when you
   choose **Bring Your Own OAuth 2.0**.
5. In Integration Service, create the connection with **Bring Your Own OAuth
   2.0**. Enter the **Client ID** and **Client Secret**, select the optional
   scopes, then sign in with Google.

If your app is **External** and requests sensitive or restricted scopes, Google
may require you to verify it before people outside your organization can use
it.

## Google service accounts

Google Workspace administrators can connect with a service account and
domain-wide delegation instead of signing in. No Google consent screen is shown.
In the Google Admin console, the administrator allows the service account to use
these scopes:

| Connector | Scopes to allow |
|---|---|
| Gmail | `https://mail.google.com/`, `https://www.googleapis.com/auth/calendar`; add `gmail.settings.basic` and `drive.readonly` to use automatic replies and Drive attachments |
| Google Drive | `https://www.googleapis.com/auth/drive`, `https://www.googleapis.com/auth/drive.labels.readonly` |
| Google Sheets | `https://www.googleapis.com/auth/spreadsheets`, `https://www.googleapis.com/auth/drive.metadata.readonly`; add `drive` to create spreadsheets in folders |
| Google Docs | `https://www.googleapis.com/auth/documents`, `https://www.googleapis.com/auth/drive.file`; add `drive.metadata.readonly` for List Documents and `drive` for your own folders |

Domain-wide delegation lets a service account act as any user in the domain. In
**Other mailboxes**, list only the mailboxes a Gmail connection may act on.

## Refresh tokens

Integration Service stores the refresh token that Google returns, encrypted,
and uses it to get new access tokens. Google stops accepting a refresh token
when, for example:

- the user removes the app's access in their Google account;
- the token has not been used for six months;
- the user changes their Google password, and the token includes Gmail scopes;
- the account has more than 100 refresh tokens for the same OAuth client, in
  which case the oldest one stops working;
- your own OAuth app is **External** with publishing status **Testing**, in
  which case tokens expire after seven days.

When this happens, activities and triggers on the connection fail with an error
from Google. Use **Reconnect** on the connection, or create it again.

## How Akabot handles Google user data

The use and transfer of information received from Google APIs to any other app
will adhere to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

The [Google User Data Privacy Notice](../../../../legal/latest/google-workspace/google-user-data-privacy-notice.md) explains what data
connections access, how Akabot uses, stores and shares it, and how to ask for
it to be deleted.

## Remove access

- **Delete the connection** in Integration Service. This removes its stored
  credentials. See [Connections](./connections.md).
- **Revoke access in your Google account** at
  [myaccount.google.com/connections](https://myaccount.google.com/connections).

## Related topics

- [Connectors](./connectors.md)
- [Connections](./connections.md)
- [Triggers](./triggers.md)
- [Google User Data Privacy Notice](../../../../legal/latest/google-workspace/google-user-data-privacy-notice.md)
