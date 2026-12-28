---
id: google-email-sender
title: "Gửi email bằng Google Workspace"
sidebar_label: "Email với Google"
sidebar_position: 11.5
description: "Cho phép Akabot Cloud gửi email mời và thông báo từ một hộp thư Gmail của công ty, từ cấu hình Google Cloud đến email kiểm tra đầu tiên."
displayed_sidebar: cloudSidebar
---

# Gửi email bằng Google Workspace

Sau khi thiết lập, Akabot Cloud gửi email mời và thông báo từ một hộp thư Gmail của công ty, ví dụ **no-reply@company.com**. Bạn đăng nhập hộp thư này bằng Google, không phải nhập mật khẩu của hộp thư vào Akabot Cloud.

| Bước | Việc cần làm | Nơi thực hiện |
| --- | --- | --- |
| 1 | Sao chép Redirect URI | Akabot Cloud |
| 2 | Bật Gmail API | Google Cloud console |
| 3 | Cấu hình Google Auth Platform | Google Cloud console |
| 4 | Tạo OAuth client | Google Cloud console |
| 5 | Đăng nhập bằng hộp thư gửi | Akabot Cloud |
| 6 | Gửi email kiểm tra và lưu | Akabot Cloud |

Trang này hướng dẫn **gửi email**. Để người dùng đăng nhập Akabot Cloud bằng Google, xem [Thiết lập đăng nhập một lần (SSO) với Google Workspace](./google-single-sign-on.md).

:::note
Ảnh trong trang này là giao diện tiếng Anh. Tên menu và nút của Akabot Cloud được ghi bằng tiếng Việt, kèm tên tiếng Anh trong ngoặc. Tên trên trang của Google được giữ nguyên tiếng Anh.
:::

## Trước khi bắt đầu \{#before-you-start}

- **Akabot Cloud:** bạn là Quản trị viên hệ thống (System Administrator).
- **Google Cloud:** bạn có quyền tạo project, hoặc có sẵn một project, trong **organization** Google Cloud của công ty.
- **Hộp thư gửi:** bạn có một tài khoản Google Workspace có Gmail và đăng nhập được vào tài khoản đó. Đây phải là tài khoản người dùng, không phải nhóm, và thuộc cùng organization với project.

Nên dùng một hộp thư riêng cho Akabot Cloud, ví dụ **no-reply@company.com**, để kết nối không phụ thuộc vào tài khoản của một cá nhân. Không dùng được tài khoản gmail.com cá nhân.

:::note
Akabot Cloud chỉ xin Google quyền **gửi** email từ hộp thư này, không đọc được email trong hộp thư.
:::

## Bước 1: Sao chép Redirect URI \{#step-1-copy-the-redirect-uri}

1. Trong **Quản trị** (Administration), bấm **Email**.
2. Nếu trang có mục **Máy chủ gửi email** (Mail server), chọn **Dùng máy chủ email riêng** (Use your own mail server).
3. Ở **Gửi qua** (Send through), chọn **OAuth 2.0** ①.
4. Ở **Nhà cung cấp** (Provider) ②, chọn **Google**.
5. Sao chép **Redirect URI** ③.

   ![Trang Email với OAuth 2.0, nhà cung cấp Google và Redirect URI](/static/img/cloud/user-guide/2-11-google-email-redirect-uri.png)

6. Giữ tab trình duyệt này. Mở Google Cloud console ở một tab khác.

Địa chỉ có dạng:

```text
https://<akabot-address>/portal/google-mail-callback
```

Luôn sao chép địa chỉ từ trang này. Địa chỉ này khác với Redirect URI dùng cho đăng nhập một lần.

## Bước 2: Bật Gmail API \{#step-2-turn-on-the-gmail-api}

