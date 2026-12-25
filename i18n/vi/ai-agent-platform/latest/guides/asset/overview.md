---
title: "Asset"
description: "Hướng dẫn về Asset."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Asset

Hướng dẫn về Asset.

## Quản lý giá trị dùng chung cho agent (Asset)

Tạo, sửa hoặc xóa asset, là các giá trị như hạn mức, email, token mà agent và workflow đọc khi chạy.

**Khi nào sử dụng:**

- Nhiều agent cần cùng một giá trị cấu hình, ví dụ hạn mức duyệt hoặc email nhận thông báo
- Cần lưu token hoặc mật khẩu mà không ghi thẳng vào workflow
- Cần đổi một giá trị cấu hình mà không sửa và xuất bản lại agent

Asset có năm loại: String, Number, Boolean, Secret và Object (JSON).

- [Tạo Asset](create.md) — Lưu một giá trị dùng chung (chuỗi, số, đúng/sai, bí mật, JSON) để agent và workflow đọc khi chạy.
- [Sửa giá trị Asset](edit.md) — Đổi mô tả, nhãn hoặc giá trị của một asset có sẵn.
- [Xóa Asset](delete.md) — Xóa một asset không còn dùng, sau khi chắc chắn không agent hay workflow nào cần nó.
