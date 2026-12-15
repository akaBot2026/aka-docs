---
id: configure-aws-secrets-manager
title: "Configure akaBot Center to Use AWS Secrets Manager"
sidebar_label: "Configure AWS Secrets Manager"
sidebar_position: 24
description: "Configure AWS Secrets Manager for akaBot Center on both On-Premise servers and AWS instances (EC2, ECS, EKS)."
displayed_sidebar: centerSidebar
---

# Configure akaBot Center to Use AWS Secrets Manager

This guide explains how system administrators and DevOps engineers set up **AWS Secrets Manager** for **akaBot Center** (`v5.x`) across both **On-Premise** and **AWS Instance (EC2 / ECS / EKS)** deployments.

For end-user instructions on selecting AWS secrets in the akaBot Center UI (Agents, Assets, `Get Asset`, and `Set Asset`), see the [AWS Secrets Manager User Guide](../user-guide/aws-secrets-manager.md).

---

## 1. Prerequisites & Architecture Overview

- **akaBot Center:** `v5.x` with `spring-cloud-aws-starter-secrets-manager` enabled.
- **AWS Account:** Permissions to create Secrets in AWS Secrets Manager and an IAM Policy / Role / User.
- **Read-Only Access Model:** akaBot Center only needs read permissions (`secretsmanager:ListSecrets` and `secretsmanager:GetSecretValue`). Creating, editing, and rotating secret values stay centralized in the AWS Console.

---

## 2. Create Secrets & Naming Conventions on AWS Console

### 2.1. Recommended Naming Convention

Use a consistent structure **`<env>/akabot/<type>/<name>`** (lowercase, no leading `/`, and ≤ 50 characters so Agent forms validate cleanly):

| Purpose | Naming Pattern | Example Secret Name | Example Flat JSON Value |
| :--- | :--- | :--- | :--- |
| **Agent Credential** | `` `<env>/akabot/credential/<bot>` `` | `prod/akabot/credential/bot-01` | `` `{"username": "DOMAIN\\bot-01", "password": "YourPassword!123"}` `` |
| **Asset (`AWS_SECRET`)** | `` `<env>/akabot/asset/<asset>` `` | `prod/akabot/asset/erp-api` | `` `{"apiUrl": "https://api.example.com", "apiKey": "sk-example"}` `` |

### 2.2. Required Rules for Secret Values

- **Flat JSON Key-Value Object Only:** Every secret used by akaBot Center must be a flat JSON object whose values are strings. Plaintext strings or nested JSON objects/arrays cannot be parsed and will cause `Get Asset` to return `{}`.
- **Required Keys for Agent Credentials:** Both `username` and `password` (or the custom keys configured in `user-mapping` / `pass-mapping`) must be present and non-empty.
  - Missing or empty `username` causes akaBot Center to skip the AWS credential.
  - Missing or `null` `password` causes an encryption error during Agent heartbeat.
- **No Leading Slash (`/`):** Avoid mixing `/prod/...` and `prod/...`, as AWS prefix filtering (`ListSecrets`) and IAM ARN matching treat them as different paths.

### 2.3. Steps on the AWS Console

1. Sign in to the **AWS Console**, choose the target **Region** (for example, `ap-southeast-1`), and open **Secrets Manager**.
2. Click **Store a new secret** and choose **Other type of secret**.
3. Enter your **Key/value pairs** following the rules above.
4. Keep the default encryption key (`aws/secretsmanager`), or select a Customer Managed KMS Key *(if using a custom KMS key, add `kms:Decrypt` for that key ARN to the IAM Policy below)*.
5. Click **Next**, enter the **Secret name** (for example, `prod/akabot/credential/bot-01`), click **Next**, optionally configure automatic rotation, and click **Store**.

---

## 3. Create the Read-Only IAM Policy

