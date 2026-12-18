---
title: "Đồng bộ kho kiến thức"
description: "Lấy dữ liệu mới từ các nguồn hoặc xử lý lại toàn bộ tài liệu của kho kiến thức."
id: sync
sidebar_label: "Đồng bộ kho kiến thức"
sidebar_position: 7
displayed_sidebar: aiAgentPlatformSidebar
---

# Đồng bộ kho kiến thức

Lấy dữ liệu mới từ các nguồn hoặc xử lý lại toàn bộ tài liệu của kho kiến thức.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Yêu cầu pipeline kho kiến thức](../../reference/knowledge/pipeline.md)**\
  Pipeline phải có bước Indexer với mô hình embedding; không đổi pipeline hay đồng bộ mới khi đang có công việc xử lý.

## Các bước

1. Trong Control Room, mở **Kho kiến thức** và nhấn vào kho cần đồng bộ.
2. Nhấn **Đồng bộ** và chọn: **Đồng bộ tất cả nguồn**, **Đồng bộ nguồn cụ thể** (chọn nguồn), hoặc **Xử lý mới (Fresh Ingestion)** để xử lý lại từ đầu.
3. Theo dõi cột **Trạng thái** của tài liệu đến khi là "Đã đồng bộ".

## Xử lý lỗi

- Muốn dừng: nhấn **Hủy đồng bộ** và xác nhận. Mọi công việc đồng bộ đang chờ hoặc đang chạy sẽ bị hủy.

## Kết quả

- [Tài liệu trong kho kiến thức đã đồng bộ](../../troubleshooting/knowledge/documents-synced.md) — Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Thêm dữ liệu vào kho kiến thức](overview.md) — Nạp tài liệu vào kho kiến thức bằng tải tệp lên, Google Drive hoặc thu thập web, rồi đồng bộ.
- [Tải lên tài liệu vào kho kiến thức](upload-documents.md) — Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline.
- [Tài liệu trong kho kiến thức đã đồng bộ](../../troubleshooting/knowledge/documents-synced.md) — Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung.
