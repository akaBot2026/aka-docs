---
id: aws-secrets-manager
title: "Hướng dẫn sử dụng AWS Secrets Manager"
sidebar_label: "AWS Secrets Manager"
sidebar_position: 4
description: "Cách sử dụng AWS Secrets Manager trên akaBot Center cho tài khoản Agent và Asset."
displayed_sidebar: centerSidebar
---

# Hướng dẫn sử dụng AWS Secrets Manager

Tính năng tích hợp **AWS Secrets Manager** giúp bạn quản lý tập trung tài khoản đăng nhập Windows của **Agent** và dữ liệu nhạy cảm của **Asset** trực tiếp trên AWS mà không cần lưu mật khẩu thật trong akaBot Center.

:::tip
**Nguyên tắc cốt lõi:** Mật khẩu và giá trị bí mật luôn nằm an toàn trên **AWS Secrets Manager**. akaBot Center chỉ lưu **Secret Name** (tên khóa tham chiếu) và tự động lấy giá trị thật khi Agent hoặc Workflow cần thực thi.
:::

> **Điều kiện sử dụng:** Quản trị viên hệ thống cần bật AWS Secrets Manager trước. Nếu không thấy tùy chọn **AWS Secrets Manager** trên giao diện, hãy xem [Cấu hình akaBot Center sử dụng AWS Secrets Manager](../installation/configure-aws-secrets-manager.md).

---

## 1. Tổng quan

akaBot Center hỗ trợ AWS Secrets Manager ở 2 khu vực chính:

| Khu vực | Thao tác trên Center | Điều gì xảy ra lúc chạy thực tế |
| :--- | :--- | :--- |
| **Tài khoản Agent** | Chọn **AWS Secrets Manager** và chọn **Secret Name** (không cần nhập mật khẩu). | Khi Agent gửi Heartbeat và nhận Job, Center tự động lấy username và password thật từ AWS, mã hóa mật khẩu rồi gửi xuống cho Agent đăng nhập chạy Job. |
| **Asset (`AWS_SECRET`)** | Tạo Asset loại **`AWS_SECRET`** và chọn **Secret Name** (**Common Value** hoặc **Value Per Agent**). | Khi Workflow gọi **Get Asset**, Center đọc toàn bộ cặp key-value từ AWS và trả về dạng chuỗi JSON. |

```mermaid
flowchart LR
    Admin["Người dùng (Admin)"] -->|"1. Chọn tên Secret trên giao diện"| Center["akaBot Center"]
    Center -->|"2. Chỉ lưu tên Secret"| DB[("Cơ sở dữ liệu")]
    Agent["akaBot Agent"] -->|"3. Gửi Heartbeat / Gọi Get Asset"| Center
    Center -->|"4. Lấy giá trị thật theo Secret Name"| AWS["AWS Secrets Manager"]
    AWS -->|"5. Trả về tài khoản hoặc JSON"| Center
    Center -->|"6. Gửi thông tin an toàn cho Agent"| Agent
```

---

## 2. Sử dụng AWS Secrets Manager cho tài khoản Agent

Dùng luồng này khi bạn muốn Agent tự động đăng nhập máy Windows bằng tài khoản lưu trên AWS Secrets Manager.

![Cấu hình Agent với AWS Secrets Manager](/static/img/center-aws-secrets-agent.png)

### Các bước thực hiện
1. Mở menu **Agent** **`(1)`** ở thanh điều hướng bên trái và bấm **+ Create New** (hoặc chỉnh sửa Agent có sẵn).
2. Điền các thông tin cơ bản của Agent (**Name**, **Machine name**, **Agent Group**, và **Description** nếu cần).
3. Tại mục **Secrets Manager** **`(2)`**, chọn **`AWS Secrets Manager`**.
   - Ô nhập mật khẩu sẽ tự động ẩn đi.
   - Trường tên đăng nhập đổi nhãn thành **Secret key \***.
4. Bấm **`Choose secret key`** **`(3)`** để mở hộp thoại **Choose path**:
   - Chọn thư mục gốc đã cấu hình (ví dụ `prod/akabot/credential/`) **`(1)`**:

   ![Hộp thoại Choose path - Thư mục gốc](/static/img/center-aws-secrets-choose-path-root.png)

   - Click chọn **Secret Name** tương ứng (ví dụ `prod/akabot/credential/bot-01`) **`(1)`**:

   ![Hộp thoại Choose path - Chọn Secret](/static/img/center-aws-secrets-choose-path-secret.png)

5. Kiểm tra đường dẫn Secret đã điền vào ô **Secret key \*** **`(4)`** (bạn cũng có thể nhập trực tiếp tên Secret).
6. Bấm **Save** **`(5)`**.

:::note
Hộp thoại **Choose path** chỉ hiển thị **tên** Secret — không bao giờ hiển thị mật khẩu hay giá trị bí mật.
:::

