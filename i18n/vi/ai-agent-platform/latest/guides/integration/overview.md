---
title: "Tích hợp"
description: "Hướng dẫn về Tích hợp."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Tích hợp

Hướng dẫn về Tích hợp.

## Tạo API key cho hệ thống bên ngoài

Cấp API key có phạm vi quyền để ứng dụng khác gọi API của nền tảng.

**Khi nào sử dụng:**

- Một hệ thống khác cần gọi agent hoặc API của nền tảng
- Người dùng cần thu hồi hoặc thay một API key cũ

API key chỉ hiển thị một lần. Để hệ thống bên ngoài gọi một agent, agent đó cũng cần quyền loại Hệ thống bên ngoài.

- [Tạo API key](create-api-key.md) — Tạo API key có phạm vi quyền cho hệ thống bên ngoài gọi API của nền tảng.

## Nhận sự kiện từ hệ thống khác qua webhook

Tạo URL webhook để hệ thống bên ngoài gửi sự kiện, ví dụ để kích hoạt agent.

**Khi nào sử dụng:**

- Một hệ thống khác cần báo sự kiện cho nền tảng qua HTTP
- Agent hoặc workflow cần chạy khi có sự kiện từ bên ngoài

Điểm cuối webhook có thể được chọn làm tham số loại Điểm cuối Webhook khi triển khai agent.

- [Tạo điểm cuối webhook](create-webhook.md) — Tạo URL webhook để hệ thống bên ngoài gửi sự kiện vào nền tảng, kèm xác thực và cấu hình phản hồi.

## Liên kết tài khoản bên ngoài

Kết nối một tài khoản cụ thể (Google, Microsoft, Teams, Zalo…) để kho kiến thức, action và workflow dùng.

**Khi nào sử dụng:**

- Kho kiến thức cần đọc tài liệu từ Google Drive
- Workflow cần gửi tin qua Microsoft Teams hoặc Zalo
- Action MCP cần xác thực bằng một tài khoản đã liên kết

Tài khoản liên kết dựa trên một thông tin xác thực trong Studio. Tài khoản OAuth phải được ủy quyền sau khi tạo.

- [Tạo tài khoản liên kết](create-connection.md) — Liên kết một tài khoản cụ thể (ví dụ Google) dựa trên thông tin xác thực, và ủy quyền nếu là OAuth.
