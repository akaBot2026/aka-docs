---
id: mass-install
title: "Mass install"
sidebar_label: "Mass install"
sidebar_position: 18
description: "Create a Mass install campaign to push the agent installer to many machines with Intune, SCCM or a GPO."
displayed_sidebar: cloudSidebar
---

# Mass install

Mass install pushes the agent installer to many machines with Intune, SCCM or a GPO. Each machine gets its agent by itself, with the license type of the campaign. You group the installation in a campaign.

## Before you start

- The unit must have a free Agent license. If you see "This organization unit has no Agent license left", ask a Platform administrator to allocate one. See [Licenses](../administration/licenses.md).

## Create a campaign

1. In **Administration**, click the **Mass install** tab ①.
2. Click **Create campaign** ②.

   ![Mass install tab with the Create campaign button](/static/img/cloud/user-guide/3-18-mass-install.webp)

3. In the **New Mass install campaign** dialog, check the four steps ① at the top: **License**, **Settings**, **Installer** and **Package**.
4. In step **License** ②, select the license type that the agents of the campaign use.
5. Click **Next** ③.

   ![New Mass install campaign dialog, step 1 License](/static/img/cloud/user-guide/3-18-create-campaign.webp)

:::note
Center does not reserve licenses for the campaign. When other agents take licenses in the meantime, the campaign gets fewer licenses.
:::

The campaign list shows the **Name**, **License type**, **Machine Group**, **Organization unit**, **Agents created**, **Machines installed** and **Status** of each campaign.

## Related topics

- [Licenses](../administration/licenses.md)
- [Machines](./machines.md)
