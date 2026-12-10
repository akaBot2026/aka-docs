---
id: configuration-reference-5x
title: "Tài liệu tham chiếu cấu hình (5.x)"
sidebar_label: "Tham chiếu cấu hình (5.x)"
sidebar_position: 23
description: "Bảng chi tiết các tham số cấu hình thường dùng trong application.yml và application-prod.yml cho akaBot Center 5.x (bao gồm v5.0.0.5+)."
displayed_sidebar: centerSidebar
---

# akaBot Center 5.x — Tài liệu tham chiếu cấu hình

Trang này tổng hợp các tham số cấu hình thường dùng nhất trong `application-prod.yml` và `application.yml` (nằm tại `TOMCAT\webapps\ROOT\WEB-INF\classes\config`) cho **akaBot Center 5.x** (bao gồm `v5.0.0.5+`).

:::info Đang nâng cấp từ phiên bản 4.x?
Xem [Chuyển máy chủ và Nâng cấp akaBot Center lên 5.x](./migrate-server-upgrade-5x.md) để nắm rõ các thay đổi bắt buộc (`v4.x` lên `v5.x`), quy trình sao lưu/khôi phục và danh sách kiểm tra trước khi khởi động.
:::

---

## 1. Cơ sở dữ liệu, HikariCP và Liquibase

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `spring.datasource.url` | MySQL localhost | Chuỗi kết nối JDBC tới cơ sở dữ liệu Center. | Phải khớp loại DB (MySQL, MariaDB, SQL Server, Oracle, PostgreSQL). |
| `spring.datasource.username` / `password` | `root` | Tài khoản đăng nhập cơ sở dữ liệu dùng cho Center và Liquibase. | Cần có quyền nâng cấp schema khi chạy nâng cấp phiên bản. |
| `spring.datasource.driverClassName` | `com.mysql.cj.jdbc.Driver` | Lớp JDBC driver. | Ghép URL MySQL với `com.mysql.cj.jdbc.Driver`, URL MariaDB (`jdbc:mariadb://`) với `org.mariadb.jdbc.Driver`. |
| `spring.jpa.database` | `MYSQL` | Kiểu cơ sở dữ liệu Spring JPA. | Dùng `MYSQL` *(cho cả MySQL và MariaDB)*, `SQL_SERVER`, `ORACLE`, hoặc `POSTGRESQL`. |
| `spring.jpa.database-platform` | `org.hibernate.dialect.MySQLDialect` | SQL dialect của Hibernate 7. | Luôn dùng dialect không có số phiên bản (`SQLServerDialect`, `OracleDialect`, `MySQLDialect`, `MariaDBDialect`, `PostgreSQLDialect`). |
| `spring.datasource.hikari.maximum-pool-size` | `100` | Số kết nối DB đồng thời tối đa trên mỗi node Center. | Đảm bảo `maximum-pool-size × số_node` nhỏ hơn giới hạn kết nối của DB server. |
| `spring.datasource.hikari.minimum-idle` | `10` | Số kết nối DB rỗi tối thiểu luôn giữ sẵn. | Giữ `10–20` cho môi trường production ổn định. |
| `spring.datasource.hikari.connection-timeout` | `60000` (ms) | Thời gian tối đa một yêu cầu chờ lấy kết nối từ pool. | Giữ trong khoảng `30000–60000` ms. |
| `spring.datasource.hikari.leak-detection-threshold` | `960000` (ms) | Ghi cảnh báo stack trace nếu một kết nối bị giữ quá ngưỡng này (`0` để tắt). | **Phải lớn hơn `export-config.log.query-timeout-ms`** (`900000` ms) để các lượt xuất log lớn không báo cảnh báo giả. |
| `spring.datasource.hikari.data-source-properties.oracle.jdbc.ReadTimeout` | *(chú thích)* `960000` (ms) | Thời gian chờ đọc socket trên Oracle. | Bỏ chú thích khi dùng Oracle để tránh treo socket TCP; giữ lớn hơn `900000` ms. |
| `spring.datasource.hikari.data-source-properties.oracle.net.CONNECT_TIMEOUT` | *(chú thích)* `10000` (ms) | Thời gian chờ thiết lập kết nối TCP tới Oracle. | Bỏ chú thích khi dùng Oracle (khuyến nghị `10000` ms). |
| `application.liquibase.lock-wait-minutes` | `60` | Số phút chờ khóa Liquibase khi khởi động. | Rất hữu ích trên cụm HA khi tạo chỉ mục online lần đầu cho bảng lớn (`v5.0.0.5+`). |

