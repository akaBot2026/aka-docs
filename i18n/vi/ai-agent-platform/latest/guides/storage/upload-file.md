---
title: "Tải tệp lên Kho lưu trữ"
description: "Tải một tệp lên Kho lưu trữ và đặt thời gian hết hạn cho tệp."
id: upload-file
sidebar_label: "Tải tệp lên Kho lưu trữ"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tải tệp lên Kho lưu trữ

Tải một tệp lên Kho lưu trữ và đặt thời gian hết hạn cho tệp.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Kho lưu trữ**. Ở tab **Tệp tin**, nhấn **Tải lên**.

   ![Trang Kho lưu trữ, tab Tệp tin: bảng tệp với Người tải lên, Người xử lý, Ngày tạo, Hết hạn lúc; nút Tải lên được đánh dấu](/static/img/ai-agent-platform/control-room/storage.webp)
2. Ở hộp thoại **Tải tệp lên**, chọn hoặc kéo thả một tệp vào khung. Mỗi lượt tải một tệp.

   ![Hộp thoại Tải tệp lên: khung chọn hoặc kéo thả tệp, Thời gian hết hạn với Không hết hạn, Hết hạn sau khi tạo, Hết hạn sau lần hoạt động cuối; nút Hủy và Tải lên](/static/img/ai-agent-platform/control-room/storage-upload.webp)
3. Chọn **Thời gian hết hạn**. Nếu chọn hết hạn, nhập số và chọn **Giờ** hoặc **Ngày**.
4. Nhấn **Tải lên**. Thông báo "Tải tệp lên thành công" hiện ra.

## Xử lý lỗi

- "Vui lòng chọn tệp cần tải lên": chọn tệp trước khi nhấn **Tải lên**.
- "Tải tệp lên thất bại": kiểm tra kết nối mạng và thử lại.

## Lưu ý

- **[Thời gian hết hạn của tệp và vector store](../../reference/storage/expiration.md)**\
  Tệp và vector store có thể tự hết hạn sau một số giờ hoặc ngày, tính từ lúc tạo hoặc từ lần hoạt động cuối.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Quản lý tệp trong Kho lưu trữ](overview.md) — Tải tệp lên, tìm và tải xuống tệp mà người dùng hoặc agent đã tạo, và xóa tệp không cần.
