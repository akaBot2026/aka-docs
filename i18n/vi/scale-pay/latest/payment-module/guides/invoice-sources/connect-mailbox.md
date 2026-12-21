---
title: "Email"
description: "Quản trị viên kết nối một hoặc nhiều hòm thư nhận hóa đơn để hệ thống tự động đọc hóa đơn đính kèm trong email đến."
id: connect-mailbox
sidebar_label: Email
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Email

Quản trị viên kết nối một hoặc nhiều hòm thư nhận hóa đơn để hệ thống tự động đọc hóa đơn đính kèm trong email đến. Hệ thống đọc hòm thư qua IMAP; bạn đăng nhập hòm thư bằng tài khoản Google hoặc Microsoft.

**Khi nào sử dụng:**

- Nhà cung cấp gửi hóa đơn điện tử về một địa chỉ email chung của công ty.
- Quản trị viên muốn hóa đơn trong email tự vào Quản lý hóa đơn, không cần ai tải lên.
- Quản trị viên muốn hóa đơn từ một hòm thư vào thẳng một đơn vị cụ thể.

**Quyền cần có:** admin

**Trong trang này:**

- [Nguồn Email](#nguồn-email)
- [Thêm hòm thư](#thêm-hòm-thư)
- [Chọn cách đăng nhập](#chọn-cách-đăng-nhập)
- [Đăng nhập bằng Google](#đăng-nhập-bằng-google)
- [Đăng nhập bằng Microsoft](#đăng-nhập-bằng-microsoft)
- [Cách đăng nhập khác](#cách-đăng-nhập-khác)

## Nguồn Email

**Email** là một trong các nguồn ở **Quản trị** → **Cấu hình hóa đơn** → **Hóa đơn đầu vào**. Thẻ ghi "Đọc hóa đơn đính kèm trong các hòm thư nhận hóa đơn qua IMAP." và cho biết số hòm thư đã kết nối cùng lần đồng bộ gần nhất, ví dụ "1 hòm thư · Đồng bộ lần cuối 15/12/2026 13:11".

- Bật công tắc bên phải thẻ để nhận hóa đơn từ email. Hóa đơn từ các nguồn đang bật được đưa vào **Quản lý hóa đơn**.
- Bấm mũi tên bên trái thẻ để mở rộng. Thẻ mở rộng liệt kê các hòm thư đã kết nối và thiết lập của nguồn: **Tần suất đồng bộ**, **Định dạng chấp nhận** (XML, PDF, Ảnh), **Dung lượng tối đa mỗi tệp** và **Kiểm tra trên Cổng HĐĐT**. Xem [Cài đặt nguồn](configure.md).

Hệ thống chỉ đọc thư đến sau lần quét đầu tiên của hòm thư; thư cũ đã có trong hòm thư không được nhập.

Hòm thư Gmail và Outlook cũng có thể kết nối qua AkaConnect thay vì đăng nhập tại đây: xem [AkaConnect](connect-akaconnect.md).

## Thêm hòm thư

Mở thẻ Email, bấm **Thêm hòm thư**, chọn đơn vị nhận, nhập địa chỉ email, chọn cách đăng nhập, điền các trường, kiểm tra kết nối rồi bấm **Thêm**.

### Các bước

1. Mở **Quản trị** → **Cấu hình hóa đơn** → **Hóa đơn đầu vào** (chỉ quản trị viên, trên máy tính).
2. Ở thẻ **Email**, bật công tắc nếu đang tắt, rồi mở rộng thẻ.
3. Bấm **Thêm hòm thư**. Hộp thoại **Thêm hòm thư nhận hóa đơn** mở ra và nhắc rằng mật khẩu, khóa bí mật được mã hóa và không hiển thị lại sau khi lưu.
4. Ở **Đơn vị nhận**, chọn nơi nhận hóa đơn từ hòm thư này:
   - Để trống (**Tất cả đơn vị**): hóa đơn vào **Chưa phân bổ**; trưởng đơn vị, người vận hành hoặc quản trị viên gán từng hóa đơn cho một đơn vị; xem [Phân bổ hóa đơn](../invoices/allocate-unit.md).
   - Chọn một đơn vị: hóa đơn từ hòm thư này tự động thuộc đơn vị đó.
5. Nhập **Địa chỉ email** của hòm thư (bắt buộc).
6. Ở **Cách đăng nhập**, chọn **Google** hoặc **Microsoft**. Khung **Các bước thiết lập** hiện bên dưới danh sách, còn bên phải hộp thoại hiện các trường của cách đăng nhập đó: xem [Đăng nhập bằng Google](#đăng-nhập-bằng-google) hoặc [Đăng nhập bằng Microsoft](#đăng-nhập-bằng-microsoft). Khi chưa chọn, bên phải nhắc bạn chọn cách đăng nhập ở bên trái để tiếp tục.
7. Điền mọi trường có dấu **\***, rồi đăng nhập với nhà cung cấp. Hộp thoại nhắc phải điền đủ các trường có dấu \* mới kiểm tra kết nối và lưu được.
8. Bấm **Kiểm tra kết nối** ở góc dưới bên trái và chờ kết quả.
9. Bấm **Thêm** (hoặc **Hủy** để đóng mà không lưu). Hòm thư hiện trên thẻ Email kèm trạng thái; dùng biểu tượng bút chì để sửa và biểu tượng thùng rác để gỡ.
10. Hệ thống quét hòm thư theo **Tần suất đồng bộ** của nguồn. Lần quét đầu chỉ ghi lại vị trí hiện tại của hòm thư. Sau đó, mỗi tệp đính kèm có định dạng được chấp nhận thành một hóa đơn nguồn **Email** trong **Quản lý hóa đơn**, thuộc đơn vị nhận đã chọn ở bước 4 và đi qua các bước kiểm tra như hóa đơn tải lên. Muốn quét ngay, quản trị viên hoặc người vận hành bấm **Đồng bộ ngay** trên nguồn Email ở **Quản lý hóa đơn**.

## Chọn cách đăng nhập

| Cách đăng nhập | Dùng cho | Máy chủ IMAP |
| --- | --- | --- |
| **Google** | Hòm thư Gmail và Google Workspace | imap.gmail.com, cổng 993 (tự động đặt) |
| **Microsoft** | Hòm thư Microsoft 365 và Outlook | outlook.office365.com, cổng 993 (điền sẵn, có thể đổi) |

Cả hai cách đều dùng OAuth: bạn tạo ứng dụng ở phía nhà cung cấp, chép thông tin ứng dụng vào hộp thoại, rồi đăng nhập bằng chính tài khoản của hòm thư để hệ thống đọc được. Bạn không phải nhập mật khẩu hòm thư.

## Đăng nhập bằng Google

### Các bước thiết lập

Đây là các bước hiện trong khung **Các bước thiết lập** của hộp thoại:

1. Trong Google Cloud Console, tạo OAuth client loại **Web application** (bật Gmail API nếu được yêu cầu).
2. Thêm **Redirect URL** hiện trong hộp thoại vào danh sách authorized redirect URIs của client.
3. Chép client ID và client secret vào biểu mẫu.
4. Bấm **Đăng nhập bằng Google** và cho phép truy cập hòm thư (scope https://mail.google.com/, cùng openid và email để đọc địa chỉ tài khoản).
5. Máy chủ IMAP là imap.gmail.com, cổng 993.

### Các trường

- **Client ID** (bắt buộc), ví dụ 123456789012-abc123.apps.googleusercontent.com.
- **Client secret**.
- **Nhập JSON của Google client**: điền client ID và secret từ tệp JSON bạn tải về từ Google Cloud Console.
- **Redirect URL**: chỉ đọc, có nút sao chép. Thêm đúng URL này vào danh sách redirect URI được phép của OAuth client.
- **Đăng nhập bằng Google**: bấm được khi đã điền đủ các trường bắt buộc. Đăng nhập bằng tài khoản khớp với **Địa chỉ email** và cấp quyền trong cửa sổ bật lên. Chưa đăng nhập thì chưa bấm được **Kiểm tra kết nối** và **Thêm**.

## Đăng nhập bằng Microsoft

### Các bước thiết lập

Đây là các bước hiện trong khung **Các bước thiết lập** của hộp thoại:

1. Đăng ký một ứng dụng web trong Microsoft Entra đúng với loại tài khoản của bạn và tạo client secret.
2. Thêm các quyền ủy quyền (delegated) **IMAP.AccessAsUser.All**, **openid**, **profile**, **email** và **offline_access**.
3. Thêm **Redirect URL** loại web hiện trong hộp thoại. Bạn có thể nhập manifest của ứng dụng, rồi nhập secret riêng.
4. Bấm **Đăng nhập bằng Microsoft** với địa chỉ của hòm thư và cấp quyền.
5. Kiểm tra kết nối rồi lưu. Gia hạn client secret trước khi hết hạn.

### Các trường

- **Máy chủ IMAP** (bắt buộc, điền sẵn outlook.office365.com) và **Cổng** (bắt buộc, 993).
- **Loại tài khoản Microsoft**, ví dụ **Work or school**.
- **Directory (tenant) ID** (bắt buộc).
- **Client ID** (bắt buộc).
- **Client secret** (bắt buộc).
- **Nhập JSON ứng dụng Microsoft hoặc manifest Entra**: điền thông tin ứng dụng từ tệp JSON; secret nhập riêng.
- **Redirect URL**: chỉ đọc, có nút sao chép. Thêm đúng URL này vào danh sách redirect URI được phép của ứng dụng.
- **Đăng nhập bằng Microsoft**: bấm được khi đã điền đủ các trường bắt buộc. Đăng nhập bằng địa chỉ của hòm thư và cấp quyền.

## Cách đăng nhập khác

Các bản trước của hộp thoại còn có **Mật khẩu ứng dụng** và **OAuth - máy chủ định danh khác**. Hộp thoại hiện tại chỉ có **Google** và **Microsoft**; nếu danh sách **Cách đăng nhập** của bạn vẫn còn các lựa chọn kia, chúng hoạt động như sau.

- **Mật khẩu ứng dụng**: nhập **Máy chủ IMAP** (ví dụ imap.congty.vn), kiểm tra **Cổng** (993), nhập **Tên đăng nhập** nếu khác địa chỉ email, và nhập **Mật khẩu ứng dụng** của hòm thư. Khi sửa, để trống mật khẩu để giữ mật khẩu đã lưu; chỉ giữ được khi không đổi máy chủ ("Nhập mật khẩu: không giữ được mật khẩu đã lưu khi đổi máy chủ.").
- **OAuth - máy chủ định danh khác**: tạo client theo luồng client-credentials có quyền đọc hòm thư qua IMAP, rồi nhập **Token URL** (phải bắt đầu bằng https://), **Client ID**, **Client secret**, **Scope** (không bắt buộc), **Máy chủ IMAP** và **Cổng**.

## Khắc phục sự cố

- "Lỗi xác thực": sai client ID, client secret hoặc mật khẩu. "Không kết nối được": sai máy chủ IMAP hoặc cổng. "Máy chủ IMAP này không được phép.": máy chủ bị hệ thống chặn (ví dụ địa chỉ nội bộ); dùng máy chủ khác.
- "Hòm thư này đã được khai báo.": địa chỉ đã có trong danh sách.
- "Chưa cấu hình khóa mã hóa mật khẩu. Liên hệ quản trị hệ thống.": cần đội vận hành hệ thống cấu hình, quản trị viên tổ chức không tự sửa được.
- "Trình duyệt đã chặn cửa sổ đăng nhập.": bấm **Mở trang đăng nhập** hoặc cho phép cửa sổ bật lên của trang.
- "Phiên đăng nhập Google được thực hiện cho địa chỉ email khác.": đăng nhập lại bằng tài khoản khớp với **Địa chỉ email**.
- "Google không trả về token dài hạn…": gỡ quyền của ứng dụng trong tài khoản Google rồi đăng nhập lại.
- "Google từ chối client ID hoặc client secret.": kiểm tra lại thông tin client trong Google Cloud Console.
- "Token URL này không được phép.": dùng Token URL HTTPS khác (chỉ với máy chủ định danh khác).
- Khi sửa hòm thư: để trống **Client secret** để giữ secret đã lưu, trừ khi bạn đổi client ID, Token URL hoặc máy chủ. Nếu đổi địa chỉ email hoặc client ID, hãy đăng nhập lại bằng Google hoặc Microsoft.

## Lưu ý

- **[Phạm vi thiết lập nguồn](overview.md#phạm-vi-thiết-lập-nguồn)** — Thiết lập nguồn áp dụng cho cả tổ chức; đơn vị nhận được chọn riêng cho từng hòm thư, kết nối hoặc tài khoản.

## Liên quan

- [Cài đặt nguồn](configure.md) — Bật hoặc tắt nguồn, đặt định dạng, dung lượng tệp, tần suất đồng bộ và kiểm tra trên Cổng HĐĐT.
- [AkaConnect](connect-akaconnect.md) — Kết nối hòm thư Gmail hoặc Outlook qua AkaConnect.
