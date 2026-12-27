---
id: google-single-sign-on
title: "Thiết lập đăng nhập một lần (SSO) với Google Workspace"
sidebar_label: "SSO với Google"
sidebar_position: 9.5
description: "Cho phép người dùng trong công ty đăng nhập Akabot Cloud bằng tài khoản Google Workspace, từ xác minh domain đến lần đăng nhập đầu tiên."
displayed_sidebar: cloudSidebar
---

# Thiết lập đăng nhập một lần (SSO) với Google Workspace

Sau khi thiết lập, người dùng trong công ty đăng nhập Akabot Cloud bằng tài khoản Google Workspace, không cần mật khẩu Akabot riêng.

Bạn sẽ làm việc ở ba nơi:

| Bước | Việc cần làm | Nơi thực hiện |
| --- | --- | --- |
| 1 | Xác minh domain email | Akabot Cloud và nhà cung cấp DNS |
| 2 | Sao chép Redirect URI | Akabot Cloud |
| 3 | Cấu hình Google Auth Platform | Google Cloud console |
| 4 | Tạo OAuth client | Google Cloud console |
| 5 | Nhập thông tin Google và bật đăng nhập | Akabot Cloud |
| 6 | Mời một người dùng thử và đăng nhập thử | Akabot Cloud |
| 7 | Tùy chọn: bắt buộc dùng SSO | Akabot Cloud |

:::note
Ảnh trong trang này là giao diện tiếng Anh. Tên menu và nút của Akabot Cloud được ghi bằng tiếng Việt, kèm tên tiếng Anh trong ngoặc. Tên trên trang của Google được giữ nguyên tiếng Anh.
:::

## Trước khi bắt đầu \{#before-you-start}

- **Akabot Cloud:** bạn là Quản trị viên hệ thống (System Administrator).
- **DNS:** bạn có quyền thêm bản ghi TXT cho domain của công ty, ví dụ **company.com**. Dùng nhà cung cấp DNS nào cũng được.
- **Google Cloud:** bạn có quyền tạo project, hoặc có sẵn một project, trong **organization** Google Cloud của công ty. Không dùng tài khoản Gmail cá nhân.
- **Tài khoản thử:** bạn có một tài khoản Google Workspace thuộc domain đó.

Tài khoản Google cá nhân (gmail.com và googlemail.com) không dùng được đăng nhập một lần.

:::important
Có tài khoản Google của công ty chưa đủ để vào công ty trên Akabot Cloud. **Bạn phải mời từng người trước.** Người được mời bấm **Tham gia công ty** (Join company) trong email mời, sau đó mới đăng nhập được bằng Google. Người cùng domain nhưng chưa được mời không vào được công ty. Người đã ở trong công ty thì không cần mời lại.
:::

## Bước 1: Xác minh domain email \{#step-1-verify-your-email-domain}

Đăng nhập một lần chỉ cho phép tài khoản có email thuộc domain đã xác minh. Bản ghi TXT trong DNS chứng minh công ty bạn sở hữu domain đó.

### Thêm domain \{#add-the-domain}

1. Trong **Quản trị** (Administration), bấm **Bảo mật** (Security), rồi bấm tab **Đăng nhập một lần (SSO)** (Single sign-on) ①.
2. Bấm **Thêm domain** (Add domain) ⑤.

   ![Tab Single sign-on với danh sách nhà cung cấp và nút Add domain](/static/img/cloud/user-guide/2-9-sso.webp)

3. Ở ô **Domain** ①, nhập phần sau ký tự @ trong địa chỉ email, ví dụ **company.com**.
4. Bấm **Thêm** (Add) ②.

   ![Hộp thoại Add domain với ô Domain và nút Add](/static/img/cloud/user-guide/2-9-add-domain.webp)

