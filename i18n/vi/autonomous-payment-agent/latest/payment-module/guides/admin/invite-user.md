---
title: "Quyền truy cập người dùng"
description: "Quản trị viên muốn cho một đồng nghiệp truy cập Autonomous Payment Agent - Payment module."
id: invite-user
sidebar_label: Quyền truy cập người dùng
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Quyền truy cập người dùng

Quản trị viên muốn cho một đồng nghiệp truy cập Autonomous Payment Agent - Payment module.

**Khi nào sử dụng:**

- Nhân viên mới cần dùng Autonomous Payment Agent - Payment module.
- Quản trị viên muốn cấp quyền dùng Autonomous Payment Agent - Payment module cho một đồng nghiệp.

Thêm hoặc mời qua email, rồi đặt vai trò và đơn vị.

## Trước khi bắt đầu

- **[Giới hạn xóa và vô hiệu hóa](overview.md#giới-hạn-xóa-và-vô-hiệu-hóa)** — Không vô hiệu hóa được chủ sở hữu tổ chức, người đang là trưởng một đơn vị hoặc quản trị viên cuối cùng, và không hạ được vai trò của quản trị viên cuối cùng.

## Các bước

1. Ở thanh bên, mục **Quản trị**, mở **Người dùng** (1).

   ![Trang Người dùng: (1) mục Người dùng ở thanh bên, (2) nút Thêm người dùng, (3) nút Mời; bảng Tên, Trạng thái, Hoạt động gần nhất, Đơn vị](/static/img/invite-user-list-payment-module.webp)

2. Để thêm một người: bấm **Thêm người dùng** (2), nhập email rồi **Tiếp** (2). Làm theo kết quả kiểm tra:

   - Đã là người dùng Autonomous Payment Agent - Payment module: không cần thêm lại.
   - Đã là thành viên công ty: bấm **Thêm**; họ vào Autonomous Payment Agent - Payment module ngay, không có email gửi đi.
   - Đã có tài khoản nhưng chưa thuộc công ty: bấm **Gửi lời mời**; họ nhận email và tham gia khi chấp nhận.
   - Chưa có tài khoản: nhập **Tên**, **Họ**, **Mật khẩu tạm** (tối thiểu 6 ký tự; họ đổi mật khẩu khi đăng nhập lần đầu) rồi bấm **Tạo tài khoản**; sao chép mật khẩu ngay vì nó chỉ hiển thị một lần.

   ![Hộp thoại Thêm người dùng vào Autonomous Payment Agent - Payment module: (2) ô Email và nút Tiếp](/static/img/invite-user-dialog-payment-module.webp)

3. Để mời nhiều người: bấm **Mời** (3), nhập từng email (nhấn Enter để thêm email), chọn **Vai trò** (mặc định Thành viên) rồi **Lưu**; trang báo "Đã mời người dùng", họ tự đặt mật khẩu ở lần đăng nhập đầu tiên. Người được mời nhận email và tham gia theo Tham gia công ty từ lời mời (akabot-identity).

4. Với dòng đang chờ, dùng **Gửi lại lời mời** hoặc **Thu hồi lời mời**.

5. Ở menu **Thao tác** của dòng, đặt **Nhóm phê duyệt**, **Đơn vị**, **Vai trò** (Thành viên, Vận hành, Quản trị; xem [quyền của từng vai trò](#vai-trò-và-quyền)), **Đặt lại mật khẩu ký** hoặc **Vô hiệu hóa** (**Kích hoạt lại** để bật lại).

## Khắc phục sự cố

- "Không kiểm tra được email này. Vui lòng thử lại.": kiểm tra email thất bại; xem lại địa chỉ rồi thử lại.
- Không **Vô hiệu hóa** hoặc không đổi được vai trò: người dùng là chủ sở hữu tổ chức, trưởng đơn vị hoặc quản trị viên cuối cùng; xem [Giới hạn xóa và vô hiệu hóa](overview.md#giới-hạn-xóa-và-vô-hiệu-hóa).

## Vai trò và quyền

Autonomous Payment Agent - Payment module có ba vai trò: Thành viên, Vận hành, Quản trị. Trưởng đơn vị có thêm quyền trên đơn vị mình. Bảng dưới liệt kê việc mỗi vai trò làm được.

Mỗi người dùng có đúng một vai trò, do quản trị viên đặt ở **Quản trị → Người dùng → Thao tác → Vai trò** (xem phần **Các bước** ở trên):

- **Thành viên**: tạo và nộp đề nghị, duyệt khi được giao, làm việc với hóa đơn của đơn vị mình. Người mới vào Autonomous Payment Agent - Payment module là Thành viên (trừ chủ sở hữu tổ chức, luôn là Quản trị).
- **Vận hành**: mọi quyền của Thành viên, cộng thêm thấy mọi đề nghị và hóa đơn, đánh dấu đã thanh toán, quản lý cấu hình và ngân sách.
- **Quản trị**: mọi quyền của Vận hành, cộng thêm mục **Quản trị** (người dùng, tổ chức, nhóm phê duyệt, nguồn hóa đơn, tích hợp, thời gian làm việc, cài đặt AI).

**Trưởng đơn vị** không phải là vai trò: đó là người được đặt làm trưởng một đơn vị ở **Cơ cấu tổ chức**. Họ giữ vai trò của mình và có thêm quyền trên hóa đơn của đơn vị đó và các đơn vị cấp dưới.

Ai được duyệt một bước không phụ thuộc vai trò: người được giao bước đó (theo loại đề nghị, đơn vị và nhóm phê duyệt) duyệt, dù là Thành viên.

### Bảng quyền

✓ = được phép · — = không được phép

#### Công việc hằng ngày

| Việc | Thành viên | Trưởng đơn vị | Vận hành | Quản trị |
| --- | --- | --- | --- | --- |
| Tổng quan, Việc cần xử lý, Báo cáo | ✓ | ✓ | ✓ | ✓ |
| Biểu đồ ngân sách trên Tổng quan | — | — | ✓ | ✓ |
| Tạo, nộp, sao chép đề nghị thanh toán | ✓ | ✓ | ✓ | ✓ |
| Duyệt, từ chối, trả lại, ủy quyền một bước | Khi được giao | Khi được giao | Khi được giao | Khi được giao |
| Xem đề nghị | Theo quy tắc xem (1) | Theo quy tắc xem (1) | Tất cả | Tất cả |
| Theo dõi, chia sẻ, trao đổi, chạy đối soát trên đề nghị xem được | ✓ | ✓ | ✓ | ✓ |
| Xóa trao đổi của người khác | — | — | ✓ | ✓ |
| Đánh dấu đề nghị đã duyệt là **Đã thanh toán** | — | — | ✓ | ✓ |
| Lưu người thụ hưởng mới khi lập đề nghị | ✓ | ✓ | ✓ | ✓ |
| Hồ sơ cá nhân: thông báo, chữ ký, tự động hóa trả lời, cách hiện trợ lý AI | ✓ | ✓ | ✓ | ✓ |
| Dùng trợ lý AI | Công cụ được bật cho vai trò (2) | Công cụ được bật cho vai trò (2) | Công cụ được bật cho vai trò (2) | Công cụ được bật cho vai trò (2) |

#### Hóa đơn

| Việc | Thành viên | Trưởng đơn vị | Vận hành | Quản trị |
| --- | --- | --- | --- | --- |
| Tải hóa đơn lên | ✓ | ✓ | ✓ | ✓ |
| Xem hóa đơn | Đơn vị mình và hóa đơn mình tải (3) | Thêm các đơn vị mình làm trưởng và cấp dưới | Mọi đơn vị | Mọi đơn vị |
| Thử lại, Ghi đè, sửa thông tin đã đọc trên hóa đơn xem được | ✓ | ✓ | ✓ | ✓ |
| Gán hóa đơn **Chưa phân bổ** cho một đơn vị ([Phân bổ hóa đơn](../invoices/allocate-unit.md)) | — (chỉ xem) | Đơn vị mình làm trưởng | Mọi đơn vị | Mọi đơn vị |
| Chuyển hóa đơn đã phân bổ sang đơn vị khác | — | — | ✓ | ✓ |
| **Đồng bộ ngay** trên thẻ nguồn | — | — | ✓ | ✓ |
| Thêm nhà cung cấp mới từ hóa đơn | — | — | ✓ | ✓ |

#### Cấu hình và ngân sách (chỉ trên máy tính)

| Việc | Thành viên | Trưởng đơn vị | Vận hành | Quản trị |
| --- | --- | --- | --- | --- |
| **Quản lý ngân sách**: Khoản mục ngân sách, Dự án, Phân bổ ngân sách | — | — | ✓ | ✓ |
| **Cấu hình → Loại đề nghị**: tạo, sửa, xuất bản quy trình | — | — | ✓ | ✓ |
| **Cấu hình → Quy tắc dùng chung** (đối soát) | — | — | ✓ | ✓ |
| **Cấu hình → Danh mục dùng chung**: thêm, sửa, ngừng dùng (sửa người thụ hưởng đã lưu cũng vậy) | — | — | ✓ | ✓ |

#### Quản trị

| Việc | Thành viên | Trưởng đơn vị | Vận hành | Quản trị |
| --- | --- | --- | --- | --- |
| **Người dùng**: mời, đặt vai trò, đơn vị, nhóm phê duyệt | — | — | — | ✓ |
| **Cơ cấu tổ chức**, **Nhóm phê duyệt**, **Thời gian làm việc** | — | — | — | ✓ |
| **Cấu hình hóa đơn**: Hóa đơn đầu vào (nguồn, hòm thư, kết nối), Tra cứu định kỳ, Nhật ký | — | — | — | ✓ |
| **Tích hợp** (webhook, hành động AkaConnect) | — | — | — | ✓ |
| **Cài đặt AI**: mô hình, công cụ và kỹ năng của trợ lý, mức dùng token | — | — | — | ✓ |
| Nhận thông báo khi tích hợp hoặc tra cứu định kỳ lỗi | — | — | — | ✓ |

Ghi chú:

1. Xem [Quyền xem đề nghị](../tracking/find-request.md#quyền-xem-đề-nghị): người tạo, người được giao duyệt hoặc theo dõi, người trong cây đơn vị liên quan, người được chia sẻ.
2. Quản trị viên bật từng công cụ và chọn vai trò được dùng ở **Cài đặt AI → Trợ lý**. Mặc định, công cụ chạy đối soát chỉ dành cho Vận hành và Quản trị. Trợ lý chỉ làm được những gì người dùng tự làm được trên giao diện.
3. Xem [Quyền xem hóa đơn](../invoices/find-invoice.md#quyền-xem-hóa-đơn). Người không thuộc đơn vị nào chỉ thấy hóa đơn mình tải lên.

### Giới hạn khi đổi vai trò

- Chủ sở hữu tổ chức luôn là Quản trị; không đổi được vai trò của họ.
- Không hạ vai trò hoặc vô hiệu hóa quản trị viên đang hoạt động cuối cùng (xem [quy tắc xóa và vô hiệu hóa](overview.md#giới-hạn-xóa-và-vô-hiệu-hóa)).
- Ai được vào Autonomous Payment Agent - Payment module do cổng ScaleX quyết định; vai trò, đơn vị và nhóm do Autonomous Payment Agent - Payment module quản lý.
- Thao tác ngoài quyền bị từ chối (lỗi 403), và mục menu tương ứng không hiện.
