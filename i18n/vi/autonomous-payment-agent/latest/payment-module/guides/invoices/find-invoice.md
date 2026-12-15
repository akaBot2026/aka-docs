---
title: "Tìm hóa đơn"
description: "Người dùng muốn tìm một hóa đơn đã tiếp nhận (tải lên, email, Cổng HĐĐT, AkaConnect, Autonomous Payment Agent) và xem tệp gốc, thông tin đã đọc, nguồn."
id: find-invoice
sidebar_label: Tìm hóa đơn
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Tìm hóa đơn

Người dùng muốn tìm một hóa đơn đã tiếp nhận (tải lên, email, Cổng HĐĐT, AkaConnect, Autonomous Payment Agent) và xem tệp gốc, thông tin đã đọc, nguồn.

**Khi nào sử dụng:**

- Người dùng cần kiểm tra một hóa đơn của nhà cung cấp đã về hệ thống chưa.
- Người dùng muốn xem các hóa đơn chưa lập đề nghị thanh toán.
- Người dùng muốn tra một hóa đơn đầu vào theo số hóa đơn, nhà cung cấp hoặc mã số thuế.
- Người dùng muốn xem các hóa đơn đã về qua tải lên, email, Cổng HĐĐT, AkaConnect hoặc Autonomous Payment Agent.

Màn hình Quản lý hóa đơn liệt kê mọi hóa đơn đầu vào bạn được phép xem, kèm nguồn, trạng thái và đề nghị đã dùng hóa đơn.

## Các bước

1. Mở **Quản lý hóa đơn** ở thanh bên. Đầu trang có một thẻ cho mỗi nguồn đang bật, với lần đồng bộ gần nhất; không nguồn nào bật thì không có thẻ nào.
2. Chọn tab **Chưa tạo ĐNTT**, **Đã tạo ĐNTT** hoặc **Tất cả**. Quản trị viên và người vận hành chọn đơn vị ở ô chọn đơn vị ở góc trên bên phải (bỏ chọn = mọi đơn vị).
3. Gõ vào ô tìm kiếm (số hóa đơn, nhà cung cấp, MST), lọc **Nhà cung cấp** (ô "Tên hoặc MST") và **Ngày hóa đơn**. Bấm **Thêm bộ lọc** để lọc **Trạng thái**, **Nguồn**, **Số tiền** (Từ–Đến, hoặc < 10 tr, 10–30 tr, > 30 tr), rồi bấm **Áp dụng** (**Xóa** để bỏ lọc).
4. Rê chuột lên số hóa đơn để xem nhanh thông tin đã đọc, **Thông tin từ nguồn** (nguồn nhận) và mục **Kiểm tra** (Là hóa đơn, Đọc hóa đơn, Tra cứu cổng thuế: Đạt, Không đạt, hoặc "Không kiểm tra" khi nguồn không bật tra cứu).
5. Bấm vào dòng để mở trang chi tiết hóa đơn. Bên trái là tệp gốc: tệp XML hiện dạng văn bản; ảnh và PDF có thu nhỏ/phóng to, **Vừa chiều rộng**, **Vừa trang**. Góc trên bên phải có nút **Tải xuống**. Bên phải là thẻ **Thông tin hóa đơn** (nhãn nguồn ở góc thẻ), sửa được rồi bấm **Lưu**. Khung kiểm tra ở trên thẻ chỉ hiện khi hóa đơn Bị từ chối, Gián đoạn, đã ghi đè, hoặc có kết quả tra cứu Cổng HĐĐT. Bấm mũi tên ‹ cạnh tiêu đề để quay lại danh sách.

## Khắc phục sự cố

- "Không tìm thấy hóa đơn": hóa đơn không tồn tại hoặc thuộc đơn vị bạn không thấy. Xem [Quyền xem hóa đơn](#quyền-xem-hóa-đơn).

## Quyền xem hóa đơn

Mỗi hóa đơn thuộc một đơn vị, xác định theo nguồn của hóa đơn; đơn vị đó và các đơn vị cấp trên xem được. Quản trị viên và người vận hành xem được hóa đơn của mọi đơn vị.

- Mỗi hóa đơn được gán cho một đơn vị ngay khi tiếp nhận: hóa đơn tải lên thuộc đơn vị của người tải lên; hóa đơn từ Email, AkaConnect, Cổng HĐĐT hoặc pipeline APA thuộc đơn vị đã chọn cho hòm thư hoặc tài khoản đó. Nếu không chọn đơn vị nhận (**Tất cả đơn vị**), hóa đơn nằm ở **Chưa phân bổ** cho đến khi trưởng đơn vị, người vận hành hoặc quản trị viên gán: xem [Phân bổ hóa đơn](allocate-unit.md). Thành viên đơn vị đó, trưởng đơn vị và trưởng mọi đơn vị cấp trên xem được hóa đơn. Người tải lên không thuộc đơn vị nào thì chỉ người đó xem được hóa đơn.
- Quản trị viên, người vận hành và chủ sở hữu tổ chức thấy hóa đơn của mọi đơn vị.
- Ai thấy được hóa đơn thì cũng dùng được **Thử lại**, **Ghi đè** và sửa được thông tin đã đọc từ hóa đơn đó. Hóa đơn không thấy được thì báo "Không tìm thấy hóa đơn".
- **Đồng bộ ngay** trên thẻ nguồn ở Quản lý hóa đơn chỉ hiện với quản trị viên và người vận hành.
- Trùng lặp được xét trong một đơn vị: cùng một tệp (cùng nội dung) đã có trong đơn vị thì không được thêm lại, dù hóa đơn cũ đang ở trạng thái nào.
