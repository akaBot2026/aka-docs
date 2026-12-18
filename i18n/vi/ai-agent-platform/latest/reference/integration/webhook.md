---
title: "Quy tắc điểm cuối webhook"
description: "Đường dẫn webhook phải duy nhất; endpoint bị tắt hoặc origin không được phép sẽ từ chối yêu cầu."
id: webhook
sidebar_label: "Quy tắc điểm cuối webhook"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc điểm cuối webhook

Đường dẫn webhook phải duy nhất; endpoint bị tắt hoặc origin không được phép sẽ từ chối yêu cầu.

**Mức độ yêu cầu:** Bắt buộc

- **Tên** bắt buộc, dưới 255 ký tự; **Mô tả** dưới 500 ký tự.
- Đường dẫn webhook bắt buộc và không trùng ("Webhook with path … already exists").
- **Phương thức HTTP** bắt buộc (POST hoặc PUT). **Mã phản hồi** từ 100 đến 599.
- Endpoint bị tắt từ chối yêu cầu ("Webhook is disabled").
- Yêu cầu từ origin ngoài **Nguồn gốc được phép** bị từ chối.

## Được dùng trong các hướng dẫn

- [Tạo điểm cuối webhook](../../guides/integration/create-webhook.md) — Tạo URL webhook để hệ thống bên ngoài gửi sự kiện vào nền tảng, kèm xác thực và cấu hình phản hồi.
