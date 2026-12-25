---
title: "Thêm nguồn dữ liệu cho kho kiến thức"
description: "Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập."
id: add-source
sidebar_label: "Thêm nguồn dữ liệu cho kho kiến thức"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Thêm nguồn dữ liệu cho kho kiến thức

Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Kho kiến thức**, nhấn vào kho cần thêm nguồn.
2. Chọn **Quản lý nguồn**, rồi nhấn **Tạo**.

   ![Trang Quản lý nguồn của kho kiến thức: bảng Nguồn dữ liệu với Loại và Trạng thái; nút Tạo được đánh dấu](/static/img/ai-agent-platform/control-room/knowledge-sources.webp)
3. Nhập **Tên** cho nguồn.
4. Dữ liệu nằm ở đâu? (xem **Chọn phương thức** bên dưới)
5. Nhấn **Tạo**. Hệ thống báo "Tạo nguồn kiến thức thành công".
6. Quay lại trang chi tiết và nhấn **Đồng bộ** để lấy dữ liệu từ nguồn mới.

## Xử lý lỗi

- Tài liệu từ máy tính không cần tạo nguồn: dùng [Tải lên tài liệu](upload-documents.md).

## Chọn phương thức

### Dữ liệu nằm ở đâu?

- [Chọn thư mục Google Drive làm nguồn](source-google-drive.md): Tài liệu nằm trong một thư mục Google Drive
- [Thu thập trang web làm nguồn](source-web-crawl.md): Nội dung nằm trên các trang web

## Hướng dẫn chuẩn bị

- [Tạo kho kiến thức](create.md) — Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer).

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Các phương thức khả dụng

- [Chọn thư mục Google Drive làm nguồn](source-google-drive.md) — Cấu hình nguồn Google Drive bằng một tài khoản Google đã liên kết và thư mục cần đồng bộ.
- [Thu thập trang web làm nguồn](source-web-crawl.md) — Cấu hình nguồn thu thập web bằng danh sách URL và số trang tối đa.

## Được dùng trong các hướng dẫn

- [Thêm dữ liệu vào kho kiến thức](overview.md) — Nạp tài liệu vào kho kiến thức bằng tải tệp lên, Google Drive hoặc thu thập web, rồi đồng bộ.
