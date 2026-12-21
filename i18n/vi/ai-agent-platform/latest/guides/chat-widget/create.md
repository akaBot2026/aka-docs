---
title: "Tạo chatbox"
description: "Tạo chatbox gắn với agent hội thoại, đặt origin được phép, chế độ hiển thị và giao diện."
id: create
sidebar_label: "Tạo chatbox"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo chatbox

Tạo chatbox gắn với agent hội thoại, đặt origin được phép, chế độ hiển thị và giao diện.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Quy tắc chatbox](../../reference/chat-widget/rules.md)**\
  Chatbox cần tên và ít nhất một agent hội thoại, chỉ chạy trên origin được phép, và phải bật Kích hoạt mới hoạt động.

## Các bước

1. Trong Control Room, mở **Tích hợp chatbox** và nhấn **Tạo chatbox**.

   ![Trang Danh sách chatbox: bảng Tên, Mô tả, Agents, Loại, Kích hoạt; nút Tạo chatbox được đánh dấu](/static/img/ai-agent-platform/control-room/chat-widgets.webp)
2. Nhập **Tên** và **Mô tả**.

   ![Form Tạo chat widget, tab Tạo chatbox: Tên, Mô tả, Chọn Agent, Origin được phép, Hiển thị (Công khai hoặc Riêng tư), Kích hoạt; tab Tùy chỉnh giao diện](/static/img/ai-agent-platform/control-room/chat-widget-form.webp)
3. Ở **Chọn Agent**, chọn một hoặc nhiều agent hội thoại đã triển khai.
4. Nhập **Origin được phép**, ví dụ `https://example.com`.
5. Chọn **Hiển thị**: **Riêng tư** hoặc **Công khai** (nhập giới hạn nếu cần), và bật **Kích hoạt**.
6. Tùy chọn: mở tab **Tùy chỉnh giao diện** để đổi màu và kiểu chữ.
7. Nhấn **Tạo chatbox**. Hệ thống báo "Chatbox đã được tạo thành công!".

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Nhúng chatbox vào website](embed.md) — Lấy mã nhúng của chatbox và dán vào phần head của website.
