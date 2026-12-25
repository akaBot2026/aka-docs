---
title: "Giám sát"
description: "Hướng dẫn về Giám sát."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Giám sát

Hướng dẫn về Giám sát.

## Theo dõi tác vụ của agent làm việc

Xem agent làm việc đã xử lý bao nhiêu tác vụ, tác vụ nào lỗi hoặc đang chạy, và chi tiết từng tác vụ.

**Khi nào sử dụng:**

- Người dùng muốn biết agent làm việc chạy có ổn không
- Người dùng cần xem vì sao một tác vụ của agent thất bại

Bảng điều khiển của agent nằm trong Workspace, ở nhóm Agents trên thanh bên.

- [Xem hiệu suất và tác vụ của agent làm việc](view-agent-tasks.md) — Mở bảng điều khiển của agent làm việc để xem trạng thái, biểu đồ hiệu suất và danh sách tác vụ.

## Tra cứu nhật ký kiểm toán

Xem agent nào đã chạy tác vụ nào, vào lúc nào, cùng dữ liệu của lần chạy.

**Khi nào sử dụng:**

- Cần kiểm tra một agent đã chạy tác vụ vào thời điểm nào
- Cần dữ liệu đầu vào của một lần chạy để điều tra sự cố

Để xem toàn bộ tác vụ của một agent, dùng danh sách công việc của agent đó trong Agent của tôi.

- [Xem nhật ký kiểm toán](view-audit-logs.md) — Lọc nhật ký kiểm toán theo loại thực thể, ngày và giờ, rồi xem chi tiết từng bản ghi.

## Xem lại hội thoại của chat agent

Đọc lại các hội thoại khách đã có với agent hội thoại, ví dụ qua chatbox trên website, và xem thống kê.

**Khi nào sử dụng:**

- Người dùng muốn biết khách đã hỏi agent những gì
- Người dùng muốn xem số lượng hội thoại và tin nhắn của agent

Danh sách hội thoại và biểu đồ đều tính riêng cho agent đang chọn, gồm cả hội thoại của khách ẩn danh qua chatbox
nhúng trên website và của người dùng đã đăng nhập.

- [Xem hội thoại của chat agent](view-chat-conversations.md) — Xem thống kê và đọc lại mọi hội thoại của một agent hội thoại, cả khách ẩn danh qua chatbox và người dùng đã đăng nhập.

## Dựng bảng điều khiển giám sát trong Control Room

Ghim biểu đồ thống kê lên Bảng điều khiển, sắp xếp, đổi kích thước và xuất dữ liệu của các thẻ.

**Khi nào sử dụng:**

- Cần một màn hình tổng hợp số liệu của các agent cho đội vận hành
- Cần xuất dữ liệu biểu đồ ra Excel hoặc hình ảnh để báo cáo

Thẻ chỉ thêm được từ trang Thống kê; Bảng điều khiển không có nút thêm thẻ.

- [Ghim biểu đồ lên Bảng điều khiển](pin-to-dashboard.md) — Ghim thẻ kết quả từ Thống kê để nó hiện trên Bảng điều khiển của Control Room.
- [Sắp xếp và chỉnh thẻ trên Bảng điều khiển](arrange-dashboard.md) — Đổi thứ tự, tiêu đề, kích thước của thẻ, hoặc bỏ thẻ khỏi Bảng điều khiển.

## Xem thống kê số liệu của agent

Vẽ biểu đồ số liệu mà agent ghi lại, bằng cách chọn key, đặt câu hỏi bằng lời hoặc chọn metrics định sẵn.

**Khi nào sử dụng:**

- Cần biết agent xử lý bao nhiêu việc, giá trị bao nhiêu theo ngày hoặc tháng
- Cần một biểu đồ để đưa lên bảng điều khiển chung

Truy vấn thô chọn key và khoảng thời gian; Truy vấn tự nhiên nhận câu hỏi bằng lời; Truy vấn metrics dùng chỉ số định
sẵn cho phiên bản mẫu agent đang triển khai.

- [Vẽ biểu đồ số liệu của agent theo thời gian](raw-statistics.md) — Chọn agent, các key số liệu và khoảng thời gian để vẽ biểu đồ ở chế độ Truy vấn thô.
- [Hỏi số liệu bằng ngôn ngữ tự nhiên](ask-statistics.md) — Đặt câu hỏi bằng lời ở chế độ Truy vấn tự nhiên để hệ thống tạo truy vấn và vẽ biểu đồ.
- [Xem metrics định sẵn của agent](metrics-statistics.md) — Chọn một metrics định sẵn cho agent ở chế độ Truy vấn metrics để xem biểu đồ ngay.

## Chạy lại tác vụ bị lỗi

Chạy lại một tác vụ của agent làm việc với cùng dữ liệu đầu vào.

**Khi nào sử dụng:**

- Một tác vụ thất bại do lỗi tạm thời và cần chạy lại
- Người dùng muốn chạy lại tác vụ sau khi sửa cấu hình agent

Chạy lại tạo tác vụ mới; tác vụ cũ vẫn giữ trong lịch sử.

- [Chạy lại tác vụ](rerun-task.md) — Tạo một tác vụ mới từ dữ liệu đầu vào của tác vụ cũ và chạy ngay.
