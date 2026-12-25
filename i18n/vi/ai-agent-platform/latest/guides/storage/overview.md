---
title: "Kho lưu trữ"
description: "Hướng dẫn về Kho lưu trữ."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Kho lưu trữ

Hướng dẫn về Kho lưu trữ.

## Quản lý tệp trong Kho lưu trữ

Tải tệp lên, tìm và tải xuống tệp mà người dùng hoặc agent đã tạo, và xóa tệp không cần.

**Khi nào sử dụng:**

- Cần tìm tệp mà agent đã nhận hoặc tạo ra, ví dụ hóa đơn từ email
- Cần dọn tệp cũ hoặc đặt tệp tự hết hạn

Mỗi tệp ghi lại **Người tải lên** và **Người xử lý**, là một người dùng, một agent hoặc một kho kiến thức.

- [Tải tệp lên Kho lưu trữ](upload-file.md) — Tải một tệp lên Kho lưu trữ và đặt thời gian hết hạn cho tệp.
- [Tìm, xem và tải xuống tệp](find-file.md) — Lọc tệp theo người tải lên hoặc người xử lý, xem chi tiết và tải tệp xuống.
- [Xóa tệp khỏi Kho lưu trữ](delete-files.md) — Xóa một tệp hoặc nhiều tệp đã chọn khỏi Kho lưu trữ.

## Lập chỉ mục nội dung trong vector store

Tạo vector store, thêm văn bản hoặc tệp, và thử tìm kiếm ngữ nghĩa trên nội dung đó.

**Khi nào sử dụng:**

- Cần một chỉ mục vector riêng, tạm thời hoặc có hạn dùng, ngoài kho kiến thức
- Cần kiểm tra nội dung đã nhúng trả về đúng đoạn khi tìm kiếm

Muốn agent trả lời từ tài liệu doanh nghiệp, thường dùng [kho kiến thức](../knowledge/create.md).

- [Tạo vector store](create-vector-store.md) — Tạo kho vector với cách phân tích, chia đoạn và mô hình embedding để lập chỉ mục nội dung.
- [Thêm nội dung vào vector store](add-vector-item.md) — Thêm một đoạn văn bản hoặc một tệp vào vector store để lập chỉ mục.
- [Kiểm tra tìm kiếm trong vector store](test-vector-store.md) — Đặt câu hỏi để xem vector store trả về đoạn nội dung nào.
