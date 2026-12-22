---
id: organizational-units
title: "Organizational units"
sidebar_label: "Organizational units"
sidebar_position: 3
description: "Create and manage organizational units, sub-units and their access in Akabot Cloud."
displayed_sidebar: cloudSidebar
---

# Organizational units

An organizational unit (OU) is a department or team. Units form a tree, for example FPT IS › AKB › CS. Use organizational units to separate resources and access for each team.

## See the unit tree

1. In **Administration**, click **Organizational units**.
2. To show or hide the sub-units of a unit, click the arrow ② next to it.
3. To open a unit, click the eye icon ③ in its row.
4. To see more actions for a unit, click **⋯** ④ in its row.
5. Check the **Groups with a role here** column ⑤ to see the groups that work in the unit.

   ![Organizational units page: unit tree and row actions](/static/img/cloud/user-guide/2-3-ou-list.webp)

## Create a top-level unit

1. On the **Organizational units** page, click **Create organizational unit** ①. This adds a top-level unit.
2. Enter the following information:

   | Field | Description |
   | --- | --- |
   | **Name** ① | The unit name, for example **FPT IS**. |
   | **Code** ② | Fills in from the name. You can change it. Use 2 to 20 characters: A-Z, 0-9, `_` or `-`. The code is saved in uppercase. |
   | **Description** ③ | Optional. A short description of the unit. |

3. Click **Save** ④.

   ![Create organizational unit dialog: name, code and description](/static/img/cloud/user-guide/2-3-create-ou.webp)

## Create a sub-unit

1. In the row of the parent unit, click **⋯** ①.
2. Click **Create sub-unit** ②.

   ![Unit row menu with Create sub-unit, Edit, Deactivate and Delete](/static/img/cloud/user-guide/2-3-ou-row-menu.webp)

   The same menu has **Edit** ③, **Deactivate** ④ and **Delete** ⑤. You can delete a unit only after you delete its sub-units.

3. Check **Parent organizational unit** ①.
4. In **Name** ②, type the name, for example **QA**.
5. Check the code ③. **Full code** ④ shows the full path of the unit.
6. In **Who works here?** ⑤, choose how to give access to the new unit. See the options below.
7. Click **Save** ⑥.

   ![Create sub-unit dialog: parent, name, code and Who works here](/static/img/cloud/user-guide/2-3-create-subunit.webp)

In **Who works here?** you have three choices:

- **Use other groups** ① - give a role in the new unit to groups that exist.
- **Create a team group** ② - create a new group for the unit.
- **Skip for now** ③ - add people later.

![Who works here options: use other groups, create a team group, skip for now](/static/img/cloud/user-guide/2-3-subunit-who-works-here.webp)

## See the details of a unit

1. On the **Organizational units** page, click the eye icon of the unit.
2. Check the following items:

   | Item | Description |
   | --- | --- |
   | **Unit code** ① | The full code of the unit. |
   | **Parent administration** ② | Administrators of parent units also administer this unit. |
   | **Access** tab ③ | Who has a role in the unit. |
   | **Groups** tab ④ | The groups of the unit. |
   | **Sub-units** tab ⑤ | The units directly below this one. |
   | **Include sub-units** ⑥ | Also shows access in the sub-units. |
   | **Grant access** ⑦ | Gives a role in this unit. |
   | **⋯** ⑧ | More actions for the unit. |

   ![Unit details: code, parent administration, tabs and actions](/static/img/cloud/user-guide/2-3-ou-detail.webp)

## Restrict a unit

Restrict a unit when administrators of parent units must not manage it.

1. Open the unit and click **⋯**.
2. Click **Restrict unit** ②.

   ![Unit More menu with the Restrict unit action](/static/img/cloud/user-guide/2-3-ou-more-menu.webp)

3. Read the message ①.
4. Click **Restrict unit** ②.

   ![Restrict unit confirmation dialog](/static/img/cloud/user-guide/2-3-restrict-unit.webp)

:::warning
Administrators of parent units lose all administration in this unit and its sub-units, unless they are assigned directly in it.
:::

## See and create sub-units of a unit

1. Open the unit and click the **Sub-units** tab ①.
2. To add a sub-unit, click **Create sub-unit** ②.
3. Check the **Compared with …** column ③. It shows if the sub-unit uses the same groups as the parent.

   ![Sub-units tab with Create sub-unit and comparison column](/static/img/cloud/user-guide/2-3-ou-subunits.webp)

## Use the unit overview

Unit administrators use this page when the scope is a unit. See [Change the organizational unit (scope)](../getting-started/change-organizational-unit.md).

1. In the menu, click **Unit overview** ①.
2. Check the unit name and code ②.
3. Use the tabs **Access**, **Groups** and **Sub-units** ③.
4. To also show access in the sub-units, use **Include sub-units** ④.
5. To give a role in the unit, click **Grant access** ⑤.
6. For more actions, click **⋯** ⑥.

   ![Unit overview page for unit administrators](/static/img/cloud/user-guide/2-3-unit-overview.webp)

## Related topics

- [Groups](./groups.md)
- [Users](./users.md)
- [Manage access and roles](./manage-access-and-roles.md)
