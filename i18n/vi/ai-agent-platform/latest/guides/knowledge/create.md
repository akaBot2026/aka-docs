---
title: "Tạo kho kiến thức"
description: "Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer)."
id: create
sidebar_label: "Tạo kho kiến thức"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo kho kiến thức

Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer).

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Yêu cầu pipeline kho kiến thức](../../reference/knowledge/pipeline.md)**\
  Pipeline phải có bước Indexer với mô hình embedding; không đổi pipeline hay đồng bộ mới khi đang có công việc xử lý.

## Các bước

1. Trong Control Room, mở **Kho kiến thức** và nhấn **Tạo kho kiến thức**.

   ![Trang Kho kiến thức: thẻ kho với trạng thái đồng bộ và nhãn; nút Tạo kho kiến thức được đánh dấu](/static/img/ai-agent-platform/control-room/knowledge-list.webp)
2. Ở bước **Thông tin cơ bản**, nhập **Tên**. Tùy chọn: **Nhãn**, **Mô tả**. Nhấn **Tiếp tục**.

   ![Bước Thông tin cơ bản khi tạo kho kiến thức: Tên, Nhãn, Mô tả, nút Hủy và Tiếp tục](/static/img/ai-agent-platform/control-room/knowledge-create.webp)
3. Ở bước **Pipeline**, giữ hoặc chỉnh các bước Parser, Chunker, Transformer; nhấn **Thêm bước** để thêm **Indexer** và chọn **Mô hình Embedding**. Nhấn **Tiếp tục**.

   ![Bước Pipeline của kho kiến thức: các bước Parser, Chunker, Indexer bên trái, cấu hình parser theo loại tệp bên phải, nút Hủy và Lưu](/static/img/ai-agent-platform/control-room/knowledge-pipeline.webp)
4. Ở bước **Xem lại**, kiểm tra thông tin và nhấn **Tạo**. Hệ thống báo "Đã tạo kho kiến thức" và mở trang chi tiết.

## Xử lý lỗi

- "Không tìm thấy mô hình embedding. Vui lòng cấu hình model providers trước.": [thêm mô hình embedding](../model/add-model.md).

## Điều kiện cần kiểm tra

- [Có mô hình embedding](../../troubleshooting/model/embedding-model-available.md) — Ít nhất một mô hình loại "Text embedding" tồn tại, để dùng cho kho kiến thức và kho vector.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Thêm nguồn dữ liệu cho kho kiến thức](add-source.md) — Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập.
- [Tải lên tài liệu vào kho kiến thức](upload-documents.md) — Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline.
