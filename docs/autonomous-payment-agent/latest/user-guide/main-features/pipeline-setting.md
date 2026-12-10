---
id: pipeline-setting
title: Pipeline Setting
sidebar_label: Pipeline Setting
sidebar_position: 1
description: Configure dynamic and flexible AP matching rules with Autonomous Payment Agent pipelines, from workflow creation to outbound delivery.
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Pipeline Setting

This guide shows you how to build a matching pipeline in Autonomous Payment Agent. A pipeline lets you configure mapping and matching rules that are dynamic and flexible. Autonomous Payment Agent already includes several common pipelines with basic default settings, so you can start quickly or customize an existing one to fit your business.

## Open the Pipeline tab

1. In the header bar, click **Pipeline**.
2. The left panel shows your existing pipelines.
3. The right panel is the workspace for creating and editing pipelines.


![Open Pipeline](/static/img/open_pipeline.png)

## Step 1: Create a pipeline

You can start a pipeline in two ways:

1. Click **New** to build a pipeline from scratch.
2. **Clone** an existing pipeline and adjust it to your needs.

Choose **New** if you want full control from the beginning. Choose **Clone** if a similar pipeline already exists and you only need to change a few rules.

![Create Pipeline](/static/img/create_pipeline.png)

## Step 2: Set up rules

### Step 2.1: Create workflow

Start by defining the basic information for your pipeline:

- **Name**: a clear label for your pipeline.
- **Description**: explain what this pipeline reconciles.
- **Workflow type**: choose **2-way**, **3-way**, or **4-way** matching.
- **Documents**: select the document types used for reconciliation.

![Create Pipeline](/static/img/workflow.png)

### Step 2.2: Set up inbound

Configure how Autonomous Payment Agent receives and extracts data from each document type:

- **Source**: select the data source for each document type.

![Create Pipeline](/static/img/input_source.png)

- **Required fields for extraction**: choose which fields Autonomous Payment Agent must extract from each file.

![Create Pipeline](/static/img/require_fields.png)

- **AI extraction engine**:
  - Choose the model.
  - Choose accepted file types (CSV, PDF, image, and so on).
  - Customize the extraction prompt to improve accuracy for your document format.

![Create Pipeline](/static/img/ai_extraction_engine.png)

### Step 2.3: Matching

The **Matching** step decides which vendor each document belongs to, how documents are linked into one document set (matching set), and how their data is compared. It has three parts: **Vendor identification**, **Auto mapping**, and **Matching**.

#### Vendor identification

Vendor identification links each document to a vendor in your vendor list, based on the vendor name and tax ID printed on the document. Turn the **Enabled** toggle on to use it.

![Vendor identification toggle and advanced scoring settings](/static/img/toggle-vendor-matching.png)

- **Auto-link from (%)**: when the confidence score is at or above this value, the document is linked to the vendor automatically (default **95**).
- **Suggest from (%)**: when the score is at or above this value but below the auto-link value, the vendor is only suggested for a person to confirm (default **60**).
- **Candidates kept**: the number of vendor suggestions kept for a person to choose from (default **5**).
- **Learning**: when **ON**, each time a person assigns a vendor, the printed name or tax ID is added to that vendor, so similar documents are recognized automatically next time.

#### Auto mapping

Auto mapping links individual documents (PO, goods receipt, invoice, and so on) into one document set. Turn the **Enabled** toggle on to use it.

Documents are linked through **3 levels**, in order. A document is linked by the first level that finds a match; if a level finds nothing, the next enabled level is tried. You can turn each level on or off.

| Level | How documents are linked |
|---|---|
| 1. Reference number | The same PO, invoice, or GR number is printed on the documents. |
| 2. AI header comparison | The documents share details: same vendor, close amount, and close date. |
| 3. AI line-item comparison | Line items are compared when the levels above find nothing (coming soon). |

Links that a person made or accepted are always kept (**Confirmed by a person**). Links shown with a dashed yellow line are suggestions waiting for your decision.

**Level 1: Reference number (Reference Detection)**

Documents are linked when they carry the same reference number. Choose the **Key scope**:

- **Global Key Mapping**: one key links all documents in the set. Select the **Mapping key**, for example **PO Number** (most reliable).
- **Pairwise Mapping**: set a key for each pair of document types, for example link Invoice ↔ Purchase Order by PO number and Invoice ↔ Goods Receipt by GR number.

![Pairwise Mapping rule builder with document pairs and linking keys](/static/img/pairwise-mapping.png)

Each rule works both ways: when either document arrives, the system searches for the other. A document whose printed number matches nothing only gets suggestions, never an automatic link.

Click **Preview** to check how documents will be linked with the selected key.

![Create Pipeline](/static/img/mapping_rule.png)

**Level 2: AI header comparison**

When documents cannot be linked by a reference number, AI compares header details between documents. The result depends on how many documents fit:

