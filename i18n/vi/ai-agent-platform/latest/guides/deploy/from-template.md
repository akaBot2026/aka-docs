---
title: "Triển khai agent từ mẫu"
description: "Tạo một agent chạy thật trong Agent của tôi từ mẫu agent đã phát hành, kèm cấu hình và guardrail."
id: from-template
sidebar_label: "Triển khai agent từ mẫu"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Triển khai agent từ mẫu

Tạo một agent chạy thật trong Agent của tôi từ mẫu agent đã phát hành, kèm cấu hình và guardrail.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Mẫu agent** và tìm mẫu bằng ô **Tìm kiếm**.

   ![Trang Mẫu agent: bảng mẫu với Phiên bản hiện tại, Loại mẫu, Loại agent; ô Tìm kiếm và bộ lọc theo nhãn](/static/img/ai-agent-platform/control-room/agent-templates.webp)
2. Nhấn biểu tượng tên lửa ở dòng của mẫu, hoặc mở mẫu và nhấn **Triển khai**.

   ![Trang chi tiết mẫu agent: Loại agent, Loại, Phiên bản, Nhãn, người tạo; nút Triển khai được đánh dấu](/static/img/ai-agent-platform/control-room/template-detail.webp)
3. Nhập **Tên** (ví dụ "Hỗ trợ Khách hàng"), chọn **Phiên bản** và nhập **Mô tả**.

   ![Trang Triển khai agent: Tên, Phiên bản, Mô tả, Cấu hình công khai với tham số Kho kiến thức, Nhãn, Guardrail, nút Hủy và Tạo Agent](/static/img/ai-agent-platform/control-room/deploy-form.webp)
4. Điền **Cấu hình công khai**: các tham số mà agent cần, ví dụ chọn kho kiến thức cho tham số loại Cơ sở tri thức.
5. Tùy chọn: thêm **Nhãn** và điền mục **Cấu hình**.
6. Với agent hội thoại, chọn **Guardrail** nếu cần chặn nội dung không phù hợp.
7. Nhấn **Tạo Agent**. Hệ thống mở trang chi tiết agent trong **Agent của tôi**.

## Xử lý lỗi

- Workflow báo "Một số trường chưa được cấu hình. Vui lòng kiểm tra lại trước khi tạo.": vẫn tạo được, nhưng agent
  có thể lỗi khi chạy. Nên điền đủ các trường.
- Không thấy mẫu: agent hoặc workflow chưa được lưu phiên bản trong Studio
  ([Có mẫu agent để triển khai](../../troubleshooting/deploy/template-available.md)).
- Toast "Failed to create my agent": thử lại; kiểm tra đã chọn **Phiên bản**.

## Lưu ý

- **[Ảnh hưởng khi nâng cấp, đổi cấu hình hoặc xóa agent](../../reference/deploy/change-impact.md)**\
  Nâng cấp, đổi cấu hình hay xóa agent đã triển khai có thể ảnh hưởng công việc đang chạy; xóa có thể mất tới 5 phút.

## Điều kiện cần kiểm tra

- [Có mẫu agent để triển khai](../../troubleshooting/deploy/template-available.md) — Agent hoặc workflow đã được lưu phiên bản (phát hành) trong Studio, nên xuất hiện trong Mẫu agent của Control Room.

## Chuẩn bị tùy chọn

- [Có rào cản bảo vệ đang bật](../../troubleshooting/guardrail/exists.md) — Ít nhất một rào cản bảo vệ đã tạo và ở trạng thái Đã bật, để chọn khi triển khai agent hội thoại.

## Kết quả

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

## Được dùng trong các hướng dẫn

- [Tạo rào cản bảo vệ](../guardrail/create.md) — Tạo guardrail chặn chủ đề cấm, nội dung độc hại, từ ngữ và thông tin nhạy cảm cho agent hội thoại.
- [Chọn kho kiến thức cho agent đã triển khai](../knowledge/attach-to-agent.md) — Gán kho kiến thức vào tham số Cơ sở tri thức của agent, khi triển khai hoặc trong tab Cấu hình.
- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.
