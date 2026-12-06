---
id: configuration-reference-5x
title: "Configuration Reference (5.x)"
sidebar_label: "Configuration Reference (5.x)"
sidebar_position: 23
description: "Detailed reference of commonly used application.yml and application-prod.yml parameters for akaBot Center 5.x (including v5.0.0.5+)."
displayed_sidebar: centerSidebar
---

# akaBot Center 5.x — Configuration Reference

This page documents the most commonly configured parameters in `application-prod.yml` and `application.yml` (located under `TOMCAT\webapps\ROOT\WEB-INF\classes\config`) for **akaBot Center 5.x** (including `v5.0.0.5+`).

:::info Upgrading from 4.x?
See [Migrate akaBot Center to a New Server and Upgrade to 5.x](./migrate-server-upgrade-5x.md) for required breaking changes (`v4.x` to `v5.x`), backup/restore procedures, and the pre-start checklist.
:::

---

## 1. Database, HikariCP & Liquibase

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `spring.datasource.url` | MySQL localhost | JDBC connection URL for the Center database. | Must match your DB engine (MySQL, MariaDB, SQL Server, Oracle, PostgreSQL). |
| `spring.datasource.username` / `password` | `root` | Database credentials used by Center and Liquibase. | Account needs schema upgrade permissions during upgrades. |
| `spring.datasource.driverClassName` | `com.mysql.cj.jdbc.Driver` | JDBC driver class. | Pair MySQL URL with `com.mysql.cj.jdbc.Driver` and MariaDB URL (`jdbc:mariadb://`) with `org.mariadb.jdbc.Driver`. |
| `spring.jpa.database` | `MYSQL` | Spring JPA database enum. | Use `MYSQL` *(for both MySQL and MariaDB)*, `SQL_SERVER`, `ORACLE`, or `POSTGRESQL`. |
| `spring.jpa.database-platform` | `org.hibernate.dialect.MySQLDialect` | Hibernate 7 SQL dialect. | Always use unversioned dialects (`SQLServerDialect`, `OracleDialect`, `MySQLDialect`, `MariaDBDialect`, `PostgreSQLDialect`). |
| `spring.datasource.hikari.maximum-pool-size` | `100` | Maximum simultaneous DB connections per Center node. | Ensure `maximum-pool-size × number_of_nodes` stays below your DB server's connection limit. |
| `spring.datasource.hikari.minimum-idle` | `10` | Minimum idle DB connections kept warm. | Keep `10–20` for steady production load. |
| `spring.datasource.hikari.connection-timeout` | `60000` (ms) | Max time a request waits for a DB connection from the pool. | Keep `30000–60000` ms. |
| `spring.datasource.hikari.leak-detection-threshold` | `960000` (ms) | Logs a stack trace warning if a DB connection is held longer than this (`0` disables). | **Keep greater than `export-config.log.query-timeout-ms`** (`900000` ms) so legitimate large exports do not trigger false warnings. |
| `spring.datasource.hikari.data-source-properties.oracle.jdbc.ReadTimeout` | *(commented)* `960000` (ms) | Oracle socket read timeout. | Uncomment on Oracle to bound dead TCP sockets; keep greater than `900000` ms. |
| `spring.datasource.hikari.data-source-properties.oracle.net.CONNECT_TIMEOUT` | *(commented)* `10000` (ms) | Oracle TCP connect timeout. | Uncomment on Oracle (`10000` ms recommended). |
| `application.liquibase.lock-wait-minutes` | `60` | Minutes to wait for the Liquibase lock during startup. | Useful in HA clusters during first-time online index creation on large tables (`v5.0.0.5+`). |

---

## 2. Search Backend (Lucene / Elasticsearch)

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `spring.jpa.properties.hibernate.search.backend.type` | `lucene` | Full-text search backend (`lucene` or `elasticsearch`). | Use `lucene` for standalone; use `elasticsearch` for HA clusters so all nodes share one index. |
| `spring.jpa.properties.hibernate.search.backend.directory.root` | `indexes/` | Local disk folder for Lucene indexes. | Point to fast local SSD storage with sufficient free space. |
| `spring.jpa.properties.hibernate.search.backend.hosts` | *(commented)* `localhost:9200` | Elasticsearch host(s) when `type: elasticsearch`. | Set to your Elasticsearch endpoint(s). |
| `spring.jpa.properties.hibernate.search.backend.username` / `password` | *(empty)* | Elasticsearch authentication credentials. | Required when Elasticsearch security is enabled. |

---

