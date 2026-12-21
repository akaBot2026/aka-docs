---
title: "Quy tắc Asset"
description: "Asset tạo trên giao diện luôn có phạm vi toàn cục; tên và loại không đổi được sau khi tạo."
id: rules
sidebar_label: "Quy tắc Asset"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc Asset

Asset tạo trên giao diện luôn có phạm vi toàn cục; tên và loại không đổi được sau khi tạo.

**Mức độ yêu cầu:** Bắt buộc

- **Tên** bắt buộc, từ 1 đến 255 ký tự. **Giá trị** bắt buộc. Nút **Tạo** bị khóa khi biểu mẫu chưa hợp lệ.
- **Loại** là một trong String, Number, Boolean, Secret, Object. Ô **Giá trị** đổi theo loại: Boolean chọn
  **Đúng**/**Sai**, Secret là ô mật khẩu, Object là trình soạn JSON.
- Hộp thoại tạo không có trường phạm vi: asset mới luôn có phạm vi toàn cục, mọi agent đều dùng được. Bộ lọc
  **Phạm vi:** trên danh sách chỉ dùng để xem asset theo agent.
- Khi chỉnh sửa, **Tên** và **Loại** bị khóa. Muốn đổi, xóa asset rồi tạo lại.
- Giá trị Secret hiện dạng `••••••••` trong danh sách.

## Được dùng trong các hướng dẫn

- [Tạo Asset](../../guides/asset/create.md) — Lưu một giá trị dùng chung (chuỗi, số, đúng/sai, bí mật, JSON) để agent và workflow đọc khi chạy.
- [Sửa giá trị Asset](../../guides/asset/edit.md) — Đổi mô tả, nhãn hoặc giá trị của một asset có sẵn.
