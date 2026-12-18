---
title: "Có mô hình embedding"
description: "Ít nhất một mô hình loại \"Text embedding\" tồn tại, để dùng cho kho kiến thức và kho vector."
id: embedding-model-available
sidebar_label: "Có mô hình embedding"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Có mô hình embedding

Ít nhất một mô hình loại "Text embedding" tồn tại, để dùng cho kho kiến thức và kho vector.

**Kiểm tra:** Trong Studio, mở Mô hình AI → Mô hình AI; có ít nhất một mô hình gắn nhãn loại "Text embedding".

Nếu chưa có, ô chọn mô hình ở bước Indexer của kho kiến thức trống, và khi lưu hệ thống báo "Vui lòng chọn mô hình
embedding cho bước Indexer".

## Cách khắc phục

- [Thêm mô hình AI cho nhà cung cấp](../../guides/model/add-model.md) — Khai báo một mô hình (ví dụ gpt-4o-mini hoặc mô hình embedding) thuộc một nhà cung cấp.

## Được dùng trong các hướng dẫn

- [Tạo kho kiến thức](../../guides/knowledge/create.md) — Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer).
- [Thêm mô hình AI cho nhà cung cấp](../../guides/model/add-model.md) — Khai báo một mô hình (ví dụ gpt-4o-mini hoặc mô hình embedding) thuộc một nhà cung cấp.
- [Tạo vector store](../../guides/storage/create-vector-store.md) — Tạo kho vector với cách phân tích, chia đoạn và mô hình embedding để lập chỉ mục nội dung.
