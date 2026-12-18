---
title: "Quy tắc API key"
description: "API key chỉ hiển thị một lần khi tạo; cần ít nhất một phạm vi; thu hồi và xóa không thể hoàn tác."
id: api-key
sidebar_label: "Quy tắc API key"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc API key

API key chỉ hiển thị một lần khi tạo; cần ít nhất một phạm vi; thu hồi và xóa không thể hoàn tác.

**Mức độ yêu cầu:** Bắt buộc

- "Quan trọng: Đây là lần duy nhất bạn có thể xem API key của mình." Sao chép và lưu key ngay.
- Cần ít nhất một **Phạm vi** ("At least one scope is required"). Phạm vi có dạng tài nguyên + quyền (Đọc, Ghi, Tất cả).
  Thêm trùng phạm vi: "Phạm vi này đã được thêm".
- **Tên hiển thị** tối đa 500 ký tự.
- **Thu hồi** vô hiệu hóa key ngay và không kích hoạt lại được. **Xóa** cũng thu hồi quyền truy cập ngay.

## Được dùng trong các hướng dẫn

- [Tạo API key](../../guides/integration/create-api-key.md) — Tạo API key có phạm vi quyền cho hệ thống bên ngoài gọi API của nền tảng.
