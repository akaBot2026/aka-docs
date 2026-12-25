---
title: "Thêm nhà cung cấp mô hình AI"
description: "Tạo nhà cung cấp mô hình AI (ví dụ OpenAI) và gắn API key cho nó."
id: add-provider
sidebar_label: "Thêm nhà cung cấp mô hình AI"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Thêm nhà cung cấp mô hình AI

Tạo nhà cung cấp mô hình AI (ví dụ OpenAI) và gắn API key cho nó.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc nhà cung cấp và mô hình AI](../../reference/model/naming.md)**\
  Tên nhà cung cấp và tên mô hình phải duy nhất; tên mô hình không chứa khoảng trắng; mô hình embedding cần số chiều.

## Các bước

1. Trong Studio, mở **Mô hình AI → Nhà cung cấp** và nhấn **Tạo**.

   ![Trang Nhà cung cấp mô hình AI: thẻ nhà cung cấp với số mô hình; nút Tạo được đánh dấu](/static/img/ai-agent-platform/studio/provider-list.webp)
2. Trong hộp thoại **Tạo Nhà Cung Cấp Mô Hình**, nhập **Tên** (ví dụ "OpenAI"). **ID Nhà Cung Cấp** tự tạo từ tên.

   ![Hộp thoại Tạo Nhà Cung Cấp Mô Hình: Tên, ID Nhà Cung Cấp, Icon, Mô tả, Credential (Chọn credential có sẵn hoặc Tạo Credential), Chọn một credential, nút Hủy và Tạo](/static/img/ai-agent-platform/studio/provider-dialog.webp)
3. Tùy chọn: nhập **Icon** (đường dẫn ảnh) và **Mô tả**.
4. Đã có credential API key cho nhà cung cấp này chưa? (xem **Chọn phương thức** bên dưới)
5. Nhấn **Tạo**. Hệ thống báo "Tạo nhà cung cấp thành công" và mở danh sách mô hình của nhà cung cấp này.

## Xử lý lỗi

- Trùng tên: đổi tên khác ([quy tắc](../../reference/model/naming.md)).
- Muốn đổi credential sau này: menu ⋮ của thẻ → **Cập nhật nhà cung cấp**.

## Chọn phương thức

### Đã có credential API key cho nhà cung cấp này chưa?

- [Chọn credential có sẵn cho nhà cung cấp](use-existing-credential.md): Đã lưu API key trong Thông tin xác thực
- [Tạo credential mới trong form nhà cung cấp](create-provider-credential.md): Chưa có, muốn nhập API key ngay trong form

## Kết quả

- [Nhà cung cấp mô hình AI đã cấu hình xác thực](../../troubleshooting/model/provider-has-credential.md) — Nhà cung cấp mô hình AI đã gắn một credential loại API key để gọi được mô hình.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Các phương thức khả dụng

- [Chọn credential có sẵn cho nhà cung cấp](use-existing-credential.md) — Gắn một credential API key đã lưu vào nhà cung cấp mô hình AI.
- [Tạo credential mới trong form nhà cung cấp](create-provider-credential.md) — Nhập API key ngay khi tạo nhà cung cấp; hệ thống tạo credential mới và gắn vào nhà cung cấp.

## Được dùng trong các hướng dẫn

- [Nhà cung cấp mô hình AI đã cấu hình xác thực](../../troubleshooting/model/provider-has-credential.md) — Nhà cung cấp mô hình AI đã gắn một credential loại API key để gọi được mô hình.
