---
title: "Thêm hoặc sửa nhóm phê duyệt"
description: "Ở Nhóm phê duyệt, bấm Thêm nhóm phê duyệt, rồi thêm hoặc bớt thành viên."
id: manage-approval-group
sidebar_label: Thêm hoặc sửa nhóm phê duyệt
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Thêm hoặc sửa nhóm phê duyệt

Ở Nhóm phê duyệt, bấm Thêm nhóm phê duyệt, rồi thêm hoặc bớt thành viên.

## Trước khi bắt đầu

- **[Không xóa hoặc vô hiệu hóa được khi còn đang được dùng](../../../reference/admin/directory-delete-guards.md)**\
  Đơn vị còn đơn vị con, thành viên, đề nghị hoặc phân bổ thì không xóa được; nhóm còn thành viên hoặc đang được loại đề nghị dùng thì không xóa được.


## Các bước

1. Ở thanh bên, mục **Quản trị**, mở **Nhóm phê duyệt** (1).

   ![Trang Nhóm phê duyệt: (1) mục Nhóm phê duyệt ở thanh bên, danh sách nhóm với (2) nút + Thêm nhóm phê duyệt; bên phải là thành viên của nhóm đang chọn với nút Thêm người dùng](/static/img/manage-approval-group-payment-module.webp)

2. Bấm **Thêm nhóm phê duyệt** (nút +, 2) và nhập **Tên**, **Mô tả**, rồi **Lưu**; hoặc dùng menu **Thao tác** của nhóm: **Thêm người dùng**, **Chỉnh sửa nhóm phê duyệt**, **Xóa nhóm phê duyệt**.
3. Chọn nhóm và bấm **Thêm người dùng** để thêm thành viên; bấm biểu tượng thùng rác ở dòng thành viên để bỏ họ khỏi nhóm.
4. Chỉ định nhóm cho một bước ở tab **Luồng phê duyệt** của loại đề nghị ([Thiết lập và phát hành loại đề nghị](../../config/how-to/publish-request-type.md)).

## Xử lý lỗi

- Không xóa được nhóm: xem [Không xóa hoặc vô hiệu hóa được khi còn đang được dùng](../../../reference/admin/directory-delete-guards.md).


## Được dùng trong các hướng dẫn

- [Quản lý nhóm người phê duyệt](../manage-approval-group.md) — Quản trị viên muốn đổi người duyệt ở một bước của luồng phê duyệt bằng cách sửa thành viên nhóm.
