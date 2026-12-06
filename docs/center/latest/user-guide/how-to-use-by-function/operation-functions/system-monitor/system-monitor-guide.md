---
id: system-monitor-guide
title: System Monitor User & Operations Guide
sidebar_label: System Monitor Guide
sidebar_position: 1
description: Step-by-step guide to enabling, monitoring, diagnosing, alerting, and configuring System Monitor in akaBot Center.
displayed_sidebar: centerSidebar
---

# System Monitor User & Operations Guide

**System Monitor** is the built-in observability, diagnostics, and runtime operations console for **akaBot Center** (v5.0.0.5+). It enables system administrators and operations teams to:

- Monitor real-time resource utilization across every node in a **Standalone** or **HA (Redis)** cluster (CPU, JVM Heap, HikariCP DB Pool, Disk Usage, ActiveMQ Connections, Online Agents, Async Thread Pools) with **1h to 7d** trend charts.
- Detect bottlenecks early with **Automated Root-Cause Diagnostics**, **Dependency Latency Probes**, **Database Health & Space**, on-demand **Largest Tables** inspection, and **Thread Dump & Deadlock** analysis.
- Receive and manage cluster-wide **Alerts** (UI banner, Email, Slack/Teams/NOC Webhook), including **Close (Acknowledge)** and **Reopen** synced across all HA nodes.
- Download redacted **System Logs** (`.gz`), export a **Diagnostic Bundle** (`.zip`), adjust **Log Levels** at runtime with automatic TTL revert, and tune thresholds live in **Settings** without restarting Center.

### Access Requirements & Defaults

- **Required Role:** `ROLE_ADMIN`. Non-admin users cannot access **System Monitor** in the left navigation menu (`/system-monitor`) or `/api/admin/system/**`.
- **Default State:** **Disabled** (`application.system-monitor.enabled: false`) so no background sampling runs until explicitly enabled.
- **Operating Modes:**
  - **Standalone:** Collects metrics and stores history locally on the single node.
  - **HA (Redis):** Discovers all active nodes via Redis heartbeats (`node-ttl-seconds: 180`, marked `STALE` after `60s`), proxies metrics/logs/thread dumps across nodes, and synchronizes settings and alert acknowledgements cluster-wide.

---

## 1. Enabling System Monitor (Initial Setup)

To enable System Monitor, update `application-prod.yml` (or `application.yml`) on **every Center node** and restart Tomcat:

```yaml
application:
  system-monitor:
    enabled: true
    # Optional friendly identifier in HA clusters (defaults to <hostname>:<port>-<shortId>)
    node-id: "center-node1"
    # Center log directory (defaults to ${application.home:-.}/logs/center)
    log-dir: ""
    history:
      enabled: true
      # Defaults to ${application.home:-.}/logs/sysmon/sysmon-history
      path: ""
      retention-days: 7
      max-db-size-mb: 100
      pause-write-min-free-mb: 512
    alerts:
      enabled: true
      email-recipients: "ops@company.com,admin@company.com"
      webhook-url: "https://hooks.slack.com/services/..."
```

> **Note:**
> - When `enabled: false`, the page displays a disabled notice and all monitoring endpoints (including database table-size queries) are blocked.
> - Once enabled, alert thresholds, inspection intervals, and Email/Webhook recipients can be updated live on the **Settings** tab without restarting.

---

## 2. Step-by-Step Guide by Tab

### 2.1. System Metrics — Overview & Cluster Controls

![System Metrics Overview](/static/img/center-system-monitor-metrics-overview.png)

**How to open and navigate:**
1. Sign in to **akaBot Center** with an administrator account (`ROLE_ADMIN`) and click **System Monitor** **`(1)`** in the left sidebar (or navigate to `/#/system-monitor`).
2. Use the **Node** selector & status bar **`(2)`** to pick any node in the cluster (your current node is marked `- Current`) and check its heartbeat (`UP`/`STALE`), mode (`HA (Redis)` / `Standalone`), version, **Uptime**, and overall health (`HEALTHY`/`DEGRADED`).
3. Use the **Action Toolbar** **`(3)`** to set **Auto-refresh** (`10s`, `30s`, or `Off`), click **Refresh**, trigger an immediate diagnostic check (**Check Now**), or download a redacted support archive (**Export Bundle (.zip)**).
4. If any alert is firing, the **Active Cluster Alerts** banner **`(4)`** appears at the top — click **Show details** or **View Diagnostics** to jump straight to remediation.
5. Inspect the **6 KPI Cards** **`(5)`** (color-coded **Safe**, **Warning**, **Critical**):

