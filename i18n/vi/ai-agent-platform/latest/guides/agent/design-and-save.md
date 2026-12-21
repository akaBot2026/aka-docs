---
title: "Thiết kế và lưu phiên bản agent"
description: "Viết Runbook, chọn mô hình AI và công cụ, rồi lưu thành phiên bản mới; lưu sẽ phát hành agent thành mẫu."
id: design-and-save
sidebar_label: "Thiết kế và lưu phiên bản agent"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Thiết kế và lưu phiên bản agent

Viết Runbook, chọn mô hình AI và công cụ, rồi lưu thành phiên bản mới; lưu sẽ phát hành agent thành mẫu.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc tên và phiên bản agent](../../reference/agent/versioning.md)**\
  Tên agent duy nhất, Runbook bắt buộc, và mỗi lần lưu cần phiên bản semver lớn hơn phiên bản hiện tại.

## Các bước

1. Trong Studio, mở **Xây dựng agents** và nhấn vào thẻ agent để mở tab **Thiết kế**.

   ![Tab Thiết kế của agent: Tên, Mô tả, Runbook, Mô hình, Logo, Thẻ, Hành động, Tham số đầu vào, Cấu hình, Code Interpreter; nút Lưu được đánh dấu](/static/img/ai-agent-platform/studio/agent-design.webp)
2. Nhập **Runbook**: agent cần làm gì, kết quả mong đợi và các bước. Có thể nhấn **Tạo Runbook** hoặc **Tinh chỉnh Runbook** để AI hỗ trợ.
3. Chọn **Mô hình** (chỉ hiện mô hình loại Text to text).
4. Tùy chọn: thêm hành động và các cài đặt khác. Agent hội thoại có thêm **Tin nhắn chào mừng**, **Gợi ý nhanh** và **Đính kèm**; agent làm việc có thêm trigger và đầu ra có cấu trúc.
5. Nhấn **Lưu**.
6. Trong hộp thoại **Lưu Agent**, kiểm tra **Phiên bản mới** (tự tăng) và nhập **Nhật ký thay đổi**.
7. Nhấn **Lưu thay đổi**. Hệ thống báo "Lưu agent thành công".

## Xử lý lỗi

- Nút **Lưu thay đổi** bị khóa: form còn lỗi, ví dụ thiếu Runbook hoặc phiên bản không lớn hơn phiên bản hiện tại
  ([quy tắc](../../reference/agent/versioning.md)).
- Không có mô hình để chọn: [thêm mô hình AI](../model/add-model.md).

## Hướng dẫn chuẩn bị

- [Tạo agent mới](create.md) — Tạo một agent ở dạng bản nháp, chọn loại hội thoại hoặc làm việc, rồi mở trang thiết kế.

## Điều kiện cần kiểm tra

- [Có mô hình AI loại văn bản](../../troubleshooting/model/text-model-available.md) — Ít nhất một mô hình loại "Text to text" tồn tại, để chọn được trong mục Mô hình khi thiết kế agent.

## Kết quả

- [Có mẫu agent để triển khai](../../troubleshooting/deploy/template-available.md) — Agent hoặc workflow đã được lưu phiên bản (phát hành) trong Studio, nên xuất hiện trong Mẫu agent của Control Room.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Được dùng trong các hướng dẫn

- [Thêm tham số Cơ sở tri thức cho agent](../knowledge/add-parameter.md) — Trong Studio, khai báo tham số loại Cơ sở tri thức để người triển khai chọn kho kiến thức cho agent.
- [Có mẫu agent để triển khai](../../troubleshooting/deploy/template-available.md) — Agent hoặc workflow đã được lưu phiên bản (phát hành) trong Studio, nên xuất hiện trong Mẫu agent của Control Room.
