---
title: "Lưu phiên bản workflow"
description: "Lưu thiết kế hiện tại thành phiên bản mới; lần lưu đầu tiên phát hành workflow."
id: save-version
sidebar_label: "Lưu phiên bản workflow"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Lưu phiên bản workflow

Lưu thiết kế hiện tại thành phiên bản mới; lần lưu đầu tiên phát hành workflow.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc tên và phiên bản workflow](../../reference/workflow/versioning.md)**\
  Tên workflow duy nhất; phiên bản mới phải là semver lớn hơn phiên bản hiện tại; phiên bản đã phát hành không sửa được.

## Các bước

1. Trong **Trình xây dựng Workflow**, nhấn **Lưu Workflow**.

   ![Trình xây dựng Workflow: các bước trên canvas từ điểm bắt đầu đến điểm kết thúc, nút Lưu Workflow được đánh dấu](/static/img/ai-agent-platform/studio/workflow-builder.webp)
2. Trong hộp thoại **Lưu Workflow**, kiểm tra **Phiên bản mới** (tự tăng, phải lớn hơn phiên bản hiện tại).

   ![Hộp thoại Lưu Workflow: Phiên bản mới 1.2.1 tự tăng từ phiên bản hiện tại 1.2.0, Nhật ký thay đổi, nút Lưu thay đổi](/static/img/ai-agent-platform/studio/workflow-save-dialog.webp)
3. Nhập **Nhật ký thay đổi**.
4. Nhấn **Lưu thay đổi**. Trình xây dựng mở phiên bản vừa lưu.

## Xử lý lỗi

- Lỗi phiên bản: dùng semver lớn hơn phiên bản hiện tại ([quy tắc](../../reference/workflow/versioning.md)).

## Hướng dẫn chuẩn bị

- [Tạo workflow](create.md) — Tạo workflow mới từ đầu hoặc nhập từ tệp JSON, rồi mở trình xây dựng workflow.

## Kết quả

- [Có mẫu agent để triển khai](../../troubleshooting/deploy/template-available.md) — Agent hoặc workflow đã được lưu phiên bản (phát hành) trong Studio, nên xuất hiện trong Mẫu agent của Control Room.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Được dùng trong các hướng dẫn

- [Có mẫu agent để triển khai](../../troubleshooting/deploy/template-available.md) — Agent hoặc workflow đã được lưu phiên bản (phát hành) trong Studio, nên xuất hiện trong Mẫu agent của Control Room.
