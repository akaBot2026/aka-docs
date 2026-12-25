---
title: "Thêm tham số Cơ sở tri thức cho agent"
description: "Trong Studio, khai báo tham số loại Cơ sở tri thức để người triển khai chọn kho kiến thức cho agent."
id: add-parameter
sidebar_label: "Thêm tham số Cơ sở tri thức cho agent"
sidebar_position: 9
displayed_sidebar: aiAgentPlatformSidebar
---

# Thêm tham số Cơ sở tri thức cho agent

Trong Studio, khai báo tham số loại Cơ sở tri thức để người triển khai chọn kho kiến thức cho agent.

**Quyền cần có:** Lập trình viên

## Các bước

1. Trong Studio, mở **Xây dựng agents**, nhấn vào agent và mở tab **Thiết kế**.
2. Ở mục **Cấu hình**, nhấn **Thêm mục**.

   ![Hộp thoại Cấu hình của agent: danh sách mục cấu hình (ví dụ knowledge_base với kho Chính sách bán hàng) và nút Thêm mục được đánh dấu](/static/img/ai-agent-platform/studio/agent-config-dialog.webp)
3. Trong hộp thoại **Thêm mục**, nhập **Tên** và **Tên hiển thị**, chọn **Loại** là **Cơ sở tri thức**, và bật **Bắt buộc** nếu cần.

   ![Form thêm mục trong hộp thoại Cấu hình: Loại Cơ sở tri thức được đánh dấu, ô Bắt buộc, Ẩn, Tên, Giá trị, phần Thêm với Tên hiển thị, Tên nhóm, Mô tả; nút Hủy và Lưu](/static/img/ai-agent-platform/studio/agent-config-knowledge-item.webp)
4. Lưu mục, rồi [lưu phiên bản agent](../agent/design-and-save.md) để cập nhật mẫu agent.

## Hướng dẫn chuẩn bị

- [Tạo agent mới](../agent/create.md) — Tạo một agent ở dạng bản nháp, chọn loại hội thoại hoặc làm việc, rồi mở trang thiết kế.

## Kết quả

- [Agent có tham số Cơ sở tri thức](../../troubleshooting/knowledge/parameter-defined.md) — Trong Studio, mục Cấu hình của agent có một tham số loại Cơ sở tri thức, để chọn kho kiến thức khi triển khai.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Được dùng trong các hướng dẫn

- [Agent có tham số Cơ sở tri thức](../../troubleshooting/knowledge/parameter-defined.md) — Trong Studio, mục Cấu hình của agent có một tham số loại Cơ sở tri thức, để chọn kho kiến thức khi triển khai.
