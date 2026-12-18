---
title: "Tạo công việc mới cho agent làm việc"
description: "Chạy agent làm việc một lần với dữ liệu đầu vào nhập tay từ Control Room."
id: create-task
sidebar_label: "Tạo công việc mới cho agent làm việc"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo công việc mới cho agent làm việc

Chạy agent làm việc một lần với dữ liệu đầu vào nhập tay từ Control Room.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Agent của tôi**, nhấn **Xem** ở dòng của agent và mở tab **Danh sách công việc**.

   ![Tab Danh sách công việc của agent đã triển khai: bảng công việc với trạng thái và thời gian; nút Công việc mới được đánh dấu](/static/img/ai-agent-platform/control-room/my-agent-tasks.webp)
2. Nhấn **Công việc mới**.
3. Trong hộp thoại **Tạo công việc mới**, điền **Dữ liệu đầu vào** dưới dạng các cặp tham số:
   - Mỗi dòng gồm một **Key** và một giá trị. Nhấn biểu tượng bên phải ô Key để chọn kiểu giá trị (String, Number, Boolean, Object, Array).
   - Nhấn **Thêm tham số** để thêm dòng, nhấn biểu tượng thùng rác để xóa dòng.
   - Nếu agent hoặc workflow đã khai báo tham số đầu vào, các dòng đó được điền sẵn; chỉ cần nhập giá trị.
4. Nhấn **Tạo công việc**. Công việc bắt đầu chạy ngay và trang chi tiết công việc được mở.
5. Trên trang chi tiết, theo dõi các bước đã chạy. Có thể **Khởi động lại công việc** hoặc **Dừng công việc**.

   ![Trang chi tiết công việc: tên và trạng thái công việc, các bước workflow đã chạy trên canvas, nút Restart](/static/img/ai-agent-platform/control-room/task-detail.webp)

## Xử lý lỗi

- Giá trị kiểu Object hoặc Array phải là JSON hợp lệ.
- "Failed to create task": kiểm tra lại các tham số đầu vào rồi thử lại.
- "You don't have permission to access this agent": cần [quyền truy cập agent](../../troubleshooting/deploy/agent-accessible.md).

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

