---
id: assets
title: "Assets"
sidebar_label: "Assets"
sidebar_position: 13
description: "Create assets, shared values such as a URL, a folder path or a credential, that your automations read."
displayed_sidebar: cloudSidebar
---

# Assets

An asset is a shared value, for example a URL, a folder path or a credential, that you can use in different automation projects. Assets store specific information so that machines can access it. Developers can use an asset when they design a process, and the value of the asset can be hidden from them.

## Find an asset

1. Click **Asset** in the left menu.
2. To narrow the list, type text in **Search** or use the **Select Type...**, **Select Status...** and **Sharing** filters ①.

   ![Asset list: filters, eye icon, more actions, Create New and list actions](/static/img/cloud/user-guide/3-13-assets.webp)

3. To see an asset, click the eye icon ② in its row.
4. To see more actions for an asset, click **⋯** ③ in its row.

The list shows the name, sharing, type, value and creator of each asset. The **⋯** button ⑤ next to **Create New** ④ opens more actions for the list.

## Create an asset

1. In the **Asset** list, click **Create New** ④.
2. In **Create a new Asset**, enter the following information. Fields that are marked with an asterisk are required.

   | Field | Description |
   | --- | --- |
   | **Name** ① | The name of the asset, for example **Invoice_Folder**. |
   | **Type** ② | The type of the value: **STRING**, **BOOL**, **INTEGER**, **CREDENTIAL** or **OBJECT**. See [Asset types](#asset-types). Required. |
   | **Common Value** or **Value Per Agent** ③ | **Common Value** is the default value that every machine receives, unless you assign a specific value to a machine. **Value Per Agent** is a value that only the machines you specify receive. |
   | **Value** ④ | The value of the asset, for example a folder path. |
   | **Assign all values to specific users** ⑤ | Optional. Turn it on to give all values of the asset to selected users. Only the assigned users can view and edit the asset. |

3. Click **Save** ⑥.

   ![Create a new Asset dialog: name, type, value kind, value, assignment switch and Save](/static/img/cloud/user-guide/3-13-create-asset.webp)

:::note
Credentials that are stored in assets are encrypted with the AES 256 algorithm.
:::

## Asset types

The list of types also includes **OBJECT**.

| Type | Use it to store |
| --- | --- |
| **STRING** | A text value, for example a URL or a folder path. |
| **BOOL** | A true or false value. The **Value** field shows the options **True** and **False**. |
| **INTEGER** | A whole number. |
| **CREDENTIAL** | A user name and a password. The **Value** field is replaced by the **Username** and **Password** fields. |

## Related topics

- [Machines](./machines.md)
