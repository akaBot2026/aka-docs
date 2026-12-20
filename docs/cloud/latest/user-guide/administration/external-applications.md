---
id: external-applications
title: "External applications"
sidebar_label: "External applications"
sidebar_position: 8
description: "Register a third-party system that uses OAuth 2.0 client credentials in one organizational unit."
displayed_sidebar: cloudSidebar
---

# External applications

An external application is a third-party system that uses OAuth 2.0 client credentials in one organizational unit. Register an external application so that the system can get access tokens for that unit.

## Register an external application

1. In the scope selector, select the organizational unit. For more information, see [Change the organizational unit (scope)](../getting-started/change-organizational-unit.md).
2. In **Administration**, click **External applications** ①.
3. Click **Register external application** ②.

   ![External applications page with the Register external application button](/static/img/cloud/user-guide/2-8-external-apps.webp)

4. In the **Register external application** dialog, enter the following information:

   | Field | Description |
   | --- | --- |
   | **Name** ① (required) | The name of the application, for example **SAP ERP Connector**. |
   | **Organizational unit** ② | Check that the unit is the one you want. Tokens of this application work only in this unit. |
   | **Access token lifespan** ③ (required) | How long each OAuth 2.0 access token is valid. Select a value from the list. After this time, the integration must request a new token. |
   | **Allowed CIDRs** ④ | Optional. The IPv4 or IPv6 CIDR ranges that can use the tokens of this application. Separate the ranges with commas, for example `203.0.113.0/24, 198.51.100.10/32`. |
   | **Description** ⑤ | Optional. A description of the application, for example **Starts invoice jobs from SAP**. |

5. Click **Save** ⑥.

   ![Register external application dialog with name, organizational unit, token lifespan, allowed CIDRs and description](/static/img/cloud/user-guide/2-8-register-app.webp)

To find an application in the list, type its name in **Search**.