---

## 2. Công cụ tìm kiếm (Lucene / Elasticsearch)

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `spring.jpa.properties.hibernate.search.backend.type` | `lucene` | Backend tìm kiếm toàn văn (`lucene` hoặc `elasticsearch`). | Dùng `lucene` cho standalone; dùng `elasticsearch` cho cụm HA để mọi node dùng chung chỉ mục. |
| `spring.jpa.properties.hibernate.search.backend.directory.root` | `indexes/` | Thư mục ổ đĩa lưu chỉ mục Lucene. | Trỏ về ổ SSD nội bộ tốc độ cao và còn đủ dung lượng trống. |
| `spring.jpa.properties.hibernate.search.backend.hosts` | *(chú thích)* `localhost:9200` | Địa chỉ Elasticsearch khi `type: elasticsearch`. | Điền đúng địa chỉ cụm Elasticsearch. |
| `spring.jpa.properties.hibernate.search.backend.username` / `password` | *(trống)* | Tài khoản xác thực Elasticsearch. | Bắt buộc khi Elasticsearch bật bảo mật. |

---

## 3. Bộ nhớ đệm (Cache) và High Availability (HA)

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `cache.mode` | `0` | Chế độ cache và điều phối cụm (`0` = Ehcache độc lập, `1` = Redis HA). | Đặt `1` trên **mọi node** trong cụm HA. |
| `jhipster.cache.redis.server` | `redis://localhost:6379` | Chuỗi kết nối Redis (nếu mật khẩu có `@`, mã hóa thành `%40`). | Bắt buộc khi `cache.mode=1`. Ngăn cách bằng dấu phẩy khi `cluster: true`. |
| `jhipster.cache.redis.cluster` | `false` | Bật chế độ Redis Cluster. | Chỉ đặt `true` khi kết nối tới Redis Cluster. |
| `jhipster.cache.redis.expiration` | `3600` (giây) | Thời gian sống mặc định của dữ liệu trong Redis cache. | Giữ `3600` trừ khi cần tối ưu RAM Redis. |
| `application.web-socket.sync-event` | `false` | Đồng bộ cập nhật giao diện WebSocket giữa các node HA qua Redis. | **Bắt buộc đặt `true` ở chế độ HA** (`cache.mode=1`) để mọi người dùng thấy trạng thái job/cảnh báo thời gian thực trên mọi node. |

---

