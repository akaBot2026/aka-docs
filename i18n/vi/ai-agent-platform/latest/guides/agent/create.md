---
title: "Tạo agent mới"
description: "Tạo một agent ở dạng bản nháp, chọn loại hội thoại hoặc làm việc, rồi mở trang thiết kế."
id: create
sidebar_label: "Tạo agent mới"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo agent mới

Tạo một agent ở dạng bản nháp, chọn loại hội thoại hoặc làm việc, rồi mở trang thiết kế.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc tên và phiên bản agent](../../reference/agent/versioning.md)**\
  Tên agent duy nhất, Runbook bắt buộc, và mỗi lần lưu cần phiên bản semver lớn hơn phiên bản hiện tại.

## Các bước

1. Trong Studio, mở **Xây dựng agents** và nhấn **Tạo**.

   ![Trang Danh sách agent trong Studio: các thẻ agent với loại, trạng thái, phiên bản; nút Tạo ở góc phải được đánh dấu](/static/img/ai-agent-platform/studio/agent-list.webp)
2. Trong hộp thoại **Tạo agent mới**, nhập **Tên** (ví dụ "Lập kế hoạch công việc"). Tùy chọn: **Mô tả**, **Nhãn**, **Logo**.

   ![Hộp thoại Tạo agent mới: Tên, Mô tả, Nhãn, Logo, Loại Agent (Agent hội thoại hoặc Agent làm việc), nút Hủy và Tạo](/static/img/ai-agent-platform/studio/agent-create-dialog.webp)
3. Chọn **Loại Agent**: **Agent hội thoại** (trò chuyện với người dùng) hoặc **Agent làm việc** (chạy tác vụ tự động).
4. Với Agent làm việc, chọn **Chế độ Agent**: **Agent đơn** hoặc **Đa agent**.
5. Nhấn **Tạo**. Hệ thống báo "Tạo agent thành công" và mở trang **Thiết kế agent**.

## Xử lý lỗi

- "Tạo agent thất bại: …": thường do trùng tên ([quy tắc](../../reference/agent/versioning.md)).

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Được dùng trong các hướng dẫn

- [Thiết kế và lưu phiên bản agent](design-and-save.md) — Viết Runbook, chọn mô hình AI và công cụ, rồi lưu thành phiên bản mới; lưu sẽ phát hành agent thành mẫu.
- [Kiểm thử agent](test.md) — Chạy thử agent ngay trong Studio và xem kết quả ở tab Debug trước khi triển khai.
- [Thêm tham số Cơ sở tri thức cho agent](../knowledge/add-parameter.md) — Trong Studio, khai báo tham số loại Cơ sở tri thức để người triển khai chọn kho kiến thức cho agent.
