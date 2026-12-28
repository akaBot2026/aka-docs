---
title: "Pipeline APA"
description: "Quản trị viên muốn đưa hóa đơn từ một pipeline Akabot Payment vào Quản lý hóa đơn bằng API key, lọc theo trạng thái trong Akabot Pay."
id: connect-apa
sidebar_label: Pipeline APA
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Pipeline APA

Quản trị viên muốn đưa hóa đơn từ một pipeline Akabot Payment vào Quản lý hóa đơn bằng API key, lọc theo trạng thái trong Akabot Pay.

**Khi nào sử dụng:**

- Công ty đã xử lý hóa đơn trong Akabot Payment và muốn dùng chúng để lập đề nghị thanh toán.
- Quản trị viên muốn đưa hóa đơn từ một pipeline Akabot Payment vào Quản lý hóa đơn.

**Quyền cần có:** admin

Mỗi tài khoản Akabot Payment là một API key đọc một pipeline; hệ thống kiểm tra định kỳ và nhận hóa đơn khớp các trạng thái đã chọn.

## Các bước

1. Trong Akabot Pay, tạo API key tại **Organization** → **Integration Access**.
2. Mở **Quản trị** → **Cấu hình hóa đơn** → **Hóa đơn đầu vào**.
3. Ở thẻ **Tài khoản Akabot Pay**, bật công tắc nếu đang **Đã tắt**, chọn **Tần suất đồng bộ** (Mỗi 5/15/30 phút hoặc Mỗi giờ; không có Thời gian thực) và **Kiểm tra trên Cổng HĐĐT** (công tắc này quyết định việc kiểm tra trên Cổng HĐĐT cho mọi hóa đơn Akabot Pay), rồi bấm **Lưu thay đổi** ở đầu trang.
4. Dưới **Tài khoản Akabot Pay**, bấm **Thêm tài khoản**. Hộp thoại **Kết nối Akabot Pay** mở ra. Ở **Đơn vị nhận**, chọn nơi nhận hóa đơn từ pipeline này:
   - Để trống (**Tất cả đơn vị**): hóa đơn vào **Chưa phân bổ** và được gán thủ công cho một đơn vị; xem [Phân bổ hóa đơn](../invoices/allocate-unit.md).
   - Chọn một đơn vị: hóa đơn nhận qua kênh này tự động thuộc đơn vị đó.
5. Bước **Kết nối bằng API key**: dán **API key**, bấm **Tải pipeline** và chờ "Key này đọc được N pipeline.".
6. Bước **Chọn pipeline**: chọn một **Pipeline** (key chỉ đọc được một pipeline thì pipeline đó được chọn sẵn).
7. Bước **Chọn hóa đơn cần nhận**: đánh dấu các trạng thái theo nhóm Trích xuất, Xác thực, Đối chiếu, Phê duyệt, Hạch toán. Mặc định đã đánh dấu sẵn Trích xuất: **Đạt**. Hóa đơn phải khớp mọi nhóm có đánh dấu (trong một nhóm, khớp bất kỳ giá trị nào); bỏ hết dấu chọn để nhận mọi hóa đơn trong pipeline.
8. Bước **Đặt tên tài khoản**: giữ **Tên tài khoản** mặc định (tên pipeline) hoặc đổi để phân biệt, rồi bấm **Thêm** (hộp thoại không có bước kiểm tra kết nối riêng).

## Khắc phục sự cố

- "Akabot Payment từ chối API key này.": tạo lại key trong Akabot Pay. "API key này không đọc được pipeline nào.": key không có quyền đọc pipeline nào.
- "Không tải được pipeline" / "Không thêm được tài khoản": thử lại sau.
- Hóa đơn Akabot Payment đã trích xuất đạt thì dùng kết quả đọc của Akabot Pay, không đọc lại; trạng thái Xác thực của Akabot Payment không thay cho kiểm tra trên Cổng HĐĐT.
- Tài khoản Akabot Payment không sửa được sau khi thêm (dòng chỉ có nút **Gỡ**); muốn đổi key, pipeline hay trạng thái thì gỡ rồi thêm lại. Gỡ tài khoản: hóa đơn sẽ không còn về từ tài khoản đó; hóa đơn đã nhận vẫn được giữ.

## Lưu ý

- **[Phạm vi thiết lập nguồn](overview.md#phạm-vi-thiết-lập-nguồn)** — Thiết lập nguồn áp dụng cho cả tổ chức; đơn vị nhận được chọn riêng cho từng hòm thư, kết nối hoặc tài khoản.

## Liên quan

- [Cài đặt nguồn](configure.md) — Ở Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào, bật/tắt từng nguồn, chỉnh định dạng, dung lượng, kiểm tra trên Cổng HĐĐT và tần suất đồng bộ rồi bấm Lưu thay đổi.
