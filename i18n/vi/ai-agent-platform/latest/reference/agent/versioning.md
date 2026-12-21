---
title: "Quy tắc tên và phiên bản agent"
description: "Tên agent duy nhất, Runbook bắt buộc, và mỗi lần lưu cần phiên bản semver lớn hơn phiên bản hiện tại."
id: versioning
sidebar_label: "Quy tắc tên và phiên bản agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc tên và phiên bản agent

Tên agent duy nhất, Runbook bắt buộc, và mỗi lần lưu cần phiên bản semver lớn hơn phiên bản hiện tại.

**Mức độ yêu cầu:** Bắt buộc

- **Tên** dài 1–255 ký tự và không trùng agent khác ("Agent with name … already exists").
- **Runbook** là bắt buộc. **Mô tả** và **Tin nhắn chào mừng** tối đa 2000 ký tự.
- **Phiên bản mới** phải là semver hợp lệ và lớn hơn phiên bản hiện tại: "Phiên bản phải là semver hợp lệ (ví dụ:
  1.0.0) và lớn hơn phiên bản hiện tại". Nếu không, hệ thống báo "New version must be greater than current version".
- Agent hội thoại luôn ở chế độ Agent đơn.
- Lưu trữ agent không thể hoàn tác; agent đã lưu trữ không nhân bản được.

## Được dùng trong các hướng dẫn

- [Tạo agent mới](../../guides/agent/create.md) — Tạo một agent ở dạng bản nháp, chọn loại hội thoại hoặc làm việc, rồi mở trang thiết kế.
- [Thiết kế và lưu phiên bản agent](../../guides/agent/design-and-save.md) — Viết Runbook, chọn mô hình AI và công cụ, rồi lưu thành phiên bản mới; lưu sẽ phát hành agent thành mẫu.