---

## 3. Tạo và sử dụng Asset loại `AWS_SECRET`

### 3.1. Tạo mới Asset loại `AWS_SECRET`

![Tạo mới Asset với loại AWS_SECRET](/static/img/center-aws-secrets-asset.png)

1. Mở menu **Asset** **`(1)`** ở thanh điều hướng bên trái và bấm **+ Create New**.
2. Nhập **Name** (tên duy nhất) và chọn **Type \*** **`(2)`** là **`AWS_SECRET`**.
3. Chọn phạm vi áp dụng **`(3)`**:
   - **Common Value:** Dùng chung một Secret Name cho mọi Agent.
   - **Value Per Agent:** Gán Secret Name riêng cho từng Agent cụ thể.
4. Bấm **`Choose secret key`** **`(4)`** để chọn Secret Name từ AWS (hoặc nhập trực tiếp vào ô **Value \*** **`(5)`**).
5. Bấm **Save** **`(6)`**.

### 3.2. Đọc giá trị trong Workflow (`Get Asset`)

Khi Workflow chạy hoạt động **Get Asset** cho Asset loại `AWS_SECRET`:
1. Agent hoặc Studio gửi yêu cầu lấy Asset về akaBot Center.
2. Center tra cứu **Secret Name** đã lưu (từ **Common Value** hoặc dòng **Value Per Agent** tương ứng).
3. Center gọi AWS Secrets Manager lấy toàn bộ cặp key-value và trả về dạng **chuỗi JSON** (kiểu `STRING`), ví dụ:
   ```json
   {"apiUrl": "https://api.example.com", "apiKey": "sk-example"}
   ```
4. Trong Workflow, sử dụng bước **Deserialize JSON** để đọc từng trường dữ liệu cần dùng.

### 3.3. Lưu ý quan trọng khi dùng `Set Asset`

:::warning
Hoạt động **Set Asset** **không** ghi dữ liệu ngược lên AWS Secrets Manager.
- Gọi **Set Asset** đối với Asset loại `AWS_SECRET` sẽ ghi đè trực tiếp **Secret Name** đang lưu trong cơ sở dữ liệu của akaBot Center.
- Chỉ dùng **Set Asset** khi bạn chủ đích muốn trỏ Asset sang một Secret Name khác đã tồn tại trên AWS.
- **Không** truyền mật khẩu hay giá trị dữ liệu thô vào **Set Asset** — việc này sẽ làm mất Secret Name trong Center và khiến các lần **Get Asset** sau bị lỗi.
:::

---

## 4. Quá trình tương tác chi tiết lúc chạy thực tế

### 4.1. Luồng cấu hình trên giao diện (`Choose secret key`)

```mermaid
sequenceDiagram
    actor User as Người dùng (Admin)
    participant Center as akaBot Center
    participant DB as Cơ sở dữ liệu
    participant AWS as AWS Secrets Manager

    User->>Center: Mở form tạo/sửa Agent hoặc Asset
    Center-->>User: Trả danh sách Secrets Manager đang bật (AWS_SECRET)
    User->>Center: Chọn AWS Secrets Manager và bấm Choose secret key
    Center->>AWS: Gọi ListSecrets theo thư mục gốc (root-path)
    AWS-->>Center: Trả về danh sách tên Secret (chỉ tên, không kèm mật khẩu)
    Center-->>User: Hiển thị thư mục và danh sách Secret Name
    User->>Center: Chọn 1 Secret Name và bấm Save
    Center->>DB: Chỉ lưu Secret Name vào DB
    Center-->>User: Thông báo lưu thành công
```

### 4.2. Luồng Agent Heartbeat & lấy tài khoản chạy Job

```mermaid
sequenceDiagram
    participant Agent as akaBot Agent
    participant Center as akaBot Center
    participant DB as Cơ sở dữ liệu
    participant AWS as AWS Secrets Manager

    Agent->>Center: Gửi Heartbeat định kỳ (kèm robotKey)
    Center->>DB: Kiểm tra cấu hình Agent (secretsManagerType = AWS_SECRET)
    DB-->>Center: Trả về Secret Name đã lưu
    Center->>AWS: Gọi GetSecretValue(Secret Name)
    AWS-->>Center: Trả về chuỗi JSON chứa username và password thật
    Center->>Center: Đọc theo user-mapping / pass-mapping và mã hóa password
    Center-->>Agent: Trả về Username, Password đã mã hóa kèm danh sách Job
    Agent->>Agent: Đăng nhập phiên Windows và thực thi Job
```

### 4.3. Luồng Workflow gọi `Get Asset`