5. Sao chép **Tên (host)** (Name) ① và **Giá trị** (Value) ② của bản ghi TXT. Để hộp thoại này mở, hoặc bấm **Xác minh sau** (Verify later) rồi quay lại sau.

   ![Hộp thoại xác minh domain với tên, giá trị của bản ghi TXT và nút Verify](/static/img/cloud/user-guide/2-9-google-sso-dns-record.png)

### Thêm bản ghi TXT vào DNS \{#add-the-txt-record-to-your-dns}

Tại nhà cung cấp DNS, tạo bản ghi sau:

| Trường | Giá trị |
| --- | --- |
| Type | `TXT` |
| Name hoặc Host | `_akabot-verification.company.com` |
| Value | `akabot-verification=<mã của bạn>` |
| TTL | Giữ mặc định |

- Một số nhà cung cấp tự thêm domain vào tên. Khi đó chỉ nhập `_akabot-verification`.
- Sao chép toàn bộ giá trị, gồm cả phần `akabot-verification=`.
- Thêm một bản ghi mới. Không sửa các bản ghi có sẵn như SPF hay DKIM.
- Nếu đã có bản ghi tên `_akabot-verification`, hãy thêm bản ghi mới bên cạnh. Một tên có thể có nhiều bản ghi TXT.

### Kiểm tra bản ghi và xác minh \{#check-the-record-and-verify}

1. Kiểm tra bản ghi đã hiển thị hay chưa.

   Trên Windows:

   ```powershell
   nslookup -type=TXT _akabot-verification.company.com
   ```

   Trên macOS hoặc Linux:

   ```bash
   dig +short TXT _akabot-verification.company.com
   ```

2. Khi kết quả có đúng giá trị của bạn, quay lại hộp thoại và bấm **Xác minh** (Verify) ③. Nếu đã đóng hộp thoại, bấm **⋯** ở dòng của domain, rồi bấm **Xác minh**.
3. Kiểm tra domain có trạng thái **Đã xác minh** (Verified) ①.

   ![Danh sách domain với một domain đã xác minh](/static/img/cloud/user-guide/2-9-google-sso-domain-verified.png)

Thay đổi DNS cần thời gian để có hiệu lực. Nếu xác minh không thành công, hãy chờ vài phút rồi thử lại.

:::note
Lặp lại bước này cho từng domain email của công ty. Subdomain, ví dụ **jp.company.com**, là một domain riêng.
:::

## Bước 2: Sao chép Redirect URI \{#step-2-copy-the-redirect-uri}

1. Trong tab **Đăng nhập một lần (SSO)**, ở dòng **Google**, bấm **⋯**, rồi bấm **Thiết lập** (Set up).
2. Sao chép **Redirect URI** ①.

   ![Hộp thoại Sign in with Google với Redirect URI ở trên cùng](/static/img/cloud/user-guide/2-9-sso-google.webp)

3. Giữ tab trình duyệt này. Mở Google Cloud console ở một tab khác.

Địa chỉ có dạng:

```text
https://<akabot-address>/identity/realms/<realm>/broker/<company-id>-google/endpoint
```

Luôn sao chép địa chỉ từ hộp thoại. Mỗi công ty có một Redirect URI riêng.

## Bước 3: Cấu hình Google Auth Platform \{#step-3-configure-google-auth-platform}

