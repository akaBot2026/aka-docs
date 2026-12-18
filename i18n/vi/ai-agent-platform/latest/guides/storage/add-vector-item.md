---
title: "Thêm nội dung vào vector store"
description: "Thêm một đoạn văn bản hoặc một tệp vào vector store để lập chỉ mục."
id: add-vector-item
sidebar_label: "Thêm nội dung vào vector store"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Thêm nội dung vào vector store

Thêm một đoạn văn bản hoặc một tệp vào vector store để lập chỉ mục.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Kho lưu trữ**, tab **Kho vector**, và nhấn tên vector store.
2. Nhấn **Thêm**.

   ![Danh sách item của vector store: bảng Nguồn, Trạng thái (Hoàn tất, Trích xuất thất bại), Ngày tạo, Lỗi; nút Thêm được đánh dấu](/static/img/ai-agent-platform/control-room/storage-vector.webp)
3. Ở hộp thoại **Thêm Vector Item**, chọn **Nguồn**. Với **Nội dung**, nhập văn bản, hoặc tải một tệp văn bản (.txt, .md, .json, .csv…) để điền nội dung. Với **Tệp**, chọn một tệp bất kỳ.

   ![Hộp thoại Thêm Vector Item: Nguồn (Nội dung hoặc Tệp) đang chọn Nội dung, vùng Tải lên tệp văn bản, ô Nội dung, nút Hủy và Lưu](/static/img/ai-agent-platform/control-room/vector-item-dialog.webp)
4. Nhấn **Lưu**. Thông báo "Đã tạo vector item thành công." hiện ra.
5. Đợi cột **Trạng thái** chuyển sang "Hoàn tất".

## Xử lý lỗi

- "Vui lòng nhập nội dung trước khi tiếp tục." hoặc "Vui lòng chọn tệp trước khi tiếp tục.": điền nguồn đã chọn.
- Trạng thái thất bại: đọc cột **Lỗi**, sửa tệp rồi thêm lại.

## Điều kiện cần kiểm tra

- [Có vector store](../../troubleshooting/storage/vector-store-exists.md) — Đã có ít nhất một vector store để thêm nội dung vào.

## Kết quả

- [Vector item đã xử lý xong](../../troubleshooting/storage/vector-items-ready.md) — Các item trong vector store đã qua chia đoạn và nhúng, ở trạng thái Hoàn tất.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Lập chỉ mục nội dung trong vector store](overview.md) — Tạo vector store, thêm văn bản hoặc tệp, và thử tìm kiếm ngữ nghĩa trên nội dung đó.
- [Vector item đã xử lý xong](../../troubleshooting/storage/vector-items-ready.md) — Các item trong vector store đã qua chia đoạn và nhúng, ở trạng thái Hoàn tất.
