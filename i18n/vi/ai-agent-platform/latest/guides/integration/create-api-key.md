---
title: "Tạo API key"
description: "Tạo API key có phạm vi quyền cho hệ thống bên ngoài gọi API của nền tảng."
id: create-api-key
sidebar_label: "Tạo API key"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo API key

Tạo API key có phạm vi quyền cho hệ thống bên ngoài gọi API của nền tảng.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Quy tắc API key](../../reference/integration/api-key.md)**\
  API key chỉ hiển thị một lần khi tạo; cần ít nhất một phạm vi; thu hồi và xóa không thể hoàn tác.

## Các bước

1. Trong Control Room, mở **API Key** và nhấn **Tạo API Key**.

   ![Trang API Keys: bảng Tên hiển thị, ID Key, Phạm vi, Hết hạn lúc, Lần sử dụng cuối; nút Tạo API Key được đánh dấu](/static/img/ai-agent-platform/control-room/api-keys.webp)
2. Nhập **Tên hiển thị**.
3. Ở **Phạm vi**, chọn **Tài nguyên:** (ví dụ agent, task) và **Quyền:** (Đọc, Ghi hoặc Tất cả), rồi thêm. Lặp lại cho từng tài nguyên cần dùng.
4. Tùy chọn: chọn **Hết hạn lúc (Tùy chọn)**.
5. Nhấn **Tạo**.
6. Sao chép key hiển thị trong **API Key của bạn** và lưu ở nơi an toàn. Key không xem lại được.

## Xử lý lỗi

- Mất key: tạo key mới và **Thu hồi** key cũ.
- Hệ thống bên ngoài cần gọi một agent: [cấp quyền](../deploy/grant-permission.md) loại **Hệ thống bên ngoài**
  cho agent đó.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

