---
title: "Tải hóa đơn lên"
description: "Người dùng muốn đưa tệp hóa đơn (XML, PDF, ảnh, zip) vào kho Quản lý hóa đơn để hệ thống tự đọc và kiểm tra, trước khi lập đề nghị."
id: upload
sidebar_label: Tải hóa đơn lên
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Tải hóa đơn lên

Người dùng muốn đưa tệp hóa đơn (XML, PDF, ảnh, zip) vào kho Quản lý hóa đơn để hệ thống tự đọc và kiểm tra, trước khi lập đề nghị.

**Khi nào sử dụng:**

- Người dùng có tệp hóa đơn nhà cung cấp gửi và muốn lưu vào Quản lý hóa đơn trước, chưa lập đề nghị ngay.
- Người dùng có một tệp zip nhiều hóa đơn cần đưa vào hệ thống.
- Người dùng muốn thêm tệp PDF, XML hoặc ảnh hóa đơn của nhà cung cấp vào danh sách hóa đơn.

Hóa đơn tải lên được gán cho đơn vị của bạn, tự đọc và kiểm tra, rồi chờ ở tab Chưa tạo ĐNTT. Muốn đọc hóa đơn thẳng vào một đề nghị đang soạn thì xem [Chi phí từ hóa đơn](../requests/add-invoice-expense.md).

## Trước khi bắt đầu

- **[Quyền xem hóa đơn](find-invoice.md#quyền-xem-hóa-đơn)** — Hóa đơn tải lên thuộc đơn vị của người tải lên; hóa đơn từ Email, AkaConnect, Cổng HĐĐT hoặc pipeline APA thuộc đơn vị đã chọn cho hòm thư hoặc tài khoản đó, hoặc nằm ở **Chưa phân bổ** khi không chọn đơn vị nhận (**Tất cả đơn vị**) (xem [Phân bổ hóa đơn](allocate-unit.md)). Đơn vị đó và các đơn vị cấp trên xem được hóa đơn; quản trị viên và người vận hành xem được mọi đơn vị.
- **Nguồn Người dùng tải lên đang bật** — Ở Quản lý hóa đơn không có cảnh báo "Nguồn tải lên đang tắt. Bật lại trong Quản trị › Hóa đơn đầu vào" và có thẻ nguồn "Người dùng tải lên" với nút Tải lên. Với quản trị viên: ở Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào, thẻ "Người dùng tải lên" hiện "Đang bật". Nếu chưa, xem [Cài đặt nguồn](../invoice-sources/configure.md).

## Các bước

1. Mở **Quản lý hóa đơn** (1) ở thanh bên.

   ![Trang Quản lý hóa đơn: (1) mục Quản lý hóa đơn ở thanh bên, (2) nút Tải lên trên thẻ nguồn Người dùng tải lên](/static/img/upload-source-card-payment-module.webp)

2. Trên thẻ nguồn **Người dùng tải lên** ("Tệp XML/PDF do người dùng tải lên"), bấm **Tải lên** (2). Hộp thoại **Tải hóa đơn lên** mở ra.

3. Kéo thả hoặc chọn tệp (3): XML, PDF, ảnh PNG/JPEG/HEIC/HEIF, hoặc tệp zip chứa chúng (tối đa 200 tệp). Danh sách **Tệp đã chọn** hiện từng tệp; tệp không hợp lệ hiện lý do, bấm dấu X để gỡ. Muốn thêm tệp, kéo thả hoặc **chọn tệp** lần nữa ở ô **Thêm tệp** phía trên danh sách.

   ![Hộp thoại Tải hóa đơn lên: (3) ô "Kéo thả tệp vào đây, hoặc chọn tệp", (4) nút Tải lên](/static/img/upload-dialog.webp)

4. Bấm **Tải lên** (4). Thông báo "Đã gửi N hóa đơn để đọc". Nếu mọi tệp được nhận, hộp thoại đóng; nếu có tệp trùng, hộp thoại ở lại và liệt kê chúng dưới **Đã có trong hộp thư** (các tệp khác vẫn được gửi), bấm **Hủy** để đóng.

5. Theo dõi hóa đơn mới trong danh sách: trạng thái tự chuyển Đã nhận → Đang phân loại → Đang đọc → (Đang tra cứu) → **Sẵn sàng**, không cần tải lại trang. Hóa đơn XML thường Sẵn sàng sau vài giây; tệp không phải hóa đơn thành **Bị từ chối**.

## Khắc phục sự cố

- "Đã có trong hộp thư": tệp trùng với hóa đơn mà đơn vị đã có, không được thêm lại; bấm **Xem** để mở hóa đơn cũ. Xem [Quy định tệp hóa đơn](#quy-định-tệp-hóa-đơn).
- "Nguồn tải lên đang tắt. Bật lại trong Quản trị › Hóa đơn đầu vào": nhờ quản trị viên bật nguồn ([Cài đặt nguồn](../invoice-sources/configure.md)).
- Hóa đơn dừng ở Bị từ chối, Gián đoạn hoặc Cần nhập tay: xem [Xử lý hóa đơn bị dừng](review-check.md#xử-lý-hóa-đơn-bị-dừng).

## Quy định tệp hóa đơn

Nhận XML, PDF, ảnh PNG/JPEG/HEIC/HEIF (hoặc zip chứa chúng), tối đa 200 tệp, mỗi tệp 10 MB mặc định; tệp trùng trong đơn vị không tải lên được.

- **Định dạng**: .xml, .pdf, .png, .jpg, .jpeg, .heic, .heif, hoặc tệp .zip chứa các tệp đó (zip được mở ra ngay trong hộp thoại). GIF và WebP luôn không được nhận. Quản trị viên có thể thu hẹp định dạng ở **Định dạng chấp nhận** (XML, PDF, Ảnh) của nguồn **Người dùng tải lên**. Sai định dạng: "Định dạng không hỗ trợ. Hãy dùng XML, PDF, PNG, JPEG, HEIC hoặc HEIF."
- **Dung lượng**: mỗi tệp tối đa 10 MB theo mặc định; quản trị viên chọn 5, 10 hoặc 15 MB ở **Dung lượng tối đa mỗi tệp**. Vượt: "Kích thước vượt quá N MB".
- **Số lượng**: tối đa 200 tệp mỗi lần; tệp thừa báo "Vượt quá giới hạn 200 tệp".
- **Trùng lặp**: tệp giống hệt một hóa đơn mà đơn vị đã có thì không được thêm; hộp thoại báo "Đã có trong hộp thư" kèm nút **Xem** mở hóa đơn cũ, và bản tải lên trùng bị loại bỏ.
- **Nguồn tắt**: khi nguồn **Người dùng tải lên** đang tắt, không tải lên được và hệ thống báo "Nguồn tải lên đang tắt. Bật lại trong Quản trị › Hóa đơn đầu vào".

## Lưu ý

- **[Phạm vi thiết lập nguồn](../invoice-sources/overview.md#phạm-vi-thiết-lập-nguồn)** — Thiết lập nguồn áp dụng cho cả tổ chức; đơn vị nhận được chọn riêng cho từng hòm thư, kết nối hoặc tài khoản.