## 3. Cache & High Availability (HA)

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `cache.mode` | `0` | Cache & cluster coordination mode (`0` = Ehcache standalone, `1` = Redis HA). | Set `1` on **every node** in an HA cluster. |
| `jhipster.cache.redis.server` | `redis://localhost:6379` | Redis connection URI (URL-encode `@` in passwords as `%40`). | Required when `cache.mode=1`. Comma-separate nodes when `cluster: true`. |
| `jhipster.cache.redis.cluster` | `false` | Enables Redis Cluster mode. | Set `true` only when connecting to a Redis Cluster. |
| `jhipster.cache.redis.expiration` | `3600` (s) | Default Redis cache TTL. | Leave at `3600` unless memory tuning is needed. |
| `application.web-socket.sync-event` | `false` | Broadcasts WebSocket UI updates across HA nodes via Redis. | **Set `true` in HA mode** (`cache.mode=1`) so all users see live job/alert updates regardless of which node they hit. |

---

## 4. ActiveMQ & Queue Processing

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `server.activemq.producer-connections` | `8` | Pooled ActiveMQ producer connections per node (`v5.0.0.5+`). | Replaces legacy `max-connections: 300` (now ignored to prevent exhausting broker limits). |
| `server.activemq.consumer-connections` | `4` | Shared physical connections for Agent Pool and Queue Trigger consumers (`v5.0.0.5+`). | Increase slightly only if running hundreds of concurrent queues per node. |
| `server.activemq.log-prefetch` | `20` | Max log batches prefetched in JVM heap per log consumer thread (`v5.0.0.5+`). | Kept low (was `1000`) to prevent OutOfMemoryError under log bursts. |
| `server.activemq.log-concurrency` | `4` | Number of log consumer threads per node (`v5.0.0.5+`). | Increase to `6–8` only on high-volume log environments with spare DB capacity. |
| `server.activemq.get-transaction-timeout-ms` | `20000` (ms) | Max processing time for `Get Transaction Item` (`v5.0.0.5+`). | **Must stay below the Agent's 30,000 ms HTTP timeout** to avoid stuck `InProgress` items. |
| `server.activemq.get-transaction-max-concurrent` | `50` | Max concurrent `Get Transaction Item` calls per node (`v5.0.0.5+`). | Protects HikariPool and ActiveMQ under high Agent concurrency. |
| `server.activemq.max-redeliveries` | `20` | Exponential-backoff redeliveries before moving a message to DLQ. | Leave default unless troubleshooting poison messages. |
| `server.activemq.dlq-max-republish` | `1` | Max times a DLQ item is republished before marking Expired. | Prevents infinite DLQ loops. |
| `application.queue.publish-reconcile.enabled` | `true` | Automatically re-sends Agent Pool items whose ActiveMQ message was never published or lost (`v5.0.0.5+`). | Keep `true` for reliable Agent Pool processing. |

---

## 5. Email & SMTP Delivery

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `spring.mail.host` / `port` | `mail.domain` / `587` | SMTP server address and port. | Configure for your organization's mail relay (`25`, `465`, or `587`). |
| `spring.mail.username` / `password` | — | SMTP authentication credentials. | Required when `mail.smtp.auth: true`. |
| `spring.mail.properties.mail.smtp.auth` / `starttls.enable` | `true` / `true` | Enables SMTP authentication and STARTTLS. | Adjust to match your SMTP relay security policy. |
| `spring.mail.properties.mail.smtp.connectiontimeout` / `timeout` / `writetimeout` | `15000` / `30000` / `30000` (ms) | Explicit SMTP socket timeouts (`v5.0.0.5+`). | **Keep set in production** so a stalled mail relay cannot block mail threads forever. |
| `jhipster.mail.from` | `akaBot@localhost` | Sender address (`From`) for outgoing emails. | Set to a valid domain address allowed by your SMTP relay. |
| `jhipster.mail.base-url` | `http://localhost:9000` | Public Center URL embedded in activation/reset/notification emails. | **Always set to your real public Center URL** (e.g., `https://center.company.com`). |
| `application.mail.rate-limit-per-minute` | `30` | Max emails sent per minute (cluster-wide via Redis when `cache.mode=1`) (`v5.0.0.5+`). | Match your SMTP relay's per-minute limit (Exchange/Microsoft 365 typically enforces `30/min`). |
| `application.mail.retry.max-attempts` | `5` | Total send attempts for transient SMTP `4xx` errors (`v5.0.0.5+`). | Permanent `5xx` errors fail immediately without retrying. |
| `application.mail.retry.backoff-millis` | `5000,15000,35000,65000` | Non-blocking delay schedule between retries (total `120s`). | Keep total backoff above `60s` so per-minute SMTP quotas reset. |
| `application.mail.retry.jitter-percent` | `20` | Random jitter (`±20%`, clamped `0–50`) on retry delays. | Prevents synchronized retry spikes across nodes. |