## 4. ActiveMQ và Xử lý Queue

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `server.activemq.producer-connections` | `8` | Số kết nối producer ActiveMQ theo pool trên mỗi node (`v5.0.0.5+`). | Thay thế khóa cũ `max-connections: 300` (nay bị bỏ qua để tránh chạm giới hạn broker). |
| `server.activemq.consumer-connections` | `4` | Số kết nối vật lý dùng chung cho consumer của Agent Pool và Queue Trigger (`v5.0.0.5+`). | Chỉ tăng nhẹ nếu mỗi node chạy hàng trăm queue đồng thời. |
| `server.activemq.log-prefetch` | `20` | Số lô log tối đa nạp trước vào bộ nhớ JVM cho mỗi luồng đọc log (`v5.0.0.5+`). | Giảm từ `1000` xuống `20` để tránh tràn RAM JVM khi log tăng đột biến. |
| `server.activemq.log-concurrency` | `4` | Số luồng tiêu thụ log trên mỗi node (`v5.0.0.5+`). | Chỉ tăng lên `6–8` khi lượng log rất lớn và DB còn dư tải. |
| `server.activemq.get-transaction-timeout-ms` | `20000` (ms) | Thời gian xử lý tối đa cho `Get Transaction Item` (`v5.0.0.5+`). | **Bắt buộc nhỏ hơn timeout HTTP `30000` ms của Agent** để tránh kẹt item ở trạng thái `InProgress`. |
| `server.activemq.get-transaction-max-concurrent` | `50` | Số lệnh `Get Transaction Item` đồng thời tối đa trên mỗi node (`v5.0.0.5+`). | Bảo vệ HikariPool và ActiveMQ khi nhiều Agent gọi lấy item cùng lúc. |
| `server.activemq.max-redeliveries` | `20` | Số lần thử gửi lại (backoff lũy thừa) trước khi chuyển sang DLQ. | Giữ mặc định trừ khi cần xử lý thông điệp lỗi đặc thù. |
| `server.activemq.dlq-max-republish` | `1` | Số lần tối đa đẩy lại item từ DLQ trước khi đánh dấu Expired. | Ngăn vòng lặp DLQ vô hạn. |
| `application.queue.publish-reconcile.enabled` | `true` | Tự động gửi lại item Agent Pool bị thiếu hoặc mất message ActiveMQ (`v5.0.0.5+`). | Giữ `true` để đảm bảo Agent Pool không bỏ sót item. |

---

## 5. Email và Gửi SMTP

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `spring.mail.host` / `port` | `mail.domain` / `587` | Địa chỉ và cổng máy chủ SMTP. | Cấu hình theo máy chủ mail của doanh nghiệp (`25`, `465` hoặc `587`). |
| `spring.mail.username` / `password` | — | Tài khoản xác thực SMTP. | Bắt buộc khi `mail.smtp.auth: true`. |
| `spring.mail.properties.mail.smtp.auth` / `starttls.enable` | `true` / `true` | Bật xác thực SMTP và mã hóa STARTTLS. | Điều chỉnh theo chính sách bảo mật của SMTP relay. |
| `spring.mail.properties.mail.smtp.connectiontimeout` / `timeout` / `writetimeout` | `15000` / `30000` / `30000` (ms) | Timeout tường minh cho kết nối SMTP (`v5.0.0.5+`). | **Luôn giữ trên production** để máy chủ mail bị treo không khóa vĩnh viễn luồng gửi mail. |
| `jhipster.mail.from` | `akaBot@localhost` | Địa chỉ người gửi (`From`) cho email hệ thống. | Đặt địa chỉ hợp lệ được SMTP relay cho phép. |
| `jhipster.mail.base-url` | `http://localhost:9000` | URL công khai của Center chèn trong email kích hoạt/đặt lại mật khẩu/thông báo. | **Luôn đổi sang URL truy cập thật của Center** (ví dụ `https://center.company.com`). |
| `application.mail.rate-limit-per-minute` | `30` | Số email tối đa mỗi phút (toàn cụm qua Redis khi `cache.mode=1`) (`v5.0.0.5+`). | Chỉnh khớp giới hạn của SMTP relay (Exchange/Microsoft 365 thường giới hạn `30` mail/phút). |
| `application.mail.retry.max-attempts` | `5` | Tổng số lần thử gửi khi gặp lỗi SMTP tạm thời `4xx` (`v5.0.0.5+`). | Lỗi vĩnh viễn `5xx` sẽ báo lỗi ngay không thử lại. |
| `application.mail.retry.backoff-millis` | `5000,15000,35000,65000` | Thời gian chờ giữa các lần thử lại (tổng `120` giây, không chặn luồng). | Giữ tổng thời gian lớn hơn `60` giây để hạn mức theo phút của SMTP kịp hồi phục. |
| `application.mail.retry.jitter-percent` | `20` | Độ lệch ngẫu nhiên (`±20%`, giới hạn `0–50`) cho thời gian thử lại. | Tránh nhiều node thử lại đồng loạt cùng thời điểm. |

