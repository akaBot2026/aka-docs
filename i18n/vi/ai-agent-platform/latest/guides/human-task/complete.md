---
title: "Hoàn thành tác vụ thủ công"
description: "Mở tác vụ đang chờ, đọc nội dung, trả lời theo đúng kiểu tác vụ và gửi để agent chạy tiếp."
id: complete
sidebar_label: "Hoàn thành tác vụ thủ công"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Hoàn thành tác vụ thủ công

Mở tác vụ đang chờ, đọc nội dung, trả lời theo đúng kiểu tác vụ và gửi để agent chạy tiếp.

**Quyền cần có:** Người dùng doanh nghiệp

## Trước khi bắt đầu

- **[Quy tắc gửi tác vụ thủ công](../../reference/human-task/submit.md)**\
  Chỉ gửi được tác vụ đang chờ, mỗi tác vụ một lần, và câu trả lời không được để trống.

## Các bước

1. Trong Workspace, mở **Tác vụ thủ công**. Danh sách mặc định lọc **Trạng thái** "Đang chờ".
2. Tùy chọn: nhấn biểu tượng lọc để mở **Bộ lọc** và lọc theo **Trạng thái**, **Agent**, hoặc **Sắp xếp theo ngày**.
3. Nhấn vào tác vụ để xem nội dung chi tiết.

   ![Trang Tác vụ thủ công: danh sách tác vụ bên trái, chi tiết tác vụ bên phải với câu hỏi và các lựa chọn trả lời](/static/img/ai-agent-platform/work-room/human-task.webp)
4. Trả lời theo kiểu tác vụ:
   - Ô nhập: gõ vào "Nhập câu trả lời" rồi nhấn **Gửi**.
   - Lựa chọn: nhấn vào một lựa chọn; tác vụ được gửi ngay.
   - Form: điền form rồi gửi.
   - Chọn người hoặc nhóm: chọn rồi nhấn **Gửi**.
5. Hệ thống báo "Đã gửi Human Task!". Agent tiếp tục công việc với câu trả lời của bạn.

## Xử lý lỗi

- Ô nhập bị khóa: tác vụ không còn ở trạng thái "Đang chờ".
- Có thể mở tác vụ từ trang agent: **Agents** → agent → **Cần chú ý** → nhấn tác vụ.

## Điều kiện cần kiểm tra

- [Tác vụ thủ công đang chờ xử lý](../../troubleshooting/human-task/pending.md) — Tác vụ thủ công ở trạng thái Đang chờ, nên còn nhập liệu và gửi được.

## Tính năng sử dụng

- [Workspace](../access/features/work-room.md) — Ứng dụng Workspace để trò chuyện với agent, xử lý tác vụ thủ công và theo dõi agent. Dành cho vai trò Người dùng doanh nghiệp.