---

## 6. Authentication, Security & MFA

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `jhipster.security.authentication.jwt.base64-secret` | *(template value)* | Signing secret for JWT tokens. | **Generate a unique Base64 secret** (min 64 bytes) and keep it identical on all HA nodes. |
| `jhipster.security.authentication.jwt.token-validity-in-seconds` | `86400` (24h) | Standard login session duration. | Lower (e.g., `28800` for 8h) for stricter security policies. |
| `jhipster.security.authentication.jwt.token-validity-in-seconds-for-remember-me` | `2592000` (30d) | "Remember me" session duration. | Reduce if required by corporate policy. |
| `mfa-config.display.enabled` / `required` | `false` / `false` | Enables or enforces Multi-Factor Authentication (MFA). | Set `enabled: true` to allow MFA; set `required: true` to mandate it for users. |
| `mfa-config.otp-max-failure-count` | `3` | Max consecutive invalid OTP attempts before lockout. | Adjust between `3` and `5`. |
| `ldap-servers-list.configurations[*].enable` | `false` | Enables Active Directory / LDAP login. | Also configure `url`, `port`, `baseDn`, `userDn`, `notSyncUser`, and `roleDefault`. See [Configure LDAP](./configure-ldap.md). |
| `oauth2.enable` | `false` | Enables Azure AD OAuth2 SSO login. | Set `client-id`, `client-secret`, `redirect-uri`, and `tenantId` URIs when `true`. |
| `spring.cloud.aws.secretsmanager.enabled` | `false` | Loads secrets from AWS Secrets Manager. | Enable only when running on AWS with Secrets Manager configured. |

---

## 7. Triggers & Async Thread Pools (`v5.0.0.5+`)

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `application.trigger.max-event-age-minutes` | `30` | Skips stale immediate trigger events older than this (`0` disables). | Prevents outdated actions firing after heavy backlogs. Timeout triggers are never skipped. |
| `application.trigger.timeout-sweep.enabled` | `true` | Runs periodic recovery sweep for missed timeout triggers. | Keep `true` for HA and ActiveMQ restart resilience. |
| `application.trigger.timeout-sweep.interval-ms` | `60000` (ms) | Sweep interval (`30000–120000` ms). | Only one node runs per cycle in HA mode. |
| `application.trigger.timeout-sweep.grace-seconds` | `300` (s) | Extra wait past due time so the primary timer fires first. | Lower only if faster fallback recovery is needed. |
| `application.trigger.timeout-sweep.lookback-hours` | `48` (h) | Ignores jobs that entered their state earlier than this. | Prevents triggering on old zombie jobs after a deploy. |
| `application.trigger-async.max-pool-size` / `queue-capacity` | `50` / `5000` | Dedicated thread pool for Trigger evaluation. | **Keep `max-pool-size` at or below 50% of `hikari.maximum-pool-size`** so trigger bursts do not starve Agent heartbeats. |
| `application.outbound-io-async.max-pool-size` / `queue-capacity` | `20` / `10000` | Dedicated thread pool for Webhooks and Agent Pool callbacks. | Isolated from Mail so email bursts cannot delay webhooks. |
| `application.mail-async.max-pool-size` / `queue-capacity` | `4` / `2000` | Dedicated small pool for outgoing emails. | Lower `max-pool-size` if your SMTP relay rejects concurrent connections (`421 4.3.2`). |
| `application.queue-statistic-async.max-pool-size` / `queue-capacity` | `8` / `20000` | Dedicated pool for queue statistic updates. | Falls back automatically to coalescing recount if saturated. |

---

