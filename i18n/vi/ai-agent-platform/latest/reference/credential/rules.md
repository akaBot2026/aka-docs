---
title: "Quy tắc thông tin xác thực"
description: "Tên credential phải duy nhất, loại không đổi được sau khi tạo, và credential do hệ thống quản lý chỉ xem được."
id: rules
sidebar_label: "Quy tắc thông tin xác thực"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc thông tin xác thực

Tên credential phải duy nhất, loại không đổi được sau khi tạo, và credential do hệ thống quản lý chỉ xem được.

**Mức độ yêu cầu:** Bắt buộc

- **Tên** và **Loại Credential** là bắt buộc. Thiếu thì form báo "Name is required" / "Type is required".
- Mã credential được tạo từ tên, nên tên phải duy nhất. Trùng tên thì báo lỗi
  "Credential with name … already exists".
- Khi chỉnh sửa, không đổi được **Loại Credential**.
- Credential có cột **Quản lý** = "Có" là do hệ thống quản lý: chỉ mở được ở chế độ **Xem Credential**, không sửa
  hay xóa được ("Managed credentials cannot be modified via API.").
- Xóa credential không thể hoàn tác.

## Được dùng trong các hướng dẫn

- [Tạo thông tin xác thực](../../guides/credential/create.md) — Tạo credential (ví dụ API key) trong Studio để hệ thống kết nối với dịch vụ bên ngoài.
