---
title: "AkaConnect"
description: "Quản trị viên muốn nhận hóa đơn đính kèm từ hòm thư Gmail hoặc Outlook kết nối qua AkaConnect mà không cần thêm hòm thư vào nguồn Email."
id: connect-akaconnect
sidebar_label: AkaConnect
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# AkaConnect

Quản trị viên muốn nhận hóa đơn đính kèm từ hòm thư Gmail hoặc Outlook kết nối qua AkaConnect mà không cần thêm hòm thư vào nguồn Email.

**Khi nào sử dụng:**

- Công ty đã dùng AkaConnect và muốn hóa đơn trong Gmail hoặc Outlook tự vào Quản lý hóa đơn.
- Quản trị viên muốn lấy tệp đính kèm từ tài khoản Gmail hoặc Outlook đã kết nối mà không cần thêm hòm thư vào nguồn Email.

**Quyền cần có:** admin

AkaConnect là sản phẩm kết nối riêng; Autonomous Payment Agent - Payment module mở trang kết nối của AkaConnect trong cửa sổ bật lên rồi lấy thư định kỳ theo **Tần suất đồng bộ** đã chọn (trang quản trị không cho chọn Thời gian thực cho nguồn này).

## Các bước

1. Mở **Quản trị** → **Cấu hình hóa đơn** → **Hóa đơn đầu vào**.
2. Ở thẻ **Kết nối AkaConnect**, bật công tắc nếu đang **Đã tắt**, chọn **Tần suất đồng bộ** (Mỗi 5/15/30 phút hoặc Mỗi giờ), **Định dạng chấp nhận**, **Dung lượng tối đa mỗi tệp** và **Kiểm tra trên Cổng HĐĐT** nếu cần, rồi bấm **Lưu thay đổi** ở đầu trang.
3. Dưới **Kết nối thư**, bấm **Thêm kết nối**. Trong hộp thoại **Thêm kết nối**, chọn **Đơn vị nhận**:
   - Để trống (**Tất cả đơn vị**): hóa đơn vào **Chưa phân bổ** và được gán thủ công cho một đơn vị; xem [Phân bổ hóa đơn](../invoices/allocate-unit.md).
   - Chọn một đơn vị: hóa đơn nhận qua kênh này tự động thuộc đơn vị đó.

   Bấm tiếp tục. Cửa sổ AkaConnect mở ra và trang hiện "Đang chờ hoàn tất kết nối...".
4. Trong cửa sổ AkaConnect (cần đang đăng nhập AkaConnect), tạo kết nối như trong AkaConnect, chỉ với bộ kết nối Gmail hoặc Outlook: đặt tên, chọn cách xác thực, đăng nhập hòm thư nhận hóa đơn và cấp quyền, rồi **Kiểm Tra và Tạo**. Chi tiết: Tạo kết nối trong AkaConnect (scaleconnect).
5. Khi AkaConnect báo xong hoặc cửa sổ đóng, danh sách **Kết nối thư** tải lại; kết nối mới mang tên mặc định Gmail hoặc Outlook, kèm trạng thái và thời điểm đồng bộ lần cuối. Ở cuối dòng: nút bút chì (**Sửa**) mở hộp thoại **Sửa kết nối** để đổi **Tên kết nối**; nút con mắt (**Mở trong AkaConnect**, chỉ hiện khi AkaConnect đã được cấu hình cho hệ thống) mở kết nối bên AkaConnect; thùng rác (**Gỡ**) ngừng nhận hóa đơn và xóa kết nối cả trong AkaConnect.

## Khắc phục sự cố

- "Trình duyệt đã chặn cửa sổ kết nối.": bấm **Mở trang kết nối** hoặc cho phép cửa sổ bật lên.
- "Loại kết nối này chưa được hỗ trợ. Chỉ hỗ trợ Gmail và Outlook.": chọn lại Gmail hoặc Outlook.
- "Kết nối này đã được thêm.": hòm thư đã có trong danh sách.
- "Phiên kết nối đã hết hạn, vui lòng thử lại." (phiên chỉ giữ 10 phút) hoặc "Bạn đã hủy việc kết nối.": bấm **Thêm kết nối** lại.
- "Không thể kết nối. Vui lòng thử lại sau.": có thể AkaConnect chưa được cấu hình cho hệ thống; liên hệ đội vận hành hệ thống.
- Kết nối báo **Đăng nhập thất bại**: ủy quyền lại kết nối bên AkaConnect (nút con mắt mở thẳng kết nối), xem Ủy quyền lại kết nối (scaleconnect).

## Lưu ý

- **[Phạm vi thiết lập nguồn](overview.md#phạm-vi-thiết-lập-nguồn)** — Thiết lập nguồn áp dụng cho cả tổ chức; đơn vị nhận được chọn riêng cho từng hòm thư, kết nối hoặc tài khoản.

## Liên quan

- [Email](connect-mailbox.md) — Kết nối hòm thư nhận hóa đơn vào nguồn Email và đăng nhập bằng Google hoặc Microsoft.
- [Cài đặt nguồn](configure.md) — Ở Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào, bật/tắt từng nguồn, chỉnh định dạng, dung lượng, kiểm tra trên Cổng HĐĐT và tần suất đồng bộ rồi bấm Lưu thay đổi.
