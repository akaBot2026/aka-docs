---
id: database-permissions
title: Quyền database cho System Monitor
sidebar_label: Quyền Database
sidebar_position: 2
description: "Các quyền đọc database tùy chọn và câu lệnh GRANT mẫu cho DBA để mở khóa giám sát dung lượng DB và Bảng lớn nhất trên System Monitor."
displayed_sidebar: centerSidebar
---

# Quyền database cho System Monitor

Các mục giám sát database trong **System Monitor → Chẩn đoán & Cảnh báo** (**Sức khỏe & Dung lượng Database** và **Bảng lớn nhất**) đọc **view hệ thống của DB bằng chính tài khoản DB mà ứng dụng đang dùng** (chỉ đọc, không ghi gì).

Nếu tài khoản thiếu quyền, **akaBot Center vẫn chạy bình thường**. Mục bị thiếu quyền sẽ hiện `INSUFFICIENT_PRIVILEGE` (`Chưa cấp quyền`), kèm khung **"Quyền database chưa được cấp"** cho biết: cần quyền gì, mở khóa được gì, cấp cho tài khoản nào, ai có thể cấp, cách xử lý và **câu lệnh `GRANT` gợi ý** đã điền sẵn tên tài khoản (có nút **Sao chép SQL**).

- Khung này **chỉ để tham khảo**. Ứng dụng **không bao giờ tự chạy câu lệnh `GRANT`**; nút sao chép chỉ chép vào clipboard để admin gửi DBA.
- Việc cấp quyền là tùy chọn: các mục giám sát khác vẫn hoạt động bình thường.
- Không quyền nào dưới đây là quyền DBA đầy đủ; mỗi quyền chỉ cho phép **đọc** thông tin giám sát.

> Khi chép câu lệnh mẫu từ tài liệu này, thay `<app_db_user>` và `<app_login>` bằng tài khoản DB của ứng dụng (`spring.datasource.username`; hiển thị trên màn hình ở mục **Cấp cho**), và `<app_database>` bằng tên database.

**Thuật ngữ dùng trong trang này**

- **DBA:** quản trị viên database, người có quyền cấp quyền.
- **Quyền (privilege) / `GRANT`:** quyền được cấp cho một tài khoản database, và câu lệnh SQL dùng để cấp quyền đó.
- **Transaction log / WAL / binary log:** các file mà database dùng để ghi lại mọi thay đổi. SQL Server và Oracle gọi là transaction log và archive log, PostgreSQL gọi là WAL, MySQL/MariaDB gọi là binary log.
- **Tablespace:** vùng lưu trữ trong database nơi dữ liệu được lưu.
- **Blocking session:** phiên database phải chờ vì phiên khác đang giữ khóa (lock).

---

## Tổng hợp

| Database | Quyền | Mức độ | Mở khóa |
| :--- | :--- | :--- | :--- |
| **SQL Server** | `VIEW SERVER STATE` (2022+: `VIEW SERVER PERFORMANCE STATE`) | Nên có (màn hình có thể hiện là Tùy chọn khi đọc được `%` log) | `%` transaction log, cảnh báo log, blocking sessions của mọi kết nối |
| **SQL Server** | `VIEW DATABASE STATE` + `VIEW DEFINITION` (2022+: `VIEW DATABASE PERFORMANCE STATE` + `VIEW SECURITY DEFINITION`) | Nên có | Bảng lớn nhất |
| **Azure SQL Database** | `VIEW DATABASE STATE` | Nên có | `%` transaction log, cảnh báo log |
| **Oracle** | `SELECT` trên `SYS.DBA_TABLESPACE_USAGE_METRICS` | Nên có | `%` dùng tablespace, cảnh báo tablespace |
| **Oracle** | `SELECT` trên `SYS.V_$RECOVERY_FILE_DEST` | Nên có | `%` dùng Fast Recovery Area (vùng đĩa Oracle dùng để lưu bản sao lưu và archive log), cảnh báo |
| **PostgreSQL** | role `pg_monitor` | Tùy chọn | Dung lượng thư mục WAL (write-ahead log) |
| **MySQL** | `REPLICATION CLIENT` | Tùy chọn | Tổng dung lượng binary log (log ghi lại mọi thay đổi dữ liệu) |
| **MariaDB** | `BINLOG MONITOR` (10.5+) | Tùy chọn | Tổng dung lượng binary log |

**Không cần thêm quyền:** ping/độ trễ DB, sức khỏe CleanData, file dữ liệu SQL Server (`sys.database_files`), dung lượng DB PostgreSQL, và **Bảng lớn nhất** trên Oracle, PostgreSQL, MySQL/MariaDB.

---

## SQL Server

**Login** là tài khoản dùng để đăng nhập vào instance SQL Server. **Database user** là danh tính của tài khoản đó bên trong một database. Hai loại này thường trùng tên, nhưng mỗi quyền bên dưới phải được cấp đúng đối tượng như chú thích trong câu lệnh.

