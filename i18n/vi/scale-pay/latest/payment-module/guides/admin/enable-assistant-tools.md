---
title: "Quyền dùng trợ lý AI"
description: "Quản trị viên muốn bật trợ lý AI cho người dùng và chọn các công cụ (đọc tệp, tra cứu, tạo nháp, duyệt…) mà trợ lý được phép dùng."
id: enable-assistant-tools
sidebar_label: Quyền dùng trợ lý AI
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Quyền dùng trợ lý AI

Quản trị viên muốn bật trợ lý AI cho người dùng và chọn các công cụ (đọc tệp, tra cứu, tạo nháp, duyệt…) mà trợ lý được phép dùng.

**Khi nào sử dụng:**

- Người dùng không thấy nút Trợ lý AI ở góc trên bên phải.
- Trợ lý báo một kỹ năng cần công cụ chưa được bật.
- Quản trị viên muốn cho phép hoặc chặn trợ lý đọc tệp, tạo bản nháp, nộp hoặc duyệt đề nghị.

Mặc định trợ lý chưa có công cụ nào và ẩn với mọi người; công cụ đã bật vẫn tuân theo quyền của từng vai trò.

## Các bước

1. Ở thanh bên, mục **Quản trị**, mở **Cài đặt AI** (chỉ quản trị viên, trên máy tính) và chọn tab **Trợ lý**.

2. Mở mục **Công cụ của trợ lý** (chia nhóm: Yêu cầu và công việc, Đọc tệp, Tra cứu, Báo cáo, Trung tâm thông báo, Soạn yêu cầu, Phê duyệt). Dùng ô **Tìm công cụ** (2) để lọc; di chuột lên tên công cụ để xem nó làm gì và dành cho vai trò nào.

   ![Mục Công cụ của trợ lý đã mở (38 công cụ): (2) ô Tìm công cụ, (3) ô Chọn tất cả công cụ và nhãn Nhạy cảm, các nhóm Yêu cầu và công việc, Đọc tệp, Tra cứu, Báo cáo, Trung tâm thông báo, Soạn yêu cầu, Phê duyệt; (4) nút Lưu cạnh Hủy thay đổi](/static/img/enable-assistant-tools.webp)

3. Đánh dấu từng công cụ, ô của một nhóm, hoặc **Chọn tất cả công cụ** (3). Công cụ có nhãn **Nhạy cảm** (3) làm thay đổi dữ liệu và luôn hỏi người dùng xác nhận trong khung chat; **Đối soát đề nghị** chỉ dành cho người vận hành và quản trị viên.

4. Bấm **Lưu** (4) ("Đã lưu các công cụ của trợ lý."), hoặc **Hủy thay đổi** để bỏ các dấu chưa lưu.

## Kết quả

**Trợ lý AI đã được bật cho vai trò của bạn** — Quản trị viên đã bật ít nhất một công cụ của trợ lý mà vai trò của bạn được dùng, nên nút Trợ lý AI hiện ra.

**Kiểm tra:** Đầu trang có nút ✨ "Trợ lý AI" (hoặc bong bóng nổi ở góc màn hình); không có thì trợ lý chưa được bật cho bạn.

Mặc định không công cụ nào được bật, nên trợ lý ẩn với mọi người cho tới khi quản trị viên bật công cụ ở Cài đặt AI → Trợ lý → Công cụ của trợ lý. Người không phải quản trị viên không tự bật được: hãy nhờ quản trị viên.

## Khắc phục sự cố

- "Không tải được các công cụ của trợ lý": dịch vụ trợ lý không phản hồi hoặc bạn không có quyền quản lý; bấm **Thử lại**.
- Bật một công cụ không mở thêm quyền cho ai: ứng dụng vẫn kiểm tra quyền của từng người ở mọi thao tác.

## Liên quan

- [Quản lý skill](manage-assistant-skill.md) — Quản trị viên muốn thêm, sửa, tắt hoặc khôi phục một kỹ năng (lệnh /) để trợ lý làm theo quy trình của công ty.
- [Skill của trợ lý](../assistant/skills.md) — Công thức soạn sẵn gồm các bước viết bằng ngôn ngữ tự nhiên; người dùng gọi bằng lệnh bắt đầu bằng dấu / trong khung chat, quản trị viên quản lý.
