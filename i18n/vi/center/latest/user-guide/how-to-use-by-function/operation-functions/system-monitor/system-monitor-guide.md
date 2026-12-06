---
id: system-monitor-guide
title: "Hướng dẫn sử dụng & vận hành System Monitor"
sidebar_label: Hướng dẫn System Monitor
sidebar_position: 1
description: "Hướng dẫn từng bước bật, giám sát, chẩn đoán, quản lý cảnh báo và cấu hình System Monitor trên akaBot Center."
displayed_sidebar: centerSidebar
---

# Hướng dẫn sử dụng & vận hành System Monitor

**System Monitor (Giám sát hệ thống)** là công cụ giám sát, chẩn đoán sự cố và quản trị vận hành tích hợp sẵn trong **akaBot Center** (v5.0.0.5+). Chức năng này giúp quản trị viên và đội vận hành:

- Theo dõi tài nguyên thời gian thực của từng node trong chế độ **Đơn lẻ (Standalone)** hoặc **HA (Redis)** (CPU, JVM Heap, HikariCP DB Pool, Dung lượng đĩa, Kết nối ActiveMQ, Agent trực tuyến, Async Thread Pools) cùng biểu đồ xu hướng từ **1 giờ đến 7 ngày**.
- Phát hiện sớm điểm nghẽn với **Chẩn đoán nguyên nhân tự động**, **Độ trễ các thành phần phụ thuộc**, **Sức khỏe & Dung lượng Database**, kiểm tra **Bảng lớn nhất** theo yêu cầu và phân tích **Thread Dump & Deadlock**.
- Nhận và quản lý **Cảnh báo** toàn cụm (banner giao diện, Email, Webhook Slack/Teams/NOC), bao gồm **Đóng (Acknowledge)** và **Mở lại** đồng bộ trên mọi node HA.
- Tải **Log hệ thống** đã che thông tin nhạy cảm (`.gz`), xuất **Gói chẩn đoán** (`.zip`), thay đổi **Mức Log** runtime kèm tự hoàn nguyên theo TTL, và tinh chỉnh ngưỡng trực tiếp trên tab **Cấu hình** không cần khởi động lại Center.

### Yêu cầu truy cập & Mặc định

- **Quyền truy cập:** `ROLE_ADMIN`. Tài khoản không có quyền Admin không thể truy cập **Giám sát hệ thống** trên thanh điều hướng bên trái (`/system-monitor`) hoặc `/api/admin/system/**`.
- **Trạng thái mặc định:** **Tắt** (`application.system-monitor.enabled: false`) để không phát sinh tài nguyên nền khi chưa có nhu cầu sử dụng.
- **Chế độ hoạt động:**
  - **Đơn lẻ (Standalone):** Thu thập thông số và lưu lịch sử cục bộ trên node hiện tại.
  - **HA (Redis):** Tự động phát hiện các node đang chạy qua heartbeat Redis (`node-ttl-seconds: 180`, đánh dấu `STALE` sau `60s`), lấy metrics/log/thread dump xuyên node và đồng bộ cấu hình, trạng thái đóng cảnh báo toàn cụm.

---

## 1. Kích hoạt System Monitor (Cấu hình ban đầu)

Để bật System Monitor, cập nhật `application-prod.yml` (hoặc `application.yml`) trên **tất cả các node Center** rồi khởi động lại Tomcat:

```yaml
application:
  system-monitor:
    enabled: true
    # Tùy chọn đặt tên node dễ nhận diện trong cụm HA (mặc định: <hostname>:<port>-<shortId>)
    node-id: "center-node1"
    # Thư mục log của Center (mặc định: ${application.home:-.}/logs/center)
    log-dir: ""
    history:
      enabled: true
      # Mặc định: ${application.home:-.}/logs/sysmon/sysmon-history
      path: ""
      retention-days: 7
      max-db-size-mb: 100
      pause-write-min-free-mb: 512
    alerts:
      enabled: true
      email-recipients: "ops@company.com,admin@company.com"
      webhook-url: "https://hooks.slack.com/services/..."
```

> **Lưu ý:**
> - Khi `enabled: false`, màn hình sẽ hiển thị thông báo chức năng đang tắt và toàn bộ API giám sát (bao gồm truy vấn dung lượng bảng DB) đều bị chặn.
> - Sau khi bật, các ngưỡng cảnh báo, chu kỳ kiểm tra và danh sách Email/Webhook có thể cập nhật trực tiếp trên tab **Cấu hình** mà không cần khởi động lại.

---

## 2. Hướng dẫn thao tác từng bước theo Tab

