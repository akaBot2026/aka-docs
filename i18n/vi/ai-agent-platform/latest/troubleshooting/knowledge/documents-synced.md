---
title: "Tài liệu trong kho kiến thức đã đồng bộ"
description: "Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung."
id: documents-synced
sidebar_label: "Tài liệu trong kho kiến thức đã đồng bộ"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tài liệu trong kho kiến thức đã đồng bộ

Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung.

**Kiểm tra:** Trong Control Room, mở Kho kiến thức → kho cần kiểm tra; trong bảng tài liệu, cột Trạng thái là "Đã đồng bộ".

"Đang chờ" và "Đang xử lý" nghĩa là pipeline chưa xong. "Thất bại" nghĩa là tài liệu cần đồng bộ lại.
"INVALID" nghĩa là không thu thập được trang web (nguồn Web); xem lỗi, sửa nguồn rồi đồng bộ lại.

## Cách khắc phục

- [Tải lên tài liệu vào kho kiến thức](../../guides/knowledge/upload-documents.md) — Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline.
- [Đồng bộ kho kiến thức](../../guides/knowledge/sync.md) — Lấy dữ liệu mới từ các nguồn hoặc xử lý lại toàn bộ tài liệu của kho kiến thức.

## Được dùng trong các hướng dẫn

- [Chọn kho kiến thức cho agent đã triển khai](../../guides/knowledge/attach-to-agent.md) — Gán kho kiến thức vào tham số Cơ sở tri thức của agent, khi triển khai hoặc trong tab Cấu hình.
- [Đồng bộ kho kiến thức](../../guides/knowledge/sync.md) — Lấy dữ liệu mới từ các nguồn hoặc xử lý lại toàn bộ tài liệu của kho kiến thức.
- [Kiểm tra câu trả lời của kho kiến thức](../../guides/knowledge/test.md) — Đặt câu hỏi thử cho kho kiến thức và xem câu trả lời cùng nội dung tìm được.
- [Tải lên tài liệu vào kho kiến thức](../../guides/knowledge/upload-documents.md) — Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline.