- **Exactly one document fits**: the documents are linked automatically.
- **Several documents fit**: up to the configured number of candidates (1–10) are kept as suggestions for a person to pick.
- **No document fits**: the document stays unlinked. It is searched again when a new document arrives, or a person can link it manually.

![Shared details settings and document-pair rules](/static/img/mapping-level-2.png)

Under **Rules**, set the conditions for each pair of document types. The default rules are:

- **Invoice ↔ Purchase Order**: same vendor · total amount within ±0.5% · PO date up to 180 days before invoice date.
- **Invoice ↔ Goods Receipt**: same vendor · total amount within ±0.5% · GR date up to 180 days before invoice date.

Click **Add rule** to add a rule, or **Restore defaults** to go back to the default rules.

**Level 3: AI line-item comparison**

AI compares the line items of documents, such as item description, quantity, and unit price, to link documents when the reference number and header details are not enough.

:::note
AI line-item comparison is coming soon and is not yet available.
:::

#### Matching

After documents are linked into a set, matching rules compare fields across documents at two levels:

- **Header level**: match high-level fields such as Seller name, Buyer name, Seller tax code, Buyer tax code...
- **Line item level**: match detailed fields such as quantity, unit price, or tax amount.

For each level, you can add or remove fields to match.

Autonomous Payment Agent also lets you control which document types participate in each comparison. For example, you can compare **tax ID** between PO and invoice only, without involving the payment document.

![Create Pipeline](/static/img/matching_fields.png)

You can apply the **global LLM engine** for all matching fields. Especially, you can also customize the engine and prompt for each individual field, making the process dynamic and flexible.

![Create Pipeline](/static/img/customize_engine.png)

### Step 2.4: Approval workflow

Choose which approval flow a matched invoice goes through, so the right people approve it.

In the **Approval workflow** step, you can see the approval flows bound to the pipeline. If no approval flow is bound, every invoice is routed to the **Default flow (fallback) — Invoice approval**, where the organization **Owner** approves it.

![Approval workflow settings with Select workflow and Manage approval flows](/static/img/approval-pipeline-config.png)

#### Bind an existing approval flow

1. Click **Select workflow**.
2. Select one or more workflows, then click **Bind**. The pipeline evaluates bound workflows from top to bottom in priority order.
3. Save and publish the pipeline to apply the changes.

![Select approval workflows to bind to the pipeline](/static/img/approval-flow-option1-select.png)

#### Create an approval flow

1. Click **Manage approval flows** (or go to **Admin** > **Approval Flows**).
2. Click **New**.
3. Enter a **Name** for the flow, for example *High-value invoice approval*, then click **Create**.
4. In the flow editor, set up the **Start Trigger**:
   - **Document type**: the document type that triggers the flow, for example **Invoice**.
   - **Entry conditions**: the conditions a matched invoice must meet to enter this flow. All conditions must match (joined with AND).
5. Add the approval steps. For each step, choose who approves:
   - **Role**: everyone with a role, for example **Owner**.
   - **Team**: members of a team.
   - **Specific users**: selected users.
6. Publish the flow.
7. Return to **Approval workflow** and follow the steps above to bind the new flow and publish the pipeline.

![Approval flow editor with a start trigger, automatic approval conditions, and a manager review step](/static/img/approval-flow-option2-createnew.png)

When a matched invoice meets the entry conditions of a bound flow, it follows that flow. Otherwise, it goes to the default fallback flow. Approvers can review the active step and make a decision in [Documents](/autonomous-payment-agent/latest/user-guide/main-features/document-upload#approve-or-reject-an-invoice).

### Step 2.5: Notifications

Configure when and how users are notified:

- Trigger events such as match success, exception found, or pipeline completed.
- Choose notification channels such as **in-app**, **email**, or other methods.

![Create Pipeline](/static/img/noti.png)

### Step 2.6: Outbound configuration

Define where Autonomous Payment Agent delivers matched results:

- Push results to multiple destinations in parallel, such as ERP, accounting software, or data warehouses.
- Expose a **Pull API** so downstream systems can fetch matched data on demand.

![Create Pipeline](/static/img/outbound.png)

### Step 2.7: Review and activate

After completing all configuration steps, review every setting before activation. Autonomous Payment Agent shows a summary of your workflow, inbound config, matching settings, approval workflow, notifications, and outbound config. Confirm that everything is correct, then activate the pipeline.

![Create Pipeline](/static/img/review.png)

## After publishing

Once a pipeline is active, you can still:
- **Archive** the pipeline if it is no longer needed
- **Edit** the pipeline to update rules or document types.

## What to do next

If you are setting up Autonomous Payment Agent for the first time, go to [Import documents](./documents.md) next to learn how to add your invoices, purchase orders, and payment files.

If you want to review and manage matched results, go to [Manage matching sets](./auto-mapping-matching.md).
