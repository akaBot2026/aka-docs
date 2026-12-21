---
title: "Phân quyền truy cập agent"
description: "Cho phép người dùng, nhóm hoặc hệ thống bên ngoài (API key) dùng một agent đã triển khai."
id: grant-permission
sidebar_label: "Phân quyền truy cập agent"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Phân quyền truy cập agent

Cho phép người dùng, nhóm hoặc hệ thống bên ngoài (API key) dùng một agent đã triển khai.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Agent của tôi**, nhấn **Xem** ở dòng của agent và mở tab **Quyền hạn**.

   ![Tab Quyền hạn của agent đã triển khai: bảng Agent, Người dùng, Nhóm, Hệ thống bên ngoài, Quyền; nút Thêm](/static/img/ai-agent-platform/control-room/my-agent-permissions.webp)
2. Nhấn **Thêm**.
3. Trong hộp thoại **Thêm quyền**, chọn loại: **Người dùng**, **Nhóm**, hoặc **Hệ thống bên ngoài** (cho API key).
4. Chọn người dùng ở **Chọn người dùng** hoặc nhóm ở **Chọn nhóm**.
5. Nhấn **Thêm**. Hệ thống báo "Tạo thành công".

## Xử lý lỗi

- "Vui lòng chọn người dùng" / "Vui lòng chọn nhóm": chưa chọn đối tượng.
- Lưu ý: khi agent đã có ít nhất một quyền, những người không có trong danh sách sẽ không thấy agent nữa.

## Kết quả

- [Người dùng có quyền truy cập agent](../../troubleshooting/deploy/agent-accessible.md) — Người dùng được phép dùng agent, vì agent chưa giới hạn quyền hoặc người dùng (hay nhóm của họ) có trong tab Quyền hạn.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Tạo API key](../integration/create-api-key.md) — Tạo API key có phạm vi quyền cho hệ thống bên ngoài gọi API của nền tảng.
- [Người dùng có quyền truy cập agent](../../troubleshooting/deploy/agent-accessible.md) — Người dùng được phép dùng agent, vì agent chưa giới hạn quyền hoặc người dùng (hay nhóm của họ) có trong tab Quyền hạn.