---

## 6. Xác thực, Bảo mật và MFA

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `jhipster.security.authentication.jwt.base64-secret` | *(giá trị mẫu)* | Khóa bí mật ký JWT token. | **Tạo chuỗi Base64 riêng** (tối thiểu 64 byte) và dùng giống nhau trên mọi node HA. |
| `jhipster.security.authentication.jwt.token-validity-in-seconds` | `86400` (24 giờ) | Thời hạn phiên đăng nhập thông thường. | Giảm xuống (ví dụ `28800` cho 8 giờ) nếu yêu cầu bảo mật cao hơn. |
| `jhipster.security.authentication.jwt.token-validity-in-seconds-for-remember-me` | `2592000` (30 ngày) | Thời hạn phiên khi chọn "Remember me". | Giảm theo chính sách bảo mật nội bộ nếu cần. |
| `mfa-config.display.enabled` / `required` | `false` / `false` | Bật hoặc bắt buộc xác thực hai yếu tố (MFA). | Đặt `enabled: true` để cho phép dùng MFA; `required: true` để bắt buộc mọi người dùng bật MFA. |
| `mfa-config.otp-max-failure-count` | `3` | Số lần nhập sai mã OTP liên tiếp tối đa trước khi tạm khóa. | Có thể điều chỉnh từ `3` đến `5`. |
| `ldap-servers-list.configurations[*].enable` | `false` | Bật đăng nhập qua Active Directory / LDAP. | Cấu hình thêm `url`, `port`, `baseDn`, `userDn`, `notSyncUser`, `roleDefault`. Xem [Cấu hình LDAP](./configure-ldap.md). |
| `oauth2.enable` | `false` | Bật đăng nhập SSO Azure AD OAuth2. | Điền `client-id`, `client-secret`, `redirect-uri` và `tenantId` khi đặt `true`. |
| `spring.cloud.aws.secretsmanager.enabled` | `false` | Đọc thông tin bí mật từ AWS Secrets Manager. | Chỉ bật khi triển khai trên AWS có cấu hình Secrets Manager. |

---

## 7. Trigger và Các Async Thread Pool (`v5.0.0.5+`)

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `application.trigger.max-event-age-minutes` | `30` | Bỏ qua sự kiện Trigger tức thời quá cũ (`0` để tắt). | Tránh chạy hành động lỗi thời khi hệ thống vừa hồi phục quá tải. Timeout Trigger không bị bỏ qua. |
| `application.trigger.timeout-sweep.enabled` | `true` | Chạy tác vụ quét định kỳ để phục hồi Timeout Trigger bị lỡ. | Giữ `true` để đảm bảo an toàn khi restart node hoặc ActiveMQ. |
| `application.trigger.timeout-sweep.interval-ms` | `60000` (ms) | Chu kỳ quét (`30000–120000` ms). | Trong cụm HA chỉ một node chạy mỗi lượt. |
| `application.trigger.timeout-sweep.grace-seconds` | `300` (giây) | Thời gian chờ thêm sau mốc quá giờ để timer chính ưu tiên chạy trước. | Chỉ giảm nếu cần phục hồi nhanh hơn. |
| `application.trigger.timeout-sweep.lookback-hours` | `48` (giờ) | Bỏ qua các job đã vào trạng thái trước khoảng thời gian này. | Tránh kích hoạt hàng loạt job treo cũ sau khi deploy. |
| `application.trigger-async.max-pool-size` / `queue-capacity` | `50` / `5000` | Thread pool riêng cho xử lý Trigger. | **Giữ `max-pool-size` tối đa bằng 50% `hikari.maximum-pool-size`** để tránh làm nghẽn heartbeat của Agent. |
| `application.outbound-io-async.max-pool-size` / `queue-capacity` | `20` / `10000` | Thread pool riêng cho Webhook và callback Agent Pool. | Tách riêng khỏi pool Mail để burst email không làm chậm webhook. |
| `application.mail-async.max-pool-size` / `queue-capacity` | `4` / `2000` | Thread pool nhỏ dành riêng cho gửi email. | Giảm `max-pool-size` nếu SMTP relay chặn kết nối đồng thời (`421 4.3.2`). |
| `application.queue-statistic-async.max-pool-size` / `queue-capacity` | `8` / `20000` | Thread pool cập nhật thống kê Queue. | Tự động chuyển sang đếm lại gộp khi hàng đợi đầy. |

