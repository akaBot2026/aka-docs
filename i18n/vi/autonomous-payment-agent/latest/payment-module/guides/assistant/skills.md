---
title: "Skill của trợ lý"
description: "Công thức soạn sẵn gồm các bước viết bằng ngôn ngữ tự nhiên; người dùng gọi bằng lệnh bắt đầu bằng dấu / trong khung chat, quản trị viên quản lý."
id: skills
sidebar_label: Skill của trợ lý
sidebar_position: 3
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Skill của trợ lý

Công thức soạn sẵn gồm các bước viết bằng ngôn ngữ tự nhiên; người dùng gọi bằng lệnh bắt đầu bằng dấu / trong khung chat, quản trị viên quản lý.

Có 4 kỹ năng có sẵn, đều được bật sẵn và hiện trên màn hình chào: "Lập đề nghị từ hóa đơn" (/hoa-don), "Lập đề nghị từ bản kê và hóa đơn" (/ban-ke), "Lập đề nghị bằng hỏi đáp" (/nhap-tay), "Báo cáo kèm bảng và biểu đồ" (/bao-cao). Quản trị viên sửa và khôi phục được kỹ năng có sẵn, thêm/sửa/xóa kỹ năng riêng; tối đa 50 kỹ năng mỗi tổ chức.

Một kỹ năng chỉ dùng được khi vai trò của người dùng có đủ các công cụ mà các bước của kỹ năng cần. Công cụ do quản trị viên bật ở Cài đặt AI → Trợ lý → Công cụ của trợ lý (38 công cụ, mặc định đều tắt): xem [Quyền dùng trợ lý AI](../admin/enable-assistant-tools.md). Mọi thao tác thay đổi dữ liệu hiện thẻ xác nhận và chỉ chạy khi người dùng bấm **Đồng ý** (**Hủy** thì không làm gì); trợ lý không tự ký; bước duyệt cần chữ ký hoặc câu trả lời thì người dùng tự làm trong ứng dụng. Tệp thả vào khung chat: xem [Giới hạn khi tải chứng từ](../requests/overview.md#giới-hạn-khi-tải-chứng-từ).

## Liên quan

- [Quản lý skill](../admin/manage-assistant-skill.md) — Ở Cài đặt AI, tab Trợ lý, mục Kỹ năng, bấm Thêm kỹ năng hoặc biểu tượng bút để sửa; bật/tắt, khôi phục hoặc xóa ở từng dòng.
- [Tạo đề nghị bằng trợ lý](create-draft.md) — Mở Trợ lý AI, chọn kỹ năng /hoa-don, /ban-ke hoặc /nhap-tay, thả hóa đơn hoặc bản kê, trả lời biểu mẫu và bấm Đồng ý ở thẻ xác nhận.
