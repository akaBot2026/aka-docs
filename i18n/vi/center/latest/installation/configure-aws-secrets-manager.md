---
id: configure-aws-secrets-manager
title: "Cấu hình akaBot Center sử dụng AWS Secrets Manager"
sidebar_label: "Cấu hình AWS Secrets Manager"
sidebar_position: 24
description: "Hướng dẫn cấu hình AWS Secrets Manager cho akaBot Center trên cả máy chủ On-Premise và AWS Instance (EC2, ECS, EKS)."
displayed_sidebar: centerSidebar
---

# Cấu hình akaBot Center sử dụng AWS Secrets Manager

Tài liệu này hướng dẫn quản trị viên hệ thống (IT Admin / DevOps) cài đặt và kết nối **AWS Secrets Manager** cho **akaBot Center** (`v5.x`) trên cả hai mô hình triển khai **On-Premise** và **AWS Instance (EC2 / ECS / EKS)**.

Để xem hướng dẫn thao tác trên giao diện dành cho người dùng cuối (Agent, Asset, `Get Asset` và `Set Asset`), xem [Hướng dẫn sử dụng AWS Secrets Manager](../user-guide/aws-secrets-manager.md).

---

## 1. Điều kiện tiên quyết & Tổng quan kiến trúc

- **akaBot Center:** phiên bản `v5.x` có tích hợp `spring-cloud-aws-starter-secrets-manager`.
- **Tài khoản AWS:** Có quyền tạo Secret trong AWS Secrets Manager và tạo IAM Policy / Role / User.
- **Mô hình chỉ đọc (Read-only):** akaBot Center chỉ cần quyền đọc (`secretsmanager:ListSecrets` và `secretsmanager:GetSecretValue`). Việc tạo, sửa và xoay vòng giá trị mật khẩu được quản lý tập trung trên AWS Console.

---

## 2. Tạo Secret & Quy ước đặt tên trên AWS Console

### 2.1. Quy ước đặt tên chuẩn

Sử dụng cấu trúc thống nhất **`<env>/akabot/<loại>/<tên>`** (chữ thường, không đặt dấu `/` ở đầu và độ dài ≤ 50 ký tự để form tạo Agent xác thực hợp lệ):

| Mục đích | Quy ước đặt tên | Ví dụ Secret Name | Ví dụ giá trị JSON phẳng |
| :--- | :--- | :--- | :--- |
| **Tài khoản Agent** | `` `<env>/akabot/credential/<bot>` `` | `prod/akabot/credential/bot-01` | `` `{"username": "DOMAIN\\bot-01", "password": "YourPassword!123"}` `` |
| **Asset (`AWS_SECRET`)** | `` `<env>/akabot/asset/<asset>` `` | `prod/akabot/asset/erp-api` | `` `{"apiUrl": "https://api.example.com", "apiKey": "sk-example"}` `` |

### 2.2. Quy tắc bắt buộc đối với giá trị Secret

- **Chỉ dùng JSON Key-Value phẳng:** Mọi secret dùng cho akaBot Center phải là JSON object phẳng với giá trị là chuỗi (`string`). Chuỗi plaintext hoặc JSON lồng nhiều cấp không parse được và sẽ khiến `Get Asset` trả về `{}`.
- **Key bắt buộc cho tài khoản Agent:** Phải có đầy đủ cả `username` và `password` (hoặc tên key tùy chỉnh theo `user-mapping` / `pass-mapping`) với giá trị **khác rỗng**.
  - Thiếu hoặc rỗng `username`: akaBot Center bỏ qua credential từ AWS.
  - Thiếu hoặc `null` `password`: gây lỗi mã hóa khi Agent gửi Heartbeat.
- **Không đặt dấu `/` ở đầu:** Tránh dùng lẫn `/prod/...` và `prod/...` vì bộ lọc prefix (`ListSecrets`) và ARN trong IAM Policy xem đây là hai đường dẫn khác nhau.

### 2.3. Các bước tạo Secret trên AWS Console

1. Đăng nhập **AWS Console**, chọn đúng **Region** (ví dụ `ap-southeast-1`) và mở **Secrets Manager**.
2. Bấm **Store a new secret** và chọn **Other type of secret**.
3. Nhập các cặp **Key/value pairs** theo đúng quy tắc ở mục 2.2.
4. Giữ khóa mã hóa mặc định (`aws/secretsmanager`) hoặc chọn Customer Managed KMS Key *(nếu dùng KMS key tùy chỉnh, cần bổ sung quyền `kms:Decrypt` cho ARN của key đó vào IAM Policy bên dưới)*.
5. Bấm **Next**, nhập **Secret name** (ví dụ `prod/akabot/credential/bot-01`), bấm **Next**, tùy chọn cấu hình tự động xoay vòng mật khẩu và bấm **Store**.

---

## 3. Tạo IAM Policy chỉ đọc (Read-Only)

1. Mở **IAM → Policies → Create policy → tab JSON**.
2. Dán nội dung policy sau (thay `<REGION>` và `<ACCOUNT_ID>`):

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
Trên AWS IAM, `secretsmanager:ListSecrets` bắt buộc `"Resource": "*"`. Đối với `secretsmanager:GetSecretValue`, hãy giới hạn chặt theo prefix ARN của bạn (`prod/akabot/*`).
:::

3. Đặt tên policy (ví dụ `AkaBotCenterSecretsReadOnly`) và bấm **Create policy**.

---

## 4. Phân biệt 2 phần cấu hình YAML

Trước khi chỉnh sửa `application-prod.yml` và `application.yml`, cần phân biệt rõ **2 option cấu hình độc lập**:

