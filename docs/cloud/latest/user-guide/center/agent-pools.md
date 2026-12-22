---
id: agent-pools
title: "Agent pools"
sidebar_label: "Agent pools"
sidebar_position: 11
description: "Create an agent pool that receives requests from other systems through an API and runs one workflow."
displayed_sidebar: cloudSidebar
---

# Agent pools

An agent pool is a pool of machines that run one workflow. It receives requests from other systems through an API. Each time the workflow must run, a machine that is available in the pool at that time runs it, so you make the best use of your machines. Center creates a dedicated queue for the pool.

## Before you start

- Create the workflow that the pool runs. See [Workflows](./workflows.md).
- Create a personal access token (PAT), or be ready to create one in the pool dialog. See [Personal access tokens](./personal-access-tokens.md).

## Create an agent pool

1. Click **Machine** in the left menu, and then click the **Agent Pool** tab ①.
2. Click **Create New** ②.

   ![Agent Pool tab: tab and Create New button](/static/img/cloud/user-guide/3-11-agent-pools.webp)

3. In **Create a new Agent Pool**, on the **General** tab, enter the following information. Fields that are marked with an asterisk are required.

   | Field | Description |
   | --- | --- |
   | **Name** ① | The name of the pool. |
   | **Description** | A description of the pool. |
   | **Workflow** ② | The workflow that the pool runs. Each workflow can be bound to at most one agent pool. |
   | **Authentication Method** ③ | The method that authorizes requests to the pool, for example **Personal Access Token (PAT)**. |
   | **Personal Access Tokens (PAT)** ③ | The token that is used to call the Push and Get APIs of the pool. You can select a token from the current organizational unit or from a parent unit. |
   | **Machine** ⑤ | The machines that run the requests of the pool. Select a machine and click **Add**. If you leave it empty, the pool uses the machines of the machine group of the workflow. |

4. If you have no token, click **Quick Create PAT** ④ and create one.
5. Optional: to send the result of each request to another system, click the **Callback Setup** tab ⑥ and continue with [Set up a callback](#set-up-a-callback). Otherwise, click **Save** ⑦.

   ![Create a new Agent Pool dialog, General tab: name, workflow, authentication, token and machines](/static/img/cloud/user-guide/3-11-create-agent-pool.webp)

## Set up a callback

A callback sends the output to a third party when the machines in the pool finish a request.

1. In **Create a new Agent Pool**, click the **Callback Setup** tab ①.
2. In **Callback option** ②, select how Center calls back your system when a request is done. The default is **No callback**, which does not send the output.
3. Click **Save**.

   ![Create a new Agent Pool dialog, Callback Setup tab: callback option](/static/img/cloud/user-guide/3-11-callback-setup.webp)

The new pool appears in the list.

:::note
On Center Cloud, you trigger an agent pool by sending an HTTP request to it with a token. A schedule cannot target an agent pool on Center Cloud.
:::

## Related topics

- [Machines](./machines.md)
- [Machine groups](./machine-groups.md)
- [Personal access tokens](./personal-access-tokens.md)
