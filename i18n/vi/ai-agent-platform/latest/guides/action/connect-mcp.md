---
title: "Kết nối MCP server"
description: "Thêm một MCP server làm nhóm hành động, kiểm tra kết nối và chọn các công cụ (action) cho agent dùng."
id: connect-mcp
sidebar_label: "Kết nối MCP server"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Kết nối MCP server

Thêm một MCP server làm nhóm hành động, kiểm tra kết nối và chọn các công cụ (action) cho agent dùng.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc nhóm hành động](../../reference/action/group-rules.md)**\
  Tên nhóm hành động phải duy nhất và không đổi được sau khi tạo; nhóm do hệ thống quản lý chỉ xem được.

## Các bước

1. Trong Studio, mở **Hành động → MCP** và nhấn **Thêm MCP Server**.

   ![Trang Hành động → MCP: thẻ nhóm MCP; nút Thêm MCP Server được đánh dấu](/static/img/ai-agent-platform/studio/action-mcp.webp)
2. Nhập **Tên Nhóm**.

   ![Hộp thoại Thêm MCP Server: Tên Nhóm, Nguồn URL Máy chủ, MCP Server, Kiểu xác thực, nút Kết nối](/static/img/ai-agent-platform/studio/mcp-dialog.webp)
3. Ở **Nguồn URL Máy chủ**, chọn **Các MCP Server khả dụng** rồi chọn **MCP Server**, hoặc chọn **Nhập URL thủ công** rồi nhập **URL Máy chủ** (ví dụ `https://api.example.com/mcp`).
4. Chọn **Kiểu xác thực**: **Không xác thực**, **API Key** (nhập **Tên Header** và **Giá trị Header**), **Credential** hoặc **Kết nối Credential**. Nếu chọn MCP server có sẵn, kiểu xác thực được đặt tự động và không đổi được.
5. Nhấn **Kết nối** để tải danh sách action của server.
6. Mọi action được chọn sẵn. Bỏ chọn những action không cần (hoặc nhấn **Bỏ chọn tất cả**), rồi nhấn **Thêm \{n\} action**. Hệ thống báo "Thêm nhóm MCP thành công!".

## Xử lý lỗi

- "Kết nối MCP server thất bại": kiểm tra URL và kiểu xác thực, rồi nhấn **Kết nối** lại.
- Muốn kiểm tra kết nối của nhóm đã thêm: mở nhóm để chỉnh sửa và nhấn **Kiểm tra**.
- Muốn tải lại danh sách công cụ sau này: mở nhóm để chỉnh sửa và nhấn **Tải lại**.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