### 2.1. Thông số hệ thống — Tổng quan & Điều khiển cụm

![Tổng quan Thông số hệ thống](/static/img/center-system-monitor-metrics-overview.png)

**Cách mở và điều hướng:**
1. Đăng nhập **akaBot Center** bằng tài khoản quản trị (`ROLE_ADMIN`) và bấm **System Monitor** (**Giám sát hệ thống**) **`(1)`** ở menu bên trái (hoặc truy cập `/#/system-monitor`).
2. Dùng hộp chọn **Node** & thanh trạng thái **`(2)`** để chọn node cần theo dõi (node đang phục vụ phiên hiện tại có nhãn `- Current`) và xem trạng thái heartbeat (`UP`/`STALE`), chế độ (`HA (Redis)` / `Standalone`), phiên bản, **Uptime** và sức khỏe tổng thể (`HEALTHY`/`DEGRADED`).
3. Dùng **Thanh công cụ thao tác** **`(3)`** để chỉnh **Auto-refresh** (`10s`, `30s` hoặc `Off`), bấm **Refresh**, chạy kiểm tra chẩn đoán ngay (**Check Now**), hoặc tải gói hỗ trợ đã che thông tin nhạy cảm (**Export Bundle (.zip)**).
4. Khi có cảnh báo đang kích hoạt, banner **Active Cluster Alerts** **`(4)`** hiện ở đầu trang — bấm **Show details** hoặc **View Diagnostics** để đi thẳng tới khu vực xử lý.
5. Theo dõi **6 thẻ KPI** **`(5)`** (màu trạng thái: **Safe / An toàn**, **Warning / Cảnh báo**, **Critical / Nghiêm trọng**):

| Thẻ KPI | Ý nghĩa | Ngưỡng mặc định |
| :--- | :--- | :--- |
| **Process / System CPU** | `% CPU` tiến trình Center (`App`) và toàn máy chủ (`Server`), kèm số nhân CPU và load. | Cảnh báo `>= 85%`, Nghiêm trọng `>= 95%` (tính theo App CPU) |
| **JVM Heap Memory** | Bộ nhớ Heap đang dùng so với giới hạn `-Xmx` và số luồng **Threads**. | Cảnh báo `>= 80%`, Nghiêm trọng `>= 90%` |
| **HikariCP Pool** | Kết nối DB đang dùng / tối đa, kèm `Idle` và `Pending` (đang chờ). | Cảnh báo khi dùng cao; Nghiêm trọng khi `Pending > 0` |
| **Disk Usage** | Mức đầy cao nhất trong các ổ đĩa máy chủ và dung lượng còn trống. | Cảnh báo `>= 80%`, Nghiêm trọng `>= 90%` |
| **ActiveMQ Connections** | Số kết nối Producer (`P`) / Consumer (`C`), Leases và **Online Agents**. | Xác nhận kết nối broker và Agent ổn định |
| **Webhook Breakers Open** | Số Webhook Circuit Breaker đang mở, lỗi HTTP `5xx` và hạn mức Mail còn lại. | Bình thường: `0` breaker mở |

6. Dùng thanh **Trend Range** **`(6)`** để chuyển khung thời gian biểu đồ (`1h`, `6h`, `24h`, `7d`).

---

### 2.2. Thông số hệ thống — Biểu đồ xu hướng

![Biểu đồ xu hướng Thông số hệ thống](/static/img/center-system-monitor-metrics-charts.png)

**Thao tác:**
1. Chọn khung thời gian ở **Trend Range** **`(1)`**:
   - **`1h`** hiển thị mẫu chi tiết mỗi 10 giây từ bộ nhớ RAM.
   - **`6h`**, **`24h`**, **`7d`** truy vấn từ kho lịch sử **H2** nội bộ.
2. Xem badge **H2 History** **`(2)`** ở góc phải để biết số ngày lưu trữ, dung lượng file và số mẫu đã lưu.
3. Đối chiếu từng biểu đồ với các đường ngưỡng nét đứt Cảnh báo / Nghiêm trọng:
   - **`(3)` CPU:** So sánh `Process CPU %` và `System CPU %` (cảnh báo tính theo `Process CPU %`).
   - **`(4)` JVM Heap:** Dạng răng cưa lên rồi tụt sau mỗi chu kỳ GC là bình thường; đáy răng cưa tăng dần là dấu hiệu áp lực bộ nhớ.
   - **`(5)` DB connections (HikariCP):** Theo dõi `Active` và `Pending`. `Pending > 0` kéo dài nghĩa là DB pool đã cạn.
   - **`(6)` JVM threads:** Theo dõi số luồng JVM; cần kiểm tra nếu số luồng tăng liên tục không giảm lại.

