---
id: aws-secrets-manager
title: "AWS Secrets Manager User Guide"
sidebar_label: "AWS Secrets Manager"
sidebar_position: 4
description: "How to use AWS Secrets Manager in akaBot Center for Agent credentials and Assets."
displayed_sidebar: centerSidebar
---

# AWS Secrets Manager User Guide

**AWS Secrets Manager** integration allows you to manage Windows login credentials for **Agents** and sensitive configuration values for **Assets** securely in AWS—without storing plaintext passwords in akaBot Center.

:::tip
**Core Principle:** Real passwords and secret values always stay in **AWS Secrets Manager**. akaBot Center stores only the **Secret Name** (reference key) and fetches the actual value automatically when an Agent or Workflow needs it.
:::

> **Prerequisite:** Your System Administrator must enable AWS Secrets Manager first. See [Configure akaBot Center to Use AWS Secrets Manager](../installation/configure-aws-secrets-manager.md) if the **AWS Secrets Manager** option does not appear in your UI.

---

## 1. Overview

akaBot Center supports AWS Secrets Manager in two areas:

| Area | What You Configure in Center | What Happens at Runtime |
| :--- | :--- | :--- |
| **Agent Credentials** | Select **AWS Secrets Manager** and pick a **Secret Name** (no password input required). | When the Agent sends a heartbeat and receives a job, Center retrieves the real username and password from AWS, encrypts the password, and sends it to the Agent to sign in and run the job. |
| **Assets (`AWS_SECRET`)** | Create an Asset with Type **`AWS_SECRET`** and pick a **Secret Name** (**Common Value** or **Value Per Agent**). | When a Workflow calls **Get Asset**, Center retrieves all key-value pairs from AWS and returns them as a JSON string. |

```mermaid
flowchart LR
    Admin["Admin / User"] -->|"1. Select Secret Name in UI"| Center["akaBot Center"]
    Center -->|"2. Store Secret Name only"| DB[("Database")]
    Agent["akaBot Agent"] -->|"3. Heartbeat / Get Asset"| Center
    Center -->|"4. Fetch real value by Secret Name"| AWS["AWS Secrets Manager"]
    AWS -->|"5. Return credentials or JSON"| Center
    Center -->|"6. Deliver securely to Agent"| Agent
```

---

## 2. Using AWS Secrets Manager for Agent Credentials

Use this flow when you want an Agent to sign in to its Windows machine using credentials stored in AWS Secrets Manager.

![Configure Agent with AWS Secrets Manager](/static/img/center-aws-secrets-agent.png)

### Steps
1. Open **Agent** **`(1)`** in the left navigation menu and click **+ Create New** (or edit an existing Agent).
2. Fill in the standard Agent fields (**Name**, **Machine name**, **Agent Group**, and optional **Description**).
3. In the **Secrets Manager** dropdown **`(2)`**, select **`AWS Secrets Manager`**.
   - The password input disappears automatically.
   - The username field changes to **Secret key \***.
4. Click **`Choose secret key`** **`(3)`** to open the **Choose path** dialog:
   - Select the configured root folder (for example, `prod/akabot/credential/`) **`(1)`**:

   ![Choose path dialog - Root folder](/static/img/center-aws-secrets-choose-path-root.png)

   - Click the target **Secret Name** (for example, `prod/akabot/credential/bot-01`) **`(1)`**:

   ![Choose path dialog - Select secret](/static/img/center-aws-secrets-choose-path-secret.png)

5. Confirm the selected path is populated in **Secret key \*** **`(4)`** (you may also type the Secret Name directly).
6. Click **Save** **`(5)`**.

:::note
The **Choose path** dialog displays secret **names** only—never passwords or secret values.
:::

---

## 3. Creating and Using `AWS_SECRET` Assets

### 3.1. Create an `AWS_SECRET` Asset

![Create a new Asset with AWS_SECRET](/static/img/center-aws-secrets-asset.png)

1. Open **Asset** **`(1)`** in the left navigation menu and click **+ Create New**.
2. Enter a unique **Name** and set **Type \*** **`(2)`** to **`AWS_SECRET`**.
3. Choose the scope **`(3)`**:
   - **Common Value:** Uses one Secret Name for all Agents.
   - **Value Per Agent:** Assigns a separate Secret Name to each Agent.
4. Click **`Choose secret key`** **`(4)`** to pick a Secret Name from AWS (or enter it directly into **Value \*** **`(5)`**).
5. Click **Save** **`(6)`**.

### 3.2. Read Values in a Workflow (`Get Asset`)

When a Workflow runs **Get Asset** for an `AWS_SECRET` Asset:
1. The Agent or Studio requests the Asset from akaBot Center.
2. Center resolves the saved **Secret Name** (from **Common Value** or the matching **Value Per Agent** row).
3. Center fetches all key-value pairs from AWS Secrets Manager and returns them as a **JSON string** (type: `STRING`), for example:
   ```json
   {"apiUrl": "https://api.example.com", "apiKey": "sk-example"}
   ```
4. In your Workflow, use **Deserialize JSON** to read individual fields.

### 3.3. Important Note on `Set Asset`

:::warning
The **Set Asset** activity does **not** write values back to AWS Secrets Manager.
- Calling **Set Asset** on an `AWS_SECRET` Asset overwrites the **Secret Name** stored in akaBot Center's database.
- Only use **Set Asset** if you intentionally want to point the Asset to a different existing AWS Secret Name.
- Do **not** pass raw passwords or application values to **Set Asset**—doing so overwrites the Secret Name in Center and causes subsequent **Get Asset** calls to fail.
:::