```sql
-- % transaction log + blocking của mọi kết nối. Cấp cho LOGIN, chạy bởi sysadmin
USE [master];
GRANT VIEW SERVER STATE TO [<app_login>];
-- SQL Server 2022+ có thể dùng quyền hẹp hơn:
-- GRANT VIEW SERVER PERFORMANCE STATE TO [<app_login>];

-- Bảng lớn nhất. Cấp cho DATABASE USER, chạy bởi sysadmin hoặc db_owner
USE [<app_database>];
GRANT VIEW DATABASE STATE TO [<app_db_user>];
GRANT VIEW DEFINITION TO [<app_db_user>];
-- SQL Server 2022+:
-- GRANT VIEW DATABASE PERFORMANCE STATE TO [<app_db_user>];
-- GRANT VIEW SECURITY DEFINITION TO [<app_db_user>];
```

- Nếu thiếu `VIEW SERVER STATE`, `sys.dm_exec_requests` chỉ trả về session hiện tại nên số blocking sessions gần như luôn bằng `0` mà không báo lỗi. Màn hình có thể vẫn hiện quyền này ở mức **Tùy chọn** khi đọc được `%` log. Khi đó quyền này chủ yếu cần để xem blocking sessions của mọi kết nối.
- Nếu tài khoản ứng dụng là `db_owner` hoặc owner của schema, thường đã có sẵn `VIEW DEFINITION`.

### Azure SQL Database

Không cấp được quyền cấp server nên `sys.dm_exec_requests` luôn chỉ thấy kết nối hiện tại.

```sql
-- Chạy bởi server admin / Microsoft Entra admin trong database của ứng dụng
GRANT VIEW DATABASE STATE TO [<app_db_user>];
```

Với gói Basic, S0, S1 và elastic pool, `%` log cần server admin, Entra admin hoặc thành viên server role `##MS_ServerStateReader##`.

---

## Oracle

Chạy bởi **SYS** hoặc user có **SYSDBA**. Tên user Oracle viết HOA.

```sql
GRANT SELECT ON SYS.DBA_TABLESPACE_USAGE_METRICS TO <app_db_user>;
GRANT SELECT ON SYS.V_$RECOVERY_FILE_DEST TO <app_db_user>;

-- Hoặc role rộng hơn (đọc được toàn bộ data dictionary):
-- GRANT SELECT_CATALOG_ROLE TO <app_db_user>;
```

- Phải grant trực tiếp trên `V_$RECOVERY_FILE_DEST` (có dấu gạch dưới); `V$RECOVERY_FILE_DEST` chỉ là synonym nên không grant trực tiếp được.
- Nếu database **không cấu hình Fast Recovery Area** (`db_recovery_file_dest` để trống), mục log space hiện `Không cấu hình` (`UNSUPPORTED`) — đây không phải lỗi thiếu quyền.
- **Bảng lớn nhất** đọc `USER_SEGMENTS`, `USER_INDEXES`, `USER_LOBS`, `USER_TABLES` nên không cần quyền thêm. Số dòng lấy từ thống kê optimizer (`DBMS_STATS`).

---

## PostgreSQL

Chạy bởi **superuser**:

```sql
GRANT pg_monitor TO "<app_db_user>";
```

- `pg_monitor` có từ PostgreSQL 10.
- PostgreSQL không có giới hạn dung lượng cố định cho data hay WAL, nên cần dựa vào cảnh báo **ổ đĩa** của máy chủ DB.

---

## MySQL / MariaDB

Chạy bởi **root** hoặc user có `GRANT OPTION`. Màn hình hiển thị tài khoản dạng `user@host` đúng với cú pháp `GRANT`:

```sql
-- MySQL
GRANT REPLICATION CLIENT ON *.* TO '<app_db_user>'@'<host>';

-- MariaDB 10.5+ (bản cũ hơn dùng REPLICATION CLIENT)
GRANT BINLOG MONITOR ON *.* TO '<app_db_user>'@'<host>';
```

- Nếu server **tắt binary log** (`log_bin=OFF`), mục log space hiện `Không cấu hình` (`UNSUPPORTED`) kèm ghi chú `"Binary logging is disabled"`. Trường hợp này không cần cấp quyền.
- **Bảng lớn nhất** đọc từ `information_schema.TABLES`; số dòng và dung lượng InnoDB là ước tính và MySQL 8 có thể cache tới 24 giờ (`information_schema_stats_expiry`).

---

## Kiểm tra sau khi DBA cấp quyền

1. Mở **System Monitor → Chẩn đoán & Cảnh báo** và bấm **Kiểm tra ngay** (hoặc chờ chu kỳ kiểm tra DB, mặc định 60 giây).
2. Quyền đã cấp sẽ biến mất khỏi khung **Quyền database chưa được cấp** và mục tương ứng hiện số liệu.
3. Với **Bảng lớn nhất**, bấm **Đồng bộ** (tối đa 1 lần/phút toàn cụm).
