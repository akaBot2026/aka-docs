---
title: "Tạo thông tin xác thực"
description: "Tạo credential (ví dụ API key) trong Studio để hệ thống kết nối với dịch vụ bên ngoài."
id: create
sidebar_label: "Tạo thông tin xác thực"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo thông tin xác thực

Tạo credential (ví dụ API key) trong Studio để hệ thống kết nối với dịch vụ bên ngoài.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc thông tin xác thực](../../reference/credential/rules.md)**\
  Tên credential phải duy nhất, loại không đổi được sau khi tạo, và credential do hệ thống quản lý chỉ xem được.

## Các bước

1. Trong Studio, mở **Thông tin xác thực** và nhấn **Thêm Credential**.

   ![Trang Thông tin xác thực: bảng Tên, Id, Loại Credential, Quản lý; nút Thêm Credential được đánh dấu](/static/img/ai-agent-platform/studio/credential-list.webp)
2. Trong hộp thoại **Tạo Credential**, chọn **Loại Credential**.

   ![Hộp thoại Tạo Credential: Loại Credential, Tên, nút Hủy và Tạo](/static/img/ai-agent-platform/studio/credential-dialog.webp)
3. Nhập **Tên** (ví dụ "OpenAI Production Key").
4. Điền các trường của loại credential đã chọn (ví dụ khóa API).
5. Nhấn **Tạo**. Hệ thống báo "Tạo credential thành công!".

## Xử lý lỗi

- Báo "Credential with name … already exists": đổi sang tên khác ([quy tắc](../../reference/credential/rules.md)).
- Muốn sửa: nhấn biểu tượng bút chì **Chỉnh sửa**, đổi thông tin rồi nhấn **Cập nhật**. Không đổi được loại.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Được dùng trong các hướng dẫn

- [Tạo tài khoản liên kết](../integration/create-connection.md) — Liên kết một tài khoản cụ thể (ví dụ Google) dựa trên thông tin xác thực, và ủy quyền nếu là OAuth.
