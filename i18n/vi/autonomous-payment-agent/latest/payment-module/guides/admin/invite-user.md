---
title: "Mời người dùng mới vào Autonomous Payment Agent - Payment module"
description: "Quản trị viên muốn cho một đồng nghiệp truy cập Autonomous Payment Agent - Payment module."
id: invite-user
sidebar_label: Mời người dùng mới vào Autonomous Payment Agent - Payment module
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Mời người dùng mới vào Autonomous Payment Agent - Payment module

Quản trị viên muốn cho một đồng nghiệp truy cập Autonomous Payment Agent - Payment module.

**Khi nào sử dụng:**

- Nhân viên mới cần dùng Autonomous Payment Agent - Payment module.
- Quản trị viên muốn cấp quyền dùng Autonomous Payment Agent - Payment module cho một đồng nghiệp.


Thêm hoặc mời qua email, rồi đặt vai trò và đơn vị.


## Các cách thực hiện

- [Thêm hoặc mời người dùng](how-to/invite-user.md) — Ở Người dùng, bấm Thêm người dùng (kiểm tra từng email) hoặc Mời (nhiều email cùng vai trò).

## Được dùng trong các hướng dẫn

- [Vai trò người dùng và quyền của từng vai trò](../../reference/access/roles.md) — Autonomous Payment Agent - Payment module có ba vai trò: Thành viên, Vận hành, Quản trị. Trưởng đơn vị có thêm quyền trên đơn vị mình. Bảng dưới liệt kê việc mỗi vai trò làm được.

## Trước khi bắt đầu

- **[Không xóa hoặc vô hiệu hóa được khi còn đang được dùng](../../reference/admin/directory-delete-guards.md)**\
  Đơn vị còn đơn vị con, thành viên, đề nghị hoặc phân bổ thì không xóa được; nhóm còn thành viên hoặc đang được loại đề nghị dùng thì không xóa được.
- **[Vai trò người dùng và quyền của từng vai trò](../../reference/access/roles.md)**\
  Autonomous Payment Agent - Payment module có ba vai trò: Thành viên, Vận hành, Quản trị. Trưởng đơn vị có thêm quyền trên đơn vị mình. Bảng dưới liệt kê việc mỗi vai trò làm được.

## Các bước

[Thêm hoặc mời người dùng](how-to/invite-user.md)

1. [Thêm hoặc mời người dùng](how-to/invite-user.md)
   1. Ở thanh bên, mục **Quản trị**, mở **Người dùng** (1).
      ![Trang Người dùng: (1) mục Người dùng ở thanh bên, (2) nút Thêm người dùng, (3) nút Mời; bảng Tên, Trạng thái, Hoạt động gần nhất, Đơn vị](/static/img/invite-user-list-payment-module.webp)
   2. Để thêm một người: bấm **Thêm người dùng** (2), nhập email rồi **Tiếp** (2). Làm theo kết quả kiểm tra:
      ![Hộp thoại Thêm người dùng vào Autonomous Payment Agent - Payment module: (2) ô Email và nút Tiếp](/static/img/invite-user-dialog-payment-module.webp)
   3. Để mời nhiều người: bấm **Mời** (3), nhập từng email (nhấn Enter để thêm email), chọn **Vai trò** (mặc định Thành viên) rồi **Lưu**; trang báo "Đã mời người dùng", họ tự đặt mật khẩu ở lần đăng nhập đầu tiên. Người được mời nhận email và tham gia theo Tham gia công ty từ lời mời (akabot-identity).
   4. Với dòng đang chờ, dùng **Gửi lại lời mời** hoặc **Thu hồi lời mời**.
   5. Ở menu **Thao tác** của dòng, đặt **Nhóm phê duyệt**, **Đơn vị**, **Vai trò** (Thành viên, Vận hành, Quản trị; xem [quyền của từng vai trò](../../reference/access/roles.md)), **Đặt lại mật khẩu ký** hoặc **Vô hiệu hóa** (**Kích hoạt lại** để bật lại).

## Nếu có sự cố

### [Thêm hoặc mời người dùng](how-to/invite-user.md)

- Không kiểm tra được email: "Không kiểm tra được email này. Vui lòng thử lại." Không vô hiệu hóa được chủ tài khoản, trưởng bộ phận hoặc quản trị viên cuối cùng: xem [Không xóa hoặc vô hiệu hóa được khi còn đang được dùng](../../reference/admin/directory-delete-guards.md).
