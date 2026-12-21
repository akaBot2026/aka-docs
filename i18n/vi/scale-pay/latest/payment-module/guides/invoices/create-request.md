---
title: "Đề nghị từ hóa đơn"
description: "Người dùng muốn chọn nhiều hóa đơn đã đọc sẵn trong Quản lý hóa đơn và lập một đề nghị thanh toán, mỗi hóa đơn là một khoản chi."
id: create-request
sidebar_label: Đề nghị từ hóa đơn
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Đề nghị từ hóa đơn

Người dùng muốn chọn nhiều hóa đơn đã đọc sẵn trong Quản lý hóa đơn và lập một đề nghị thanh toán, mỗi hóa đơn là một khoản chi.

**Khi nào sử dụng:**

- Người dùng đang ở Quản lý hóa đơn và muốn thanh toán các hóa đơn chưa tạo ĐNTT.
- Người dùng muốn gom nhiều hóa đơn của nhà cung cấp vào một đề nghị thanh toán.

Đề nghị được tạo thành bản nháp với các khoản chi điền sẵn từ hóa đơn; người dùng xem lại, hoàn tất và nộp như khi [Bắt đầu đề nghị](../requests/create-draft.md#bắt-đầu-đề-nghị).

## Trước khi bắt đầu

- **[Quyền xem hóa đơn](find-invoice.md#quyền-xem-hóa-đơn)** — Hóa đơn tải lên thuộc đơn vị của người tải lên; hóa đơn từ Email, AkaConnect, Cổng HĐĐT hoặc pipeline APA thuộc đơn vị đã chọn cho hòm thư hoặc tài khoản đó, hoặc nằm ở **Chưa phân bổ** khi không chọn đơn vị nhận (**Tất cả đơn vị**) (xem [Phân bổ hóa đơn](allocate-unit.md)). Đơn vị đó và các đơn vị cấp trên xem được hóa đơn; quản trị viên và người vận hành xem được mọi đơn vị.
- **Hóa đơn ở trạng thái Sẵn sàng.** Nếu chưa, xem [Xử lý hóa đơn bị dừng](review-check.md#xử-lý-hóa-đơn-bị-dừng).

## Các bước

1. Mở **Quản lý hóa đơn**, tab **Chưa tạo ĐNTT**.

2. Tích ô đầu dòng (2) các hóa đơn **Sẵn sàng** cần thanh toán (tối đa 50), hoặc ô ở tiêu đề để chọn tất cả hóa đơn trên trang. Thanh lệnh hiện "Đã chọn N".

   ![Tab Chưa tạo ĐNTT: (2) ô chọn của hai hóa đơn Sẵn sàng, thanh lệnh Đã chọn 2 với Bỏ chọn, (3) nút Tạo ĐNTT](/static/img/create-request-select.webp)

3. Bấm **Tạo ĐNTT** (3). Hộp thoại **Chọn loại yêu cầu** mở ra.

4. Chọn **Loại yêu cầu** (4); điền các trường tổng quan mà loại đó hỏi (ví dụ mục đích yêu cầu, đối tượng thanh toán).

   ![Hộp thoại Chọn loại yêu cầu: (4) ô Loại yêu cầu, các ô Mục đích yêu cầu và Đối tượng thanh toán, (5) nút Tạo ĐNTT](/static/img/create-request-dialog.webp)

5. Bấm **Tạo ĐNTT** (5). Hệ thống tạo đề nghị nháp (có số chứng từ) và mở **Quy trình tạo** ở bước **Tổng quan** với các trường vừa điền; tổng đề nghị đã bằng tổng các hóa đơn.

6. Bấm **Tiếp tục** sang **Bảng kê chi phí**: mỗi hóa đơn là một dòng chi phí với số hóa đơn, mô tả và tổng tiền điền sẵn. Xem lại, sửa rồi đi tiếp như khi tạo đề nghị: [Điền đề nghị](../requests/create-draft.md#điền-đề-nghị), rồi nộp ở [Gửi đề nghị](../requests/submit.md).

## Kết quả

- [Bắt đầu đề nghị](../requests/create-draft.md#bắt-đầu-đề-nghị) — Một đề nghị đang ở trạng thái Bản nháp trong quy trình tạo và đã có số chứng từ.

## Khắc phục sự cố

- Ô chọn bị khóa, nút Tạo ĐNTT bị khóa, hoặc "Có hóa đơn chưa đọc xong" / "Hóa đơn đã nằm trong ĐNTT …": xem [Điều kiện tạo đề nghị](#điều-kiện-tạo-đề-nghị).
- Đóng trang giữa chừng: bản nháp đã được tạo, mở lại ở **Đề nghị thanh toán** → **Đề nghị của tôi**.

## Điều kiện tạo đề nghị

Chỉ chọn được hóa đơn Sẵn sàng, tối đa 50 hóa đơn mỗi đề nghị, và chỉ với loại đề nghị có dùng hóa đơn.

- Chỉ hóa đơn ở trạng thái **Sẵn sàng** mới có ô chọn; hóa đơn đã nằm trong một ĐNTT khác (ví dụ đề nghị bị từ chối) vẫn chọn lại được nếu đang Sẵn sàng. Nếu khi gửi có hóa đơn chưa sẵn sàng, hệ thống báo "Có hóa đơn chưa đọc xong".
- Tối đa 50 hóa đơn mỗi đề nghị; đủ 50 thì các ô còn lại bị khóa.
- Hộp thoại **Chọn loại yêu cầu** chỉ liệt kê loại đề nghị đã phát hành có dùng hóa đơn trong bảng kê chi phí. Không có loại nào: nút **Tạo ĐNTT** bị khóa với gợi ý "Không có loại yêu cầu nào hỗ trợ hóa đơn".
- Không tạo được ĐNTT với hóa đơn đang nằm trong một đề nghị còn hiệu lực; hệ thống báo "Hóa đơn đã nằm trong ĐNTT …".
- Hóa đơn đã nằm trong ĐNTT thì phần thông tin hóa đơn bị khóa, không sửa được ("Hóa đơn đã nằm trong ĐNTT nên không thể sửa.").
