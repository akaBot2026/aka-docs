---
title: "Xóa Asset"
description: "Xóa một asset không còn dùng, sau khi chắc chắn không agent hay workflow nào cần nó."
id: delete
sidebar_label: "Xóa Asset"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Xóa Asset

Xóa một asset không còn dùng, sau khi chắc chắn không agent hay workflow nào cần nó.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Asset** và nhấn biểu tượng thùng rác ở dòng của asset.
2. Đọc cảnh báo "Xóa asset này có thể ảnh hưởng tới các agent hoặc workflow đang chạy."

   ![Hộp thoại xác nhận Xóa Asset: cảnh báo ảnh hưởng agent hoặc workflow, tên asset cần xóa; nút Hủy và Xóa](/static/img/ai-agent-platform/control-room/asset-delete-dialog.webp)

3. Nhấn **Xóa**. Thông báo "Xóa asset thành công!" hiện ra.

## Notes

- Xóa là xóa hẳn, không hoàn tác được, và hệ thống không kiểm tra asset có đang được dùng hay không.

## Xử lý lỗi

- "Xóa asset thất bại": tải lại trang và thử lại.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Quản lý giá trị dùng chung cho agent (Asset)](overview.md) — Tạo, sửa hoặc xóa asset, là các giá trị như hạn mức, email, token mà agent và workflow đọc khi chạy.
