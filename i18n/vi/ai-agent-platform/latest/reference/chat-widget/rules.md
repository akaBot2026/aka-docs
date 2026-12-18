---
title: "Quy tắc chatbox"
description: "Chatbox cần tên và ít nhất một agent hội thoại, chỉ chạy trên origin được phép, và phải bật Kích hoạt mới hoạt động."
id: rules
sidebar_label: "Quy tắc chatbox"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc chatbox

Chatbox cần tên và ít nhất một agent hội thoại, chỉ chạy trên origin được phép, và phải bật Kích hoạt mới hoạt động.

**Mức độ yêu cầu:** Bắt buộc

- **Tên** bắt buộc ("Name is required"); **Chọn Agent** cần ít nhất một agent ("At least one agent must be selected").
- Chỉ chọn agent hội thoại. Agent làm việc không dùng cho chatbox.
- **Origin được phép**: chỉ website có origin trong danh sách mới nhúng được chatbox. Dùng `*` cho subdomain, ví dụ
  `https://*.example.com`.
- Chatbox mới mặc định **Riêng tư** và chưa kích hoạt; bật **Kích hoạt** để dùng.
- **Công khai** cho phép đặt giới hạn: **Giới hạn hằng ngày**, **Tức thời**, **Tốc độ nạp lại** (số nguyên ≥ 0).
- Website phải cho phép nhúng iframe của chatbox (cấu hình Content Security Policy).

## Được dùng trong các hướng dẫn

- [Tạo chatbox](../../guides/chat-widget/create.md) — Tạo chatbox gắn với agent hội thoại, đặt origin được phép, chế độ hiển thị và giao diện.
- [Nhúng chatbox vào website](../../guides/chat-widget/embed.md) — Lấy mã nhúng của chatbox và dán vào phần head của website.
