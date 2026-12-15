---
title: "Bản ghi danh mục"
description: "Quản trị viên muốn thêm hoặc sửa bản ghi danh mục: nhà cung cấp, ngân hàng, loại chi phí, hay khoản mục ngân sách và dự án."
id: manage-list
sidebar_label: Danh mục
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Bản ghi danh mục

Quản trị viên muốn thêm hoặc sửa bản ghi danh mục: nhà cung cấp, ngân hàng, loại chi phí, hay khoản mục ngân sách và dự án.

**Khi nào sử dụng:**

- Hóa đơn của nhà cung cấp mới chưa có trong hệ thống.
- Cần một khoản mục ngân sách hoặc dự án mới trước khi phân bổ ngân sách.
- Người dùng muốn tạo dự án mới để phân bổ ngân sách theo dự án.
- Quản trị viên muốn thêm hoặc sửa một mục trong danh mục dùng chung.

Có 14 danh mục dùng chung một màn hình; 12 danh mục nằm ở Cấu hình → Danh mục dùng chung: tiền tệ, hình thức thanh toán, loại hóa đơn, loại chứng từ, loại thuế, điều khoản thanh toán, nhà cung cấp, tài khoản thụ hưởng, công ty, loại chi phí, hệ thống tài khoản, ngân hàng. Khoản mục ngân sách và Dự án nằm ở Quản lý ngân sách.

## Các bước

1. Mở danh mục: ở thanh bên, mục **Cấu hình** → **Danh mục dùng chung** rồi chọn danh mục (1) (Nhà cung cấp, Ngân hàng, Loại chi phí, Tài khoản thụ hưởng…); riêng **Khoản mục ngân sách** và **Dự án** nằm ở mục **Quản lý ngân sách**.

   ![Danh mục Nhà cung cấp: (1) mục Nhà cung cấp trong Danh mục dùng chung ở thanh bên, (2) ô Tìm kiếm, (3) nút Thêm nhà cung cấp cạnh mũi tên thao tác; bảng Tên, Mã số thuế, Điện thoại, Địa chỉ, Trạng thái](/static/img/supplier-list-payment-module.webp)

2. Dùng ô **Tìm kiếm** (2) để tìm bản ghi đã có (Nhà cung cấp và Tài khoản thụ hưởng cần gõ vài ký tự; Tài khoản thụ hưởng lọc thêm theo loại).

3. Bấm nút **Thêm …** (3) trên thanh công cụ (ví dụ **Thêm nhà cung cấp**: Tên, Mã số thuế, Địa chỉ, Điện thoại, Email và **Thêm tài khoản mới** cho tài khoản thụ hưởng; **Thêm khoản mục** / **Thêm dự án**: Tên, Mô tả), hoặc biểu tượng bút **Sửa bản ghi** ở dòng; bấm **Lưu**.

4. Để bỏ khỏi danh sách chọn mà không xóa, dùng **Ngừng sử dụng** ở dòng (và **Sử dụng lại** để bật lại); loại chứng từ Hóa đơn không ngừng sử dụng được.

5. Menu mũi tên cạnh nút Thêm có **Xuất Excel**; tùy danh mục còn có **Nhập từ Excel** (tài khoản thụ hưởng của nhân viên), **Nhập loại tài liệu** (Loại chứng từ, từ tệp JSON) và **Đồng bộ dữ liệu hệ thống** (các danh mục hệ thống như tiền tệ, ngân hàng, loại thuế).

## Khắc phục sự cố

- Trùng mã số thuế, tài khoản hoặc mã loại chi phí: xem [Quy tắc trùng lặp](#quy-tắc-trùng-lặp).

## Quy tắc trùng lặp

Không tạo được nhà cung cấp trùng mã số thuế, tài khoản thụ hưởng trùng số tài khoản và ngân hàng, hay loại chi phí trùng mã; hệ thống chỉ ra bản ghi đã có.

Không tạo được nhà cung cấp trùng mã số thuế ("Đã có nhà cung cấp mã số thuế …: …."). Không tạo được tài khoản thụ hưởng trùng số tài khoản và ngân hàng ("Tài khoản … tại … đã tồn tại."; khi lưu từ đề nghị: "Liên hệ thanh toán này đã tồn tại."). Mã loại chi phí không được trùng (không phân biệt chữ hoa, chữ thường, kể cả loại đã ngừng dùng) và không sửa được sau khi lưu. Thêm hoặc sửa phần lớn danh mục cần quyền người vận hành hoặc quản trị viên (các trang danh mục, kể cả Khoản mục ngân sách và Dự án, chỉ mở cho hai vai trò này); riêng tài khoản thụ hưởng thì người đề nghị cũng thêm được khi lập đề nghị.

## Liên quan

- [Phân bổ ngân sách](../budget/allocate.md) — Ở Quản lý ngân sách → Phân bổ ngân sách chọn năm, tháng, đơn vị (và dự án), bấm Phân bổ để nhập số tiền theo khoản mục và đơn vị.
