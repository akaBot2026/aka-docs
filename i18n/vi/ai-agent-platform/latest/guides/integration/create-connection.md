---
title: "Tạo tài khoản liên kết"
description: "Liên kết một tài khoản cụ thể (ví dụ Google) dựa trên thông tin xác thực, và ủy quyền nếu là OAuth."
id: create-connection
sidebar_label: "Tạo tài khoản liên kết"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo tài khoản liên kết

Liên kết một tài khoản cụ thể (ví dụ Google) dựa trên thông tin xác thực, và ủy quyền nếu là OAuth.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Tài khoản liên kết** và nhấn **Tạo**.

   ![Trang Tài khoản liên kết: bảng Tên, Mô tả, Thông tin xác thực, Loại, Trạng thái; nút Làm mới và Tạo](/static/img/ai-agent-platform/control-room/connections.webp)
2. Trong hộp thoại **Tạo kết nối mới**, nhập **Tên**.
3. Chọn **Thông tin xác thực**. Nếu chưa có, nhấn **Tạo thông tin xác thực mới** để mở Studio trong tab mới ([tạo thông tin xác thực](../credential/create.md)).
4. Tùy chọn: nhập **Mô tả**.
5. Nhấn **Tạo**. Hệ thống báo "Tạo kết nối thành công".
6. Với tài khoản OAuth (ví dụ Google): nhấn biểu tượng con mắt ở dòng kết nối, rồi nhấn **Ủy quyền** và đăng nhập tài khoản. Xong thì nút hiện "Đã ủy quyền".

## Xử lý lỗi

- "Tên phải ít hơn 255 ký tự", "Mô tả phải ít hơn 500 ký tự", "Credential là bắt buộc": sửa trường tương ứng.
- "Không thể ủy quyền": thử lại; kiểm tra thông tin xác thực OAuth trong Studio.

## Kết quả

- [Đã liên kết và ủy quyền tài khoản Google Drive](../../troubleshooting/knowledge/google-drive-connected.md) — Có một Tài khoản liên kết dùng thông tin xác thực Google và đã được ủy quyền, để làm nguồn Google Drive.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Chọn thư mục Google Drive làm nguồn](../knowledge/source-google-drive.md) — Cấu hình nguồn Google Drive bằng một tài khoản Google đã liên kết và thư mục cần đồng bộ.
- [Đã liên kết và ủy quyền tài khoản Google Drive](../../troubleshooting/knowledge/google-drive-connected.md) — Có một Tài khoản liên kết dùng thông tin xác thực Google và đã được ủy quyền, để làm nguồn Google Drive.
