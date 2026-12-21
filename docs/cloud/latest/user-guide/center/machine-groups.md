---
id: machine-groups
title: "Machine groups"
sidebar_label: "Machine groups"
sidebar_position: 10
description: "Create machine groups to deploy workflows to several machines, and merge groups."
displayed_sidebar: cloudSidebar
---

# Machine groups

A machine group is a set of machines that run the same workflows. You deploy a workflow to a machine group, and the package is distributed to all machines in that group. The **Machine Group** tab lists all groups and lets you create or merge them.

## Before you start

- Create the machines first. See [Machines](./machines.md).

## Create a machine group

1. Click **Machine** in the left menu, and then click the **Machine Group** tab ①.
2. Click **Create New** ②.

   ![Machine Group tab: tab, Create New and Merge buttons](/static/img/cloud/user-guide/3-10-machine-groups.webp)

3. In **Create a new Machine Group**, enter the following information.

   | Field | Description |
   | --- | --- |
   | **Name** ① | The name of the group, for example **Finance Bots**. Required. |
   | **Description** ② | A description of the group. Optional. |
   | **Machine** ③ | The machines in the group. Select a machine, and then click **Add** ④. Repeat for each machine. |

4. Click **Save** ⑤.

   ![Create a new Machine Group dialog: name, description, machine, Add and Save](/static/img/cloud/user-guide/3-10-create-machine-group.webp)

The new group appears in the list with its name, description and creator.

## Merge machine groups

Merging moves the machines and workflows of the source groups to a target group. The source groups are then deleted.

1. Click **Machine** in the left menu, and then click the **Machine Group** tab.
2. Click **Merge** ③ at the top right of the list, next to **Create New**.
3. In **Merge Machine Groups**, select the group to keep in **Target Machine Group** ①.
4. In **Source Machine Groups** ②, select one or more groups to merge into the target group.
5. Read the message ③ below the fields.
6. Click **Check** ④ and follow the instructions.

   ![Merge Machine Groups dialog: target group, source groups, warning message and Check button](/static/img/cloud/user-guide/3-10-merge-groups.webp)

:::warning
The source groups are deleted after the merge.
:::

## Related topics

- [Machines](./machines.md)
- [Agent pools](./agent-pools.md)
- [Workflows](./workflows.md)