| KPI Card | What It Shows | Default Thresholds |
| :--- | :--- | :--- |
| **Process / System CPU** | Center JVM CPU (`App`) vs. total OS CPU (`Server`), plus CPU cores and load average. | Warning `>= 85%`, Critical `>= 95%` (evaluated on App CPU) |
| **JVM Heap Memory** | Used heap vs. `-Xmx` maximum, plus live JVM **Threads**. | Warning `>= 80%`, Critical `>= 90%` |
| **HikariCP Pool** | Active / max DB connections, plus `Idle` and `Pending` (waiting) requests. | Warning when heavily used; Critical whenever `Pending > 0` |
| **Disk Usage** | Highest utilization across mounted volumes and free space remaining. | Warning `>= 80%`, Critical `>= 90%` |
| **ActiveMQ Connections** | Broker Producers (`P`) / Consumers (`C`), active Leases, and **Online Agents**. | Confirms healthy broker & agent connectivity |
| **Webhook Breakers Open** | Open outbound webhook circuit breakers, HTTP `5xx` count, and remaining Mail Permits. | Healthy: `0` open breakers |

6. Use the **Trend Range** bar **`(6)`** to switch the chart time window (`1h`, `6h`, `24h`, `7d`).

---

### 2.2. System Metrics — Trend Charts

![System Metrics Trend Charts](/static/img/center-system-monitor-metrics-charts.png)

**Steps:**
1. Select a window in **Trend Range** **`(1)`**:
   - **`1h`** displays 10-second in-memory samples.
   - **`6h`**, **`24h`**, and **`7d`** query the local embedded **H2** history store.
2. Check the **H2 History badge** **`(2)`** on the right to see retention days, file size, and stored sample count.
3. Read each chart against its dashed Warning / Critical threshold lines:
   - **`(3)` CPU:** Compares `Process CPU %` vs. `System CPU %` (alerts evaluate `Process CPU %`).
   - **`(4)` JVM Heap:** Sawtooth rises and drops after GC are normal; a steadily rising floor signals memory pressure.
   - **`(5)` DB connections (HikariCP):** Tracks `Active` and `Pending` connections. Sustained `Pending > 0` means the DB pool is exhausted.
   - **`(6)` JVM threads:** Tracks live JVM threads; investigate if the count climbs continuously without returning to baseline.

---

### 2.3. System Metrics — Server Storage Volumes, Async Thread Pools & Health Components

![Server Storage Volumes and Async Thread Pools](/static/img/center-system-monitor-metrics-pools-storage.png)

**Steps:**
1. Check **Server Storage Volumes** **`(1)`** for each mounted volume's **Free / Total**, **Usage**, **Write Status** (`Writable` vs. `Read-Only`, verified via periodic write-probe), and **Consumption / ETA**.
2. Click **Async Thread Pools** **`(2)`** to expand all 8 background worker pools. Healthy pools show **`0 rejected`** and low **Queue / Capacity** (alerts trigger at `70%` queue, `5,000` queued tasks, or full thread saturation with waiting tasks).
3. Click **Health Components** **`(3)`** to inspect individual Spring Boot Actuator indicators (Database, Redis, ActiveMQ, Disk, Mail).

| Pool Name | Purpose |
| :--- | :--- |
| `taskExecutor` | General background work: audit records, job state updates, and miscellaneous async tasks. |
| `triggerTaskExecutor` | Evaluates event-driven triggers and checks trigger timeouts. |
| `outboundIoTaskExecutor` | Calls external systems (webhooks and Agent Pool callbacks). Slow external endpoints are isolated here. |
| `mailTaskExecutor` | Sends emails (intentionally small because outbound mail is rate-limited). |
| `queueStatisticTaskExecutor` | Updates queue counters (`New` / `InProgress` / `Done`); rejected updates self-heal via recount. |
| `dataMaintenanceTaskExecutor` | Runs Clean Data history cleanup (single-threaded to avoid impacting operational workloads). |
| `systemMonitorTaskExecutor` | Handles inter-node System Monitor RPC requests in HA clusters. |
| `workflowDeletionExecutor` | Deletes workflows along with related jobs and queue items in bounded batches. |

---

