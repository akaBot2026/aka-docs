---
title: "Xem nhật ký kiểm toán"
description: "Lọc nhật ký kiểm toán theo loại thực thể, ngày và giờ, rồi xem chi tiết từng bản ghi."
id: view-audit-logs
sidebar_label: "Xem nhật ký kiểm toán"
sidebar_position: 10
displayed_sidebar: aiAgentPlatformSidebar
---

# Xem nhật ký kiểm toán

Lọc nhật ký kiểm toán theo loại thực thể, ngày và giờ, rồi xem chi tiết từng bản ghi.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Nhật ký kiểm toán**.
2. Chọn **Loại thực thể**, chọn ngày ở **Chọn thời gian**, và chọn **Giờ** nếu cần.
3. Nhấn **Bộ lọc**. Bảng hiện **Thời gian**, **Người dùng**, **Loại thực thể**, **Thực thể**, **Hành động** và **Nguồn**.

   ![Trang Nhật ký kiểm toán đã lọc theo loại thực thể User Agent và ngày: bảng Thời gian, Người dùng (agent), Loại thực thể, Thực thể (tên tác vụ), Hành động EXECUTED, Nguồn](/static/img/ai-agent-platform/control-room/audit-logs.webp)
4. Nhấn tên agent ở cột **Người dùng** để mở agent, hoặc tên tác vụ ở cột **Thực thể** để mở chi tiết tác vụ.
5. Nhấn biểu tượng con mắt để xem chi tiết và **Dữ liệu** JSON của bản ghi.

## Xử lý lỗi

- Bảng trống sau khi lọc: không có tác vụ nào chạy trong ngày hoặc giờ đó. Chọn ngày khác hoặc bỏ chọn giờ.

## Lưu ý

- **[Phạm vi của nhật ký kiểm toán](../../reference/monitor/audit-log-scope.md)**\
  Nhật ký kiểm toán hiện chỉ ghi các lần agent chạy tác vụ, và chỉ hiện dữ liệu sau khi chọn loại thực thể và ngày.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

