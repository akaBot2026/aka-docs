---
title: "Tạo Asset"
description: "Lưu một giá trị dùng chung (chuỗi, số, đúng/sai, bí mật, JSON) để agent và workflow đọc khi chạy."
id: create
sidebar_label: "Tạo Asset"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo Asset

Lưu một giá trị dùng chung (chuỗi, số, đúng/sai, bí mật, JSON) để agent và workflow đọc khi chạy.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Quy tắc Asset](../../reference/asset/rules.md)**\
  Asset tạo trên giao diện luôn có phạm vi toàn cục; tên và loại không đổi được sau khi tạo.

## Các bước

1. Trong Control Room, mở **Asset** và nhấn **Tạo Asset**.

   ![Trang Assets: bảng Tên, Mô tả, Giá trị (giá trị Secret bị ẩn), Nhãn, Loại; bộ lọc Phạm vi và Loại; nút Tạo Asset được đánh dấu](/static/img/ai-agent-platform/control-room/asset.webp)
2. Ở hộp thoại **Tạo một Asset**, nhập **Tên** và **Mô tả**, chọn **Nhãn** nếu cần.

   ![Hộp thoại Tạo một Asset: Tên, Mô tả, Nhãn, Loại (String), Giá trị; nút Hủy và Tạo](/static/img/ai-agent-platform/control-room/asset-dialog.webp)
3. Chọn **Loại** và nhập **Giá trị**.
4. Nhấn **Tạo**. Thông báo "Asset đã được lưu thành công" hiện ra.

## Xử lý lỗi

- "Không thể lưu asset": nhấn **Thử lại**. Kiểm tra tên chưa trùng với asset khác.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Quản lý giá trị dùng chung cho agent (Asset)](overview.md) — Tạo, sửa hoặc xóa asset, là các giá trị như hạn mức, email, token mà agent và workflow đọc khi chạy.