| Phần cấu hình | Phục vụ cho ai? | Chạy khi nào? | Có bắt buộc không? |
| :--- | :--- | :--- | :--- |
| **Option 1: `spring.config.import`** | **Chính server akaBot Center** (nạp cấu hình DB/hệ thống như `spring.datasource.username`, `password` từ AWS) | **1 lần duy nhất** lúc khởi động ứng dụng | **Tùy chọn.** Bỏ hẳn khối này nếu thông tin DB đã cấu hình trực tiếp trong file YAML. |
| **Option 2: `spring.cloud.aws.secretsmanager` + `server.aws-secrets-manager`** | **Agent & Workflow** (bật **AWS Secrets Manager** trên UI, **Choose secret key**, đăng nhập Agent khi Heartbeat và `Get Asset`) | **Liên tục** trong quá trình vận hành | **Bắt buộc** nếu muốn dùng AWS Secrets Manager cho Agent và Asset. |

### Tùy chọn: Cách điền thông tin DB cho `spring.config.import`

Nếu muốn giấu thông tin Database của Center trong một AWS Secret (ví dụ `prod/akabot/db`), bạn có thể chọn 1 trong 2 cách:

- **Cách 1 (Khuyến nghị — Đặt trực tiếp tên property Spring Boot trong AWS Secret):**
  Điền các key sau vào `prod/akabot/db`:
  ```json
  {
    "spring.datasource.url": "jdbc:mysql://<db-host>:3306/aka_orchestrator?useUnicode=true&characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true",
    "spring.datasource.username": "akabot_user",
    "spring.datasource.password": "StrongDbPassword!123"
  }
  ```
  Sau đó xóa hoặc comment các dòng `url`, `username`, `password` đang ghi cứng dưới `spring.datasource` trong `application-prod.yml`.

- **Cách 2 (Dùng Secret do AWS RDS tạo sẵn với các key `host`, `port`, `dbname`, `username`, `password`):**
  Tham chiếu lại trong `application-prod.yml`:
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
Luôn thêm tiền tố `optional:` cho `spring.config.import` (ví dụ `optional:aws-secretsmanager:prod/akabot/db`), hoặc bỏ hẳn khối này nếu không lưu cấu hình DB trên AWS. Nếu thiếu `optional:`, akaBot Center sẽ không khởi động được khi bật `enabled: true` mà secret đó chưa tồn tại.
:::

---

## 5. Cấu hình theo mô hình triển khai

### 5.1. Triển khai On-Premise

Máy chủ On-Premise không có IAM Role gắn sẵn nên xác thực bằng một IAM User chỉ đọc riêng:

1. **Tạo IAM User & Access Key:**
   - Vào **IAM → Users → Create user** (ví dụ `akabot-center-onprem`) và gắn policy `AkaBotCenterSecretsReadOnly`.
   - Mở **Security credentials → Create access key** (*Application running outside AWS*) và lưu `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` vào biến môi trường hệ điều hành.
2. **Mở kết nối mạng Outbound:**
   - Mở outbound **HTTPS (port 443)** tới `https://secretsmanager.<region>.amazonaws.com`.
   - Nếu đi qua proxy nội bộ, thêm `-Dhttps.proxyHost=<proxy-host> -Dhttps.proxyPort=<proxy-port>` vào `setenv.bat` (Windows) hoặc `setenv.sh` (Linux) của Tomcat.
3. **Cập nhật `application-prod.yml` và `application.yml`:**

```yaml
spring:
  # Option 1 (Tùy chọn): Chỉ mở comment nếu muốn import cấu hình DB từ AWS lúc khởi động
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
    cache-refresh-interval: 3600000 # 1 giờ (ms)
```

---

### 5.2. Triển khai trên AWS Instance (EC2 / ECS / EKS)

Khi chạy trực tiếp trên AWS, sử dụng **IAM Role** thay cho Access Key tĩnh:

1. **Tạo & gắn IAM Role:**
   - Tạo **IAM Role** cho **EC2**, **ECS Task** hoặc **EKS ServiceAccount (IRSA)** và gắn policy `AkaBotCenterSecretsReadOnly`.
   - Gắn Role vào EC2 Instance (**Actions → Security → Modify IAM role**), ECS task definition (`taskRoleArn`) hoặc EKS ServiceAccount.
2. **Cấu hình mạng VPC:**
   - Nếu instance có Internet/NAT, mở outbound HTTPS (`443`) trong Security Group.
   - Nếu instance nằm trong Private Subnet cô lập, tạo **VPC Interface Endpoint** cho `com.amazonaws.<region>.secretsmanager`, bật **Private DNS** và mở inbound HTTPS (`443`) từ Security Group của Center.
3. **Cập nhật `application-prod.yml` và `application.yml`** (để trống `access-key` và `secret-key` để Spring Cloud AWS tự dùng IAM Role của instance):

```yaml
spring:
  config:
    import:
      # Option 1 (Tùy chọn): Bỏ nếu cấu hình DB đã ghi trực tiếp trong YAML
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
    cache-refresh-interval: 3600000 # 1 giờ (ms)
```

---

## 6. Checklist kiểm tra sau khi cấu hình

1. Khởi động lại dịch vụ **akaBot Center**.
2. Mở **Agent → + Create New** và kiểm tra tùy chọn **AWS Secrets Manager** xuất hiện trong dropdown **Secrets Manager**.
3. Bấm **Choose secret key** và xác nhận thư mục `root-path-credential` cùng danh sách secret hiển thị đầy đủ.
4. Mở **Asset → + Create New** và kiểm tra **`AWS_SECRET`** xuất hiện trong dropdown **Type**.
5. Xem tiếp [Hướng dẫn sử dụng AWS Secrets Manager](../user-guide/aws-secrets-manager.md) để thao tác hàng ngày trên giao diện.