---

## 4. Detailed Runtime Interaction Flows

### 4.1. UI Configuration Flow (`Choose secret key`)

```mermaid
sequenceDiagram
    actor User as Admin / User
    participant Center as akaBot Center
    participant DB as Database
    participant AWS as AWS Secrets Manager

    User->>Center: Open Create/Edit Agent or Asset form
    Center-->>User: Return enabled Secrets Manager types (AWS_SECRET)
    User->>Center: Select AWS Secrets Manager and click Choose secret key
    Center->>AWS: Call ListSecrets with configured root-path
    AWS-->>Center: Return list of Secret Names (names only, no passwords)
    Center-->>User: Display folders and Secret Names
    User->>Center: Pick a Secret Name and click Save
    Center->>DB: Save Secret Name only
    Center-->>User: Saved successfully
```

### 4.2. Agent Heartbeat & Credential Retrieval Flow

```mermaid
sequenceDiagram
    participant Agent as akaBot Agent
    participant Center as akaBot Center
    participant DB as Database
    participant AWS as AWS Secrets Manager

    Agent->>Center: Send periodic Heartbeat (with robotKey)
    Center->>DB: Read Agent configuration (secretsManagerType = AWS_SECRET)
    DB-->>Center: Return saved Secret Name
    Center->>AWS: Call GetSecretValue(Secret Name)
    AWS-->>Center: Return JSON with username and password
    Center->>Center: Map username/password and encrypt password
    Center-->>Agent: Return Username, encrypted Password, and pending Jobs
    Agent->>Agent: Sign in to Windows session and execute Job
```

### 4.3. Workflow `Get Asset` Flow

```mermaid
sequenceDiagram
    participant Agent as akaBot Agent / Studio
    participant Center as akaBot Center
    participant DB as Database
    participant AWS as AWS Secrets Manager

    Agent->>Center: Call Get Asset (assetName, robotKey)
    Center->>DB: Look up Asset (Common Value or Value Per Agent)
    DB-->>Center: Return Asset (type = AWS_SECRET, value = Secret Name)
    Center->>AWS: Call GetSecretValue(Secret Name)
    AWS-->>Center: Return secret key-value pairs
    Center->>Center: Serialize to JSON string (type = STRING)
    Center-->>Agent: Return JSON string value
    Agent->>Agent: Deserialize JSON and use values in Workflow
```

### 4.4. Workflow `Set Asset` & Secret Rotation Flow

```mermaid
sequenceDiagram
    actor Admin as Admin / DevOps
    participant Agent as akaBot Agent / Studio
    participant Center as akaBot Center
    participant DB as Database
    participant AWS as AWS Secrets Manager

    Note over Agent,DB: Case A - Workflow calls Set Asset
    Agent->>Center: Call Set Asset (assetName, new value)
    Center->>DB: Overwrite Secret Name in DB only
    Note right of Center: Does NOT write to AWS Secrets Manager
    Center-->>Agent: Return true

    Note over Admin,AWS: Case B - Updating / Rotating Secret Values in AWS
    Admin->>AWS: Update secret value in AWS Console (or automatic rotation)
    Admin->>Center: Wait for scheduled cache refresh (1h) or call Refresh Cache API
    Center->>Center: Clear local secret cache
    Note right of Center: Next Heartbeat or Get Asset fetches the new value from AWS
```

---

## 5. Rotating or Updating Secret Values

Because actual secret values are managed in AWS:
1. Update the password or key-value pairs directly in the **AWS Secrets Manager Console** (or rely on AWS automatic rotation).
2. You do **not** need to edit the Agent or Asset in akaBot Center as long as the **Secret Name** stays the same.
3. akaBot Center refreshes its local secret cache automatically on a schedule (default: every **1 hour**). If you need the updated value immediately, ask your System Administrator to trigger a secret cache refresh (`POST /api/secrets-manager/cache/refresh?type=AWS_SECRET`).

---

## 6. Conventions & Best Practices for Users

- **Flat JSON Format:** Secrets on AWS must be flat JSON key-value pairs with string values (avoid plaintext or nested JSON objects).
- **Required Agent Keys:** Secrets used for Agent credentials must contain non-empty `username` and `password` values (matching the administrator's key mapping).
- **Concise Secret Names:** Keep Secret Names **≤ 50 characters** and without a leading `/` so they pass Agent form validation cleanly.
- **Read-Only UI:** Secret values cannot be edited from the akaBot Center UI; always manage values in AWS Secrets Manager.

---

## 7. Frequently Asked Questions

### Why does `AWS Secrets Manager` or `AWS_SECRET` not appear in the dropdown?
AWS Secrets Manager is disabled by default. Ask your System Administrator to enable it following the [installation guide](../installation/configure-aws-secrets-manager.md).

### Why is the **Choose path** dialog empty?
Check with your System Administrator that `root-path-credential` / `root-path-asset` are configured and that the AWS IAM policy includes `secretsmanager:ListSecrets`.

### Why did `Get Asset` return `{}`?
Verify that the **Secret Name** saved in the Asset matches an existing AWS secret, that the secret is stored as a flat JSON key-value object, and that Center has `secretsmanager:GetSecretValue` permission for that secret ARN.

### Why does an Agent fail to log in right after changing its password in AWS?
akaBot Center caches secrets temporarily (default: **1 hour**). Wait for the next scheduled refresh or ask your System Administrator to refresh the cache immediately.
