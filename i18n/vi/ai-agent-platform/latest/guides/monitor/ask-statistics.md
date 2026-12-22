---
title: "Hỏi số liệu bằng ngôn ngữ tự nhiên"
description: "Đặt câu hỏi bằng lời ở chế độ Truy vấn tự nhiên để hệ thống tạo truy vấn và vẽ biểu đồ."
id: ask-statistics
sidebar_label: "Hỏi số liệu bằng ngôn ngữ tự nhiên"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Hỏi số liệu bằng ngôn ngữ tự nhiên

Đặt câu hỏi bằng lời ở chế độ Truy vấn tự nhiên để hệ thống tạo truy vấn và vẽ biểu đồ.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Thống kê** và chọn thẻ **Truy vấn tự nhiên**.
2. Ở **Chọn Agent**, chọn agent.
3. Ở **Nhập câu hỏi**, gõ câu hỏi, ví dụ "Số đơn hàng theo tháng", và nhấn **Tìm**.
4. Xem biểu đồ kết quả. Rê chuột lên thẻ và nhấn biểu tượng ghim để [đưa thẻ lên Bảng điều khiển](pin-to-dashboard.md).

   ![Truy vấn tự nhiên: Chọn Agent, câu hỏi Số hóa đơn theo tháng và nút Tìm; biểu đồ cột kết quả với nút ghim được đánh dấu](/static/img/ai-agent-platform/control-room/statistics-ask.webp)

## Xử lý lỗi

- "Không có kết quả": viết lại câu hỏi rõ hơn (nội dung, khoảng thời gian), hoặc chọn một câu gợi ý bên dưới.

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Xem thống kê số liệu của agent](overview.md) — Vẽ biểu đồ số liệu mà agent ghi lại, bằng cách chọn key, đặt câu hỏi bằng lời hoặc chọn metrics định sẵn.
- [Ghim biểu đồ lên Bảng điều khiển](pin-to-dashboard.md) — Ghim thẻ kết quả từ Thống kê để nó hiện trên Bảng điều khiển của Control Room.
