---
id: migrate-server-upgrade-5x
title: "Chuyển máy chủ và Nâng cấp akaBot Center lên phiên bản 5.x"
sidebar_label: "Chuyển máy chủ và Nâng cấp lên 5.x"
sidebar_position: 22
description: "Hướng dẫn chuyển akaBot Center sang máy chủ Windows mới, chuyển đổi cấu hình chi tiết từ v4 lên v5.x và nâng cấp lên phiên bản 5.x."
displayed_sidebar: centerSidebar
---

# Chuyển máy chủ và Nâng cấp akaBot Center lên phiên bản 5.x

> Tài liệu này hướng dẫn chuyển akaBot Center sang máy chủ Windows mới và nâng cấp lên **Center 5.x.x.x** cho mô hình **độc lập (standalone)**, trong đó Tomcat và ActiveMQ chạy trên cùng máy chủ. Đội ngũ IT phụ trách sao lưu và chuyển cơ sở dữ liệu riêng biệt.

## **1. Điều kiện tiên quyết**

### **1.1. Các gói phần mềm cần chuẩn bị**

Quá trình cài đặt phải được thực hiện bằng tài khoản có quyền **Administrator** trên máy chủ mới.

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **#** | **Tên phần mềm** | **Phiên bản yêu cầu / gói đề xuất** | **Link tải** | **Các phiên bản khác** |
| 1 | akaBot Center | 5.x.x.x (WAR) | akaBot cung cấp qua email. | |
| 2 | Java Developer Kit (OpenLogic) | **17–25** (LTS: 17, 21, 25); gói: **17.0.20+8** | **[Tải xuống](https://builds.openlogic.com/downloadJDK/openlogic-openjdk/17.0.20+8/openlogic-openjdk-17.0.20+8-windows-x64.msi)** | [OpenLogic downloads](https://www.openlogic.com/openjdk-downloads?field_java_parent_version_target_id=All&field_operating_system_target_id=202&field_architecture_target_id=185&field_java_package_target_id=188) |
| 3 | Apache Tomcat | **10.1.x hoặc 11.0.x** tùy gói Center; gói: **10.1.61** | **[Tải xuống](https://archive.apache.org/dist/tomcat/tomcat-10/v10.1.61/bin/apache-tomcat-10.1.61.exe)** | [Tomcat 10.1](https://tomcat.apache.org/download-10.cgi) / [Tomcat 11](https://tomcat.apache.org/download-11.cgi) |
| 4 | ActiveMQ Classic | **5.15.x–6.3.x**; gói: **6.3.3** | **[Tải xuống](https://archive.apache.org/dist/activemq/6.3.3/apache-activemq-6.3.3-bin.zip)** | [ActiveMQ downloads](https://activemq.apache.org/components/classic/download/) |

**Lưu ý:**
- Hướng dẫn này sử dụng **JDK 17**, **Tomcat 10.1.61** và **ActiveMQ 6.3.3**. Nếu gói Center được cung cấp yêu cầu Tomcat 11, hãy sử dụng link tải Tomcat 11 tương ứng. Đảm bảo phiên bản JDK tương thích với Center và ActiveMQ đã chọn.
- Center 5.x hoạt động với ActiveMQ **5.15.x–6.3.x**. Ưu tiên dùng nhánh ActiveMQ **6.3.x** đang được hỗ trợ tích cực (hỗ trợ Java 17, 21 và 25).
- Mở các cổng mạng tương ứng với máy chủ cũ: `8080` (hoặc `443`) cho Center, `61616` và `8161` cho ActiveMQ, cùng cổng kết nối cơ sở dữ liệu.

## **2. Cài đặt phần mềm trên máy chủ mới**

### **2.1. Cài đặt Java JDK 17**

Chạy bộ cài đặt **openlogic-openjdk-17.0.20** đã tải về, sau đó nhấn **"Next"** để tiếp tục.

![1773026436457-662.png](/static/img/8350c5_1773026436457-662.png)

![1773026455322-826.png](/static/img/6cc868_1773026455322-826.png)

![1773026480063-797.png](/static/img/54da96_1773026480063-797.png)

![1773026504396-498.png](/static/img/f18e37_1773026504396-498.png)

* Khi cài đặt hoàn tất, nhấn **Finish** để kết thúc.

![1773026554098-998.png](/static/img/a9f0ae_1773026554098-998.png)

**Kiểm tra biến môi trường `JAVA_HOME`:**
1. Mở Command Prompt và chạy:
   ```cmd
   echo %JAVA_HOME%
   ```
   Kết quả cần trỏ tới thư mục cài đặt JDK 17 (ví dụ: `C:\Program Files\OpenLogic\jdk-17.0.20.8-hotspot`).
2. **Nếu `JAVA_HOME` chưa được thiết lập**, cấu hình thủ công:
   - Mở **Windows Search**, gõ `env` và chọn **Edit the system environment variables**.
   - Nhấn **Environment Variables...**.
   - Trong mục **System variables**, nhấn **New...**, đặt **Variable name** là `JAVA_HOME` và **Variable value** là đường dẫn thư mục JDK.
   - Chọn biến `Path`, nhấn **Edit...**, chọn **New** và thêm `%JAVA_HOME%\bin`.
   - Nhấn **OK** để lưu, mở Command Prompt mới để kiểm tra lại với `echo %JAVA_HOME%` và `java -version`.

### **2.2. Cài đặt Apache Tomcat**

#### **2.2.1. Cài đặt Apache Tomcat**

Trong quá trình cài đặt Apache Tomcat:
- Bỏ chọn "Run Apache Tomcat"
- Bỏ chọn "Show Readme"
- Nhấn "Finish" để hoàn tất.

![1773039471617-579.png](/static/img/28a716_1773039471617-579.png)

![1773039448180-898.png](/static/img/bd8a9b_1773039448180-898.png)

![1773039436317-278.png](/static/img/9a9700_1773039436317-278.png)

Thư mục cài đặt Apache Tomcat: **%TOMCAT\_PATH%** = **C:\Program Files\Apache Software Foundation\Tomcat 10.1** (hoặc `Tomcat 11.0`).

#### **2.2.2. Cấu hình lưu trữ log**

**Bước 1:** Mở tệp **%TOMCAT\_PATH%\conf\logging.properties**.

**Bước 2:** Thiết lập **maxDays** cho log `catalina`, `localhost`, `manager` và `host-manager` (ví dụ giữ 90 ngày):

```properties
1catalina.org.apache.juli.AsyncFileHandler.maxDays = 90
2localhost.org.apache.juli.AsyncFileHandler.maxDays = 90
3manager.org.apache.juli.AsyncFileHandler.maxDays = 90
4host-manager.org.apache.juli.AsyncFileHandler.maxDays = 90
```

![1773039597849-397.png](/static/img/b6cfba_1773039597849-397.png)

**Bước 3:** Mở tệp **%TOMCAT\_PATH%\conf\server.xml**, bỏ chú thích phần `AccessLogValve` và bổ sung thuộc tính **maxDays** như hình minh họa:

![1773039659797-700.png](/static/img/0de343_1773039659797-700.png)

#### **2.2.3. Các thiết lập dịch vụ Tomcat**

**Bước 1:** Mở **Tomcat10w.exe** trong **%TOMCAT\_PATH%\bin** (hoặc **Tomcat11w.exe** với Tomcat 11). Tại tab **Java**, trỏ **Java Virtual Machine** tới tệp `bin\server\jvm.dll` của JDK vừa cài đặt.

![1773039700842-636.png](/static/img/25160e_1773039700842-636.png)

**Bước 2:** Tại tab **General**, đặt Startup type là **Automatic**, sau đó nhấn **Apply**.

![1773039738250-351.png](/static/img/d37ef5_1773039738250-351.png)

**Bước 3:** Tại tab **Logging**:

(1) Log prefix: **Xóa "commons-daemon"**

(2) Redirect Stdout: **Xóa "auto"**

(3) Redirect Stderror: **Xóa "auto"**

(4) Nhấn **Apply** để áp dụng.

![1773039839582-669.png](/static/img/af673e_1773039839582-669.png)

**Bước 4:** Tại tab **Java**, cấu hình bộ nhớ RAM cấp cho Tomcat và nhấn **Apply**:

* **Initial memory pool:** khoảng **1/4 tổng RAM máy chủ** (tối thiểu 2048 MB).
* **Maximum memory pool:** khoảng **1/2 tổng RAM máy chủ** (ví dụ **16384** MB cho máy chủ 32 GB RAM).

![1773039888230-493.png](/static/img/65d78f_1773039888230-493.png)

#### **2.2.4. Chuyển các cấu hình tùy chỉnh từ Tomcat cũ**

Ghi lại hoặc chụp ảnh các thiết lập tùy chỉnh trên **máy chủ cũ** để đối chiếu áp dụng lên máy chủ mới:

| Máy chủ cũ | Nội dung cần kiểm tra |
| --- | --- |
| `bin\Tomcat*w.exe` → tab **General**, **Logging**, **Java** | Tên dịch vụ, chế độ khởi động, bộ nhớ RAM và **Java Options** (các tham số `-D...` như `-Dspring.profiles.active`, `-Dfile.encoding`). Trỏ JVM và các đường dẫn về thư mục mới. |
| `conf\server.xml` | Cổng `Connector`, HTTPS connector và keystore (`certificateKeystoreFile`, mật khẩu), `maxPostSize`, `maxHttpHeaderSize`, `AccessLogValve` |
| `conf\logging.properties` | `maxDays` và mức log |
| `bin\setenv.bat` (nếu có) | Các tùy chọn JVM cấu hình ngoài dịch vụ |
| Tệp keystore / chứng chỉ SSL | Sao chép về đúng đường dẫn tương ứng trên máy chủ mới |

![1776754130100-744.png](/static/img/7198ba_1776754130100-744.png)

![1776754151093-356.png](/static/img/744530_1776754151093-356.png)

**Lưu ý:** Không ghi đè nguyên tệp `conf` cũ lên Tomcat mới. Hãy dùng công cụ so sánh tệp (như WinMerge, MobaDiff) và chỉ chép lại các giá trị tùy chỉnh (đặc biệt là khối `Connector`).

![1776757773722-234.png](/static/img/65e305_1776757773722-234.png)

![1776757794030-167.png](/static/img/dad40a_1776757794030-167.png)

#### **2.2.5. Kiểm tra cài đặt Apache Tomcat**

Khởi động dịch vụ Apache Tomcat và truy cập [http://localhost:8080](http://localhost:8080/) (hoặc cổng đã cấu hình) để xác nhận hoạt động. Sau đó **dừng Tomcat** và giữ trạng thái dừng cho đến Mục 10.

![1773040793096-753.png](/static/img/0a10a3_1773040793096-753.png)

### **2.3. Cài đặt ActiveMQ**

#### **2.3.1. Cài đặt ActiveMQ**

**Bước 1:** Giải nén tệp `apache-activemq-6.3.3-bin.zip` vào thư mục mong muốn, ví dụ: **ACTIVEMQ\_PATH = C:\akaBot\apache-activemq-6.3.3** (đường dẫn không chứa dấu cách).

![1773042407269-516.png](/static/img/8ef4e2_1773042407269-516.png)

**Bước 2:** Mở Command Prompt với quyền Administrator và chạy **%ACTIVEMQ\_PATH%\bin\win64\InstallService.bat** để cài đặt dịch vụ ActiveMQ.

![1773042444158-931.png](/static/img/28f86f_1773042444158-931.png)

#### **2.3.2. Cấu hình ActiveMQ**

**Bước 1:** Dừng dịch vụ ActiveMQ (nếu đang chạy).

**Bước 2:** Mở **%ACTIVEMQ\_PATH%\bin\win64\wrapper.conf** và cấu hình:

```properties
wrapper.java.command=%JAVA_HOME%/bin/java.exe
wrapper.java.initmemory=1024
wrapper.java.maxmemory=4096
```

![1773040188173-944.png](/static/img/dd0c2e_1773040188173-944.png)

**Bước 3:** Mở **%ACTIVEMQ\_PATH%\conf\jetty-realm.properties** và đổi mật khẩu mặc định ở dòng `admin: admin, admin`. Nếu máy chủ cũ có tùy chỉnh tài khoản/cổng trong `conf\activemq.xml`, `conf\login.config`, `conf\users.properties` hoặc `conf\groups.properties`, hãy đối chiếu và chuyển sang máy chủ mới sao cho tài khoản ActiveMQ khớp với cấu hình của Center.

**Bước 4:** Khởi động dịch vụ ActiveMQ và kiểm tra tại [http://localhost:8161](http://localhost:8161/). Sau đó dừng dịch vụ để chuẩn bị khôi phục dữ liệu ở Mục 7.

![1773040248186-927.png](/static/img/1ea791_1773040248186-927.png)

## **3. Sao lưu Giấy phép (License) và Cấu hình**

Tạo thư mục sao lưu ngoài Tomcat, ví dụ `D:\backup-center-data`, và sao chép các tệp sau từ **máy chủ cũ trước khi hủy kích hoạt license**:

| Thư mục nguồn trong `OLD_TOMCAT` | Nội dung cần sao lưu |
| --- | --- |
| `webapps\ROOT\WEB-INF\classes\license` | Toàn bộ thư mục `license` |
| `webapps\ROOT\WEB-INF\classes\quartz.properties` | Tệp `quartz.properties` |
| `webapps\ROOT\WEB-INF\classes\config` | `application.yml`, `application-dev.yml` và `application-prod.yml` |

![Sao lưu thư mục license và cấu hình Quartz](/static/img/center-migrate-backup-license-and-quartz.png)

![Sao lưu 3 tệp cấu hình application YAML](/static/img/center-migrate-backup-application-config.png)

## **4. Lưu License Key và Hủy kích hoạt trên máy chủ cũ**

Khi Center cũ vẫn đang chạy:

**Bước 1:** Vào **Administration → License**, mở menu license và chọn **Get LMS license**.

![Lấy LMS license key trước khi hủy kích hoạt](/static/img/center-migrate-get-lms-license-and-deactivate.png)

**Bước 2:** Sao chép license key lưu vào thư mục sao lưu (ví dụ `lms-license-key.txt`).

![Sao chép và lưu LMS license key](/static/img/center-migrate-get-lms-license-key.png)

**Bước 3:** Chọn **Deactive License** và sao chép chuỗi **Deactivate Request**.

![Xác nhận hủy kích hoạt và sao chép yêu cầu](/static/img/center-migrate-confirm-and-copy-deactivate-request.png)

**Bước 4:** Truy cập [LMS Deactivation](https://aegis.akabot.com/#/deactivation), dán chuỗi yêu cầu và nhấn **Deactivate License**.

![Gửi yêu cầu hủy kích hoạt trên trang LMS](/static/img/center-migrate-deactive-on-lms.png)

## **5. Dừng Center cũ và Sao chép dữ liệu**

Chờ các tác vụ đang chạy hoàn tất trước khi dừng Center cũ.

**Bước 1:** Mở `services.msc` trên máy chủ cũ và **dừng dịch vụ Apache Tomcat** của Center.

![Dừng dịch vụ Tomcat của Center cũ](/static/img/center-migrate-stop-tomcat-center.png)

**Bước 2:** Sao chép **`OLD_TOMCAT\indexes`** và **`OLD_TOMCAT\filestorage`** vào thư mục sao lưu.

![Sao chép filestorage và indexes sau khi dừng Center](/static/img/center-migrate-backup-filestorage-indexes.png)

**Bước 3: Sao lưu dữ liệu ActiveMQ.** Dừng dịch vụ **ActiveMQ** cũ và sao chép toàn bộ thư mục **`kahadb`** vào `D:\backup-center-data\kahadb`:

| Máy chủ cũ (ví dụ) | Thư mục sao lưu |
| --- | --- |
| `C:\akaBot\apache-activemq-5.15.1\data\kahadb` | `D:\backup-center-data\kahadb` |

![Dừng dịch vụ ActiveMQ cũ](/static/img/center-migrate-stop-activemq.png)

![Sao chép thư mục kahadb của ActiveMQ](/static/img/center-migrate-copy-activemq-kahadb.png)

Kiểm tra thư mục sao lưu đã có đủ: `license`, `quartz.properties`, 3 tệp `application*.yml`, `lms-license-key.txt`, `indexes`, `filestorage` và `kahadb`.

![Hoàn tất sao lưu dữ liệu Center và ActiveMQ](/static/img/center-migrate-all-backup.png)

## **6. Chuẩn bị Cơ sở dữ liệu**

Đội ngũ IT phụ trách cơ sở dữ liệu thực hiện các bước sau (giữ Center cũ ở trạng thái dừng):

1. Sao lưu cơ sở dữ liệu Center hiện tại sau khi đã dừng Center cũ và kiểm tra khả năng khôi phục.
2. Nếu chuyển sang máy chủ DB mới, khôi phục bản sao lưu và kiểm tra dữ liệu. Nếu giữ nguyên máy chủ DB cũ, đảm bảo cho phép kết nối từ máy chủ Center mới.
3. Xác nhận tài khoản DB của Center có đủ quyền đăng nhập và chạy nâng cấp schema (Liquibase).
4. Ghi lại địa chỉ máy chủ DB, cổng, tên database, tên đăng nhập và mật khẩu để sử dụng ở Mục 9.

## **7. Triển khai Center và Khôi phục dữ liệu**

Trên **máy chủ mới** (giữ Tomcat ở trạng thái dừng):

**Bước 1:** Sao chép tệp **Center 5.x.x.x WAR** vào `NEW_TOMCAT\webapps\ROOT.war` và giải nén ra `NEW_TOMCAT\webapps\ROOT`.

**Bước 2:** Sao chép 2 thư mục `indexes` và `filestorage` từ bản sao lưu vào `NEW_TOMCAT`.

**Bước 3:** Sao chép `quartz.properties` vào `NEW_TOMCAT\webapps\ROOT\WEB-INF\classes\`. Bật đúng cấu hình delegate cho loại DB đang dùng (ví dụ `org.quartz.impl.jdbcjobstore.MSSQLDelegate` cho SQL Server) và chú thích các loại DB khác.

**Bước 4: Khôi phục dữ liệu ActiveMQ.** Đảm bảo ActiveMQ mới đang dừng, đổi tên `ACTIVEMQ_PATH\data\kahadb` hiện có (nếu có) thành `kahadb-before-restore`, sau đó chép `D:\backup-center-data\kahadb` vào `ACTIVEMQ_PATH\data\kahadb` (tránh tạo thư mục lồng `kahadb\kahadb`). Khởi động **ActiveMQ** mới và kiểm tra tại `http://localhost:8161`.

![Khởi động dịch vụ ActiveMQ mới](/static/img/center-migrate-start-activemq.png)

**Bước 5:** Mở `NEW_TOMCAT\webapps\ROOT\WEB-INF\classes\logback-spring.xml` và đặt `maxFileSize` = **200MB**, `maxHistory` = **20**, `totalSizeCap` = **20GB**.

![Cấu hình giới hạn xoay vòng log Center](/static/img/9fcee7_1773043114230-690.png)

## **8. Chuyển đổi cấu hình ứng dụng**

Bạn có thể chuyển đổi `application.yml`, `application-dev.yml` và `application-prod.yml` bằng công cụ script trên Windows (**Cách A**) hoặc cấu hình thủ công (**Cách B** — phù hợp với máy chủ Linux/RedHat, nâng cấp trực tiếp hoặc môi trường hạn chế chạy script ngoài).

:::danger Không bao giờ ghi đè tệp YAML 5.x mới bằng tệp 4.x cũ
Center `5.x` nâng cấp nền tảng lên **Spring Boot 4** và **Hibernate 7**. Chép đè trực tiếp `application.yml` hoặc `application-prod.yml` từ `4.x` sang `5.x` sẽ gây lỗi không khởi động được hoặc phát sinh lỗi âm thầm (lỗi bảng mã UTF-8, hỏng định tuyến gateway). Luôn bắt đầu từ **tệp `5.x` mới** trong `NEW_TOMCAT\webapps\ROOT\WEB-INF\classes\config` và chỉ chép sang các thông số môi trường của bạn.
:::

### **8.1. Cách A — Chuyển đổi bằng Script trên Windows**

Tải và giải nén [Application Configuration Migration Tool](https://ws3.akabot.com/s/GVlG0mQ2AqMyxEz), ví dụ tại `D:\migration-application-config-tool`.

| Thư mục trong tool | Tệp cần đặt vào |
| --- | --- |
| `old` | 3 tệp `application*.yml` sao lưu từ **Center cũ** |
| `new` | 3 tệp `application*.yml` mới từ `NEW_TOMCAT\webapps\ROOT\WEB-INF\classes\config` |
| `result` | Được công cụ tự động sinh ra |

Mở Command Prompt với quyền Administrator và chạy:

```cmd
cd /d D:\migration-application-config-tool
migrate-config.bat
```

![Chạy công cụ chuyển đổi cấu hình trên Windows](/static/img/center-migrate-run-migration-config-on-windows.png)

Khi thấy **Migration completed successfully**, sao chép 3 tệp trong `result` vào `NEW_TOMCAT\webapps\ROOT\WEB-INF\classes\config` để thay thế.

![Sao chép các tệp YAML đã tạo từ thư mục result](/static/img/center-migrate-copy-result-config.png)

### **8.2. Cách B — Chuyển đổi cấu hình thủ công (`v4.x` lên `v5.x`)**

Khi cấu hình thủ công (hoặc rà soát kết quả sau khi chạy script), hãy dùng bộ tệp `5.x` mới làm gốc, chép các thông tin kết nối của môi trường (DB, ActiveMQ, Redis, SMTP, đường dẫn lưu trữ, LDAP/OAuth2/Vault, URL truy cập) và kiểm tra đầy đủ các thay đổi bắt buộc dưới đây.

#### **Các thay đổi bắt buộc (`v4.x` lên `v5.0.0.0+`)**

| Tệp | Cấu hình `v4.x` cũ | Cấu hình `v5.x` bắt buộc | Hệ quả nếu không cập nhật |
| --- | --- | --- | --- |
| `application-prod.yml` | `spring.profiles.group.dev: [...]` nằm trong `application-prod.yml` | **Xóa** `spring.profiles.group` khỏi các tệp cấu hình theo profile | **Lỗi khởi động** (`InvalidConfigDataPropertyException`). |
| `application-prod.yml` | `spring.jpa.database-platform` dùng dialect có số phiên bản (`SQLServer2012Dialect`, `Oracle10gDialect`, `MySQL5InnoDBDialect`) | Dùng dialect chuẩn Hibernate 7:<br />- MSSQL: `org.hibernate.dialect.SQLServerDialect`<br />- Oracle: `org.hibernate.dialect.OracleDialect`<br />- MySQL: `org.hibernate.dialect.MySQLDialect`<br />- MariaDB: `org.hibernate.dialect.MariaDBDialect`<br />- PostgreSQL: `org.hibernate.dialect.PostgreSQLDialect` | **Lỗi khởi động** (`ClassNotFoundException` trên Hibernate 7). |
| `application-prod.yml` | `spring.jpa.database: sql-server` | Dùng đúng tên chuẩn: `SQL_SERVER`, `ORACLE`, `MYSQL` *(cho cả MySQL và MariaDB)* hoặc `POSTGRESQL` | Lỗi khởi động hoặc sai dialect SQL. |
| `application-prod.yml` | URL MySQL đi kèm `org.mariadb.jdbc.Driver` | Ghép đúng driver và URL:<br />- MySQL: `com.mysql.cj.jdbc.Driver` + `jdbc:mysql://...`<br />- MariaDB: `org.mariadb.jdbc.Driver` + `jdbc:mariadb://...` | Lỗi không tương thích JDBC driver. |
| `application-prod.yml` | `server.servlet.encoding.charset: utf-8`<br />`server.servlet.encoding.force-response: true` | Đổi sang `spring.servlet.encoding.charset: utf-8` và `spring.servlet.encoding.force-response: true` | Khóa cũ bị bỏ qua; có thể gây lỗi hiển thị tiếng Việt/Nhật. |
| `application-prod.yml` | `management.metrics.export.prometheus.enabled` | Đổi sang `management.prometheus.metrics.export.enabled` | Cấu hình xuất Prometheus bị bỏ qua. |
| `application.yml` | `spring.jpa.hibernate.naming.implicit-strategy: org.springframework.boot.orm.jpa.hibernate.SpringImplicitNamingStrategy` | Giữ nguyên giá trị `v5.x` mới: `org.springframework.boot.hibernate.SpringImplicitNamingStrategy` | **Lỗi khởi động** (`ClassNotFoundException`). |
| `application.yml` | `spring.cloud.gateway.mvc.routes` | Giữ nguyên tiền tố `v5.x`: `spring.cloud.gateway.server.webmvc.routes` | Các tuyến `/data-service/**`, `/insights/**`, `/integration-service/**` trả lỗi `404`. |
| `application.yml` | `spring.jackson.serialization.write_dates_as_timestamps: false` | Giữ nguyên khóa Jackson 3 mới: `spring.jackson.use-jackson2-defaults: true` và `spring.jackson.datatype.datetime.WRITE_DATES_AS_TIMESTAMPS: false` | Sai định dạng ngày/giờ trong JSON. |
| `application.yml` | `management.endpoint.jhimetrics.enabled: true` | Giữ nguyên khóa mới: `management.endpoint.jhimetrics.access: unrestricted` | Endpoint metrics không hoạt động. |

#### **Các khóa cũ đã gỡ bỏ hoặc tự động bỏ qua**

| Khóa cũ | Trạng thái ở `v5.x` | Hành động |
| --- | --- | --- |
| `spring.mvc.pathmatch.matching-strategy: ant_path_matcher` | Đã gỡ từ `v5.0.0.0` | Xóa khỏi tệp cấu hình tùy chỉnh. |
| `spring.jpa.properties.hibernate.id.new_generator_mappings` | Đã gỡ từ `v5.0.0.0` | Xóa khỏi tệp cấu hình tùy chỉnh. |
| `spring.devtools.livereload.enabled` | Đã gỡ từ `v5.0.0.0` | Xóa khỏi tệp cấu hình tùy chỉnh. |
| `server.activemq.max-connections: 300` | Bị bỏ qua (có cảnh báo) từ `v5.0.0.5+` | Thay bằng `server.activemq.producer-connections` (mặc định `8`). |
| `server.activemq.consumer.*.prefetch-size` | Đã gỡ và tự bỏ qua từ `v5.0.0.5+` | Hệ thống quản lý an toàn trong mã nguồn; có thể xóa khóa cũ. |

## **9. Kiểm tra và Tinh chỉnh cấu hình trước khi khởi động Center**

### **9.1. Kết nối cốt lõi và thông số môi trường**

Kiểm tra `spring.profiles.active` trong `application.yml` hoặc **Java Options** của Tomcat. Nếu là `prod`, chỉnh sửa `application-prod.yml`; nếu là `dev`, chỉnh sửa `application-dev.yml`:

- **Cơ sở dữ liệu (`spring.datasource` và `spring.jpa`):** Điền địa chỉ DB, cổng, tên database, tài khoản, mật khẩu ở Mục 6; kiểm tra đúng JDBC driver, `spring.jpa.database` và Hibernate 7 `database-platform` theo Mục 8.2.
- **ActiveMQ (`server.activemq`):** Kiểm tra URL broker (`tcp://<host>:61616`), tài khoản và mật khẩu.
- **Redis / High Availability (`cache.mode`):** Giữ `0` cho standalone; đặt `1` và kiểm tra thông tin Redis cho cụm HA.
- **Thư mục lưu trữ và Public URL:** Kiểm tra đường dẫn `filestorage`, `indexes` và địa chỉ truy cập Center.

![Kiểm tra datasource URL và thông tin đăng nhập cơ sở dữ liệu](/static/img/center-migrate-check-db-config-and-edit.png)

### **9.2. Cấu hình khuyến nghị cho `v5.0.0.0` – `v5.0.0.4`**

| Khóa cấu hình | Giá trị khuyến nghị | Ghi chú |
| --- | --- | --- |
| `logging.level.ROOT` | `ERROR` | Tránh giữ mức `DEBUG` từ bản `v4.x` gây đầy ổ cứng production. |
| `application.web-socket.sync-event` | `true` *(chỉ cho HA)* / `false` *(Standalone)* | Bắt buộc bật khi `cache.mode=1` để đồng bộ cập nhật giao diện thời gian thực giữa các node. |
| `retention.workflow.enable` | `true` | Lịch dọn dữ liệu workflow hàng ngày (`cron: "0 0 2 * * ?"`, `default-days: 30`, `default-log-only: true`). |
| `calendar-setting.make-up-workday.*` | `sync-cron: "0 5 0 * * *"`, `lookahead-days: 14` | Đồng bộ lịch ngày làm bù (`time-zone: ""` dùng múi giờ máy chủ). |
| `settings.audit-logs.*` | `default-filter-days: 30`, `max-filter-days: 60` | Giới hạn khoảng ngày lọc và xuất Excel của Audit Logs. |
| `help.*` | Các liên kết hỗ trợ Center/Studio | Hiển thị trong menu **Help** (`support-tickets`, `documentation`, `center-download`, `center-release-notes`). |

### **9.3. Các cấu hình mới trên `v5.0.0.5+` (Tối ưu Production và Tính năng tùy chọn)**

Tất cả khóa mới của `v5.0.0.5+` đều có giá trị mặc định an toàn sẵn trong hệ thống. Để xem giải thích chi tiết, giá trị mặc định và khuyến nghị tinh chỉnh cho **toàn bộ các tham số thường dùng** (Database, HikariCP, ActiveMQ, Redis/HA, SMTP, LDAP/OAuth2, MFA, Trigger, Clean Data, Export, Webhook và System Monitor), xem [Tài liệu tham chiếu cấu hình (5.x)](./configuration-reference-5x.md).

Bạn có thể rà soát và bổ sung các khối cấu hình chính của `v5.0.0.5+` vào `application-prod.yml` khi tối ưu hiệu năng hoặc bật tính năng tùy chọn:

```yaml
spring:
  datasource:
    hikari:
      # Phải lớn hơn export-config.log.query-timeout-ms (900000 ms)
      leak-detection-threshold: 960000
      # Bỏ chú thích nếu dùng Oracle để tránh treo socket TCP:
      # data-source-properties:
      #   oracle.jdbc.ReadTimeout: 960000
      #   oracle.net.CONNECT_TIMEOUT: 10000
  mail:
    properties:
      mail.smtp.connectiontimeout: 15000
      mail.smtp.timeout: 30000
      mail.smtp.writetimeout: 30000

server:
  activemq:
    producer-connections: 8            # Thay thế khóa cũ max-connections: 300
    consumer-connections: 4            # Kết nối dùng chung cho Agent Pool và Queue Trigger
    log-prefetch: 20                   # Giới hạn bộ nhớ JVM khi đọc log
    get-transaction-timeout-ms: 20000  # Giữ nhỏ hơn ngưỡng timeout 30s của Agent
    get-transaction-max-concurrent: 50 # Giới hạn số lượt lấy item đồng thời mỗi node

application:
  liquibase:
    lock-wait-minutes: 60              # Thời gian chờ khóa nâng cấp chỉ mục online lần đầu (HA)
  mail:
    rate-limit-per-minute: 30          # Giới hạn chung toàn cụm qua Redis khi cache.mode=1
    retry:
      max-attempts: 5
      backoff-millis: 5000,15000,35000,65000
      jitter-percent: 20
  trigger:
    max-event-age-minutes: 30          # Bỏ qua sự kiện tức thời quá cũ; timeout vẫn được phục hồi
    timeout-sweep:
      enabled: true
      interval-ms: 60000
      grace-seconds: 300
      lookback-hours: 48
  clean-data:
    batch-size: 2000
    sleep-ms: 100
    search-sync-mode: PURGE            # Xóa chỉ mục tìm kiếm tăng dần (không cần reindex toàn bộ)
    log-search-sync-mode: PURGE
  system-monitor:
    enabled: false                     # Mặc định tắt: đổi thành true trên mọi node để bật

export-config:
  log:
    query-timeout-ms: 900000
    max-concurrent: 4
  queue:
    max-concurrent: 8

network:
  http:
    connect-timeout-ms: 15000
    response-timeout-ms: 60000
  webhook-http:
    connect-timeout-ms: 5000
    response-timeout-ms: 10000
```

:::tip Bật tính năng System Monitor (`v5.0.0.5+`)
**System Monitor** mặc định tắt (`application.system-monitor.enabled: false`). Để bật, đặt `enabled: true` trên tất cả các node Center, khởi động lại Tomcat và cấp quyền đọc metadata cơ sở dữ liệu nếu cần chẩn đoán dung lượng bảng lớn. Xem [Hướng dẫn sử dụng System Monitor](/docs/center/latest/user-guide/how-to-use-by-function/operation-functions/system-monitor/system-monitor-guide.md) và [Quyền Cơ sở dữ liệu cho System Monitor](/docs/center/latest/user-guide/how-to-use-by-function/operation-functions/system-monitor/database-permissions.md).
:::

### **9.4. Danh sách kiểm tra trước khi khởi động**

Trước khi chạy Tomcat ở Mục 10, hãy xác nhận:

1. **Đúng phiên bản Tomcat:** Dùng **Tomcat 10.1.x hoặc 11.0.x** (tương ứng với gói Center) cùng JDK 17+.
2. **Không ghi đè `application.yml`:** Giữ nguyên tệp `application.yml` mới từ gói WAR `5.x`.
3. **Đã xóa `spring.profiles.group`** khỏi `application-prod.yml` và `application-dev.yml`.
4. **Đúng dialect Hibernate 7 và driver:** Không còn dùng dialect có số phiên bản cũ (`SQLServer2012Dialect`, `Oracle10gDialect`, `MySQL5InnoDBDialect`).
5. **Đúng khóa UTF-8:** Đã chuyển sang `spring.servlet.encoding.charset: utf-8`.
6. **Mức log Production:** `logging.level.ROOT` đặt là `ERROR` (không để `DEBUG`).
7. **Timeout SMTP và HTTP:** Đã cấu hình đầy đủ `mail.smtp.*` và `network.http.*`.
8. **Môi trường HA (`cache.mode=1`):** Đã bật `application.web-socket.sync-event: true` và kiểm tra kết nối Redis trên mọi node.

## **10. Khởi động Center, Kích hoạt License và Kiểm tra**

**Bước 1:** Xác nhận cơ sở dữ liệu và ActiveMQ đang hoạt động, sau đó **khởi động dịch vụ Tomcat của Center mới**. Giữ Center cũ ở trạng thái dừng.

![Khởi động dịch vụ Tomcat Center mới](/static/img/center-migrate-start-center-tomcat.png)

**Bước 2:** Kiểm tra log Tomcat/Center xem có lỗi không, sau đó truy cập địa chỉ Center mới và đăng nhập.

**Bước 3:** Sử dụng **license key đã lưu ở Mục 4** và thực hiện theo hướng dẫn [Kích hoạt License](/docs/center/latest/installation/license-activation.md).

**Bước 4:** Xác nhận phiên bản Center là 5.x, license đang hoạt động, kiểm tra danh sách người dùng, Agent, quy trình, lịch chạy, Queue và tải tệp. Chạy thử một tác vụ trước khi chuyển Agent hoặc DNS sang máy chủ mới.

**Lưu ý:** Giữ lại bản sao lưu cho đến khi hoàn tất kiểm thử. Không kết nối Center cũ vào cơ sở dữ liệu đã được nâng cấp bởi Center 5.x.