### 2.4. Diagnostics & Alerts — Root-Cause Analysis, Probes & Database Health

![Diagnostics and Alerts Overview](/static/img/center-system-monitor-diagnostics-overview.png)

**Steps:**
1. Click the **Diagnostics & Alerts** tab **`(1)`** (the red badge shows the number of currently active alerts).
2. Review **Automated Root-Cause Diagnostics** **`(2)`** for detected issues with **Severity / Node**, **Summary**, **Evidence**, and **Recommendation**.
3. Check **Dependency Latency Probes** **`(3)`** for live round-trip latency and `UP`/`DOWN` status of **Database**, **Redis (HA)**, and **Storage Write Probe**.
4. Inspect **Database Health & Space** **`(4)`** for DB ping latency, **Systemic DB Errors**, **Blocking Sessions**, **DB Log Space**, **Tablespaces**, and **CleanData** status.

---

### 2.5. Diagnostics & Alerts — Largest Tables & Thread Dump Inspector

![Largest Tables and Thread Dump Inspector](/static/img/center-system-monitor-diagnostics-largest-tables.png)

**Steps:**
1. Click **Sync** **`(1)`** to read the top 10 largest tables on demand (metadata catalog query only — never scans table rows; throttled to **at most 1 sync per minute cluster-wide**).
2. Inspect the **Largest Tables** breakdown **`(2)`** (`Rows (est.)`, `Data`, `Index`, `Total`) to identify fast-growing tables (such as audit or log tables).
   - If the DB account lacks read-only privileges for system views, a **Database permissions not granted** panel appears with a **Copy SQL** button to share with your DBA (Center never runs `GRANT` automatically). See [Database Permissions for System Monitor](./database-permissions.md).
3. Click **Capture Thread Dump** **`(3)`** to inspect live thread states on the selected node and detect any JVM deadlock (`DEADLOCK DETECTED!`).

---

### 2.6. Diagnostics & Alerts — Alert History & Acknowledgement

![Alert History](/static/img/center-system-monitor-diagnostics-alert-history.png)

**Steps:**
1. Click **Send Test Alert** **`(1)`** to verify UI, Email, and Webhook alert delivery end-to-end.
2. Check **Alert status** & **Severity** **`(2)`** for each recorded event:
   - **`Happening`:** Currently active; notifications are being dispatched.
   - **`Closed (still happening)`:** Acknowledged by an admin; banner and repeat notifications are muted while investigating.
   - **`Fixed`:** Condition automatically resolved (`Resolved` timestamp recorded).
3. On an active alert, click **Close** **`(3)`** to acknowledge and mute it across **all HA nodes** (`Closed by user`):
   - If severity escalates (for example, `Warning` to `Critical`), the alert automatically reopens.
   - Once fixed, the acknowledgement expires so future recurrences alert normally.
   - Click **Reopen** on any closed alert to resume notifications immediately.

---

### 2.7. System Logs

![System Logs](/static/img/center-system-monitor-system-logs.png)

**Steps:**
1. Select the target node in the **Node** dropdown **`(1)`** (works for any node in an HA cluster without SSH).
2. Enter a filename keyword or date in **Filter log file name...** and click **Refresh** **`(2)`**.
3. The currently written log file is marked **`Active`** **`(3)`**.
4. Click **Download (.gz)** **`(4)`** to download a **redacted** (sensitive tokens/credentials masked) and gzip-compressed log file.

> **Protection:** Concurrent downloads are capped per node (`max-concurrent-downloads: 2`) to protect Center performance.

---

### 2.8. Log Levels (Runtime Override)

![Log Levels](/static/img/center-system-monitor-log-levels.png)

**Steps:**
1. Enter a package or class name in **Filter logger name...** **`(1)`** (for example, `aka.rpa.orchestrator.service`).
2. Select **Auto-revert TTL** **`(2)`** (default **15 minutes**, max **60 minutes**) so verbose logging automatically reverts to its original level and never fills the disk.
3. Check **Apply to all HA nodes** **`(3)`** to apply across every node in the cluster, or leave unchecked to apply only to the selected node.
4. Pick the target level in **New Level** (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `OFF`) and click **Apply** **`(4)`**. The **Temporary Override** column will display the active override and its **Reverts at** timestamp.

---

### 2.9. Settings (Live Configuration)

![System Monitor Settings](/static/img/center-system-monitor-settings.png)