---

### 2.3. Thông số hệ thống — Ổ đĩa máy chủ, Async Thread Pools & Thành phần sức khỏe

![Ổ đĩa máy chủ và Async Thread Pools](/static/img/center-system-monitor-metrics-pools-storage.png)

**Thao tác:**
1. Xem **Server Storage Volumes** **`(1)`** để kiểm tra **Free / Total**, **Usage**, **Write Status** (`Writable` hay `Read-Only` qua write-probe định kỳ) và **Consumption / ETA**.
2. Bấm mở **Async Thread Pools** **`(2)`** để xem chi tiết 8 nhóm luồng nền. Hệ thống khỏe có **`0 rejected`** và **Queue / Capacity** thấp (cảnh báo khi đạt `70%` hàng đợi, `5.000` task tồn đọng, hoặc toàn bộ luồng bận kèm task chờ).
3. Bấm mở **Health Components** **`(3)`** để kiểm tra các thành phần Spring Boot Actuator (Database, Redis, ActiveMQ, Disk, Mail).

| Tên Pool | Vai trò |
| :--- | :--- |
| `taskExecutor` | Việc nền chung: ghi audit, cập nhật trạng thái job và các tác vụ bất đồng bộ khác. |
| `triggerTaskExecutor` | Chạy Trigger theo sự kiện và kiểm tra Trigger quá hạn. |
| `outboundIoTaskExecutor` | Gọi hệ thống bên ngoài (Webhook và callback Agent Pool); đích chậm chỉ ảnh hưởng pool này. |
| `mailTaskExecutor` | Gửi email (giữ kích thước nhỏ vì gửi mail có giới hạn tốc độ). |
| `queueStatisticTaskExecutor` | Cập nhật bộ đếm hàng đợi (`New` / `InProgress` / `Done`); lượt bị từ chối tự bù bằng đếm lại. |
| `dataMaintenanceTaskExecutor` | Chạy Clean Data xóa lịch sử cũ (chỉ 1 luồng để không làm chậm tác vụ nghiệp vụ). |
| `systemMonitorTaskExecutor` | Xử lý yêu cầu RPC của System Monitor giữa các node HA. |
| `workflowDeletionExecutor` | Xóa Workflow cùng Job và Queue Item liên quan theo từng lô nhỏ. |

---

### 2.4. Chẩn đoán & Cảnh báo — Chẩn đoán tự động, Độ trễ & Sức khỏe DB

![Tổng quan Chẩn đoán và Cảnh báo](/static/img/center-system-monitor-diagnostics-overview.png)

**Thao tác:**
1. Bấm tab **Diagnostics & Alerts** (**Chẩn đoán & Cảnh báo**) **`(1)`** (badge đỏ hiển thị số cảnh báo đang kích hoạt).
2. Xem **Automated Root-Cause Diagnostics** **`(2)`** để biết các bất thường tự phát hiện gồm **Severity / Node**, **Summary**, **Evidence** và **Recommendation**.
3. Xem **Dependency Latency Probes** **`(3)`** để kiểm tra độ trễ và trạng thái `UP`/`DOWN` của **Database**, **Redis (HA)** và **Storage Write Probe**.
4. Xem **Database Health & Space** **`(4)`** để theo dõi độ trễ Ping DB, **Systemic DB Errors**, **Blocking Sessions**, **DB Log Space**, **Tablespaces** và trạng thái **CleanData**.

---

### 2.5. Chẩn đoán & Cảnh báo — Bảng lớn nhất & Thread Dump

![Bảng lớn nhất và Phân tích Thread Dump](/static/img/center-system-monitor-diagnostics-largest-tables.png)

**Thao tác:**
1. Bấm **Sync** (**Đồng bộ**) **`(1)`** để đọc top 10 bảng lớn nhất theo yêu cầu (chỉ truy vấn metadata catalog, không quét dữ liệu bảng; giới hạn **tối đa 1 lần/phút toàn cụm HA**).
2. Xem bảng **Largest Tables** **`(2)`** (`Rows (est.)`, `Data`, `Index`, `Total`) để phát hiện các bảng phình to nhanh (như bảng audit hoặc log).
   - Nếu tài khoản DB thiếu quyền chỉ đọc view hệ thống, khung **Quyền database chưa được cấp** sẽ xuất hiện kèm nút **Copy SQL** gửi DBA (Center không bao giờ tự chạy `GRANT`). Xem thêm [Quyền database cho System Monitor](./database-permissions.md).