---

## 8. Bảo trì dữ liệu, Clean Data, Retention và Xuất file

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `application.clean-data.batch-size` | `2000` | Số dòng xóa mỗi lô khi chạy Clean Data (`v5.0.0.5+`). | Giảm xuống `1000` nếu I/O cơ sở dữ liệu tăng cao khi dọn dữ liệu. |
| `application.clean-data.sleep-ms` | `100` (ms) | Thời gian nghỉ giữa các lô xóa. | Tăng lên `300–500` ms nếu cần giảm tải DB trong giờ cao điểm. |
| `application.clean-data.search-sync-mode` / `log-search-sync-mode` | `PURGE` / `PURGE` | Đồng bộ chỉ mục tìm kiếm sau khi xóa (`PURGE`, `MASS_INDEX` hoặc `NONE`). | Giữ `PURGE` để xóa chỉ mục tăng dần nhanh chóng, không cần reindex toàn bộ. |
| `application.clean-data.max-duration-minutes` | `180` | Thời gian chạy tối đa cho mỗi lượt dọn dữ liệu. | Chỉ tăng khi cần dọn tồn đọng dữ liệu lịch sử rất lớn. |
| `application.data-maintenance.pool-guard.max-active-percent` | `70` | Tạm nhường tài nguyên dọn dữ liệu khi mức dùng HikariPool vượt ngưỡng %. | Bảo vệ lưu lượng production đang chạy. |
| `retention.workflow.enable` / `cron` | `true` / `0 0 2 * * ?` | Lịch tự động dọn dữ liệu workflow hàng ngày (02:00). | Điều chỉnh cron về khung giờ thấp điểm của hệ thống. |
| `retention.workflow.default-days` / `default-log-only` | `30` / `true` | Số ngày lưu mặc định và chế độ chỉ xóa log. | Có thể tùy biến theo từng Workflow trên giao diện. |
| `application.workflow-delete.batch-timeout-seconds` | `120` (giây) | Timeout giao dịch mỗi lô khi xóa Workflow bất đồng bộ (`v5.0.0.5+`). | Chỉ tăng nếu xóa Workflow có hàng triệu bản ghi liên quan trên ổ lưu trữ chậm. |
| `export-config.log.max-rows-per-file` | `1000000` | Số dòng tối đa trong mỗi tệp xuất log. | Giảm xuống nếu người dùng gặp khó khăn khi mở tệp Excel quá nặng. |
| `export-config.log.query-timeout-ms` | `900000` (15 phút) | Giới hạn thời gian tối đa cho một lượt xuất log (`v5.0.0.5+`). | Phải **nhỏ hơn `hikari.leak-detection-threshold`**. |
| `export-config.log.max-concurrent` / `export-config.queue.max-concurrent` | `4` / `8` | Số lượt xuất log / queue đồng thời tối đa mỗi node (`v5.0.0.5+`). | Tránh nhiều lượt xuất đồng thời làm cạn kết nối DB và RAM JVM. |

---

