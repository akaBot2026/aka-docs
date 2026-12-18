---
title: "Kiểm thử workflow"
description: "Chạy thử workflow trong Studio với tham số đầu vào và xem kết quả ở tab Gỡ lỗi."
id: test
sidebar_label: "Kiểm thử workflow"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Kiểm thử workflow

Chạy thử workflow trong Studio với tham số đầu vào và xem kết quả ở tab Gỡ lỗi.

**Quyền cần có:** Lập trình viên

## Các bước

1. Trong **Trình xây dựng Workflow**, mở menu ⋮ cạnh **Lưu Workflow** và chọn **Kiểm thử Workflow**.

   ![Trình xây dựng Workflow với menu ⋮ cạnh nút Lưu Workflow đang mở: Xuất JSON, Kiểm thử Workflow](/static/img/ai-agent-platform/studio/workflow-more-menu.webp)
2. Nhập **Tham số đầu vào**. Với workflow hội thoại, có thể chọn **Rào cản bảo vệ**.

   ![Hộp thoại kiểm thử workflow: mục Tham số đầu vào với nút Thêm tham số, nút Hủy và Kiểm thử](/static/img/ai-agent-platform/studio/workflow-test-dialog.webp)
3. Nhấn **Kiểm thử** và xem kết quả ở tab **Gỡ lỗi**.
4. Khi xong, chọn **Dừng kiểm thử** trong menu ⋮.

## Xử lý lỗi

- Workflow làm việc không chạy khi kiểm thử: worker phải có biến môi trường TASK_DOMAIN khớp với giá trị hiển thị
  trong hộp thoại kiểm thử.

## Hướng dẫn chuẩn bị

- [Tạo workflow](create.md) — Tạo workflow mới từ đầu hoặc nhập từ tệp JSON, rồi mở trình xây dựng workflow.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

