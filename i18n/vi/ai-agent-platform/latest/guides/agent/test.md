---
title: "Kiểm thử agent"
description: "Chạy thử agent ngay trong Studio và xem kết quả ở tab Debug trước khi triển khai."
id: test
sidebar_label: "Kiểm thử agent"
sidebar_position: 4
displayed_sidebar: aiAgentPlatformSidebar
---

# Kiểm thử agent

Chạy thử agent ngay trong Studio và xem kết quả ở tab Debug trước khi triển khai.

**Quyền cần có:** Lập trình viên

## Các bước

1. Trên trang **Thiết kế agent**, mở menu ⋮ cạnh nút **Lưu** và chọn **Kiểm thử agent**.
2. Agent hội thoại: chọn **Rào cản bảo vệ** và thêm **Tham số đầu vào** nếu cần, nhấn **Kiểm thử** rồi trò chuyện trong cửa sổ kiểm thử. Agent làm việc: nhập **Tham số đầu vào** (có sẵn tham số `content`; cần ít nhất một tham số) rồi nhấn **Kiểm thử**.

   ![Hộp thoại kiểm thử agent hội thoại: Rào cản bảo vệ, Tham số đầu vào với nút Thêm tham số; nút Hủy và Kiểm thử](/static/img/ai-agent-platform/studio/agent-test-dialog.webp)
3. Hệ thống báo "Bắt đầu kiểm thử" và mở tab **Debug** để xem từng bước agent chạy.
4. Khi xong, mở menu ⋮ và chọn **Dừng kiểm thử**. Muốn chạy lại, chọn **Kiểm thử lại agent**.

## Xử lý lỗi

- "Yêu cầu đầu vào": agent làm việc cần ít nhất một tham số đầu vào để chạy thử.

## Hướng dẫn chuẩn bị

- [Tạo agent mới](create.md) — Tạo một agent ở dạng bản nháp, chọn loại hội thoại hoặc làm việc, rồi mở trang thiết kế.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

