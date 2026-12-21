---
title: "Tạo lịch trình chạy agent"
description: "Đặt agent tự chạy một lần vào thời điểm định trước hoặc lặp lại theo chu kỳ."
id: create
sidebar_label: "Tạo lịch trình chạy agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo lịch trình chạy agent

Đặt agent tự chạy một lần vào thời điểm định trước hoặc lặp lại theo chu kỳ.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Quy tắc lịch trình](../../reference/schedule/rules.md)**\
  Lịch trình cần tên, agent, múi giờ, và thời gian bắt đầu (một lần) hoặc khoảng cách/biểu thức Cron (định kỳ).

## Các bước

1. Trong Control Room, mở **Lịch trình** và nhấn **Tạo lịch trình**.

   ![Trang Lịch trình: bảng Tên, Agent, Trạng thái, Tần suất, thời gian chạy; nút Tạo lịch trình được đánh dấu](/static/img/ai-agent-platform/control-room/schedules.webp)
2. Nhập **Tên**, chọn **Agent** và **Múi giờ**.
3. Chọn **Loại tần suất**: **Một lần** (nhập **Thời gian bắt đầu**, tùy chọn **Thời gian kết thúc**) hoặc **Định kỳ** (chọn **Đơn vị khoảng cách** và **Giá trị khoảng cách**, hoặc nhập **Biểu thức Cron** với đơn vị ADVANCED).
4. Tùy chọn: nhập **Tham số đầu vào**, bật **Bật thử lại khi thất bại**, thêm **Thẻ**.
5. Nhấn **Tạo**.

## Xử lý lỗi

- Muốn tạm ngừng: chọn **Tạm dừng** ở dòng lịch trình; chọn **Tiếp tục** để chạy lại.

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

