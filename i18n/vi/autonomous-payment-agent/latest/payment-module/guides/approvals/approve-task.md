---
title: "Phê duyệt đề nghị"
description: "Người duyệt xử lý một việc đang chờ mình trong Việc cần xử lý."
id: approve-task
sidebar_label: Phê duyệt đề nghị
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Phê duyệt đề nghị

Người duyệt xử lý một việc đang chờ mình trong Việc cần xử lý.

**Khi nào sử dụng:**

- Người dùng thấy thông báo "Có đề nghị cần tôi duyệt" và muốn duyệt.
- Người dùng có bước duyệt đang chờ và muốn duyệt.

Bạn có một bước phê duyệt được giao và muốn duyệt đề nghị đó.

## Trước khi bắt đầu

- **[Quy tắc khi duyệt, từ chối, trả lại, ủy quyền](overview.md#quy-tắc-khi-duyệt-từ-chối-trả-lại-ủy-quyền)** — Trả lại bắt buộc có lý do; Ủy quyền bắt buộc chọn người nhận khác; Từ chối không bắt buộc nhập lý do; Duyệt có thể yêu cầu ký.

## Các bước

1. Mở **Việc cần xử lý** ở thanh bên; trang "Công việc của tôi" mở ở tab **Chờ xử lý** (1).

   ![Trang Công việc của tôi: (1) tab Chờ xử lý, (2) ô Tìm kiếm, (3) nút Duyệt ở cuối dòng](/static/img/approve-task-list-payment-module.webp)

2. Tìm việc bằng ô **Tìm kiếm** (2) hoặc các bộ lọc **Tất cả công việc**, **Tất cả đơn vị**, **Tất cả hạn xử lý** nếu cần.

3. Bấm **Duyệt** (3) ở cuối dòng, hoặc bấm vào đề nghị để mở trang chi tiết rồi bấm **Duyệt** ở thẻ "Việc của bạn" (ở danh sách có hộp thoại hỏi lại "Duyệt `{mã}`?").

4. Nếu bước có trường riêng bắt buộc, điền chúng trước (nút Duyệt bị khóa cho đến khi điền đủ). Nếu bước cho phép điều chỉnh phân bổ ngân sách và cần sửa khoản mục hoặc đơn vị chịu chi phí, làm theo [Phân bổ khi phê duyệt](adjust-allocation.md) trước khi duyệt.

5. Nếu hộp thoại **Ký duyệt** hiện ra, nhập **Mật khẩu ký** (và **Lý do** nếu cần) rồi bấm **Ký và duyệt**. Nếu báo "Hãy hoàn tất hồ sơ ký trước.", bấm **Đi đến hồ sơ** để đặt chữ ký rồi quay lại.

6. Nếu không có hộp thoại ký, xác nhận hộp thoại duyệt (ô **Lý do** không bắt buộc): bấm **Chấp nhận** (6) ở hộp thoại mở từ danh sách, hoặc **Xác nhận** ở trang chi tiết.

   ![Hộp thoại "Duyệt \{mã\}?" mở từ danh sách: ô Lý do không bắt buộc và (6) nút Chấp nhận](/static/img/approve-task-dialog.webp)

## Khắc phục sự cố

- Cần lý do, ủy quyền hoặc bị khóa ký: xem [Quy tắc khi duyệt, từ chối, trả lại, ủy quyền](overview.md#quy-tắc-khi-duyệt-từ-chối-trả-lại-ủy-quyền).
- Muốn trả lại, từ chối hoặc giao việc thay vì duyệt: xem [Trả về người tạo](return-or-reject.md#trả-về-người-tạo), [Từ chối một đề nghị](return-or-reject.md#từ-chối-một-đề-nghị), [Ủy quyền tác vụ](delegate-task.md).

## Liên quan

- [Chữ ký phê duyệt](../profile/set-signature.md#kết-quả) — Hồ sơ cá nhân đã có ảnh chữ ký và mật khẩu ký, cần cho bước duyệt bắt buộc ký.
