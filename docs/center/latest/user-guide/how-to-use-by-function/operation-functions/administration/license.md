---
id: license
title: "License"
sidebar_label: "License"
sidebar_position: 5
description: "License documentation."
displayed_sidebar: centerSidebar
---
# License

Agent/Studio license is accessible on Organization Unit based on the License page in the Center. This allows you to accelerate deployment and manage activation from a single place. With the press of a button, you may activate, renew, or cancel licenses. You may also track license usage throughout the year.

After selecting the **License** tab, the system displays the following page:

![License page on Center](/static/img/center-license-overview.png)

* [Add license](/docs/center/latest/installation/license-activation.md)

* [Renew license](/docs/center/latest/installation/license-renewal.md)

* [Deactivate Studio and Agent license on Center](#deactivate-studio-and-agent-license-on-center)

## Deactivate Studio and Agent license on Center

Use this function to release the license of an akaBot Studio or akaBot Agent that was activated through your akaBot Center. The released license returns to the pool of remaining licenses, so you can activate it on another machine.

You can deactivate the license directly on Center. You do not need to access the Studio or Agent machine.

### Before you start

* Your account must have permission to access **Administration** > **License**.
* The Studio or Agent must be in the **Active** status in the **Activated Agents** list.

### Steps

1. On the left menu, select **Administration**.

2. Select the **License** tab.

   The **License** page shows the license summary of the Organization Unit, including **Total Licensed Agents**, **Total Licensed Studios**, **License key**, **Center URL**, and **Expires on**.

3. Click the arrow (**>**) next to **Network License** to expand it.

   The **Activated Agents** list appears and shows the details of each activated Studio and Agent.

4. In the **Activated Agents** section, find the Studio or Agent that you want to deactivate.

   You can use the **Search** box to find it by name. The **Component** column shows whether the row is a **Studio** or an **Agent**. The **Machine Name** and **User Name** columns show which machine and user the license is activated on.

5. In the **Action** column of that row, click the red deactivate icon (a circle with a diagonal line).

   ![Activated Agents list on Center](/static/img/center-license-activated-agents.png)

6. In the **Confirm deactivate operation** dialog, read the message "Are you sure you want to deactivate this component?" and click **Deactivate**. To keep the license active, click **Cancel**.

   ![Confirm deactivate operation dialog](/static/img/center-license-confirm-deactivate.png)

After the deactivation is successful:

* The number of **Activated Agents** or **Activated Studio** decreases by 1.
* The number of **Remaining Agents** or **Remaining Studios** increases by 1.

:::note

* The deactivate icon appears only on rows in the **Active** status. Rows in the **Inactive** status do not have this icon.
* The steps are the same for Studio and Agent. Select the row whose **Component** is **Studio** to deactivate a Studio license, or the row whose **Component** is **Agent** to deactivate an Agent license.
* To deactivate from the Studio or Agent machine instead, see [Studio license deactivation](/docs/studio/latest/installation/deactivation.md) and [Agent license deactivation](/docs/agent/latest/installation/license-deactivation.md).

:::