## 8. Data Maintenance, Clean Data, Retention & Exports

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `application.clean-data.batch-size` | `2000` | Rows deleted per batch during Clean Data runs (`v5.0.0.5+`). | Lower to `1000` if DB I/O spikes during cleanup. |
| `application.clean-data.sleep-ms` | `100` (ms) | Pause between cleanup batches. | Increase (e.g., `300–500`) to reduce DB load on busy systems. |
| `application.clean-data.search-sync-mode` / `log-search-sync-mode` | `PURGE` / `PURGE` | Post-clean search index sync (`PURGE`, `MASS_INDEX`, or `NONE`). | Keep `PURGE` for fast incremental cleanup without full reindexing. |
| `application.clean-data.max-duration-minutes` | `180` | Max runtime per cleanup job before stopping safely. | Increase only for very large historical backlogs. |
| `application.data-maintenance.pool-guard.max-active-percent` | `70` | Pauses bulk cleanup when HikariPool usage exceeds this %. | Protects live production traffic during maintenance. |
| `retention.workflow.enable` / `cron` | `true` / `0 0 2 * * ?` | Daily scheduled workflow retention cleanup (02:00). | Adjust cron to your off-peak maintenance window. |
| `retention.workflow.default-days` / `default-log-only` | `30` / `true` | Default retention age (days) and whether to delete logs only. | Set per-workflow policies in the UI when needed. |
| `application.workflow-delete.batch-timeout-seconds` | `120` (s) | Per-batch transaction timeout for async workflow deletion (`v5.0.0.5+`). | Increase only if deleting workflows with millions of related rows on slow storage. |
| `export-config.log.max-rows-per-file` | `1000000` | Max rows per exported log file. | Lower if users experience memory issues opening huge Excel files. |
| `export-config.log.query-timeout-ms` | `900000` (15m) | Total time budget per log export (`v5.0.0.5+`). | Must remain **less than `hikari.leak-detection-threshold`**. |
| `export-config.log.max-concurrent` / `export-config.queue.max-concurrent` | `4` / `8` | Max simultaneous exports per node (`v5.0.0.5+`). | Prevents concurrent exports from exhausting DB and JVM heap. |

---

## 9. Outbound HTTP, Webhooks & Integrations

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `network.http.connect-timeout-ms` / `response-timeout-ms` | `15000` / `60000` (ms) | Timeouts for Trigger `Call API` and Agent Pool callbacks (`v5.0.0.5+`). | Raise `response-timeout-ms` (up to `120000`) only for slow external APIs. |
| `network.http.max-conn-per-route` / `max-conn-total` | `20` / `100` | Pooled outbound HTTP connections. | Increase if calling many external APIs simultaneously. |
| `network.webhook-http.connect-timeout-ms` / `response-timeout-ms` | `5000` / `10000` (ms) | Short timeouts for webhook notifications (`v5.0.0.5+`). | Keep short so unreachable webhook targets do not stall delivery threads. |
| `application.webhook.circuit-breaker.failure-threshold` | `5` | Consecutive failures before pausing a failing webhook (`v5.0.0.5+`). | Backoff scales from `60000` ms up to `600000` ms. |
| `application.webhook.rate-limiter.limit-for-period` | `5` | Max webhook calls per webhook per second (`v5.0.0.5+`). | Excess bursts are dropped fail-fast instead of queuing indefinitely. |
| `data-service.enabled` / `insight.enabled` / `app-connect.enabled` | `false` | Enables optional add-on modules (Data Service, Insights, Integration Service). | Also configure matching `frontend-url` and `backend-url` when enabled. |

---

## 10. Logging, Encoding, System Monitor & UI Settings

| Parameter | Default | Purpose | When to Tune & Safety Notes |
| --- | --- | --- | --- |
| `logging.level.ROOT` | `ERROR` | Root application log level. | Keep `ERROR` (or `WARN`) in production; never leave `DEBUG` enabled long-term. |
| `spring.servlet.encoding.charset` / `force-response` | `utf-8` / `true` | Forces UTF-8 encoding on HTTP responses. | Required in Spring Boot 4 (`v5.x`) for Vietnamese/Japanese characters. |
| `spring.servlet.multipart.max-file-size` / `max-request-size` | `200MB` / `200MB` | Max upload size for packages and attachments (`application.yml`). | Increase if deploying RPA packages larger than 200 MB (also check Tomcat `maxPostSize`). |
| `application.system-monitor.enabled` | `false` | Enables the **System Monitor** console (`v5.0.0.5+`). | Opt-in: set `true` on every node and restart Tomcat. See [System Monitor User Guide](/docs/center/latest/user-guide/how-to-use-by-function/operation-functions/system-monitor/system-monitor-guide.md). |
| `calendar-setting.make-up-workday.sync-cron` / `time-zone` / `lookahead-days` | `0 5 0 * * *` / `""` / `14` | Daily sync for make-up workday schedules. | Set `time-zone` (e.g., `Asia/Ho_Chi_Minh`) if server OS timezone differs from business timezone. |
| `settings.audit-logs.default-filter-days` / `max-filter-days` | `30` / `60` | Default and max date range (days) for Audit Log queries/exports. | Keep `max-filter-days` reasonable to protect DB performance. |
| `help.*` | akaBot support/doc URLs | Links shown in the top **Help** menu. | Customize if your organization hosts internal documentation or support portals. |
