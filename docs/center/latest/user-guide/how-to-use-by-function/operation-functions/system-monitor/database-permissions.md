---
id: database-permissions
title: Database Permissions for System Monitor
sidebar_label: Database Permissions
sidebar_position: 2
description: Optional read-only database privileges and DBA GRANT statements for System Monitor database health and largest tables inspection.
displayed_sidebar: centerSidebar
---

# Database Permissions for System Monitor

Database monitoring checks in **System Monitor → Diagnostics & Alerts** (**Database Health & Space** and **Largest Tables**) query **database system views using the application's own database account** (read-only, no writes).

If the account lacks a privilege, **akaBot Center continues running normally**. The affected metric displays `INSUFFICIENT_PRIVILEGE` (`Permission needed`) along with an informational **"Database permissions not granted"** panel showing: what privilege is missing, what it unlocks, which account to grant it to, who can grant it, resolution steps, and a **suggested `GRANT` SQL** pre-filled with the account name (with a **Copy SQL** button).

- This panel is **informational only**. akaBot Center **never executes `GRANT` statements automatically**; the Copy button only copies the SQL to the clipboard so an administrator can send it to the DBA.
- Granting these privileges is optional: all other monitoring panels continue to work normally.
- None of the privileges below is a full DBA role; each grants **read-only** access to monitoring metadata.

> Replace `<app_db_user>` and `<app_login>` with the application DB account (`spring.datasource.username`; shown in the UI under **Grant to**), and `<app_database>` with the database name.

**Terms used on this page**

- **DBA:** the database administrator, who is allowed to grant privileges.
- **Privilege / `GRANT`:** a permission given to a database account, and the SQL command that gives it.
- **Transaction log / WAL / binary log:** files where the database records every change. SQL Server and Oracle call them transaction log and archive log, PostgreSQL calls them WAL, and MySQL/MariaDB call them binary log.
- **Tablespace:** a storage area in the database where data is kept.
- **Blocking session:** a database session waiting because another session holds a lock.

---

## Summary

| Database | Privilege | Priority | Unlocks |
| :--- | :--- | :--- | :--- |
| **SQL Server** | `VIEW SERVER STATE` (2022+: `VIEW SERVER PERFORMANCE STATE`) | Recommended (the UI may show it as Optional when log % is readable) | Transaction log %, log alerts, blocking sessions across all connections |
| **SQL Server** | `VIEW DATABASE STATE` + `VIEW DEFINITION` (2022+: `VIEW DATABASE PERFORMANCE STATE` + `VIEW SECURITY DEFINITION`) | Recommended | Largest Tables |
| **Azure SQL Database** | `VIEW DATABASE STATE` | Recommended | Transaction log %, log alerts |
| **Oracle** | `SELECT` on `SYS.DBA_TABLESPACE_USAGE_METRICS` | Recommended | Tablespace usage %, tablespace alerts |
| **Oracle** | `SELECT` on `SYS.V_$RECOVERY_FILE_DEST` | Recommended | Fast Recovery Area (the disk area Oracle uses for backups and archived logs) usage %, alerts |
| **PostgreSQL** | `pg_monitor` role | Optional | WAL (write-ahead log) directory size |
| **MySQL** | `REPLICATION CLIENT` | Optional | Total binary log size (the log of all data changes) |
| **MariaDB** | `BINLOG MONITOR` (10.5+) | Optional | Total binary log size |

**No extra privileges needed for:** DB ping/latency, CleanData health, SQL Server data files (`sys.database_files`), PostgreSQL database size, and **Largest Tables** on Oracle, PostgreSQL, and MySQL/MariaDB.

---

## SQL Server

A **login** is the account used to sign in to the SQL Server instance. A **database user** is that account's identity inside one database. They usually have the same name, but each privilege below must be granted to the right one, as the comments show.

