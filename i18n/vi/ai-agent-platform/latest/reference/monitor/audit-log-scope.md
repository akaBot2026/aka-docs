---
title: "Phạm vi của nhật ký kiểm toán"
description: "Nhật ký kiểm toán hiện chỉ ghi các lần agent chạy tác vụ, và chỉ hiện dữ liệu sau khi chọn loại thực thể và ngày."
id: audit-log-scope
sidebar_label: "Phạm vi của nhật ký kiểm toán"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Phạm vi của nhật ký kiểm toán

Nhật ký kiểm toán hiện chỉ ghi các lần agent chạy tác vụ, và chỉ hiện dữ liệu sau khi chọn loại thực thể và ngày.

**Mức độ yêu cầu:** Lưu ý

- Hệ thống chỉ ghi một loại thực thể là "User Agent": mỗi lần agent chạy một tác vụ, với hành động EXECUTED. Thay
  đổi người dùng, rào cản bảo vệ hoặc cấu hình không được ghi.
- Bảng trống cho đến khi chọn **Loại thực thể** và ngày, rồi nhấn **Bộ lọc**. Nút **Bộ lọc** bị khóa khi thiếu một
  trong hai.
- Mỗi lần lọc xem một ngày, có thể thu hẹp theo một giờ.

## Được dùng trong các hướng dẫn

- [Xem nhật ký kiểm toán](../../guides/monitor/view-audit-logs.md) — Lọc nhật ký kiểm toán theo loại thực thể, ngày và giờ, rồi xem chi tiết từng bản ghi.
