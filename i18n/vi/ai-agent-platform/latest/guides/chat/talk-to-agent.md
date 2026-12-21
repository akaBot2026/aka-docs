---
title: "Trò chuyện với agent"
description: "Chọn một agent hội thoại trong Kênh trò chuyện và gửi tin nhắn; cuộc trò chuyện được lưu vào lịch sử."
id: talk-to-agent
sidebar_label: "Trò chuyện với agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Trò chuyện với agent

Chọn một agent hội thoại trong Kênh trò chuyện và gửi tin nhắn; cuộc trò chuyện được lưu vào lịch sử.

**Quyền cần có:** Người dùng doanh nghiệp

## Các bước

1. Trong Workspace, mở **Kênh trò chuyện**. Trang hiện "Chọn một Agent để bắt đầu trò chuyện".

   ![Trang Kênh trò chuyện trong Workspace: tiêu đề Chọn một Agent để bắt đầu trò chuyện và ô Tìm kiếm chats; thanh bên có nhóm Agents và Chat Agents](/static/img/ai-agent-platform/work-room/chat-channel.webp)
2. Tìm agent bằng ô tìm kiếm nếu cần, rồi nhấn vào thẻ agent.
3. Đọc lời chào và chọn một gợi ý nhanh, hoặc tự nhập câu hỏi.

   ![Cửa sổ trò chuyện với Trợ lý CSKH: lịch sử hội thoại bên trái, lời chào và các gợi ý nhanh, ô nhập tin nhắn ở dưới](/static/img/ai-agent-platform/work-room/chat.webp)
4. Gửi tin nhắn và đọc câu trả lời. Cuộc trò chuyện hiện trong danh sách lịch sử bên trái.

## Xử lý lỗi

- "Không có agent khả dụng": chưa có agent hội thoại nào đang chạy mà bạn được phép dùng. Nhờ IT Operator
  [triển khai](../deploy/from-template.md) hoặc [cấp quyền](../deploy/grant-permission.md).
- "Lỗi tải danh sách agent": thử lại sau.

## Lưu ý

- **[Giới hạn đính kèm khi trò chuyện](../../reference/chat/attachments.md)**\
  Chỉ gửi được tệp đính kèm khi agent bật Đính kèm, trong giới hạn số tệp, dung lượng và loại tệp của agent đó.

## Điều kiện cần kiểm tra

- [Agent đã triển khai đang chạy](../../troubleshooting/deploy/agent-running.md) — Agent trong Agent của tôi ở trạng thái Đang chạy, nên người dùng dùng được.
- [Người dùng có quyền truy cập agent](../../troubleshooting/deploy/agent-accessible.md) — Người dùng được phép dùng agent, vì agent chưa giới hạn quyền hoặc người dùng (hay nhóm của họ) có trong tab Quyền hạn.

## Tính năng sử dụng

- [Workspace](../access/features/work-room.md) — Ứng dụng Workspace để trò chuyện với agent, xử lý tác vụ thủ công và theo dõi agent. Dành cho vai trò Người dùng doanh nghiệp.