```sql
-- Transaction log % + blocking across all connections. Grant to LOGIN, run by sysadmin
USE [master];
GRANT VIEW SERVER STATE TO [<app_login>];
-- SQL Server 2022+ narrower equivalent:
-- GRANT VIEW SERVER PERFORMANCE STATE TO [<app_login>];

-- Largest Tables. Grant to DATABASE USER, run by sysadmin or db_owner
USE [<app_database>];
GRANT VIEW DATABASE STATE TO [<app_db_user>];
GRANT VIEW DEFINITION TO [<app_db_user>];
-- SQL Server 2022+ narrower equivalents:
-- GRANT VIEW DATABASE PERFORMANCE STATE TO [<app_db_user>];
-- GRANT VIEW SECURITY DEFINITION TO [<app_db_user>];
```

- Without `VIEW SERVER STATE`, `sys.dm_exec_requests` only returns the current session, so blocking session count stays near `0` without erroring. The UI may still show this privilege as **Optional** when the log % is readable. In that case the privilege is needed mainly to see blocking sessions from all connections.
- If the application account is `db_owner` or schema owner, `VIEW DEFINITION` is typically already granted.

### Azure SQL Database

Server-level permissions cannot be granted on Azure SQL Database, so `sys.dm_exec_requests` is always scoped to the current connection.

```sql
-- Run by server admin or Microsoft Entra admin in the application database
GRANT VIEW DATABASE STATE TO [<app_db_user>];
```

On Basic, S0, S1, and elastic pool tiers, reading log % requires server admin, Entra admin, or membership in `##MS_ServerStateReader##`.

---

## Oracle

Run as **SYS** or a user with **SYSDBA**. Oracle usernames are uppercase.

```sql
GRANT SELECT ON SYS.DBA_TABLESPACE_USAGE_METRICS TO <app_db_user>;
GRANT SELECT ON SYS.V_$RECOVERY_FILE_DEST TO <app_db_user>;

-- Alternative broader role (grants read access to the full data dictionary):
-- GRANT SELECT_CATALOG_ROLE TO <app_db_user>;
```

- Grant directly on `V_$RECOVERY_FILE_DEST` (with underscore); `V$RECOVERY_FILE_DEST` is a synonym and cannot be granted directly.
- If the database has **no Fast Recovery Area configured** (`db_recovery_file_dest` empty), DB Log Space shows `Not configured` (`UNSUPPORTED`), which is not a missing privilege.
- **Largest Tables** reads `USER_SEGMENTS`, `USER_INDEXES`, `USER_LOBS`, and `USER_TABLES` (no extra privileges required). Row counts come from optimizer statistics (`DBMS_STATS`).

---

## PostgreSQL

Run as **superuser**:

```sql
GRANT pg_monitor TO "<app_db_user>";
```

- `pg_monitor` is available starting with PostgreSQL 10.
- PostgreSQL has no fixed capacity cap for data or WAL, so rely on server **Disk Usage** alerts.

---

## MySQL / MariaDB

Run as **root** or a user with `GRANT OPTION`. The UI displays the account in `user@host` format matching the `GRANT` syntax:

```sql
-- MySQL
GRANT REPLICATION CLIENT ON *.* TO '<app_db_user>'@'<host>';

-- MariaDB 10.5+ (older versions use REPLICATION CLIENT)
GRANT BINLOG MONITOR ON *.* TO '<app_db_user>'@'<host>';
```

- If **binary logging is disabled** (`log_bin=OFF`), DB Log Space shows `Not configured` (`UNSUPPORTED`) with `"Binary logging is disabled"`. No privilege is needed in that case.
- **Largest Tables** reads `information_schema.TABLES`; InnoDB row counts and sizes are estimates and may be cached up to 24 hours on MySQL 8 (`information_schema_stats_expiry`).

---

## Verifying After the DBA Grants Privileges

1. Open **System Monitor → Diagnostics & Alerts** and click **Check Now** (or wait for the next DB inspection cycle, default 60 seconds).
2. Granted privileges disappear from the **Database permissions not granted** panel and the corresponding metrics populate.
3. For **Largest Tables**, click **Sync** (at most once per minute cluster-wide).