1. Mở [Google Cloud console](https://console.cloud.google.com/) bằng tài khoản công ty.
2. Chọn hoặc tạo một project, ví dụ **akabot-sso**. Kiểm tra project nằm trong organization của công ty.
3. Mở **Google Auth Platform**. Nếu project chưa được cấu hình, bấm **Get started** và nhập các giá trị sau:

   | Trường | Giá trị |
   | --- | --- |
   | **App name** | Ví dụ **Akabot Cloud** |
   | **User support email** | Email hỗ trợ của công ty |
   | **Audience** | **Internal** |
   | **Contact information** | Email của quản trị viên có đọc thư từ Google |

4. Hoàn tất các bước còn lại để tạo cấu hình.
5. Bấm **Audience** ① và kiểm tra **User type** là **Internal** ②.

   ![Trang Audience của Google Auth Platform với User type là Internal](/static/img/cloud/user-guide/2-9-google-sso-audience.png)

Với **Internal**, chỉ tài khoản trong organization Google của công ty mới đăng nhập được. Nếu không chọn được **Internal**, project đang không thuộc organization nào. Hãy tạo lại project trong organization của công ty.

Akabot Cloud chỉ yêu cầu Google cấp các scope cơ bản `openid`, `profile` và `email`.

## Bước 4: Tạo OAuth client \{#step-4-create-the-oauth-client}

1. Trong **Google Auth Platform**, bấm **Clients** ①, rồi bấm **Create client** ②.

   ![Trang Clients của Google Auth Platform với nút Create client](/static/img/cloud/user-guide/2-9-google-sso-clients.png)

2. Ở **Application type** ①, chọn **Web application**.
3. Ở **Name** ②, nhập tên, ví dụ **Akabot SSO**.
4. Để trống **Authorized JavaScript origins**.
5. Ở **Authorized redirect URIs**, bấm **Add URI** và dán Redirect URI đã sao chép ở Bước 2 ③.
6. Bấm **Create** ④.

   ![Trang Create OAuth client ID với loại ứng dụng, tên và redirect URI](/static/img/cloud/user-guide/2-9-google-sso-create-client.png)

7. Sao chép **Client ID** ① và **Client secret** ②. Sau đó bấm **OK** ③.

   ![Hộp thoại OAuth client created, client ID và client secret đã được che](/static/img/cloud/user-guide/2-9-google-sso-client-created.png)

:::important
Google chỉ hiển thị đầy đủ client secret một lần. Hãy lưu vào công cụ quản lý mật khẩu của công ty trước khi bấm **OK**. Không gửi secret qua email hoặc chat.
:::

Google có thể mất từ 5 phút đến vài giờ để áp dụng redirect URI mới.

### Nếu công ty hạn chế quyền truy cập tài khoản Google \{#if-your-company-restricts-access-to-google-accounts}

Chỉ làm phần này khi Google báo ứng dụng bị quản trị viên chặn. Quản trị viên Google Workspace có thể cho phép ứng dụng:

1. Mở [Google Admin console](https://admin.google.com/).
2. Vào **Security → Access and data control → API controls**.
3. Bấm **Manage App Access**, tìm ứng dụng theo client ID và cho phép ứng dụng đó.

## Bước 5: Nhập thông tin Google và bật đăng nhập \{#step-5-enter-the-google-details-and-turn-on-sign-in}

1. Quay lại hộp thoại **Đăng nhập bằng Google** (Sign in with Google) trong Akabot Cloud.
2. Ở **Client ID** ② và **Client secret** ③, dán các giá trị từ Bước 4.
3. Ở **Tên miền Google Workspace** (Google Workspace domains) ④, chọn một hoặc nhiều domain đã xác minh.
4. Tùy chọn: ở **Nhóm mặc định** (Default groups) ⑤, chọn nhóm. Các nhóm này không áp dụng cho người được mời (xem [Quyền ban đầu của người dùng mới](#how-new-users-get-their-first-access)).
5. Giữ nguyên lựa chọn **Hiển thị nút trên trang đăng nhập** (Show the button on the sign-in page) ⑥.
6. Bấm **Lưu** (Save) ⑦.

   ![Hộp thoại Sign in with Google: redirect URI, client ID, client secret, domain, nhóm mặc định và nút Save](/static/img/cloud/user-guide/2-9-sso-google.webp)

7. Kiểm tra dòng **Google** có trạng thái **Hoạt động** (Active) ①.

   ![Danh sách nhà cung cấp với Google đang hoạt động](/static/img/cloud/user-guide/2-9-google-sso-active.png)

### Quyền ban đầu của người dùng mới \{#how-new-users-get-their-first-access}

Đăng nhập một lần chỉ xác nhận người đăng nhập là ai, không tự thêm người đó vào công ty. Người dùng mới được cấp quyền theo thứ tự:

1. Bạn mời người đó và chọn vai trò, nhóm ngay trong lời mời. Xem [Người dùng](./users).
2. Người đó bấm **Tham gia công ty** (Join company) trong email mời.
3. Người đó đăng nhập bằng Google và nhận đúng vai trò, nhóm đã chọn trong lời mời.

**Nhóm mặc định** và **Nhóm mặc định khi đăng nhập lần đầu** (First sign-in default group) không làm thay đổi quyền của người được mời. Bạn có thể để trống.

:::note
Hãy mời sau khi dòng Google có trạng thái **Hoạt động**. Khi đó email mời sẽ hướng dẫn đăng nhập bằng Google và người được mời không cần tạo mật khẩu.
:::

## Bước 6: Đăng nhập thử \{#step-6-test-the-sign-in}

Giữ phiên đăng nhập của quản trị viên và thử trong cửa sổ ẩn danh. Nếu có lỗi, bạn vẫn sửa được cấu hình.

1. Mời tài khoản thử (xem [Người dùng](./users)). Nếu tài khoản này đã là người dùng của công ty, bỏ qua bước 1 và 2.
2. Mở email mời của tài khoản thử trong cửa sổ ẩn danh và bấm **Tham gia công ty** (Join company).
3. Trong cửa sổ ẩn danh, mở địa chỉ Akabot Cloud của công ty.
4. Bấm **Đăng nhập bằng Google** (Sign in with Google) ①.

   ![Trang đăng nhập Akabot Cloud với nút Sign in with Google](/static/img/cloud/user-guide/2-9-google-sso-sign-in-page.png)

5. Trên trang của Google, đăng nhập bằng tài khoản thử.

   ![Trang đăng nhập Google mở từ Akabot Cloud](/static/img/cloud/user-guide/2-9-google-sso-google-page.png)

6. Trong cửa sổ của quản trị viên, vào **Quản trị → Tài khoản & nhóm → Người dùng** (Administration → Accounts & groups → Users) và mở người dùng thử. Kiểm tra tên, email, nguồn đăng nhập, vai trò và các nhóm.

Hãy thử thêm các trường hợp sau:

| Người đăng nhập | Kết quả mong đợi |
| --- | --- |
| Một tài khoản công ty chưa được mời | Không vào được công ty. |
| Người đã là người dùng của công ty với cùng email | Đăng nhập vào đúng người dùng đó, giữ nguyên vai trò và nhóm. |
| Một tài khoản gmail.com cá nhân | Bị từ chối. |
| Mỗi domain một tài khoản đã được mời, nếu bạn chọn nhiều domain | Tài khoản nào cũng đăng nhập được. |

## Bước 7: Bắt buộc dùng SSO (tùy chọn) \{#step-7-require-single-sign-on-optional}

Mặc định, người dùng đăng nhập được bằng mật khẩu hoặc Google. Chỉ làm bước này sau khi thử thành công ở Bước 6.

1. Trong **Bảo mật** (Security), bấm tab **Bảo mật đăng nhập** (Sign-in security).
2. Ở **Tùy chọn đăng nhập cho tài khoản công ty** (Sign-in options for company accounts), chọn **Chỉ đăng nhập một lần (SSO)** (Single sign-on only) ②.
3. Bấm **Lưu** (Save) ③ và xác nhận.

   ![Tùy chọn đăng nhập cho tài khoản công ty với Single sign-on only và nút Save](/static/img/cloud/user-guide/2-9-signin-options.webp)

Sau thay đổi này:

- Người dùng có email thuộc domain dùng SSO không đăng nhập bằng mật khẩu và không đặt lại mật khẩu được nữa. Điều này cũng áp dụng khi họ vào công ty khác trên Akabot Cloud.
- Thành viên nhóm **Quản trị viên hệ thống** (System Administrators) vẫn dùng được mật khẩu. Hãy giữ ít nhất một Quản trị viên hệ thống có mật khẩu dùng được, phòng khi không đăng nhập được bằng Google.
- Người dùng có email thuộc domain khác, như khách và đối tác, không bị ảnh hưởng.
- Mật khẩu chỉ bị chặn, không bị xóa. Để cho phép lại, chọn **Mọi phương thức** (All available methods).

## Quản lý đăng nhập một lần \{#manage-single-sign-on}

### Những thay đổi với người dùng \{#what-changes-for-your-users}

- **Tên và email:** Akabot Cloud cập nhật theo Google ở mỗi lần đăng nhập. Người dùng không sửa được trong Akabot Cloud.
- **Xác thực nhiều lớp (MFA):** Akabot Cloud không hỏi lớp xác thực thứ hai sau khi đăng nhập bằng Google. Hãy bật 2-Step Verification trong Google Workspace.
- **Người mới:** phải mời từng người, kể cả khi họ đã có tài khoản Google của công ty. Người được mời bấm **Tham gia công ty** trong email rồi đăng nhập bằng Google, không cần tạo mật khẩu.
- **Người nghỉ việc:** tạm ngưng tài khoản Google và ngừng kích hoạt cả người dùng trong Akabot Cloud. Người còn mật khẩu Akabot vẫn đăng nhập được, trừ khi bạn đã bắt buộc dùng SSO.

### Đổi client secret \{#change-the-client-secret}

1. Trong **Google Auth Platform → Clients**, mở client và bấm **Add Secret**.
2. Trong Akabot Cloud, ở dòng **Google**, bấm **⋯**, rồi bấm **Chỉnh sửa** (Edit). Dán secret mới và bấm **Lưu**. Nếu để trống ô này, secret cũ được giữ nguyên.
3. Đăng nhập thử trong cửa sổ ẩn danh.
4. Trên Google, bấm **Disable** ở secret cũ. Thử lại lần nữa, rồi xóa secret cũ. Đã xóa thì không khôi phục được.

:::note
Google xóa các OAuth client không được dùng trong sáu tháng. Google gửi email báo trước 30 ngày, vì vậy hãy luôn cập nhật **Contact information** trong Google Auth Platform. Client đã bị xóa có thể khôi phục trong vòng 30 ngày.
:::

### Tắt hoặc gỡ đăng nhập bằng Google \{#turn-off-or-remove-google-sign-in}

Người dùng được tạo qua SSO có thể chưa có mật khẩu Akabot. Trước khi tắt đăng nhập bằng Google, hãy nhắc họ tạo mật khẩu bằng **Quên mật khẩu?** (Forgot Password?). Nếu bạn đang chọn **Chỉ đăng nhập một lần (SSO)**, hãy đổi sang **Mọi phương thức** trước.

Ở dòng **Google**, bấm **⋯** và chọn:

| Tùy chọn | Tác dụng |
| --- | --- |
| **Ngừng kích hoạt** (Deactivate) | Ẩn nút và dừng đăng nhập bằng Google. Cấu hình được giữ lại. |
| **Xóa** (Delete) | Xóa cấu hình. Người dùng vẫn còn trong Akabot Cloud, nhưng không đăng nhập bằng Google được. |

Muốn xóa một domain đã xác minh, trước hết hãy tắt đăng nhập bằng Google hoặc bỏ domain đó khỏi cấu hình Google.

## Xử lý sự cố \{#troubleshooting}

### Domain và cấu hình \{#domain-and-settings}

| Vấn đề | Nguyên nhân thường gặp | Cách xử lý |
| --- | --- | --- |
| Không tìm thấy bản ghi TXT. | Thay đổi DNS chưa có hiệu lực, giá trị sai, hoặc tên bị lặp domain, ví dụ `_akabot-verification.company.com.company.com`. | Kiểm tra bản ghi bằng lệnh ở [Bước 1](#check-the-record-and-verify), sửa lại rồi thử lại. |
| Domain đang được tổ chức khác sử dụng. | Một công ty khác trên Akabot Cloud đã có domain này. | Nếu công ty bạn có một công ty thứ hai trên Akabot Cloud, hãy xóa domain ở đó. Nếu không, liên hệ hỗ trợ Akabot. |
| Domain đã được hỗ trợ Akabot xác minh nhưng không dùng được cho SSO. | Domain do bộ phận hỗ trợ xác minh chỉ dùng cho link sao chép. | Thêm bản ghi TXT rồi bấm **Xác minh**. |
| Không có domain để chọn ở **Tên miền Google Workspace**. | Chưa có domain nào được xác minh bằng bản ghi DNS. | Hoàn tất [Bước 1](#step-1-verify-your-email-domain). |
| Không chọn được **Chỉ đăng nhập một lần (SSO)**. | Đăng nhập bằng Google chưa hoạt động, hoặc chưa có domain đã xác minh. | Hoàn tất [Bước 5](#step-5-enter-the-google-details-and-turn-on-sign-in). |

### Đăng nhập \{#sign-in}

| Vấn đề | Nguyên nhân thường gặp | Cách xử lý |
| --- | --- | --- |
| Google báo `redirect_uri_mismatch`. | Redirect URI trên Google không giống hoàn toàn với Akabot Cloud. | Sao chép lại Redirect URI. Nếu vừa sửa, hãy chờ Google áp dụng thay đổi. |
| Google báo `org_internal`. | Tài khoản không thuộc organization Google của project. | Dùng tài khoản công ty. Kiểm tra project nằm đúng organization. |
| Google báo `invalid_client`, hoặc đăng nhập lỗi sau khi chọn tài khoản. | Client ID hoặc secret sai, hoặc secret hay client đã bị tắt hoặc xóa. | Kiểm tra client trên Google. Nhập lại secret trong Akabot Cloud. |
| Google báo quản trị viên đã chặn ứng dụng. | Công ty hạn chế quyền truy cập tài khoản Google. | Xem [Nếu công ty hạn chế quyền truy cập tài khoản Google](#if-your-company-restricts-access-to-google-accounts). |
| Akabot Cloud báo công ty không cho phép tài khoản này. | Email không thuộc domain đã xác minh và đã chọn. | Dùng email công ty, hoặc xác minh rồi chọn thêm domain. |
| Không thấy nút **Đăng nhập bằng Google**. | Đăng nhập bằng Google đang tắt, địa chỉ không phải của công ty bạn, hoặc email vừa nhập không thuộc domain của công ty. | Kiểm tra trạng thái dòng **Google**, địa chỉ và email. |
| Google chấp nhận tài khoản nhưng không vào được công ty. | Người đó chưa được mời, hoặc chưa bấm **Tham gia công ty** trong email mời. | Mời người đó hoặc gửi lại lời mời. Nhắc họ bấm **Tham gia công ty**, rồi đăng nhập bằng Google. |
| Đăng nhập được nhưng không thấy dịch vụ cần dùng. | Vai trò và nhóm của người dùng chưa đủ quyền. | Cấp đúng vai trò hoặc nhóm cho người dùng. |

Khi liên hệ hỗ trợ Akabot, hãy gửi thời điểm xảy ra lỗi, email của người dùng, ảnh chụp thông báo và client ID. Không bao giờ gửi client secret.

## Tài liệu của Google \{#google-documentation}

- [Bắt đầu với Google Auth Platform](https://support.google.com/cloud/answer/15544987)
- [Quản lý đối tượng người dùng (Audience)](https://support.google.com/cloud/answer/15549945)
- [Quản lý OAuth client](https://support.google.com/cloud/answer/15549257)
- [Kiểm soát ứng dụng truy cập dữ liệu Google Workspace](https://support.google.com/a/answer/7281227)

## Chủ đề liên quan \{#related-topics}

- [Bảo mật](./security)
- [Người dùng](./users)
- [Nhóm](./groups)
