---
title: "Kiểm tra tìm kiếm trong vector store"
description: "Đặt câu hỏi để xem vector store trả về đoạn nội dung nào."
id: test-vector-store
sidebar_label: "Kiểm tra tìm kiếm trong vector store"
sidebar_position: 7
displayed_sidebar: aiAgentPlatformSidebar
---

# Kiểm tra tìm kiếm trong vector store

Đặt câu hỏi để xem vector store trả về đoạn nội dung nào.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Kho lưu trữ**, tab **Kho vector**, và nhấn tên vector store.
2. Mở menu cạnh nút **Thêm** và chọn **Kiểm tra**.
3. Ở hộp thoại **Kiểm tra kho kiến thức**, nhập câu hỏi và nhấn Enter. Các đoạn khớp nhất hiện thành câu trả lời.

   ![Hộp thoại Kiểm tra kho kiến thức: câu hỏi về chính sách đổi trả và đoạn nội dung khớp được trả về; ô nhập tin nhắn, nút gửi và nút xóa](/static/img/ai-agent-platform/control-room/vector-test.webp)

## Xử lý lỗi

- "Không nhận được phản hồi": không có đoạn đủ gần. Thêm nội dung hoặc đặt câu hỏi khác.

## Điều kiện cần kiểm tra

- [Vector item đã xử lý xong](../../troubleshooting/storage/vector-items-ready.md) — Các item trong vector store đã qua chia đoạn và nhúng, ở trạng thái Hoàn tất.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Lập chỉ mục nội dung trong vector store](overview.md) — Tạo vector store, thêm văn bản hoặc tệp, và thử tìm kiếm ngữ nghĩa trên nội dung đó.
