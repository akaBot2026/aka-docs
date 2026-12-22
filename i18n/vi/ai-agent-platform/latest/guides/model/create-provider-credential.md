---
title: "Tạo credential mới trong form nhà cung cấp"
description: "Nhập API key ngay khi tạo nhà cung cấp; hệ thống tạo credential mới và gắn vào nhà cung cấp."
id: create-provider-credential
sidebar_label: "Tạo credential mới trong form nhà cung cấp"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo credential mới trong form nhà cung cấp

Nhập API key ngay khi tạo nhà cung cấp; hệ thống tạo credential mới và gắn vào nhà cung cấp.

## Các bước

1. Ở mục **Credential**, chọn **Tạo Credential**.

   ![Hộp thoại Tạo Nhà Cung Cấp Mô Hình với lựa chọn Tạo Credential: các ô Tên, Khóa API, Đường dẫn cơ sở; nút Hủy và Tạo](/static/img/ai-agent-platform/studio/provider-credential-create.webp)
2. Nhập **Tên** cho credential và **Khóa API**.
3. Tùy chọn: nhập **Đường dẫn cơ sở** nếu nhà cung cấp dùng địa chỉ API riêng.

## Xử lý lỗi

- Credential chỉ được tạo khi có cả tên và khóa API. Bỏ trống một trong hai thì nhà cung cấp được tạo mà không có
  xác thực.

## Được dùng trong các hướng dẫn

- [Thêm nhà cung cấp mô hình AI](add-provider.md) — Tạo nhà cung cấp mô hình AI (ví dụ OpenAI) và gắn API key cho nó.
