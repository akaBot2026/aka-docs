---
id: database-permissions
title: "システム監視のデータベース権限"
sidebar_label: "データベース権限"
sidebar_position: 2
description: "システム監視のデータベース健全性および最大のテーブル確認で使用する任意の読み取り専用権限と DBA 向け GRANT SQL を解説します。"
displayed_sidebar: centerSidebar
---

# システム監視のデータベース権限

**システム監視 → 診断とアラート** のデータベース監視項目（**データベース健全性と容量**、**最大のテーブル**）は、**アプリケーションが使用している DB アカウントでシステムビューを読み取ります**（読み取り専用で書き込みは行いません）。

権限が不足していても **akaBot Center 本体は正常に動作します**。該当項目は `INSUFFICIENT_PRIVILEGE`（`権限が必要`）と表示され、**「付与されていないデータベース権限」** パネルに不足権限、有効になる項目、付与先アカウント、付与できる権限者、対応手順、およびアカウント名入りの **推奨 `GRANT` SQL**（**SQLをコピー** ボタン付き）が表示されます。

- このパネルは **情報提供のみ** です。akaBot Center が **`GRANT` 文を自動実行することは一切ありません**。
- 権限の付与は任意です。付与しなくても他の監視項目はすべて動作します。
- いずれの権限もフル DBA 権限ではなく、監視メタデータの **読み取り専用** 権限です。

> 本ドキュメントからコピーする場合は、`<app_db_user>` と `<app_login>` をアプリ用 DB アカウント（`spring.datasource.username`、画面の **付与先** に表示）、`<app_database>` をデータベース名に置き換えてください。

**このページで使う用語**

- **DBA:** データベース管理者。権限を付与できる担当者です。
- **権限（privilege）/ `GRANT`:** データベースアカウントに与える許可と、それを与える SQL コマンドです。
- **トランザクションログ / WAL / バイナリログ:** データベースがすべての変更を記録するファイルです。SQL Server と Oracle ではトランザクションログ・アーカイブログ、PostgreSQL では WAL、MySQL/MariaDB ではバイナリログと呼びます。
- **表領域:** データベースがデータを保管する領域です。
- **ブロック中セッション:** 他のセッションがロックを保持しているため待機しているデータベースセッション。

---

## 一覧

| データベース | 権限 | 推奨度 | 有効になる項目 |
| :--- | :--- | :--- | :--- |
| **SQL Server** | `VIEW SERVER STATE`（2022+：`VIEW SERVER PERFORMANCE STATE`） | 推奨（ログ使用率を読み取れる場合、画面では任意と表示されることがあります） | トランザクションログ使用率、ログアラート、全接続のブロック中セッション |
| **SQL Server** | `VIEW DATABASE STATE` + `VIEW DEFINITION`（2022+：`VIEW DATABASE PERFORMANCE STATE` + `VIEW SECURITY DEFINITION`） | 推奨 | 最大のテーブル |
| **Azure SQL Database** | `VIEW DATABASE STATE` | 推奨 | トランザクションログ使用率、ログアラート |
| **Oracle** | `SYS.DBA_TABLESPACE_USAGE_METRICS` の `SELECT` | 推奨 | 表領域使用率、表領域アラート |
| **Oracle** | `SYS.V_$RECOVERY_FILE_DEST` の `SELECT` | 推奨 | Fast Recovery Area（Oracle がバックアップとアーカイブログを保管するディスク領域）/ アーカイブログ使用率、アラート |
| **PostgreSQL** | `pg_monitor` ロール | 任意 | WAL（先行書き込みログ）ディレクトリ容量 |
| **MySQL** | `REPLICATION CLIENT` | 任意 | バイナリログ合計容量（データ変更をすべて記録するログ） |
| **MariaDB** | `BINLOG MONITOR`（10.5+） | 任意 | バイナリログ合計容量 |

**追加権限が不要な項目:** DB Ping／遅延、CleanData 健全性、SQL Server データファイル（`sys.database_files`）、PostgreSQL DB 容量、および Oracle / PostgreSQL / MySQL / MariaDB の **最大のテーブル**。

---

## SQL Server

**ログイン（login）** は SQL Server インスタンスにサインインするためのアカウントです。**データベースユーザー** は、そのアカウントが 1 つのデータベース内で持つ ID です。両者は通常同じ名前ですが、以下の各権限はコメントに示すとおり正しい対象に付与する必要があります。