**Steps:**
1. Verify persistence and cluster sync badges **`(1)`** (`H2 Persisted`, `HA Redis Sync`, and `Customized` when overridden from `application.yml`).
2. Adjust thresholds under **Alert Thresholds** **`(3)`** (CPU, JVM Heap, Disk Usage, Disk ETA, DB Ping, DB Log Space, DB Tablespace, CleanData Max Stale, Async Pool Queue %, Backlog tasks, and saturation toggle).
3. Configure **Alert Delivery & Anti-Spam** **`(4)`** (enable/disable alerts, **Sustained Breaches**, **Alert Cooldown**, comma-separated **Email Recipients**, and **Webhook URL**), plus **History & Inspection Intervals** further down.
4. Click **Save Settings** **`(2)`** to apply immediately across the cluster with **no restart required**, or click **Reset Defaults** **`(2)`** to restore `application.yml` defaults.

> **Read-Only Guards:** Core memory/stream limits, `H2 Database Path`, `Log Directory`, and scheduler intervals shown at the bottom of the page are read-only and must be edited in `application.yml` followed by a restart.

---

## 3. Default Configuration Reference

| Property (`application.system-monitor.*`) | Default | Description |
| :--- | :--- | :--- |
| `enabled` | `false` | Master switch for System Monitor |
| `metrics-interval-ms` | `10000` (10s) | Metrics sampling and HA heartbeat interval |
| `alert-eval-interval-ms` | `30000` (30s) | Alert rule evaluation interval |
| `alert-sustained-breaches` | `2` | Consecutive breached cycles required before firing an alert |
| `alert-cooldown-minutes` | `30` | Minimum wait before re-sending notifications for the same alert |
| `cpu-warning-percent` / `cpu-critical-percent` | `85%` / `95%` | Center App CPU thresholds |
| `heap-warning-percent` / `heap-critical-percent` | `80%` / `90%` | JVM Heap utilization thresholds |
| `disk-warning-percent` / `disk-critical-percent` | `80%` / `90%` | Server volume utilization thresholds |
| `disk-eta-warning-hours` / `disk-eta-critical-hours` | `48h` / `12h` | Estimated hours remaining before disk fills |
| `db-ping-warning-ms` / `db-ping-critical-ms` | `300ms` / `1000ms` | Database ping latency thresholds |
| `db-log-warning-percent` / `db-log-critical-percent` | `75%` / `85%` | DB transaction/archive log usage thresholds |
| `db-tablespace-warning-percent` / `db-tablespace-critical-percent` | `80%` / `90%` | DB tablespace usage thresholds |
| `clean-data-max-stale-days` | `7` days | Max days without a completed CleanData run before alerting |
| `async-pool-queue-warning-percent` / `critical-percent` | `70%` / `90%` | Async Thread Pool queue fill thresholds |
| `async-pool-backlog-warning-tasks` | `5000` | Queued task count that warns regardless of queue capacity (`0` = off) |
| `history.retention-days` | `7` days | H2 metric history retention (configurable `1–30` days in UI) |

---

## 4. Troubleshooting

| Symptom | Cause & Resolution |
| :--- | :--- |
| **Page shows "System Monitor is currently disabled"** | Set `application.system-monitor.enabled: true` in `application-prod.yml` on all nodes and restart Tomcat. |
| **An HA node shows `STALE` or disappears** | The node stopped, experienced a long GC pause (`> 60s` without heartbeat), or lost Redis connectivity. Check Tomcat service status and Redis connectivity on that node. |
| **`H2 Write Paused` badge appears** | Free disk space on the H2 volume dropped below `pause-write-min-free-mb` (`512 MB`). Free up disk space; H2 persistence resumes automatically (`1h` in-memory charts continue working meanwhile). |
| **DB metric shows `Permission needed`** | The application DB user lacks read-only privileges on system monitoring views. Use **Copy SQL** on the UI to share the suggested `GRANT` with your DBA, or refer to [Database Permissions for System Monitor](./database-permissions.md). |
| **Email / Webhook alerts are not received** | Open **Diagnostics & Alerts** and click **Send Test Alert**. Verify Center SMTP configuration, **Email Recipients**, **Webhook URL**, and that **Enable automated alert evaluation & dispatch** is checked in **Settings**. |
| **Clicking `Sync` on Largest Tables does not refresh immediately** | Table-size sync is throttled to **once per minute cluster-wide** to protect the database. Wait 60 seconds and click **Sync** again. |
