---
title: "Quy tắc nhóm hành động"
description: "Tên nhóm hành động phải duy nhất và không đổi được sau khi tạo; nhóm do hệ thống quản lý chỉ xem được."
id: group-rules
sidebar_label: "Quy tắc nhóm hành động"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc nhóm hành động

Tên nhóm hành động phải duy nhất và không đổi được sau khi tạo; nhóm do hệ thống quản lý chỉ xem được.

**Mức độ yêu cầu:** Bắt buộc

- **Tên Nhóm** và **Tên Hiển thị** là bắt buộc ("Tên nhóm là bắt buộc", "Tên hiển thị là bắt buộc").
- Tên nhóm nên chỉ gồm chữ thường, số và dấu gạch dưới (ví dụ `my_native_group`).
- Trùng tên nhóm: "ActionGroup with name … already exists in shared groups".
- "Không thể thay đổi tên nhóm khi chỉnh sửa".
- Nhóm do hệ thống quản lý không có nút cập nhật, xóa, thêm hay nhập action.
- Xóa nhóm hoặc xóa action không thể hoàn tác.

## Được dùng trong các hướng dẫn

- [Kết nối MCP server](../../guides/action/connect-mcp.md) — Thêm một MCP server làm nhóm hành động, kiểm tra kết nối và chọn các công cụ (action) cho agent dùng.
- [Tạo nhóm hành động Native](../../guides/action/create-native-group.md) — Tạo nhóm để chứa các action Native tự định nghĩa.