```sql
-- トランザクションログ使用率 + 全接続のブロック監視。LOGIN に付与（sysadmin が実行）
USE [master];
GRANT VIEW SERVER STATE TO [<app_login>];
-- SQL Server 2022+ ではより狭い権限も利用可能:
-- GRANT VIEW SERVER PERFORMANCE STATE TO [<app_login>];

-- 最大のテーブル。DATABASE USER に付与（sysadmin または db_owner が実行）
USE [<app_database>];
GRANT VIEW DATABASE STATE TO [<app_db_user>];
GRANT VIEW DEFINITION TO [<app_db_user>];
-- SQL Server 2022+:
-- GRANT VIEW DATABASE PERFORMANCE STATE TO [<app_db_user>];
-- GRANT VIEW SECURITY DEFINITION TO [<app_db_user>];
```

- `VIEW SERVER STATE` がない場合、`sys.dm_exec_requests` は現在のセッションのみを返すため、エラーにはならずブロック中セッション数がほぼ `0` になります。ログ使用率を読み取れる場合、画面ではこの権限が **任意** と表示されることがあります。その場合、この権限は主に全接続のブロック中セッションを確認するために必要です。
- アカウントが `db_owner` またはスキーマ所有者の場合、`VIEW DEFINITION` は通常すでに付与されています。

### Azure SQL Database

サーバーレベル権限を付与できないため、`sys.dm_exec_requests` は常に現在の接続のみが対象になります。

```sql
-- サーバー管理者または Microsoft Entra 管理者がアプリ DB 内で実行
GRANT VIEW DATABASE STATE TO [<app_db_user>];
```

Basic、S0、S1 およびエラスティックプールでは、ログ使用率の読み取りにサーバー管理者、Entra 管理者、または `##MS_ServerStateReader##` メンバーシップが必要です。

---

## Oracle

**SYS** または **SYSDBA** 権限を持つユーザーで実行します。Oracle のユーザー名は大文字です。

```sql
GRANT SELECT ON SYS.DBA_TABLESPACE_USAGE_METRICS TO <app_db_user>;
GRANT SELECT ON SYS.V_$RECOVERY_FILE_DEST TO <app_db_user>;

-- またはより広いロール（データディクショナリ全体の読み取り）:
-- GRANT SELECT_CATALOG_ROLE TO <app_db_user>;
```

- アンダースコア付きの `V_$RECOVERY_FILE_DEST` に対して付与してください（`V$RECOVERY_FILE_DEST` はシノニムのため直接付与できません）。
- **Fast Recovery Area が未構成**（`db_recovery_file_dest` が空）の場合、DB ログ領域は `未構成`（`UNSUPPORTED`）となり権限不足ではありません。
- **最大のテーブル** は `USER_SEGMENTS`、`USER_INDEXES`、`USER_LOBS`、`USER_TABLES` を参照するため追加権限は不要です。行数はオプティマイザ統計（`DBMS_STATS`）から取得されます。

---

## PostgreSQL

**スーパーユーザー** で実行します。

```sql
GRANT pg_monitor TO "<app_db_user>";
```

- `pg_monitor` は PostgreSQL 10 以降で利用できます。
- PostgreSQL にはデータや WAL の固定上限がないため、DB サーバーの **ディスク使用率** アラートを併用してください。

---

## MySQL / MariaDB

**root** または `GRANT OPTION` を持つユーザーで実行します。画面には `GRANT` 構文と同じ `user@host` 形式で表示されます。

```sql
-- MySQL
GRANT REPLICATION CLIENT ON *.* TO '<app_db_user>'@'<host>';

-- MariaDB 10.5+（旧バージョンは REPLICATION CLIENT）
GRANT BINLOG MONITOR ON *.* TO '<app_db_user>'@'<host>';
```

- **バイナリログが無効**（`log_bin=OFF`）の場合、DB ログ領域は `未構成`（`UNSUPPORTED`）となり権限付与は不要です。
- **最大のテーブル** は `information_schema.TABLES` を参照します。InnoDB の行数・容量は推定値であり、MySQL 8 では最大 24 時間キャッシュされる場合があります（`information_schema_stats_expiry`）。

---

## 権限付与後の確認手順

1. **システム監視 → 診断とアラート** を開き、**今すぐ診断** をクリックします（または次回の DB 検査サイクル、デフォルト 60 秒を待ちます）。
2. 付与した権限が **付与されていないデータベース権限** パネルから消え、対応する指標が表示されます。
3. **最大のテーブル** は **同期** をクリックして確認します（最大 1 分に 1 回）。
