---
title: "Chọn kho kiến thức cho agent đã triển khai"
description: "Gán kho kiến thức vào tham số Cơ sở tri thức của agent, khi triển khai hoặc trong tab Cấu hình."
id: attach-to-agent
sidebar_label: "Chọn kho kiến thức cho agent đã triển khai"
sidebar_position: 10
displayed_sidebar: aiAgentPlatformSidebar
---

# Chọn kho kiến thức cho agent đã triển khai

Gán kho kiến thức vào tham số Cơ sở tri thức của agent, khi triển khai hoặc trong tab Cấu hình.

**Quyền cần có:** IT Operator

## Các bước

1. Nếu agent chưa triển khai, [triển khai agent](../deploy/from-template.md) và chọn kho kiến thức ở mục **Cấu hình công khai**; bỏ qua các bước sau.
2. Nếu agent đã triển khai, trong Control Room mở **Agent của tôi**, nhấn **Xem** ở dòng của agent và mở tab **Cấu hình**.

   ![Tab Cấu hình của agent đã triển khai: Phiên bản hiện tại và nút Hoàn tác, tham số Kho kiến thức đang chọn Chính sách bán hàng, nút Cập nhật](/static/img/ai-agent-platform/control-room/my-agent-config.webp)
3. Ở tham số Cơ sở tri thức, chọn kho kiến thức.
4. Nhấn **Cập nhật** và xác nhận phiên bản cấu hình mới.

## Xử lý lỗi

- Không thấy tham số Cơ sở tri thức: agent trong Studio chưa có tham số này, hoặc agent đang chạy phiên bản cũ; cần
  [nâng cấp agent](../deploy/upgrade.md).

## Điều kiện cần kiểm tra

- [Agent có tham số Cơ sở tri thức](../../troubleshooting/knowledge/parameter-defined.md) — Trong Studio, mục Cấu hình của agent có một tham số loại Cơ sở tri thức, để chọn kho kiến thức khi triển khai.
- [Tài liệu trong kho kiến thức đã đồng bộ](../../troubleshooting/knowledge/documents-synced.md) — Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