## 9. HTTP ra ngoài, Webhook và Tích hợp

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `network.http.connect-timeout-ms` / `response-timeout-ms` | `15000` / `60000` (ms) | Timeout cho Trigger `Call API` và callback Agent Pool (`v5.0.0.5+`). | Chỉ tăng `response-timeout-ms` (tối đa `120000`) nếu gọi API đối tác phản hồi chậm. |
| `network.http.max-conn-per-route` / `max-conn-total` | `20` / `100` | Giới hạn kết nối HTTP ra ngoài theo pool. | Tăng lên nếu gọi đồng thời nhiều hệ thống bên ngoài. |
| `network.webhook-http.connect-timeout-ms` / `response-timeout-ms` | `5000` / `10000` (ms) | Timeout ngắn cho thông báo Webhook (`v5.0.0.5+`). | Giữ ngắn để endpoint webhook lỗi không làm tắc luồng gửi. |
| `application.webhook.circuit-breaker.failure-threshold` | `5` | Số lỗi liên tiếp trước khi tạm ngắt webhook lỗi (`v5.0.0.5+`). | Thời gian tạm ngắt tự động tăng từ `60000` ms lên tối đa `600000` ms. |
| `application.webhook.rate-limiter.limit-for-period` | `5` | Số lượt gọi tối đa mỗi giây cho từng webhook (`v5.0.0.5+`). | Lưu lượng vượt ngưỡng được từ chối ngay thay vì xếp hàng kéo dài. |
| `data-service.enabled` / `insight.enabled` / `app-connect.enabled` | `false` | Bật các module mở rộng (Data Service, Insights, Integration Service). | Cấu hình thêm `frontend-url` và `backend-url` tương ứng khi bật. |

---

## 10. Logging, Bảng mã, System Monitor và Cài đặt Giao diện

| Tham số | Mặc định | Tác dụng | Khi nào nên chỉnh & Lưu ý an toàn |
| --- | --- | --- | --- |
| `logging.level.ROOT` | `ERROR` | Mức ghi log gốc của ứng dụng. | Giữ `ERROR` (hoặc `WARN`) trên production; không để `DEBUG` lâu dài. |
| `spring.servlet.encoding.charset` / `force-response` | `utf-8` / `true` | Ép bảng mã UTF-8 cho phản hồi HTTP. | Bắt buộc trên Spring Boot 4 (`v5.x`) để hiển thị đúng tiếng Việt/Nhật. |
| `spring.servlet.multipart.max-file-size` / `max-request-size` | `200MB` / `200MB` | Giới hạn dung lượng tải lên gói quy trình và tệp đính kèm (`application.yml`). | Tăng lên nếu gói RPA lớn hơn 200 MB (đồng thời kiểm tra `maxPostSize` trên Tomcat). |
| `application.system-monitor.enabled` | `false` | Bật màn hình **System Monitor** (`v5.0.0.5+`). | Mặc định tắt: đặt `true` trên mọi node và khởi động lại Tomcat. Xem [Hướng dẫn sử dụng System Monitor](/docs/center/latest/user-guide/how-to-use-by-function/operation-functions/system-monitor/system-monitor-guide.md). |
| `calendar-setting.make-up-workday.sync-cron` / `time-zone` / `lookahead-days` | `0 5 0 * * *` / `""` / `14` | Đồng bộ hàng ngày các lịch ngày làm bù. | Đặt `time-zone` (ví dụ `Asia/Ho_Chi_Minh`) nếu múi giờ hệ điều hành khác múi giờ nghiệp vụ. |
| `settings.audit-logs.default-filter-days` / `max-filter-days` | `30` / `60` | Khoảng ngày lọc mặc định và tối đa cho Audit Logs. | Giữ `max-filter-days` hợp lý để bảo vệ hiệu năng DB. |
| `help.*` | Liên kết hỗ trợ akaBot | Các đường dẫn hiển thị ở menu **Help** góc trên. | Tùy chỉnh nếu doanh nghiệp dùng cổng tài liệu hoặc hỗ trợ nội bộ. |
