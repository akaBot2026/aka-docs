---
title: "Vai trò người dùng và quyền của từng vai trò"
description: "Autonomous Payment Agent - Payment module có ba vai trò: Thành viên, Vận hành, Quản trị. Trưởng đơn vị có thêm quyền trên đơn vị mình. Bảng dưới liệt kê việc mỗi vai trò làm được."
id: roles
sidebar_label: Vai trò người dùng và quyền của từng vai trò
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Vai trò người dùng và quyền của từng vai trò

Autonomous Payment Agent - Payment module có ba vai trò: Thành viên, Vận hành, Quản trị. Trưởng đơn vị có thêm quyền trên đơn vị mình. Bảng dưới liệt kê việc mỗi vai trò làm được.

**Mức độ yêu cầu:** Bắt buộc


Mỗi người dùng có đúng một vai trò, do quản trị viên đặt ở **Quản trị → Người dùng → Thao tác → Vai trò** (xem [Thêm hoặc mời người dùng](../../guides/admin/invite-user.md)):

- **Thành viên**: tạo và nộp đề nghị, duyệt khi được giao, làm việc với hóa đơn của đơn vị mình. Người mới vào Autonomous Payment Agent - Payment module là Thành viên (trừ chủ sở hữu tổ chức, luôn là Quản trị).
- **Vận hành**: mọi quyền của Thành viên, cộng thêm thấy mọi đề nghị và hóa đơn, đánh dấu đã thanh toán, quản lý cấu hình và ngân sách.
- **Quản trị**: mọi quyền của Vận hành, cộng thêm mục **Quản trị** (người dùng, tổ chức, nhóm phê duyệt, nguồn hóa đơn, tích hợp, thời gian làm việc, cài đặt AI).

**Trưởng đơn vị** không phải là vai trò: đó là người được đặt làm trưởng một đơn vị ở **Cơ cấu tổ chức**. Họ giữ vai trò của mình và có thêm quyền trên hóa đơn của đơn vị đó và các đơn vị cấp dưới.

Ai được duyệt một bước không phụ thuộc vai trò: người được giao bước đó (theo loại đề nghị, đơn vị và nhóm phê duyệt) duyệt, dù là Thành viên.

## Bảng quyền

✓ = được phép · — = không được phép

### Công việc hằng ngày

| Việc                                                                       | Thành viên                       | Trưởng đơn vị                    | Vận hành                         | Quản trị                         |
| -------------------------------------------------------------------------- | -------------------------------- | -------------------------------- | -------------------------------- | -------------------------------- |
| Tổng quan, Việc cần xử lý, Báo cáo                                         | ✓                                | ✓                                | ✓                                | ✓                                |
| Biểu đồ ngân sách trên Tổng quan                                           | —                                | —                                | ✓                                | ✓                                |
| Tạo, nộp, sao chép đề nghị thanh toán                                      | ✓                                | ✓                                | ✓                                | ✓                                |
| Duyệt, từ chối, trả lại, ủy quyền một bước                                 | Khi được giao                    | Khi được giao                    | Khi được giao                    | Khi được giao                    |
| Xem đề nghị                                                                | Theo quy tắc xem (1)             | Theo quy tắc xem (1)             | Tất cả                           | Tất cả                           |
| Theo dõi, chia sẻ, trao đổi, chạy đối soát trên đề nghị xem được           | ✓                                | ✓                                | ✓                                | ✓                                |
| Xóa trao đổi của người khác                                                | —                                | —                                | ✓                                | ✓                                |
| Đánh dấu đề nghị đã duyệt là **Đã thanh toán**                             | —                                | —                                | ✓                                | ✓                                |
| Lưu người thụ hưởng mới khi lập đề nghị                                    | ✓                                | ✓                                | ✓                                | ✓                                |
| Hồ sơ cá nhân: thông báo, chữ ký, tự động hóa trả lời, cách hiện trợ lý AI | ✓                                | ✓                                | ✓                                | ✓                                |
| Dùng trợ lý AI                                                             | Công cụ được bật cho vai trò (2) | Công cụ được bật cho vai trò (2) | Công cụ được bật cho vai trò (2) | Công cụ được bật cho vai trò (2) |

### Hóa đơn

