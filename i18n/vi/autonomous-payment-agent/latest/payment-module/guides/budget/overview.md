---
title: "Ngân sách"
description: "Phân bổ ngân sách theo kỳ, khoản mục và đơn vị, nhập tay hoặc từ Excel."
id: overview
sidebar_label: Ngân sách
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Ngân sách

Phân bổ ngân sách theo kỳ, khoản mục và đơn vị, nhập tay hoặc từ Excel.

## Các trang trong mục này

- [Phân bổ ngân sách](allocate.md) — Người quản lý ngân sách muốn đặt hạn mức theo kỳ, khoản mục và đơn vị (và dự án khi bật phân bổ theo dự án).
- [Nhập phân bổ](import-allocations.md) — Người dùng muốn nạp phân bổ ngân sách hàng loạt từ tệp Excel.

## Quy tắc nhập phân bổ ngân sách

Số tiền không âm; mỗi tổ hợp chỉ một dòng trong một lô; một lô tối đa 5000 dòng; ghi chú tối đa 1024 ký tự.

Số tiền phải là số không âm. Khi bật phân bổ theo dự án, mỗi dòng phải có dự án (ô Dự án bắt buộc trong bảng "Phân bổ mới"); dòng thiếu một thông tin phân bổ đang bật (ví dụ Dự án) không lưu được. Hai dòng cùng tổ hợp (kỳ, khoản mục, đơn vị, dự án) trong một lô thì không lưu được. Một lô tối đa 5000 dòng. Khi nhập Excel, kỳ có dạng MM-YYYY và ghi chú tối đa 1024 ký tự; nút "Áp dụng N dòng" chỉ dùng được khi không còn dòng lỗi. Cũng không tạo được phân bổ trùng tổ hợp đã có; hệ thống báo phân bổ đã tồn tại.