```mermaid
sequenceDiagram
    participant Agent as akaBot Agent / Studio
    participant Center as akaBot Center
    participant DB as Cơ sở dữ liệu
    participant AWS as AWS Secrets Manager

    Agent->>Center: Gọi Get Asset (assetName, robotKey)
    Center->>DB: Tìm Asset theo tên (Common Value hoặc Value Per Agent)
    DB-->>Center: Trả về Asset (type = AWS_SECRET, value = Secret Name)
    Center->>AWS: Gọi GetSecretValue(Secret Name)
    AWS-->>Center: Trả về các cặp Key-Value bí mật
    Center->>Center: Đóng gói thành chuỗi JSON (type = STRING)
    Center-->>Agent: Trả về chuỗi JSON giá trị thật
    Agent->>Agent: Parse JSON và sử dụng dữ liệu trong Workflow
```

### 4.4. Luồng Workflow gọi `Set Asset` & Đổi mật khẩu (Rotate Secret)

```mermaid
sequenceDiagram
    actor Admin as Admin / DevOps
    participant Agent as akaBot Agent / Studio
    participant Center as akaBot Center
    participant DB as Cơ sở dữ liệu
    participant AWS as AWS Secrets Manager

    Note over Agent,DB: Trường hợp A - Workflow gọi Set Asset
    Agent->>Center: Gọi Set Asset (assetName, giá trị mới)
    Center->>DB: Chỉ ghi đè Secret Name trong DB
    Note right of Center: KHÔNG ghi lên AWS Secrets Manager
    Center-->>Agent: Trả về true

    Note over Admin,AWS: Trường hợp B - Đổi mật khẩu / giá trị thật trên AWS
    Admin->>AWS: Cập nhật giá trị Secret mới trên AWS Console (hoặc tự động rotate)
    Admin->>Center: Chờ lịch tự động (1 giờ) hoặc gọi API Refresh Cache
    Center->>Center: Xóa bộ nhớ đệm secret cục bộ
    Note right of Center: Lần Heartbeat hoặc Get Asset tiếp theo sẽ lấy giá trị mới từ AWS
```

---

## 5. Khi cần đổi mật khẩu hoặc cập nhật dữ liệu bí mật

Vì dữ liệu thật được quản lý tập trung trên AWS:
1. Cập nhật mật khẩu hoặc cặp key-value mới trực tiếp trên **AWS Secrets Manager Console** (hoặc để AWS tự động xoay vòng theo lịch).
2. Bạn **không cần** sửa lại Agent hay Asset trên akaBot Center miễn là **Secret Name** không thay đổi.
3. akaBot Center tự động làm mới bộ nhớ đệm theo lịch (mặc định mỗi **1 giờ**). Nếu cần áp dụng ngay lập tức, hãy liên hệ quản trị viên hệ thống gọi API làm mới cache (`POST /api/secrets-manager/cache/refresh?type=AWS_SECRET`).

---

## 6. Quy ước & lưu ý cho người dùng

- **Định dạng JSON phẳng:** Secret trên AWS phải ở dạng cặp key-value JSON phẳng có giá trị kiểu chuỗi (tránh plaintext hoặc JSON lồng nhiều cấp).
- **Key bắt buộc cho Agent:** Secret dùng cho tài khoản Agent bắt buộc phải có giá trị khác rỗng cho cả `username` và `password` (khớp với mapping của quản trị viên).
- **Độ dài Secret Name:** Nên đặt Secret Name **≤ 50 ký tự** và không có dấu `/` ở đầu để đảm bảo lưu hợp lệ trên form Agent.
- **Chỉ đọc trên UI:** Không thể sửa giá trị mật khẩu thật trực tiếp từ giao diện akaBot Center; mọi thay đổi giá trị đều thực hiện trên AWS Secrets Manager.

---

## 7. Câu hỏi thường gặp (FAQ)

### Tại sao không thấy tùy chọn `AWS Secrets Manager` hoặc `AWS_SECRET` trong dropdown?
Tính năng AWS Secrets Manager đang tắt mặc định. Hãy liên hệ quản trị viên hệ thống bật theo [hướng dẫn cấu hình](../installation/configure-aws-secrets-manager.md).

### Tại sao hộp thoại **Choose path** bị trống?
Kiểm tra với quản trị viên hệ thống xem `root-path-credential` / `root-path-asset` đã được khai báo và IAM Policy đã cấp quyền `secretsmanager:ListSecrets` hay chưa.

### Tại sao `Get Asset` trả về `{}`?
Kiểm tra xem **Secret Name** lưu trong Asset có khớp với secret đang tồn tại trên AWS không, secret có đúng định dạng JSON key-value phẳng không, và Center có quyền `secretsmanager:GetSecretValue` cho ARN đó hay không.

### Tại sao Agent vẫn báo sai mật khẩu ngay sau khi vừa đổi trên AWS?
akaBot Center lưu cache tạm thời (mặc định **1 giờ**). Hãy chờ lần làm mới tự động tiếp theo hoặc nhờ quản trị viên hệ thống làm mới cache ngay lập tức.