3. Bấm **Capture Thread Dump** **`(3)`** để chụp trạng thái luồng trên node đang chọn và phát hiện deadlock (`DEADLOCK DETECTED!`).

---

### 2.6. Chẩn đoán & Cảnh báo — Lịch sử cảnh báo & Đóng/Mở lại cảnh báo

![Lịch sử cảnh báo](/static/img/center-system-monitor-diagnostics-alert-history.png)

**Thao tác:**
1. Bấm **Send Test Alert** **`(1)`** để kiểm tra toàn bộ kênh gửi cảnh báo (UI, Email, Webhook).
2. Xem cột **Alert status** và **Severity** **`(2)`**:
   - **`Happening` (Đang xảy ra):** Sự cố đang diễn ra và hệ thống đang gửi thông báo.
   - **`Closed (still happening)` (Đã đóng - lỗi vẫn còn):** Quản trị viên đã xác nhận tiếp nhận; banner và thông báo lặp lại tạm dừng trong lúc xử lý.
   - **`Fixed` (Đã khắc phục):** Hệ thống tự phát hiện lỗi đã hết và ghi nhận thời điểm `Resolved`.
3. Trên cảnh báo đang xảy ra, bấm **Close** (**Đóng**) **`(3)`** để xác nhận và tạm ẩn trên **toàn bộ node HA**:
   - Nếu mức độ nghiêm trọng tăng lên (ví dụ từ `Warning` lên `Critical`), cảnh báo sẽ tự mở lại.
   - Khi sự cố tự khắc phục, trạng thái đóng tự hết hạn để lần tái diễn sau vẫn cảnh báo bình thường.
   - Bấm **Reopen** (**Mở lại**) bất cứ lúc nào để bật lại thông báo cho cảnh báo đã đóng.

---

### 2.7. Log hệ thống

![Log hệ thống](/static/img/center-system-monitor-system-logs.png)

**Thao tác:**
1. Chọn node cần lấy log ở hộp chọn **Node** **`(1)`** (hỗ trợ mọi node trong cụm HA mà không cần SSH).
2. Nhập từ khóa tên file hoặc ngày vào ô **Filter log file name...** rồi bấm **Refresh** **`(2)`**.
3. File đang được ghi hiện nhãn **`Active`** **`(3)`**.
4. Bấm **Download (.gz)** **`(4)`** để tải file log đã **che thông tin nhạy cảm** và nén gzip.

> **Bảo vệ tài nguyên:** Mỗi node giới hạn số lượt tải đồng thời (`max-concurrent-downloads: 2`) để không ảnh hưởng hiệu năng dịch vụ.

---

### 2.8. Mức Log (Thay đổi tạm thời không cần restart)

![Mức Log](/static/img/center-system-monitor-log-levels.png)

**Thao tác:**
1. Nhập tên package hoặc class vào ô **Filter logger name...** **`(1)`** (ví dụ: `aka.rpa.orchestrator.service`).
2. Chọn thời gian **Auto-revert TTL** **`(2)`** (mặc định **15 phút**, tối đa **60 phút**) để hệ thống tự hoàn nguyên mức log cũ, tránh quên tắt `DEBUG` làm đầy đĩa.
3. Tick **Apply to all HA nodes** **`(3)`** nếu muốn áp dụng cho toàn cụm HA; bỏ chọn để chỉ áp dụng cho node hiện tại.
4. Chọn mức mới ở **New Level** (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `OFF`) và bấm **Apply** **`(4)`**. Cột **Temporary Override** sẽ hiển thị mức tạm thời và mốc **Reverts at**.

---

### 2.9. Cấu hình (Áp dụng ngay không cần restart)

![Cấu hình System Monitor](/static/img/center-system-monitor-settings.png)

**Thao tác:**
1. Kiểm tra các badge lưu trữ và đồng bộ **`(1)`** (`H2 Persisted`, `HA Redis Sync`, và `Customized` khi đã tùy chỉnh khác `application.yml`).
2. Chỉnh ngưỡng trong mục **Alert Thresholds** **`(3)`** (CPU, JVM Heap, Disk Usage, Disk ETA, DB Ping, DB Log Space, DB Tablespace, CleanData Max Stale, Async Pool Queue %, số task tồn đọng và cảnh báo bão hòa luồng).
3. Chỉnh **Alert Delivery & Anti-Spam** **`(4)`** (bật/tắt cảnh báo, **Sustained Breaches**, **Alert Cooldown**, **Email Recipients** cách nhau dấu phẩy, **Webhook URL**) và **History & Inspection Intervals** phía dưới.
4. Bấm **Save Settings** **`(2)`** để áp dụng tức thì toàn cụm mà **không cần khởi động lại**, hoặc bấm **Reset Defaults** **`(2)`** để khôi phục mặc định từ `application.yml`.

