---
title: "Chọn thư mục Google Drive làm nguồn"
description: "Cấu hình nguồn Google Drive bằng một tài khoản Google đã liên kết và thư mục cần đồng bộ."
id: source-google-drive
sidebar_label: "Chọn thư mục Google Drive làm nguồn"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Chọn thư mục Google Drive làm nguồn

Cấu hình nguồn Google Drive bằng một tài khoản Google đã liên kết và thư mục cần đồng bộ.

## Các bước

1. Ở loại nguồn, chọn **Google Drive**.

   ![Hộp thoại Tạo nguồn với loại Google Drive: Tên, Tài khoản Google Drive, Thư mục Google Drive với nút Duyệt; nút Hủy và Tạo](/static/img/ai-agent-platform/control-room/knowledge-source-drive.webp)
2. Ở **Tài khoản Google Drive**, chọn tài khoản Google đã liên kết.
3. Ở **Thư mục Google Drive**, nhấn **Duyệt**. Trong cửa sổ Google Drive mở ra, chọn thư mục cần đồng bộ và xác nhận;
   đường dẫn thư mục hiện trong ô **Thư mục Google Drive**.

## Xử lý lỗi

- "Không tìm thấy tài khoản Google Drive…": chưa có tài khoản Google liên kết;
  [liên kết tài khoản](../integration/create-connection.md) trước.
- Nút **Duyệt** bị khóa: chưa chọn tài khoản ở **Tài khoản Google Drive**.
- "Tích hợp Google Drive chưa được cấu hình. Vui lòng liên hệ quản trị viên.": hệ thống chưa bật tích hợp Google Drive;
  liên hệ quản trị hệ thống.

## Điều kiện cần kiểm tra

- [Đã liên kết và ủy quyền tài khoản Google Drive](../../troubleshooting/knowledge/google-drive-connected.md) — Có một Tài khoản liên kết dùng thông tin xác thực Google và đã được ủy quyền, để làm nguồn Google Drive.

## Được dùng trong các hướng dẫn

- [Thêm nguồn dữ liệu cho kho kiến thức](add-source.md) — Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập.
