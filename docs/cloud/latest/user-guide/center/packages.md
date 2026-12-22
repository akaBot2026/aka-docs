---
id: packages
title: "Packages"
sidebar_label: "Packages"
sidebar_position: 7
description: "Upload an automation package to Center and find the packages that are published from Akabot Studio."
displayed_sidebar: cloudSidebar
---

# Packages

A package is an automation project that you publish from Akabot Studio. The **Package** tab lists all projects that are published from Studio and all packages that are uploaded manually. A project becomes a package when it is published to Center.

## Before you start

- Build and publish the automation project in Akabot Studio. When you publish a workflow from Studio, the package is uploaded to Center automatically. Upload a package manually only when you have the package file and it is not yet in Center.

## Find a package

1. In **Automation**, click the **Package** tab ①.
2. To find a package by name, type the name in **Search** ②.

The list shows the following information for each package:

| Column | Description |
| --- | --- |
| Name | The name of the package that is published to Center. |
| Version | The latest version of the package. You choose the version when you publish from Akabot Studio. |
| Tool version | The version of Akabot Studio that the package is published from. |
| Created date | The date when the project is published. |
| Status | The status of the newest version of the package. **ACTIVE** means a process currently uses the package. **INACTIVE** means no process uses the package. |
| Description | The description that you entered for the project. |
| Release Note | The note that you added in Akabot Studio for this version. |
| Created By | The user or agent that created the package in Center. |

## Upload a package

1. In **Automation**, click the **Package** tab ①.
2. Click **Create New** ③.

   ![Package tab in Automation: Package tab, search box and Create New button](/static/img/cloud/user-guide/3-7-packages.webp)

3. In the **Upload a Packages** dialog, click **Click to add package file here** ① and select the package file. A package file has the `.nupkg` extension.
4. Click **Save** ②.

   ![Upload a Packages dialog: add package file area and Save button](/static/img/cloud/user-guide/3-7-upload-package.webp)

## Related topics

- [Workflows](./workflows.md)
