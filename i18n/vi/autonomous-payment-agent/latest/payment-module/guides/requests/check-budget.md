---
title: "Kiểm tra ngân sách"
description: "Người dùng muốn biết đề nghị đang soạn có vượt ngân sách đã phân bổ không."
id: check-budget
sidebar_label: Kiểm tra ngân sách
sidebar_position: 7
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Kiểm tra ngân sách

Người dùng muốn biết đề nghị đang soạn có vượt ngân sách đã phân bổ không.

**Khi nào sử dụng:**

- Người dùng lo chi phí vượt ngân sách trước khi nộp.
- Người dùng muốn xem ngân sách còn lại cho các dòng chi phí trong bản nháp.

Kiểm tra theo từng khoản mục ngân sách và bộ phận chịu chi phí.

## Trước khi bắt đầu

- **[Kiểm tra từng bước](create-draft.md#kiểm-tra-từng-bước)** — Mỗi bước của quy trình tạo có trường bắt buộc; không đủ thì bấm Tiếp tục sẽ báo "Vui lòng sửa các trường được đánh dấu".
- **Đang mở một đề nghị nháp.** Nếu chưa, xem [Bắt đầu đề nghị](create-draft.md#bắt-đầu-đề-nghị).

## Các bước

1. Ở bước **2 Bảng kê chi phí**, bấm mũi tên cạnh **Thêm chi phí** (trên điện thoại: menu ⋯) rồi chọn **Kiểm tra ngân sách**. Mục này chỉ có khi loại đề nghị bật kiểm tra ngân sách.
2. Đọc hộp thoại "Kết quả kiểm tra ngân sách": với mỗi Khoản mục và Đơn vị (và Dự án khi ngân sách theo dự án) có Phân bổ, Đã sử dụng, Đề nghị này và phần Vượt, kèm nhãn "Vượt ngân sách".
3. Nếu vượt, mở "N dòng chi phí" bên dưới (có gợi ý "Chuyển khoản mục cho dòng chi phí" để đổi khoản mục) hoặc giữ nguyên nếu chấp nhận vượt ngân sách.
4. Bấm **Đóng**.

## Quy tắc vượt ngân sách

Mỗi loại đề nghị đặt Kiểm tra ngân sách là Tắt, Cảnh báo hoặc Chặn; mặc định Cảnh báo, và loại Thanh toán đang để Cảnh báo.

Ba mức: **Tắt**, **Cảnh báo** (mặc định), **Chặn**. Ở mức **Cảnh báo**, hộp thoại "Kết quả kiểm tra ngân sách" ghi "Chi phí vượt ngân sách đã phân bổ. Có thể gửi nhưng cần cân nhắc." Ở mức **Chặn**, không nộp được đề nghị (mã lỗi API `BUDGET_OVERRUN`; xem [Điều kiện gửi duyệt](submit.md#điều-kiện-gửi-duyệt)). Cùng quy tắc áp dụng khi người duyệt điều chỉnh phân bổ ([Phân bổ khi phê duyệt](../approvals/adjust-allocation.md)): mức **Chặn** không cho lưu ("Không thể lưu khi phân bổ vượt ngân sách còn lại."), mức **Cảnh báo** hỏi lại với nút "Vẫn lưu". Mức này đặt ở Cấu hình → Loại đề nghị → Thiết lập → Cách hoạt động → Kiểm tra ngân sách.
