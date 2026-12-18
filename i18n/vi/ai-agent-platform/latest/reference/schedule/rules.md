---
title: "Quy tắc lịch trình"
description: "Lịch trình cần tên, agent, múi giờ, và thời gian bắt đầu (một lần) hoặc khoảng cách/biểu thức Cron (định kỳ)."
id: rules
sidebar_label: "Quy tắc lịch trình"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc lịch trình

Lịch trình cần tên, agent, múi giờ, và thời gian bắt đầu (một lần) hoặc khoảng cách/biểu thức Cron (định kỳ).

**Mức độ yêu cầu:** Bắt buộc

- Bắt buộc: "Tên là bắt buộc", "Agent là bắt buộc", "Múi giờ là bắt buộc".
- **Một lần**: "Thời gian bắt đầu là bắt buộc cho lịch chạy một lần".
- **Định kỳ**: cần **Đơn vị khoảng cách** và **Giá trị khoảng cách** ≥ 1; với đơn vị nâng cao (ADVANCED) cần
  **Biểu thức Cron**.
- Chỉ **Tạm dừng** được lịch đang chạy theo lịch; chỉ **Tiếp tục** được lịch đang tạm dừng.

## Được dùng trong các hướng dẫn

- [Tạo lịch trình chạy agent](../../guides/schedule/create.md) — Đặt agent tự chạy một lần vào thời điểm định trước hoặc lặp lại theo chu kỳ.
