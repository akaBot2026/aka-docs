---
title: "Quy tắc gửi tác vụ thủ công"
description: "Chỉ gửi được tác vụ đang chờ, mỗi tác vụ một lần, và câu trả lời không được để trống."
id: submit
sidebar_label: "Quy tắc gửi tác vụ thủ công"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc gửi tác vụ thủ công

Chỉ gửi được tác vụ đang chờ, mỗi tác vụ một lần, và câu trả lời không được để trống.

**Mức độ yêu cầu:** Bắt buộc

- Câu trả lời là bắt buộc.
- Tác vụ đã gửi không gửi lại được ("Human task already completed or expired").
- Gửi lỗi thì hiện thông báo của hệ thống, hoặc "Cập nhật Human Task thất bại!".

## Được dùng trong các hướng dẫn

- [Hoàn thành tác vụ thủ công](../../guides/human-task/complete.md) — Mở tác vụ đang chờ, đọc nội dung, trả lời theo đúng kiểu tác vụ và gửi để agent chạy tiếp.
