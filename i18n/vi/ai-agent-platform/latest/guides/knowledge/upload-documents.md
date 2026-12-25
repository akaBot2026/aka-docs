---
title: "Tải lên tài liệu vào kho kiến thức"
description: "Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline."
id: upload-documents
sidebar_label: "Tải lên tài liệu vào kho kiến thức"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Tải lên tài liệu vào kho kiến thức

Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Định dạng và dung lượng tệp tải lên kho kiến thức](../../reference/knowledge/upload-files.md)**\
  Chỉ nhận các định dạng tài liệu và ảnh được hỗ trợ; tối đa 50 MB mỗi tài liệu và 3,75 MB mỗi ảnh.

## Các bước

1. Trong Control Room, mở **Kho kiến thức** và nhấn vào kho cần thêm tài liệu.
2. Trên trang chi tiết, nhấn **Tải lên**.

   ![Trang chi tiết kho kiến thức: bảng Tài liệu với Kích thước, Trạng thái, Loại nguồn, Đồng bộ cuối; nút Đồng bộ và nút Tải lên được đánh dấu](/static/img/ai-agent-platform/control-room/knowledge-detail.webp)
3. Chọn một hoặc nhiều tệp và nhấn **Tải lên**. Hệ thống báo "Đã tải lên tài liệu và bắt đầu xử lý".
4. Theo dõi cột **Trạng thái** của tài liệu đến khi là "Đã đồng bộ".

## Xử lý lỗi

- Tài liệu "Thất bại": nhấn **Đồng bộ** để xử lý lại ([đồng bộ](sync.md)).

## Hướng dẫn chuẩn bị

- [Tạo kho kiến thức](create.md) — Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer).

## Kết quả

- [Tài liệu trong kho kiến thức đã đồng bộ](../../troubleshooting/knowledge/documents-synced.md) — Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Thêm dữ liệu vào kho kiến thức](overview.md) — Nạp tài liệu vào kho kiến thức bằng tải tệp lên, Google Drive hoặc thu thập web, rồi đồng bộ.
- [Thêm nguồn dữ liệu cho kho kiến thức](add-source.md) — Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập.
- [Tài liệu trong kho kiến thức đã đồng bộ](../../troubleshooting/knowledge/documents-synced.md) — Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung.
