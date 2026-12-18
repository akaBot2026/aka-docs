---
title: "Nâng cấp agent lên phiên bản mới nhất của mẫu"
description: "Đưa agent đã triển khai lên phiên bản mới nhất của mẫu sau khi agent được lưu lại trong Studio."
id: upgrade
sidebar_label: "Nâng cấp agent lên phiên bản mới nhất của mẫu"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Nâng cấp agent lên phiên bản mới nhất của mẫu

Đưa agent đã triển khai lên phiên bản mới nhất của mẫu sau khi agent được lưu lại trong Studio.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Agent của tôi**. Agent có phiên bản mới hiện nhãn "Cập nhật \{phiên bản\}".

   ![Trang Agent của tôi: bảng agent đã triển khai với Trạng thái, Loại, Phiên bản; nhãn Cập nhật 1.1.0 ở dòng có phiên bản mới](/static/img/ai-agent-platform/control-room/my-agents.webp)
2. Ở dòng của agent, nhấn **dấu 3 chấm** và chọn **Cập nhật phiên bản \{phiên bản\}** (hoặc nhấn nhãn
   **Cập nhật \{phiên bản\}** ở cột Phiên bản).
3. Trong hộp thoại **Nâng cấp phiên bản Agent**, chọn phiên bản ở **Chọn phiên bản** và nhấn **Tiếp tục nâng cấp**.
4. Trên trang **Nâng cấp agent**, kiểm tra **Cấu hình công khai** và các mục cấu hình, rồi nhấn nút **Tạo Agent** ở cuối trang (nút này thực hiện nâng cấp, không tạo agent mới). Hệ thống báo "Nâng cấp agent của tôi thành công!" và mở trang chi tiết agent.

   ![Trang Nâng cấp agent: Tên, Phiên bản, Mô tả, Cấu hình công khai với tham số Kho kiến thức, Nhãn, Guardrail, nút Hủy và Tạo Agent](/static/img/ai-agent-platform/control-room/upgrade-form.webp)

## Xử lý lỗi

- Không thấy mục cập nhật phiên bản: mẫu chưa có phiên bản mới hơn phiên bản đang chạy.
- "Không thể nâng cấp agent của tôi": thử lại sau; xem [ảnh hưởng khi nâng cấp](../../reference/deploy/change-impact.md).

## Lưu ý

- **[Ảnh hưởng khi nâng cấp, đổi cấu hình hoặc xóa agent](../../reference/deploy/change-impact.md)**\
  Nâng cấp, đổi cấu hình hay xóa agent đã triển khai có thể ảnh hưởng công việc đang chạy; xóa có thể mất tới 5 phút.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Chọn kho kiến thức cho agent đã triển khai](../knowledge/attach-to-agent.md) — Gán kho kiến thức vào tham số Cơ sở tri thức của agent, khi triển khai hoặc trong tab Cấu hình.
