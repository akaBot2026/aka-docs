---
title: "Ai thấy và thao tác được hóa đơn đầu vào"
description: "Hóa đơn thuộc đơn vị của người tải lên; đơn vị đó và các đơn vị cấp trên thấy được. Quản trị viên và người vận hành thấy mọi đơn vị."
id: access
sidebar_label: Ai thấy và thao tác được hóa đơn đầu vào
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Ai thấy và thao tác được hóa đơn đầu vào

Hóa đơn thuộc đơn vị của người tải lên; đơn vị đó và các đơn vị cấp trên thấy được. Quản trị viên và người vận hành thấy mọi đơn vị.

**Mức độ yêu cầu:** Bắt buộc


- Mỗi hóa đơn được gán cho đơn vị của người tải lên (hoặc đơn vị của tài khoản nguồn đã khai báo: tài khoản Cổng HĐĐT, kết nối AkaConnect, tài khoản Autonomous Payment Agent; hòm thư email khi tính năng đọc thư được phát hành) ngay khi tiếp nhận. Thành viên đơn vị đó thấy hóa đơn, cùng trưởng đơn vị đó và trưởng mọi đơn vị cấp trên. Người tải lên không thuộc đơn vị nào thì chỉ người đó thấy hóa đơn.
- Quản trị viên, người vận hành và chủ sở hữu tổ chức thấy hóa đơn của mọi đơn vị.
- Ai thấy được hóa đơn thì cũng dùng được **Thử lại**, **Ghi đè** và sửa được thông tin đã đọc từ hóa đơn đó. Hóa đơn không thấy được thì báo "Không tìm thấy hóa đơn".
- **Đồng bộ ngay** trên thẻ nguồn ở Quản lý hóa đơn chỉ hiện với quản trị viên và người vận hành.
- Trùng lặp được xét trong một đơn vị: cùng một tệp (cùng nội dung) đã có trong đơn vị thì không được thêm lại, dù hóa đơn cũ đang ở trạng thái nào.


## Được dùng trong các hướng dẫn

- [Vai trò người dùng và quyền của từng vai trò](../access/roles.md) — Autonomous Payment Agent - Payment module có ba vai trò: Thành viên, Vận hành, Quản trị. Trưởng đơn vị có thêm quyền trên đơn vị mình. Bảng dưới liệt kê việc mỗi vai trò làm được.
- [Chọn hóa đơn và tạo đề nghị thanh toán](../../guides/invoices/how-to/create-request.md) — Tích các hóa đơn Sẵn sàng ở Quản lý hóa đơn, bấm Tạo ĐNTT, chọn Loại yêu cầu và bấm Tạo ĐNTT; mỗi hóa đơn thành một khoản chi trong bản nháp.
- [Lọc danh sách và mở một hóa đơn](../../guides/invoices/how-to/find-invoice.md) — Ở Quản lý hóa đơn, chọn tab, tìm theo số hóa đơn/nhà cung cấp/MST, lọc theo ngày, trạng thái, nguồn, số tiền (và đơn vị nếu là quản trị) rồi mở hóa đơn.
- [Ghi đè kết quả kiểm tra hóa đơn](../../guides/invoices/how-to/overrule-check.md) — Trên hóa đơn Bị từ chối hoặc Gián đoạn, bấm Ghi đè, nhập lý do (không bắt buộc) và xác nhận; hóa đơn đi tiếp, người ghi đè và lý do được lưu.
- [Xem kết quả kiểm tra và xử lý hóa đơn bị dừng](../../guides/invoices/how-to/review-check.md) — Mở hóa đơn, xem bước kiểm tra nào dừng; bấm Thử lại khi Gián đoạn, hoặc nhập tay thông tin hóa đơn rồi Lưu khi Cần nhập tay.
- [Tải tệp hóa đơn lên Quản lý hóa đơn](../../guides/invoices/how-to/upload.md) — Ở Quản lý hóa đơn, bấm Tải lên trên thẻ Người dùng tải lên, chọn tệp XML/PDF/ảnh hoặc zip rồi bấm Tải lên; hệ thống tự đọc từng hóa đơn.
