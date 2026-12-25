---
title: "Tạo workflow"
description: "Tạo workflow mới từ đầu hoặc nhập từ tệp JSON, rồi mở trình xây dựng workflow."
id: create
sidebar_label: "Tạo workflow"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Tạo workflow

Tạo workflow mới từ đầu hoặc nhập từ tệp JSON, rồi mở trình xây dựng workflow.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc tên và phiên bản workflow](../../reference/workflow/versioning.md)**\
  Tên workflow duy nhất; phiên bản mới phải là semver lớn hơn phiên bản hiện tại; phiên bản đã phát hành không sửa được.

## Các bước

1. Trong Studio, mở **Xây dựng workflows**.

   ![Trang Danh sách workflow: các thẻ workflow, nút Nhập và nút Tạo Workflow được đánh dấu](/static/img/ai-agent-platform/studio/workflow-list.webp)
2. Tạo workflow từ đầu hay từ tệp JSON đã xuất? (xem **Chọn phương thức** bên dưới)
3. Hệ thống mở **Trình xây dựng Workflow**. Kéo thả các bước để thiết kế workflow.

## Chọn phương thức

### Tạo workflow từ đầu hay từ tệp JSON đã xuất?

- [Tạo workflow từ đầu](create-blank.md): Bắt đầu một workflow mới
- [Nhập workflow từ file JSON](import.md): Đã có tệp JSON xuất từ một workflow khác

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Các phương thức khả dụng

- [Tạo workflow từ đầu](create-blank.md) — Tạo workflow trống bằng hộp thoại Tạo Workflow mới.
- [Nhập workflow từ file JSON](import.md) — Tạo workflow từ tệp JSON đã xuất bằng Xuất JSON.

## Được dùng trong các hướng dẫn

- [Lưu phiên bản workflow](save-version.md) — Lưu thiết kế hiện tại thành phiên bản mới; lần lưu đầu tiên phát hành workflow.
- [Kiểm thử workflow](test.md) — Chạy thử workflow trong Studio với tham số đầu vào và xem kết quả ở tab Gỡ lỗi.