1. Open **IAM → Policies → Create policy → JSON**.
2. Paste the policy below (replace `<REGION>` and `<ACCOUNT_ID>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListSecretsForSelectKey",
      "Effect": "Allow",
      "Action": "secretsmanager:ListSecrets",
      "Resource": "*"
    },
    {
      "Sid": "ReadAllowedSecretsOnly",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:prod/akabot/*"
    }
  ]
}
```

:::note
In AWS IAM, `secretsmanager:ListSecrets` requires `"Resource": "*"`. Restrict `secretsmanager:GetSecretValue` strictly to your secret ARN prefix (`prod/akabot/*`).
:::

3. Name the policy (for example, `AkaBotCenterSecretsReadOnly`) and click **Create policy**.

---

## 4. Understand the Two Configuration Options

Before editing `application-prod.yml` and `application.yml`, note that there are **two independent configuration options**:

| Option | Who Uses It? | When Does It Run? | Required? |
| :--- | :--- | :--- | :--- |
| **Option 1: `spring.config.import`** | **akaBot Center itself** (loads database/server properties such as `spring.datasource.username` and `password` from AWS) | Once at **application startup** | **Optional.** Remove this block if your DB credentials are already configured directly in YAML. |
| **Option 2: `spring.cloud.aws.secretsmanager` + `server.aws-secrets-manager`** | **Agents & Workflows** (enables **AWS Secrets Manager** in the UI, **Choose secret key**, Agent heartbeat login, and `Get Asset`) | Continuously at **runtime** | **Required** to use AWS Secrets Manager for Agents and Assets. |

### Optional: How to Fill In DB Config for `spring.config.import`

If you choose to store Center's database credentials in an AWS secret (for example, `prod/akabot/db`), you can use either format:

- **Method 1 (Recommended — Spring Boot property keys directly in AWS Secret):**
  Store these keys in `prod/akabot/db`:
  ```json
  {
    "spring.datasource.url": "jdbc:mysql://<db-host>:3306/aka_orchestrator?useUnicode=true&characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true",
    "spring.datasource.username": "akabot_user",
    "spring.datasource.password": "StrongDbPassword!123"
  }
  ```
  Then comment out or remove the hardcoded `url`, `username`, and `password` lines under `spring.datasource` in `application-prod.yml`.

- **Method 2 (AWS RDS-managed secret with `host`, `port`, `dbname`, `username`, `password`):**
  Reference the keys in `application-prod.yml`:
  ```yaml
  spring:
    config:
      import:
        - optional:aws-secretsmanager:prod/akabot/db
    datasource:
      url: jdbc:mysql://${host}:${port}/${dbname}?useUnicode=true&characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true
      username: ${username}
      password: ${password}
  ```

:::warning
Always prefix `spring.config.import` entries with `optional:` (for example, `optional:aws-secretsmanager:prod/akabot/db`), or remove the block completely if you do not store DB settings in AWS. Without `optional:`, akaBot Center fails to start when `enabled: true` and that secret does not exist.
:::

---

## 5. Deployment Configuration

### 5.1. On-Premise Deployment

On-Premise servers do not have an attached AWS IAM Role, so authenticate with a dedicated read-only IAM User:

1. **Create IAM User & Access Key:**
   - Go to **IAM → Users → Create user** (for example, `akabot-center-onprem`) and attach `AkaBotCenterSecretsReadOnly`.
   - Open **Security credentials → Create access key** (*Application running outside AWS*) and store `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as OS environment variables on the server.
2. **Allow Outbound Network Access:**
   - Open outbound **HTTPS (port 443)** to `https://secretsmanager.<region>.amazonaws.com`.
   - If using a corporate proxy, add `-Dhttps.proxyHost=<proxy-host> -Dhttps.proxyPort=<proxy-port>` to Tomcat's `setenv.bat` (Windows) or `setenv.sh` (Linux).
3. **Update `application-prod.yml` and `application.yml`:**

```yaml
spring:
  # Option 1 (Optional): Uncomment only if importing DB config from AWS at startup
  # config:
  #   import:
  #     - optional:aws-secretsmanager:prod/akabot/db
  cloud:
    aws:
      region:
        static: ap-southeast-1
      credentials:
        access-key: ${AWS_ACCESS_KEY_ID:}
        secret-key: ${AWS_SECRET_ACCESS_KEY:}
      secretsmanager:
        enabled: true

server:
  aws-secrets-manager:
    root-path-credential: prod/akabot/credential
    root-path-asset: prod/akabot/asset
    credential:
      user-mapping: username
      pass-mapping: password
    cache-refresh-interval: 3600000 # 1 hour (ms)
```

---

### 5.2. AWS Instance Deployment (EC2 / ECS / EKS)

When running on AWS, use an **IAM Role** instead of static access keys:

1. **Attach IAM Role:**
   - Create an **IAM Role** for **EC2**, **ECS Task**, or **EKS ServiceAccount (IRSA)** and attach `AkaBotCenterSecretsReadOnly`.
   - Attach the role to your EC2 instance (**Actions → Security → Modify IAM role**), ECS task definition (`taskRoleArn`), or EKS ServiceAccount.
2. **VPC Networking:**
   - If the instance has Internet/NAT access, allow outbound HTTPS (`443`) in its Security Group.
   - If the instance is in an isolated Private Subnet, create a **VPC Interface Endpoint** for `com.amazonaws.<region>.secretsmanager` with **Private DNS** enabled and allow inbound HTTPS (`443`) from the Center Security Group.
3. **Update `application-prod.yml` and `application.yml`** (leave `access-key` and `secret-key` blank so Spring Cloud AWS uses the instance IAM Role automatically):

```yaml
spring:
  config:
    import:
      # Option 1 (Optional): Remove if DB config is defined directly in YAML
      - optional:aws-secretsmanager:prod/akabot/db
  cloud:
    aws:
      region:
        static: ap-southeast-1
      credentials:
        access-key:
        secret-key:
      secretsmanager:
        enabled: true

server:
  aws-secrets-manager:
    root-path-credential: prod/akabot/credential
    root-path-asset: prod/akabot/asset
    credential:
      user-mapping: username
      pass-mapping: password
    cache-refresh-interval: 3600000 # 1 hour (ms)
```

---

## 6. Verification Checklist

1. Restart **akaBot Center**.
2. Open **Agent → + Create New** and verify **AWS Secrets Manager** appears in the **Secrets Manager** dropdown.
3. Click **Choose secret key** and confirm the configured `root-path-credential` folder and secrets load cleanly.
4. Open **Asset → + Create New** and verify **`AWS_SECRET`** appears in the **Type** dropdown.
5. Proceed to the [AWS Secrets Manager User Guide](../user-guide/aws-secrets-manager.md) for day-to-day usage.
