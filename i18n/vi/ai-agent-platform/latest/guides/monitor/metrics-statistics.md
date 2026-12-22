---
title: "Xem metrics định sẵn của agent"
description: "Chọn một metrics định sẵn cho agent ở chế độ Truy vấn metrics để xem biểu đồ ngay."
id: metrics-statistics
sidebar_label: "Xem metrics định sẵn của agent"
sidebar_position: 7
displayed_sidebar: aiAgentPlatformSidebar
---

# Xem metrics định sẵn của agent

Chọn một metrics định sẵn cho agent ở chế độ Truy vấn metrics để xem biểu đồ ngay.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Thống kê** và chọn thẻ **Truy vấn metrics**.
2. Ở **Chọn Agent**, chọn agent.
3. Ở **Chọn Metrics**, chọn metrics. Biểu đồ kết quả hiện ngay.

   ![Truy vấn metrics: Chọn Agent, Chọn Metrics là Hóa đơn theo trạng thái; biểu đồ tròn kết quả, nút ghim được đánh dấu và nút Export](/static/img/ai-agent-platform/control-room/statistics-metrics.webp)
4. Rê chuột lên thẻ và nhấn biểu tượng ghim để đưa thẻ lên **Bảng điều khiển**.

## Xử lý lỗi

- "Không có metrics": phiên bản mẫu agent đang triển khai chưa có metrics nào. Dùng Truy vấn tự nhiên.

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Xem thống kê số liệu của agent](overview.md) — Vẽ biểu đồ số liệu mà agent ghi lại, bằng cách chọn key, đặt câu hỏi bằng lời hoặc chọn metrics định sẵn.
- [Ghim biểu đồ lên Bảng điều khiển](pin-to-dashboard.md) — Ghim thẻ kết quả từ Thống kê để nó hiện trên Bảng điều khiển của Control Room.
