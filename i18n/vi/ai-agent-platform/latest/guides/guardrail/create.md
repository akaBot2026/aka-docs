---
title: "Tạo rào cản bảo vệ"
description: "Tạo guardrail chặn chủ đề cấm, nội dung độc hại, từ ngữ và thông tin nhạy cảm cho agent hội thoại."
id: create
sidebar_label: "Tạo rào cản bảo vệ"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo rào cản bảo vệ

Tạo guardrail chặn chủ đề cấm, nội dung độc hại, từ ngữ và thông tin nhạy cảm cho agent hội thoại.

**Quyền cần có:** IT Operator

## Trước khi bắt đầu

- **[Quy tắc rào cản bảo vệ](../../reference/guardrail/rules.md)**\
  Tên rào cản bảo vệ phải duy nhất, mỗi loại tính năng chỉ thêm một lần, và rào cản phải được bật mới có hiệu lực.

## Các bước

1. Trong Control Room, mở **Guardrails** và nhấn **Tạo rào cản bảo vệ**.

   ![Trang Rào cản bảo vệ: bảng Tên, Mô tả, Trạng thái; nút Tạo rào cản bảo vệ được đánh dấu](/static/img/ai-agent-platform/control-room/guardrail-list.webp)
2. Ở bước **Tổng quan rào cản bảo vệ**, nhập **Tên** và **Mô tả**, bật **Bật rào cản bảo vệ này**, và nhập **Thông báo đầu vào bị chặn** và **Thông báo đầu ra bị chặn**. Nhấn **Tiếp theo**.

   ![Bước Tổng quan rào cản bảo vệ: Tên, Mô tả, Thông báo đầu vào bị chặn, Thông báo đầu ra bị chặn, công tắc Bật rào cản bảo vệ này, nút Tiếp theo](/static/img/ai-agent-platform/control-room/guardrail-new.webp)
3. Ở bước **Tính năng**, nhấn **Thêm tính năng** và chọn: **Các chủ đề bị cấm**, **Bộ lọc nội dung** (Thù hận, Xúc phạm, Tình dục, Bạo lực, Hành vi sai trái với mức Thấp, Trung bình, Cao), **Bộ lọc từ ngữ** hoặc **Thông tin nhạy cảm**.

   ![Chỉnh sửa rào cản bảo vệ ở bước Tổng quan, với ba bước Tổng quan, Tính năng, Xem lại ở trên](/static/img/ai-agent-platform/control-room/guardrail-edit.webp)
4. Ở bước **Xem lại**, nhấn **Tạo rào cản bảo vệ**.
5. Chọn rào cản này ở mục **Guardrail** khi [triển khai agent hội thoại](../deploy/from-template.md).

## Kết quả

- [Có rào cản bảo vệ đang bật](../../troubleshooting/guardrail/exists.md) — Ít nhất một rào cản bảo vệ đã tạo và ở trạng thái Đã bật, để chọn khi triển khai agent hội thoại.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Có rào cản bảo vệ đang bật](../../troubleshooting/guardrail/exists.md) — Ít nhất một rào cản bảo vệ đã tạo và ở trạng thái Đã bật, để chọn khi triển khai agent hội thoại.