| Việc                                                        | Thành viên                          | Trưởng đơn vị                               | Vận hành   | Quản trị   |
| ----------------------------------------------------------- | ----------------------------------- | ------------------------------------------- | ---------- | ---------- |
| Tải hóa đơn lên                                             | ✓                                   | ✓                                           | ✓          | ✓          |
| Xem hóa đơn                                                 | Đơn vị mình và hóa đơn mình tải (3) | Thêm các đơn vị mình làm trưởng và cấp dưới | Mọi đơn vị | Mọi đơn vị |
| Thử lại, Ghi đè, sửa thông tin đã đọc trên hóa đơn xem được | ✓                                   | ✓                                           | ✓          | ✓          |
| Nhận hóa đơn **Chưa phân bổ** về đơn vị                     | — (chỉ xem)                         | Về đơn vị mình làm trưởng                   | Mọi đơn vị | Mọi đơn vị |
| Chuyển hóa đơn đã phân bổ sang đơn vị khác                  | —                                   | —                                           | ✓          | ✓          |
| **Đồng bộ ngay** trên thẻ nguồn                             | —                                   | —                                           | ✓          | ✓          |
| Thêm nhà cung cấp mới từ hóa đơn                            | —                                   | —                                           | ✓          | ✓          |

### Cấu hình và ngân sách (chỉ trên máy tính)

| Việc                                                                                            | Thành viên | Trưởng đơn vị | Vận hành | Quản trị |
| ----------------------------------------------------------------------------------------------- | ---------- | ------------- | -------- | -------- |
| **Quản lý ngân sách**: Khoản mục ngân sách, Dự án, Phân bổ ngân sách                            | —          | —             | ✓        | ✓        |
| **Cấu hình → Loại đề nghị**: tạo, sửa, xuất bản quy trình                                       | —          | —             | ✓        | ✓        |
| **Cấu hình → Quy tắc dùng chung** (đối soát)                                                    | —          | —             | ✓        | ✓        |
| **Cấu hình → Danh mục dùng chung**: thêm, sửa, ngừng dùng (sửa người thụ hưởng đã lưu cũng vậy) | —          | —             | ✓        | ✓        |

### Quản trị

| Việc                                                                                      | Thành viên | Trưởng đơn vị | Vận hành | Quản trị |
| ----------------------------------------------------------------------------------------- | ---------- | ------------- | -------- | -------- |
| **Người dùng**: mời, đặt vai trò, đơn vị, nhóm phê duyệt                                  | —          | —             | —        | ✓        |
| **Cơ cấu tổ chức**, **Nhóm phê duyệt**, **Thời gian làm việc**                            | —          | —             | —        | ✓        |
| **Cấu hình hóa đơn**: Hóa đơn đầu vào (nguồn, hòm thư, kết nối), Tra cứu định kỳ, Nhật ký | —          | —             | —        | ✓        |
| **Tích hợp** (webhook, hành động AkaConnect)                                              | —          | —             | —        | ✓        |
| **Cài đặt AI**: mô hình, công cụ và kỹ năng của trợ lý, mức dùng token                    | —          | —             | —        | ✓        |
| Nhận thông báo khi tích hợp hoặc tra cứu định kỳ lỗi                                      | —          | —             | —        | ✓        |

Ghi chú:

1. Xem [Ai xem được một đề nghị](../tracking/visibility.md): người tạo, người được giao duyệt hoặc theo dõi, người trong cây đơn vị liên quan, người được chia sẻ.
2. Quản trị viên bật từng công cụ và chọn vai trò được dùng ở **Cài đặt AI → Trợ lý**. Mặc định, công cụ chạy đối soát chỉ dành cho Vận hành và Quản trị. Trợ lý chỉ làm được những gì người dùng tự làm được trên giao diện.
3. Xem [Ai thấy và thao tác được hóa đơn đầu vào](../invoices/access.md). Người không thuộc đơn vị nào chỉ thấy hóa đơn mình tải lên.

## Giới hạn khi đổi vai trò

- Chủ sở hữu tổ chức luôn là Quản trị; không đổi được vai trò của họ.
- Không hạ vai trò hoặc vô hiệu hóa quản trị viên đang hoạt động cuối cùng (xem [quy tắc xóa và vô hiệu hóa](../admin/directory-delete-guards.md)).
- Ai được vào Autonomous Payment Agent - Payment module do cổng ScaleX quyết định; vai trò, đơn vị và nhóm do Autonomous Payment Agent - Payment module quản lý.
- Thao tác ngoài quyền bị từ chối (lỗi 403), và mục menu tương ứng không hiện.


## Được dùng trong các hướng dẫn

- [Thêm hoặc mời người dùng](../../guides/admin/how-to/invite-user.md) — Ở Người dùng, bấm Thêm người dùng (kiểm tra từng email) hoặc Mời (nhiều email cùng vai trò).
