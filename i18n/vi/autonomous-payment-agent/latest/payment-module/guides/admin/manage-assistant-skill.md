---
title: "Quản lý skill"
description: "Quản trị viên muốn thêm, sửa, tắt hoặc khôi phục một kỹ năng (lệnh /) để trợ lý làm theo quy trình của công ty."
id: manage-assistant-skill
sidebar_label: Quản lý skill
sidebar_position: 7
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Quản lý skill

Quản trị viên muốn thêm, sửa, tắt hoặc khôi phục một kỹ năng (lệnh /) để trợ lý làm theo quy trình của công ty.

**Khi nào sử dụng:**

- Quản trị viên muốn trợ lý làm đúng quy trình lập đề nghị hoặc báo cáo của công ty.
- Quản trị viên muốn thêm một lệnh / mới hoặc hoàn tác chỉnh sửa trên một kỹ năng có sẵn.

Kỹ năng là chuỗi bước viết bằng ngôn ngữ tự nhiên, dùng các công cụ đã bật.

## Các bước

1. Ở thanh bên, mục **Quản trị**, mở **Cài đặt AI** (chỉ quản trị viên, trên máy tính) và chọn tab **Trợ lý**.

2. Mở mục **Kỹ năng** (4 kỹ năng có sẵn có nhãn **Có sẵn**; mỗi dòng có công tắc bật/tắt (2); nếu trợ lý còn thiếu công cụ mà kỹ năng cần, dòng hiện "Cần bật công cụ:" (2) kèm tên công cụ).

   ![Mục Kỹ năng đã mở: bốn kỹ năng có sẵn (/ban-ke, /bao-cao, /hoa-don, /nhap-tay), mỗi dòng có (2) công tắc bật/tắt và dòng Cần bật công cụ; (3) nút Thêm kỹ năng và biểu tượng bút để sửa, cạnh biểu tượng Khôi phục mặc định](/static/img/manage-assistant-skill.webp)

3. Bấm **Thêm kỹ năng** (3) (tối đa 50 kỹ năng mỗi tổ chức), hoặc biểu tượng bút (3) ở dòng để sửa. Hộp thoại có **Tên**, **Lệnh** (người dùng gõ /lệnh trong khung chat; chữ thường, số và dấu gạch ngang (-), không trùng lệnh khác), **Khi nào dùng**, **Các bước** (gõ @ để chèn một công cụ) và công tắc **Hiện trên màn hình chào**.

4. Bấm **Lưu** ("Đã lưu kỹ năng.").

5. Để bỏ chỉnh sửa của kỹ năng có sẵn (dòng có nhãn **Đã sửa**), bấm biểu tượng mũi tên vòng **Khôi phục mặc định** và xác nhận; kỹ năng do tổ chức tự thêm thì có nút **Xóa** (không thể hoàn tác).

6. Bật các công cụ mà kỹ năng cần ở mục **Công cụ của trợ lý** ([Quyền dùng trợ lý AI](enable-assistant-tools.md)); kỹ năng chỉ chạy với người dùng mà trợ lý có đủ các công cụ đó.

## Liên quan

- [Skill của trợ lý](../assistant/skills.md) — Công thức soạn sẵn gồm các bước viết bằng ngôn ngữ tự nhiên; người dùng gọi bằng lệnh bắt đầu bằng dấu / trong khung chat, quản trị viên quản lý.
