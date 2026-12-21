---
title: "Quy tắc rào cản bảo vệ"
description: "Tên rào cản bảo vệ phải duy nhất, mỗi loại tính năng chỉ thêm một lần, và rào cản phải được bật mới có hiệu lực."
id: rules
sidebar_label: "Quy tắc rào cản bảo vệ"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc rào cản bảo vệ

Tên rào cản bảo vệ phải duy nhất, mỗi loại tính năng chỉ thêm một lần, và rào cản phải được bật mới có hiệu lực.

**Mức độ yêu cầu:** Bắt buộc

- **Tên** bắt buộc và duy nhất ("Guardrail with name … already exists"). Nút **Tiếp theo** bị khóa khi tên trống.
- Mỗi loại tính năng (**Các chủ đề bị cấm**, **Bộ lọc nội dung**, **Bộ lọc từ ngữ**, **Thông tin nhạy cảm**) chỉ thêm được
  một lần trong một rào cản ("Feature of type … already exists for this guardrail").
- Rào cản bị tắt không chặn gì ("Guardrail … is disabled").
- Rào cản bảo vệ chỉ áp dụng cho agent hội thoại.

## Được dùng trong các hướng dẫn

- [Tạo rào cản bảo vệ](../../guides/guardrail/create.md) — Tạo guardrail chặn chủ đề cấm, nội dung độc hại, từ ngữ và thông tin nhạy cảm cho agent hội thoại.
