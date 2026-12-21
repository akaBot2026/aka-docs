---
title: "Nguồn hóa đơn"
description: "Chọn nơi tiếp nhận hóa đơn đầu vào và kết nối từng kênh."
id: overview
sidebar_label: Nguồn hóa đơn
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Nguồn hóa đơn

Chọn nơi tiếp nhận hóa đơn đầu vào và kết nối từng kênh.

## Các trang trong mục này

- [Cài đặt nguồn](configure.md) — Quản trị viên muốn chọn nguồn nào đưa hóa đơn vào Quản lý hóa đơn (tải lên, email, Cổng HĐĐT, AkaConnect, Autonomous Payment Agent) và đặt định dạng, tần suất, kiểm tra trên Cổng HĐĐT.
- [Email](connect-mailbox.md) — Quản trị viên kết nối một hoặc nhiều hòm thư nhận hóa đơn để hệ thống tự động đọc hóa đơn đính kèm trong email đến. Hệ thống đọc hòm thư qua IMAP; bạn đăng nhập hòm thư bằng tài khoản Google hoặc Microsoft.
- [AkaConnect](connect-akaconnect.md) — Quản trị viên muốn nhận hóa đơn đính kèm từ hòm thư Gmail hoặc Outlook kết nối qua AkaConnect mà không cần thêm hòm thư vào nguồn Email.
- [Cổng hóa đơn điện tử](connect-tax-portal.md) — Quản trị viên muốn hệ thống tự tải hóa đơn đầu vào của một mã số thuế từ Cổng hóa đơn điện tử Tổng cục Thuế theo lịch.
- [Pipeline APA](connect-apa.md) — Quản trị viên muốn đưa hóa đơn từ một pipeline Autonomous Payment Agent vào Quản lý hóa đơn bằng API key, lọc theo trạng thái trong Autonomous Payment Agent.

## Phạm vi thiết lập nguồn

Thiết lập nguồn áp dụng cho cả tổ chức; đơn vị nhận được chọn riêng cho từng hòm thư, kết nối hoặc tài khoản.

- **Chung cho cả tổ chức**: công tắc của từng nguồn, **Định dạng chấp nhận**, **Dung lượng tối đa mỗi tệp**, **Kiểm tra trên Cổng HĐĐT**, **Tần suất đồng bộ** và lịch tải của Tải định kỳ từ Cổng HĐĐT. Trang không có ô **Đơn vị**; mọi thiết lập được lưu cho cả tổ chức.
- **Riêng từng hòm thư, kết nối hoặc tài khoản**: khi thêm hòm thư email, kết nối AkaConnect, tài khoản Cổng HĐĐT hoặc tài khoản AkaPay, chọn **Đơn vị nhận** trong hộp thoại. Hóa đơn nhận được sẽ thuộc đơn vị đó. Để trống (**Tất cả đơn vị**) thì hóa đơn vào **Chưa phân bổ** và được gán thủ công: xem [Phân bổ hóa đơn](../invoices/allocate-unit.md).
- Hóa đơn tải lên luôn thuộc đơn vị của người tải lên.
