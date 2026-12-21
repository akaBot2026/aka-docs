---
id: machines
title: "Machines"
sidebar_label: "Machines"
sidebar_position: 9
description: "Create a machine in Center, get its key and set how automations run on it."
displayed_sidebar: cloudSidebar
---

# Machines

A machine is an execution host, a computer that runs the processes you build in Akabot Studio. In the **Machine** menu, you add machines, check their status and set how automations run on them. The menu has three tabs: **Machine**, **Machine Group** and **Agent Pool**.

## Before you start

- Know the name of the computer and the Windows account that runs the automations.
- Center gives a license only for the product that you select in **Use for**. A machine that uses the Agent product takes one Agent license from the quota of the top-level organizational unit. For licenses, see [Licenses](../administration/licenses.md).

## Find a machine

1. Click **Machine** in the left menu. The **Machine** tab opens ①.
2. Use the filters ② to narrow the list. The filters are a search box and lists for machine, status, sharing, Windows session and license type.

The list shows the following information for each machine:

| Column | Description |
| --- | --- |
| Name | The name of the machine in Center. |
| Sharing | How the machine is shared. |
| Version | The installed version of the Akabot Agent tool on the computer. |
| Status | **AVAILABLE**: the machine is connected to Center, runs no process and is free to use. **BUSY**: the machine runs a process. **DISCONNECTED**: the machine and Center have not communicated in the last 10 seconds. |
| Machine Group | The machine group that the machine belongs to. |
| Machine name | The name of the computer that the machine is registered on. |
| Machine Username | The user name that is used to sign in to the computer. |

## Create a machine

Creating the machine in Center is the first step to connect a computer to Center.

1. Click **Machine** in the left menu, and then click **Create New** ③.

   ![Machine tab: tabs, filters and Create New button](/static/img/cloud/user-guide/3-9-machines.webp)

2. In **Create a new Machine**, copy the **Key** ①. You enter this key in the **Agent Key** field of the Agent on the computer.
3. Enter the following information. Fields that are marked with an asterisk are required.

   | Field | Description |
   | --- | --- |
   | **Name** ② | The name of the machine in Center, for example **Invoice Bot 01**. |
   | **Machine name** ③ | The name of the computer that the machine runs on, for example **FIS-VM-01**. |
   | **Machine Username** ④ | The Windows account that is used to sign in to the computer and run the automations. |
   | **Machine Password** ⑤ | The password of that Windows account. |
   | **Use for** ⑥ | The product that the machine is used for: **Agent**, **Studio** or both. Center gives a license only for the selected product. |

4. Optional: to change how the automations run on the machine, click **Machine Settings** ⑦ and continue with [Set machine settings](#set-machine-settings). Otherwise, click **Save**.

   ![Create a new Machine dialog, Machine tab: key, name, machine name, user name, password and use for](/static/img/cloud/user-guide/3-9-create-machine.webp)

The new machine appears in the list. To finish the connection, enter the key in the Agent on the computer.

## Set machine settings

1. In **Create a new Machine**, click the **Machine Settings** tab.
2. Set the following options. All of them are optional.

   | Field | Description |
   | --- | --- |
   | **Windows Session** ① | The type of interactive Windows session in which the automations run: **Console** or **RDP**. |
   | **Login To Console** ② | Connects the machine to a Console session. Use it with **RDP**. |
   | **Font Smoothing** ② | Improves text recognition. Use it with **RDP**. |
   | **Resolution Width**, **Resolution Height**, **Resolution Depth** ③ | A custom screen resolution for automations that need one. Use it with **RDP**. Enter a number greater than 0. |
   | **Others** ④ | Other specific parameters for this machine. |

3. Click **Save**.

   ![Machine Settings tab: Windows session, options, resolution and other settings](/static/img/cloud/user-guide/3-9-machine-settings.webp)

## Related topics

- [Machine groups](./machine-groups.md)
- [Agent pools](./agent-pools.md)
- [Licenses](../administration/licenses.md)