> **Tham số chỉ đọc:** Các giới hạn bảo vệ RAM/luồng tải, `H2 Database Path`, `Log Directory` và chu kỳ scheduler ở cuối trang chỉ chỉnh được trong `application.yml` rồi khởi động lại.

---

## 3. Bảng tham chiếu cấu hình mặc định

| Tham số (`application.system-monitor.*`) | Mặc định | Ý nghĩa |
| :--- | :--- | :--- |
| `enabled` | `false` | Công tắc bật/tắt toàn bộ System Monitor |
| `metrics-interval-ms` | `10000` (10s) | Chu kỳ thu thập metrics và gửi heartbeat HA |
| `alert-eval-interval-ms` | `30000` (30s) | Chu kỳ đánh giá quy tắc cảnh báo |
| `alert-sustained-breaches` | `2` | Số chu kỳ vượt ngưỡng liên tiếp trước khi phát cảnh báo |
| `alert-cooldown-minutes` | `30` | Thời gian chờ tối thiểu trước khi gửi lại cùng một cảnh báo |
| `cpu-warning-percent` / `cpu-critical-percent` | `85%` / `95%` | Ngưỡng CPU tiến trình Center |
| `heap-warning-percent` / `heap-critical-percent` | `80%` / `90%` | Ngưỡng sử dụng JVM Heap |
| `disk-warning-percent` / `disk-critical-percent` | `80%` / `90%` | Ngưỡng dung lượng ổ đĩa máy chủ |
| `disk-eta-warning-hours` / `disk-eta-critical-hours` | `48h` / `12h` | Dự báo thời gian còn lại trước khi đầy đĩa |
| `db-ping-warning-ms` / `db-ping-critical-ms` | `300ms` / `1000ms` | Ngưỡng độ trễ Ping Database |
| `db-log-warning-percent` / `db-log-critical-percent` | `75%` / `85%` | Ngưỡng dung lượng Transaction/Archive Log DB |
| `db-tablespace-warning-percent` / `db-tablespace-critical-percent` | `80%` / `90%` | Ngưỡng dung lượng Tablespace DB |
| `clean-data-max-stale-days` | `7` ngày | Số ngày tối đa không chạy CleanData trước khi cảnh báo |
| `async-pool-queue-warning-percent` / `critical-percent` | `70%` / `90%` | Ngưỡng đầy hàng đợi Async Thread Pool |
| `async-pool-backlog-warning-tasks` | `5000` | Số task chờ kích hoạt cảnh báo bất kể sức chứa (`0` = tắt) |
| `history.retention-days` | `7` ngày | Thời gian lưu lịch sử H2 (UI chỉnh được `1–30` ngày) |

---

## 4. Xử lý sự cố thường gặp

| Tình huống | Nguyên nhân & Cách xử lý |
| :--- | :--- |
| **Trang báo "System Monitor is currently disabled"** | Đặt `application.system-monitor.enabled: true` trong `application-prod.yml` trên tất cả các node và khởi động lại Tomcat. |
| **Một node HA báo `STALE` hoặc biến mất** | Node đã dừng, bị treo GC kéo dài (`> 60s` không gửi heartbeat), hoặc mất kết nối Redis. Kiểm tra service Tomcat và kết nối Redis trên node đó. |
| **Xuất hiện badge `H2 Write Paused`** | Dung lượng trống ổ đĩa chứa H2 giảm dưới `pause-write-min-free-mb` (`512 MB`). Dọn bớt dung lượng đĩa; H2 sẽ tự ghi lại (biểu đồ `1h` trong RAM vẫn chạy bình thường). |
| **Mục DB hiện `Permission needed`** | Tài khoản DB của ứng dụng thiếu quyền chỉ đọc view giám sát. Bấm **Copy SQL** trên màn hình gửi DBA hoặc xem [Quyền database cho System Monitor](./database-permissions.md). |
| **Không nhận được Email / Webhook cảnh báo** | Vào **Diagnostics & Alerts** bấm **Send Test Alert**. Kiểm tra cấu hình SMTP của Center, **Email Recipients**, **Webhook URL** và chắc chắn đã bật **Enable automated alert evaluation & dispatch** trong **Settings**. |
| **Bấm `Sync` ở Largest Tables không cập nhật ngay** | Đồng bộ dung lượng bảng giới hạn **tối đa 1 lần/phút toàn cụm** để bảo vệ DB. Chờ 60 giây rồi bấm **Sync** lại. |
