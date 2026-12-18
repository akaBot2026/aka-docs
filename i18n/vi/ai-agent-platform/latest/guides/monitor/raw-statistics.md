---
title: "Vẽ biểu đồ số liệu của agent theo thời gian"
description: "Chọn agent, các key số liệu và khoảng thời gian để vẽ biểu đồ ở chế độ Truy vấn thô."
id: raw-statistics
sidebar_label: "Vẽ biểu đồ số liệu của agent theo thời gian"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Vẽ biểu đồ số liệu của agent theo thời gian

Chọn agent, các key số liệu và khoảng thời gian để vẽ biểu đồ ở chế độ Truy vấn thô.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Thống kê** và chọn thẻ **Truy vấn thô**.

   ![Trang Thống kê quy trình: ba thẻ Truy vấn thô, Truy vấn tự nhiên, Truy vấn metrics và ô Chọn Agent](/static/img/ai-agent-platform/control-room/statistics.webp)
2. Ở **Chọn Agent**, chọn agent.
3. Ở **Chọn Keys**, chọn một hoặc nhiều key mà agent đã ghi.
4. Ở **Chọn khoảng thời gian**, giữ mặc định 30 ngày qua, hoặc chọn **Thường dùng** như Hôm nay, Tuần này, Tháng trước.
5. Ở **Chọn loại hiển thị**, chọn loại biểu đồ và nhấn **Thực thi**.

   ![Truy vấn thô đã chạy: Chọn Agent, Chọn Keys, Chọn khoảng thời gian, Chọn loại hiển thị (Biểu đồ cột); thẻ Thống kê số liệu của agent với biểu đồ theo ngày và ô chọn mức gộp](/static/img/ai-agent-platform/control-room/statistics-raw.webp)
6. Trên thẻ kết quả, đổi mức gộp dữ liệu (Giờ, Ngày, Tháng, Năm) nếu cần.

## Xử lý lỗi

- "Không có key của agent đó": agent chưa ghi số liệu nào. Chạy agent trước.

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Xem thống kê số liệu của agent](overview.md) — Vẽ biểu đồ số liệu mà agent ghi lại, bằng cách chọn key, đặt câu hỏi bằng lời hoặc chọn metrics định sẵn.
