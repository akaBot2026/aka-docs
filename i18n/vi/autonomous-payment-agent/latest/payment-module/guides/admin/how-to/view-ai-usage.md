---
title: "Xem mức sử dụng token AI"
description: "Ở Cài đặt AI, mở mục Mức sử dụng ở cuối tab Xử lý chứng từ hoặc tab Trợ lý, chọn khoảng ngày và xem token theo ngày, theo người."
id: view-ai-usage
sidebar_label: Xem mức sử dụng token AI
sidebar_position: 12
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Xem mức sử dụng token AI

Ở Cài đặt AI, mở mục Mức sử dụng ở cuối tab Xử lý chứng từ hoặc tab Trợ lý, chọn khoảng ngày và xem token theo ngày, theo người.


## Các bước

1. Ở thanh bên, mục **Quản trị**, mở **Cài đặt AI** (chỉ quản trị viên, trên máy tính); chọn tab **Xử lý chứng từ** (đọc hóa đơn, tách chứng từ, đối soát) hoặc **Trợ lý** (khung chat).
2. Kéo xuống cuối tab và mở mục **Mức sử dụng** (2) (tiêu đề đã hiện tổng token của khoảng ngày).

   ![Mục Mức sử dụng đã mở: (2) tiêu đề kèm tổng token, (3) ô khoảng ngày, (4) Tổng số token cạnh Đầu vào, Đầu ra, Lượt gọi mô hình, Người dùng hoạt động; biểu đồ Số token theo ngày và bảng theo Người dùng với Tỷ trọng](/static/img/view-ai-usage.webp)

3. Chọn khoảng ngày ở ô ngày (3) trên đầu mục (mặc định 30 ngày gần nhất; ngày tính theo múi giờ của tổ chức).
4. Xem **Tổng số token** (4), **Đầu vào**, **Đầu ra**, **Lượt gọi mô hình**, **Người dùng hoạt động**, biểu đồ số token theo ngày và bảng theo **Người dùng** với **Tỷ trọng**; bấm mũi tên ở một dòng để xem theo ngày của người đó.

## Xử lý lỗi

- Chưa thấy lượt dùng vừa xong: mức sử dụng mới hiển thị sau khoảng năm phút. Dòng **Khác** gom lượt dùng không gắn được với một người dùng Autonomous Payment Agent - Payment module.
- Khoảng ngày dài hơn 366 ngày bị từ chối: chọn khoảng ngắn hơn.


## Được dùng trong các hướng dẫn

- [Xem ai dùng bao nhiêu token AI](../view-ai-usage.md) — Quản trị viên muốn xem số token AI đã dùng theo ngày và theo người, cho xử lý chứng từ và cho trợ lý.
