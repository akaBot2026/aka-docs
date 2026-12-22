---
title: "Quản trị"
description: "Quản lý người dùng, cơ cấu tổ chức, nhóm phê duyệt, thời gian làm việc và cài đặt AI."
id: overview
sidebar_label: Quản trị
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Quản trị

Quản lý người dùng, cơ cấu tổ chức, nhóm phê duyệt, thời gian làm việc và cài đặt AI.

## Các trang trong mục này

- [Quyền truy cập người dùng](invite-user.md) — Quản trị viên muốn cho một đồng nghiệp truy cập Autonomous Payment Agent - Payment module.
- [Cơ cấu tổ chức](manage-organization.md) — Quản trị viên muốn thêm phòng ban, chuyển người giữa các đơn vị hoặc đặt trưởng bộ phận.
- [Nhóm phê duyệt](manage-approval-group.md) — Quản trị viên muốn đổi người duyệt ở một bước của luồng phê duyệt bằng cách sửa thành viên nhóm.
- [Thời gian làm việc](set-working-time.md) — Quản trị viên muốn chỉnh giờ làm việc và ngày nghỉ dùng để tính hạn xử lý.
- [Quyền dùng trợ lý AI](enable-assistant-tools.md) — Quản trị viên muốn bật trợ lý AI cho người dùng và chọn các công cụ (đọc tệp, tra cứu, tạo nháp, duyệt…) mà trợ lý được phép dùng.
- [Quản lý skill](manage-assistant-skill.md) — Quản trị viên muốn thêm, sửa, tắt hoặc khôi phục một kỹ năng (lệnh /) để trợ lý làm theo quy trình của công ty.
- [Chỉ dẫn cho trợ lý](set-assistant-instructions.md) — Quản trị viên muốn thêm ghi chú riêng của tổ chức để trợ lý dùng đúng tên gọi, giọng điệu và nhắc chính sách.
- [Mô hình AI](ai-models.md) — Cài đặt AI có hai mô hình độc lập: **Mô hình xử lý chứng từ** (đọc hóa đơn, tách bộ chứng từ, kiểm tra quy tắc đối soát) và **Mô hình trợ lý** (trả lời trong khung chat trợ lý). Mỗi mô hình có thể dùng Autonomous Payment Agent - Payment module AI (khuyến nghị, không cần key) hoặc nhà cung cấp AI riêng của tổ chức, và hai mô hình có thể khác nhau.
- [Mức dùng token AI](view-ai-usage.md) — Quản trị viên muốn xem số token AI đã dùng theo ngày và theo người, cho xử lý chứng từ và cho trợ lý.

## Giới hạn xóa và vô hiệu hóa

Đơn vị còn đơn vị con, thành viên, đề nghị hoặc phân bổ thì không xóa được; nhóm còn thành viên hoặc đang được loại đề nghị dùng thì không xóa được.

**Đơn vị**: không xóa được nếu còn đơn vị con, thành viên, đề nghị lập cho đơn vị hoặc phân bổ ngân sách; nút "Xóa đơn vị" bị khóa và hiện lý do. **Nhóm phê duyệt**: không xóa được nếu còn thành viên hoặc một loại đề nghị đang giao bước duyệt cho nhóm. **Người dùng**: không vô hiệu hóa được chủ sở hữu tổ chức, người đang là trưởng một đơn vị, hoặc quản trị viên cuối cùng; cũng không hạ được vai trò của quản trị viên cuối cùng.
