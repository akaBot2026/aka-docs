---
title: "Chỉnh sửa cấu hình agent đã triển khai"
description: "Đổi tham số cấu hình của agent đang chạy, lưu thành phiên bản cấu hình mới, hoặc hoàn tác về phiên bản trước."
id: configure
sidebar_label: "Chỉnh sửa cấu hình agent đã triển khai"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Chỉnh sửa cấu hình agent đã triển khai

Đổi tham số cấu hình của agent đang chạy, lưu thành phiên bản cấu hình mới, hoặc hoàn tác về phiên bản trước.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Agent của tôi** và nhấn **Xem** ở dòng của agent.
2. Mở tab **Cấu hình** và đổi giá trị các tham số.

   ![Tab Cấu hình của agent đã triển khai: Phiên bản hiện tại và nút Hoàn tác, tham số Kho kiến thức, nút Cập nhật](/static/img/ai-agent-platform/control-room/my-agent-config.webp)
3. Nhấn **Cập nhật**, nhập **Phiên bản mới** và mô tả thay đổi, rồi xác nhận. Hệ thống báo "Cập nhật thành công".

## Xử lý lỗi

- Cấu hình mới gây lỗi: trong tab **Cấu hình**, nhấn **Hoàn tác** cạnh Phiên bản hiện tại, chọn phiên bản cấu hình muốn
  quay về rồi nhấn **Hoàn tác**. Hệ thống báo "Đã quay lại phiên bản …". Danh sách hoàn tác chỉ gồm các phiên bản cấu hình
  đã lưu kể từ lần triển khai hoặc nâng cấp gần nhất.
- Muốn đổi tên hoặc bật/tắt agent: ở danh sách **Agent của tôi**, nhấn **dấu 3 chấm** ở dòng của agent, chọn
  **Chỉnh sửa cấu hình Agent**, đổi **Tên** hoặc công tắc **Kích hoạt**, rồi nhấn **Lưu**.

## Lưu ý

- **[Ảnh hưởng khi nâng cấp, đổi cấu hình hoặc xóa agent](../../reference/deploy/change-impact.md)**\
  Nâng cấp, đổi cấu hình hay xóa agent đã triển khai có thể ảnh hưởng công việc đang chạy; xóa có thể mất tới 5 phút.

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

