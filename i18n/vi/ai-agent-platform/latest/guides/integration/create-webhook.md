---
title: "Tạo điểm cuối webhook"
description: "Tạo URL webhook để hệ thống bên ngoài gửi sự kiện vào nền tảng, kèm xác thực và cấu hình phản hồi."
id: create-webhook
sidebar_label: "Tạo điểm cuối webhook"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo điểm cuối webhook

Tạo URL webhook để hệ thống bên ngoài gửi sự kiện vào nền tảng, kèm xác thực và cấu hình phản hồi.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Quy tắc điểm cuối webhook](../../reference/integration/webhook.md)**\
  Đường dẫn webhook phải duy nhất; endpoint bị tắt hoặc origin không được phép sẽ từ chối yêu cầu.

## Các bước

1. Trong Control Room, mở **Điểm cuối Webhook** và nhấn **Tạo**.

   ![Trang Điểm cuối Webhook: bảng Tên, URL Webhook, Phương thức, Trạng thái, Mô tả; nút Làm mới và Tạo](/static/img/ai-agent-platform/control-room/webhooks.webp)
2. Ở **URL Webhook**, nhấn **Tạo mới** để sinh đường dẫn, rồi **Sao chép URL Webhook**.
3. Nhập **Tên** và **Mô tả**.
4. Ở **Cấu hình HTTP**, chọn **Phương thức HTTP** (POST hoặc PUT), **Thông tin xác thực** (hoặc **Không xác thực**), **Mã phản hồi**, **Dữ liệu phản hồi** và **Nguồn gốc được phép**.
5. Tùy chọn: điền **Xác minh Webhook** nếu hệ thống gửi cần xác minh endpoint.
6. Lưu. Dán URL webhook vào hệ thống bên ngoài.
7. Để thử, chọn **Kiểm tra** ở dòng webhook và xem **Luồng sự kiện Webhook**; xem lịch sử ở **Xem lịch sử**.

   ![Trang Lịch sử yêu cầu của một webhook: bảng Dữ liệu và Ngày tạo các yêu cầu đã nhận](/static/img/ai-agent-platform/control-room/webhook-history.webp)

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

