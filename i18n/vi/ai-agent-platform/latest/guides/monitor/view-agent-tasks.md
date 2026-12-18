---
title: "Xem hiệu suất và tác vụ của agent làm việc"
description: "Mở bảng điều khiển của agent làm việc để xem trạng thái, biểu đồ hiệu suất và danh sách tác vụ."
id: view-agent-tasks
sidebar_label: "Xem hiệu suất và tác vụ của agent làm việc"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Xem hiệu suất và tác vụ của agent làm việc

Mở bảng điều khiển của agent làm việc để xem trạng thái, biểu đồ hiệu suất và danh sách tác vụ.

**Quyền cần có:** Người dùng doanh nghiệp

## Các bước

1. Trong Workspace, ở nhóm **Agents** trên thanh bên, nhấn vào agent. Chấm màu cho biết trạng thái: xanh là đang chạy, vàng là đang chờ, xám là đã dừng, đỏ là thất bại.
2. Ở tab **Bảng điều khiển**, xem thông tin agent, biểu đồ **Hiệu suất tác vụ**, **Hiệu suất tác vụ thủ công** và **Công việc** trong 7 ngày qua.

   ![Bảng điều khiển của agent làm việc: thông tin agent, biểu đồ Hiệu suất tác vụ và Hiệu suất tác vụ thủ công; các tab Cần chú ý, Thất bại, Đang xử lý, Đã xử lý bên trái](/static/img/ai-agent-platform/work-room/agent-dashboard.webp)
3. Mở tab **Thất bại**, **Đang xử lý** hoặc **Đã xử lý** để xem danh sách tác vụ.
4. Nhấn vào một tác vụ để xem chi tiết: trạng thái, thời gian, **Dữ liệu đầu vào** và tiến độ từng bước.

   ![Hộp thoại chi tiết tác vụ trong Workspace: tên tác vụ, ID, Trạng thái Lỗi, Ngày tạo, Kết thúc lúc, mục Dữ liệu đầu vào; nút Chạy lại tác vụ được đánh dấu](/static/img/ai-agent-platform/work-room/task-detail.webp)

## Điều kiện cần kiểm tra

- [Người dùng có quyền truy cập agent](../../troubleshooting/deploy/agent-accessible.md) — Người dùng được phép dùng agent, vì agent chưa giới hạn quyền hoặc người dùng (hay nhóm của họ) có trong tab Quyền hạn.

## Tính năng sử dụng

- [Workspace](../access/features/work-room.md) — Ứng dụng Workspace để trò chuyện với agent, xử lý tác vụ thủ công và theo dõi agent. Dành cho vai trò Người dùng doanh nghiệp.

## Được dùng trong các hướng dẫn

- [Chạy lại tác vụ](rerun-task.md) — Tạo một tác vụ mới từ dữ liệu đầu vào của tác vụ cũ và chạy ngay.
