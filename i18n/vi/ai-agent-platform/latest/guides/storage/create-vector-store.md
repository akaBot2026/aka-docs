---
title: "Tạo vector store"
description: "Tạo kho vector với cách phân tích, chia đoạn và mô hình embedding để lập chỉ mục nội dung."
id: create-vector-store
sidebar_label: "Tạo vector store"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo vector store

Tạo kho vector với cách phân tích, chia đoạn và mô hình embedding để lập chỉ mục nội dung.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Kho lưu trữ**, tab **Kho vector**, và nhấn **Tạo vector store**.

   ![Tab Kho vector của Kho lưu trữ: bảng Tên, Mô tả, Kiểu phân tích, Chia đoạn, Mô hình embedding; nút Tạo vector store được đánh dấu](/static/img/ai-agent-platform/control-room/vector-stores.webp)
2. Nhập **Tên** và **Mô tả** (không bắt buộc).

   ![Hộp thoại Tạo vector store: Tên, Mô tả, Kiểu phân tích, Loại chia, Kích thước đoạn 500, Độ chồng đoạn 50, Mô hình embedding, Số chiều 1536, Thời gian hết hạn; nút Đóng và Tạo vector store](/static/img/ai-agent-platform/control-room/vector-store-dialog.webp)
3. Chọn **Kiểu phân tích**: **Mặc định**, hoặc **Theo mô hình** rồi chọn mô hình đọc ảnh.
4. Nhập **Kích thước đoạn** (mặc định 500) và **Độ chồng đoạn** (mặc định 50).
5. Chọn **Mô hình embedding** và **Số chiều** (mặc định 1536).
6. Chọn **Thời gian hết hạn** và nhấn **Tạo vector store**. Thông báo "Tạo vector store thành công" hiện ra.

## Xử lý lỗi

- Danh sách **Mô hình embedding** trống: thêm một mô hình embedding trong Studio trước.

## Lưu ý

- **[Thời gian hết hạn của tệp và vector store](../../reference/storage/expiration.md)**\
  Tệp và vector store có thể tự hết hạn sau một số giờ hoặc ngày, tính từ lúc tạo hoặc từ lần hoạt động cuối.

## Điều kiện cần kiểm tra

- [Có mô hình embedding](../../troubleshooting/model/embedding-model-available.md) — Ít nhất một mô hình loại "Text embedding" tồn tại, để dùng cho kho kiến thức và kho vector.

## Kết quả

- [Có vector store](../../troubleshooting/storage/vector-store-exists.md) — Đã có ít nhất một vector store để thêm nội dung vào.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Lập chỉ mục nội dung trong vector store](overview.md) — Tạo vector store, thêm văn bản hoặc tệp, và thử tìm kiếm ngữ nghĩa trên nội dung đó.
- [Có vector store](../../troubleshooting/storage/vector-store-exists.md) — Đã có ít nhất một vector store để thêm nội dung vào.
