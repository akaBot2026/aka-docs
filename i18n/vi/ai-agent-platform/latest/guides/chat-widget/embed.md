---
title: "Nhúng chatbox vào website"
description: "Lấy mã nhúng của chatbox và dán vào phần head của website."
id: embed
sidebar_label: "Nhúng chatbox vào website"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Nhúng chatbox vào website

Lấy mã nhúng của chatbox và dán vào phần head của website.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Quy tắc chatbox](../../reference/chat-widget/rules.md)**\
  Chatbox cần tên và ít nhất một agent hội thoại, chỉ chạy trên origin được phép, và phải bật Kích hoạt mới hoạt động.

## Các bước

1. Trong Control Room, mở **Tích hợp chatbox** và mở chatbox để chỉnh sửa.
2. Ở tab cài đặt chung, nhấn **Sao chép mã nhúng**.

   ![Form chỉnh sửa chatbox: Chọn Agent, Origin được phép, Hiển thị, giới hạn, Kích hoạt; nút Sao chép mã nhúng được đánh dấu, cạnh nút Hủy và Cập nhật](/static/img/ai-agent-platform/control-room/chat-widget-embed.webp)
3. Dán thẻ script vào phần `<head>` của HTML website.
4. Cho phép website nhúng iframe của chatbox (Content Security Policy).
5. Tải lại website để thấy chatbox.

## Xử lý lỗi

- Chatbox không hiện: kiểm tra **Kích hoạt** đã bật và origin của website có trong **Origin được phép**.

## Hướng dẫn chuẩn bị

- [Tạo chatbox](create.md) — Tạo chatbox gắn với agent hội thoại, đặt origin được phép, chế độ hiển thị và giao diện.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