1. Mở [Google Cloud console](https://console.cloud.google.com/) bằng tài khoản công ty.
2. Chọn hoặc tạo một project. Kiểm tra project nằm trong organization của công ty. Bạn có thể dùng chung project với đăng nhập một lần.
3. Trong menu, vào **APIs & Services → Library**.
4. Tìm **Gmail API** và mở ra.
5. Bấm **Enable**. Khi API đã bật, trang hiện **API Enabled** ①.

   ![Trang Gmail API trong Google Cloud console với trạng thái API Enabled](/static/img/cloud/user-guide/2-11-google-email-gmail-api.png)

## Bước 3: Cấu hình Google Auth Platform \{#step-3-configure-google-auth-platform}

Nếu project này đã được cấu hình cho đăng nhập một lần, bạn chỉ cần kiểm tra mục 3.

1. Mở **Google Auth Platform**. Nếu project chưa được cấu hình, bấm **Get started** và nhập các giá trị sau:

   | Trường | Giá trị |
   | --- | --- |
   | **App name** | Ví dụ **Akabot Cloud** |
   | **User support email** | Email hỗ trợ của công ty |
   | **Audience** | **Internal** |
   | **Contact information** | Email của quản trị viên có đọc thư từ Google |

2. Hoàn tất các bước còn lại để tạo cấu hình.
3. Bấm **Audience** ① và kiểm tra **User type** là **Internal** ②.

   ![Trang Audience của Google Auth Platform với User type là Internal](/static/img/cloud/user-guide/2-9-google-sso-audience.png)

:::note
**Internal** giới hạn ai được đăng nhập vào ứng dụng, không giới hạn ai nhận được email. Akabot Cloud vẫn gửi được đến địa chỉ ngoài công ty.
:::

Nếu không chọn được **Internal**, project đang không thuộc organization nào. Hãy tạo lại project trong organization của công ty.

## Bước 4: Tạo OAuth client \{#step-4-create-the-oauth-client}

1. Trong **Google Auth Platform**, bấm **Clients** ①, rồi bấm **Create client** ②.

   ![Trang Clients của Google Auth Platform với nút Create client](/static/img/cloud/user-guide/2-9-google-sso-clients.png)

2. Ở **Application type** ①, chọn **Web application**.
3. Ở **Name** ②, nhập tên, ví dụ **Akabot Email**.
4. Để trống **Authorized JavaScript origins**.
5. Ở **Authorized redirect URIs**, bấm **Add URI** và dán Redirect URI đã sao chép ở Bước 1 ③.
6. Bấm **Create** ④.

   ![Trang Create OAuth client ID với loại ứng dụng, tên và redirect URI](/static/img/cloud/user-guide/2-11-google-email-create-client.png)

7. Sao chép **Client ID** ① và **Client secret** ②. Sau đó bấm **OK** ③.

   ![Hộp thoại OAuth client created, client ID và client secret đã được che](/static/img/cloud/user-guide/2-9-google-sso-client-created.png)

:::important
Google chỉ hiển thị đầy đủ client secret một lần. Hãy lưu vào công cụ quản lý mật khẩu của công ty trước khi bấm **OK**. Không gửi secret qua email hoặc chat.
:::

Google có thể mất từ 5 phút đến vài giờ để áp dụng redirect URI mới.

## Bước 5: Đăng nhập bằng hộp thư gửi \{#step-5-sign-in-with-the-sending-mailbox}

1. Quay lại trang **Email** trong Akabot Cloud.
2. Ở **Client ID** ① và **Client secret** ②, dán các giá trị từ Bước 4.
3. Bấm **Đăng nhập bằng Google** (Sign in with Google) ③. Google mở trong một cửa sổ riêng.

   ![Client ID, Client secret và nút Sign in with Google](/static/img/cloud/user-guide/2-11-google-email-sign-in.png)

4. Chọn hoặc đăng nhập **hộp thư gửi**, không phải tài khoản của riêng bạn. Nếu Google hiện **You're signing back in**, bấm **Continue**.
5. Kiểm tra đúng hộp thư gửi ① và quyền duy nhất được yêu cầu là **Send email on your behalf** (Thay mặt bạn gửi email) ②. Nếu quyền này có ô chọn, hãy đánh dấu.
6. Bấm **Allow** (Cho phép) ③.

   ![Trang của Google xin quyền thay mặt hộp thư gửi để gửi email](/static/img/cloud/user-guide/2-11-google-email-consent.png)

7. Cửa sổ tự đóng. Kiểm tra trang **Email** hiện **Đã đăng nhập bằng** (Signed in as) kèm địa chỉ của hộp thư gửi.

Không tải lại trang **Email** trước khi lưu. Nếu tải lại, bạn phải nhập lại các giá trị và đăng nhập lại.

### Nếu công ty hạn chế quyền truy cập tài khoản Google \{#if-your-company-restricts-access-to-google-accounts}

Chỉ làm phần này khi Google báo ứng dụng bị quản trị viên chặn. Quản trị viên Google Workspace có thể cho phép ứng dụng:

1. Mở [Google Admin console](https://admin.google.com/).
2. Vào **Security → Access and data control → API controls**.
3. Bấm **Manage App Access**, tìm ứng dụng theo client ID và cho phép ứng dụng đó.

## Bước 6: Gửi email kiểm tra và lưu \{#step-6-send-a-test-email-and-save}

1. Kiểm tra đã đăng nhập đúng hộp thư ①.
2. Ở **Tên người gửi** (Sender name) ②, nhập tên mà người nhận nhìn thấy, ví dụ **Akabot Cloud**.
3. Ở **Địa chỉ người gửi** (Sender address) ③, giữ nguyên địa chỉ của hộp thư. Akabot Cloud tự điền ô này sau khi đăng nhập.
4. Ở **Gửi email kiểm tra tới** (Send a test to) ④, nhập một địa chỉ **ngoài công ty**.
5. Bấm **Gửi email kiểm tra** (Send test email) ⑤. Email này dùng các cài đặt đang có trên trang, kể cả khi bạn chưa lưu.
6. Mở hộp thư của người nhận, kiểm tra cả hộp thư đến và thư mục spam.
7. Bấm **Lưu** (Save) ⑥.

   ![Trang Email sau khi đăng nhập, với người gửi, email kiểm tra và nút Save](/static/img/cloud/user-guide/2-11-google-email-sender-test.png)

8. Kiểm tra trang hiện **Email đang bật.** (Email is on.) ①

   ![Trang Email với trạng thái Email is on](/static/img/cloud/user-guide/2-11-google-email-on.png)

:::important
Akabot Cloud chỉ dùng cài đặt mới sau khi bạn bấm **Lưu**.
:::

Trang có thể vẫn hiện **Chưa có email nào được gửi với cài đặt này.** (No email has been sent with these settings yet.) Đây là bình thường, vì email kiểm tra không được tính.

## Giúp email vào hộp thư đến \{#help-your-emails-reach-the-inbox}

Hãy thiết lập ba bản ghi sau cho domain của hộp thư gửi. Nếu công ty đã dùng Google Workspace để gửi email, có thể các bản ghi này đã có sẵn.

| Bản ghi | Nơi thiết lập | Hướng dẫn của Google |
| --- | --- | --- |
| **SPF** | DNS | [Thiết lập SPF](https://knowledge.workspace.google.com/admin/security/set-up-spf) |
| **DKIM** | Google Admin console: **Apps → Google Workspace → Gmail → Authenticate email**, và DNS | [Thiết lập DKIM](https://knowledge.workspace.google.com/admin/security/set-up-dkim) |
| **DMARC** | DNS, sau khi có SPF hoặc DKIM | [Thiết lập DMARC](https://knowledge.workspace.google.com/admin/security/set-up-dmarc) |

## Các giới hạn cần biết \{#know-the-limits}

- **Số email mỗi ngày:** Google giới hạn lượng email một hộp thư được gửi trong 24 giờ: 2.000 email với tài khoản Google Workspace trả phí và 500 email với tài khoản dùng thử. Google còn giới hạn số người nhận và có thể thay đổi các mức này. Xem [Giới hạn gửi của Gmail](https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace).
- **Không dùng để gửi email hàng loạt:** cách này phù hợp với email mời và thông báo.
- **Quy định của công ty:** nếu quản trị viên Google Workspace giới hạn địa chỉ mà người dùng được gửi tới, quy định đó cũng áp dụng cho email từ Akabot Cloud.

## Quản lý kết nối \{#manage-the-connection}

### Khi nào phải đăng nhập lại \{#when-you-must-sign-in-again}

Phiên đăng nhập có hiệu lực cho đến khi xảy ra một trong các trường hợp sau:

- Hộp thư đổi mật khẩu.
- Có người gỡ quyền truy cập của ứng dụng trong tài khoản Google.
- Kết nối không được dùng trong sáu tháng.

Khi đó trang **Email** hiện **Email không gửi được.** (Emails are not being delivered.) Để khắc phục, bấm **Đăng nhập lại** (Sign in again), đăng nhập đúng hộp thư cũ rồi bấm **Lưu**.

### Dùng hộp thư khác \{#use-another-mailbox}

Bấm **Đổi tài khoản** (Change account), đăng nhập bằng hộp thư mới, kiểm tra địa chỉ người gửi, rồi bấm **Lưu**.

### Đổi client secret \{#change-the-client-secret}

1. Trong **Google Auth Platform → Clients**, mở client và bấm **Add Secret**.
2. Ở trang **Email**, bấm **Sửa cài đặt ứng dụng** (Edit app settings) và dán secret mới vào ô **Client secret**.
3. Bấm **Đổi tài khoản** (Change account) và đăng nhập lại **đúng hộp thư cũ**. Secret mới chỉ được dùng sau lần đăng nhập này.
4. Gửi email kiểm tra, rồi bấm **Lưu**.
5. Trên Google, bấm **Disable** ở secret cũ. Gửi thêm một email kiểm tra, rồi xóa secret cũ. Đã xóa thì không khôi phục được.

## Xử lý sự cố \{#troubleshooting}

### Đăng nhập bằng Google \{#sign-in-with-google}

| Vấn đề | Nguyên nhân thường gặp | Cách xử lý |
| --- | --- | --- |
| Google báo `redirect_uri_mismatch`. | Redirect URI trên Google không giống hoàn toàn với Akabot Cloud, hoặc Google chưa áp dụng địa chỉ mới. | Sao chép lại Redirect URI. Nếu vừa thêm, hãy chờ rồi thử lại. |
| Google báo `org_internal`. | Hộp thư không thuộc organization Google của project. | Dùng hộp thư của công ty. Kiểm tra project nằm đúng organization. |
| Google báo quản trị viên đã chặn ứng dụng. | Công ty hạn chế quyền truy cập tài khoản Google. | Xem [Nếu công ty hạn chế quyền truy cập tài khoản Google](#if-your-company-restricts-access-to-google-accounts). |
| Trình duyệt đã chặn cửa sổ Google. | Pop-up đang bị chặn. | Cho phép pop-up cho trang này rồi thử lại. |
| Google không chấp nhận client ID hoặc client secret. | Giá trị sai, hoặc secret hay client đã bị tắt hoặc xóa. | Kiểm tra client trên Google và dán lại cả hai giá trị. |
| Quyền gửi email chưa được cho phép. | Chưa đánh dấu quyền gửi email. | Đăng nhập lại và cho phép quyền này. |
| Phiên đăng nhập quá lâu. | Cửa sổ Google mở quá lâu. | Bấm lại **Đăng nhập bằng Google**. |

### Gửi email \{#send-email}

| Thông báo | Cách xử lý |
| --- | --- |
| **Google không cho tài khoản này gửi email** (Google does not let this account send email) | Kiểm tra Gmail API đã bật trong project và tài khoản có Gmail. Sau đó đăng nhập lại. |
| **Tài khoản Google này chưa có Gmail** (This Google account has no Gmail) | Trong Google Admin console, kiểm tra tài khoản có license kèm Gmail và Gmail đã được bật. Hoặc đăng nhập bằng hộp thư khác. |
| **Phiên đăng nhập Google không còn hiệu lực** (The sign-in with Google is no longer valid) | Đăng nhập lại đúng hộp thư cũ và bấm **Lưu**. |
| **Google không chấp nhận OAuth client** (Google did not accept the OAuth client) | Kiểm tra client ID, client secret, và client còn tồn tại trong Google Cloud. |

Nếu đã gửi email kiểm tra nhưng không nhận được:

1. Kiểm tra thư mục spam và địa chỉ nhận.
2. Kiểm tra [SPF, DKIM và DMARC](#help-your-emails-reach-the-inbox).
3. Hỏi quản trị viên Google Workspace xem có quy định **Restrict delivery** không: **Apps → Google Workspace → Gmail → Compliance**.

Khi liên hệ hỗ trợ Akabot, hãy gửi thời điểm xảy ra lỗi, hộp thư gửi, ảnh chụp thông báo và client ID. Không bao giờ gửi client secret.

## Tài liệu của Google \{#google-documentation}

- [Bật API của Google Workspace](https://developers.google.com/workspace/guides/enable-apis)
- [Quản lý đối tượng người dùng (Audience)](https://support.google.com/cloud/answer/15549945)
- [Quản lý OAuth client](https://support.google.com/cloud/answer/15549257)
- [Giới hạn địa chỉ hoặc domain được gửi và nhận email](https://knowledge.workspace.google.com/admin/gmail/advanced/restrict-email-messages-to-authorized-addresses-or-domains-only)

## Chủ đề liên quan \{#related-topics}

- [Email (SMTP)](./email-smtp)
- [Thiết lập đăng nhập một lần (SSO) với Google Workspace](./google-single-sign-on.md)
- [Người dùng](./users)
