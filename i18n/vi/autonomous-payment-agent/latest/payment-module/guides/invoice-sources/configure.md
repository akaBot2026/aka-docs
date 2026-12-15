---
title: "Cài đặt nguồn"
description: "Quản trị viên muốn chọn nguồn nào đưa hóa đơn vào Quản lý hóa đơn (tải lên, email, Cổng HĐĐT, AkaConnect, Autonomous Payment Agent) và đặt định dạng, tần suất, kiểm tra trên Cổng HĐĐT."
id: configure
sidebar_label: Cài đặt nguồn
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Cài đặt nguồn

Quản trị viên muốn chọn nguồn nào đưa hóa đơn vào Quản lý hóa đơn (tải lên, email, Cổng HĐĐT, AkaConnect, Autonomous Payment Agent) và đặt định dạng, tần suất, kiểm tra trên Cổng HĐĐT.

**Khi nào sử dụng:**

- Người dùng báo không tải hóa đơn lên được vì nguồn tải lên đang tắt.
- Quản trị viên muốn hóa đơn được tra cứu trên Cổng HĐĐT ngay khi nhận.
- Quản trị viên muốn chọn kênh nhận hóa đơn và tần suất đồng bộ.

**Quyền cần có:** admin

Trang Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào quyết định nguồn nào được bật, mỗi nguồn nhận loại tệp nào và đồng bộ bao lâu một lần.

Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào: bật hoặc tắt nguồn, thêm hòm thư email và tài khoản Cổng HĐĐT, kết nối AkaConnect và AkaPay. Chỉ dành cho quản trị viên.

![Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào: thẻ Người dùng tải lên, thẻ Email có 1 hòm thư, thẻ Tải định kỳ từ Cổng HĐĐT đang tắt, thẻ Kết nối AkaConnect đang mở với hòm thư đã kết nối, Tần suất đồng bộ, Định dạng chấp nhận, Dung lượng tối đa mỗi tệp và Kiểm tra trên Cổng HĐĐT, thẻ Tài khoản AkaPay đang tắt](/static/img/incoming-invoices-payment-module-2026-12-15.webp)

Có 5 nguồn: **Người dùng tải lên**, **Email** (đọc hóa đơn đính kèm thư trong các hòm thư nhận hóa đơn; xem [Email](connect-mailbox.md)), **Tải định kỳ từ Cổng HĐĐT** (tải theo lịch từ Cổng hóa đơn điện tử của Tổng cục Thuế), **Kết nối AkaConnect** (Gmail, Outlook) và **Tài khoản AkaPay** (hóa đơn từ pipeline APA). Hóa đơn từ các nguồn đang bật hiện ở trang Quản lý hóa đơn.

Chỉ quản trị viên (và chủ sở hữu tổ chức) mở được trang (**Quản trị** → **Cấu hình hóa đơn** → **Hóa đơn đầu vào**) và lưu thiết lập; người khác không mở và không lưu được (lỗi 403). Trang chỉ dùng trên máy tính, không mở được trên điện thoại. Người vận hành không vào được trang này nhưng bấm được **Đồng bộ ngay** trên thẻ nguồn ở Quản lý hóa đơn.

## Các bước

1. Mở **Quản trị** → **Cấu hình hóa đơn** → **Hóa đơn đầu vào** (trên máy tính).
2. Mỗi nguồn là một thẻ. Bấm mũi tên bên trái thẻ để mở rộng và xem thiết lập. Trang không có ô **Đơn vị**: thiết lập áp dụng cho cả tổ chức, còn đơn vị nhận được chọn cho từng hòm thư, kết nối hoặc tài khoản khi thêm (xem [Phạm vi thiết lập nguồn](overview.md#phạm-vi-thiết-lập-nguồn)).
3. Bật hoặc tắt công tắc trên từng thẻ nguồn (nhãn **Đang bật** / **Đã tắt**): **Người dùng tải lên**, **Email**, **Tải định kỳ từ Cổng HĐĐT**, **Kết nối AkaConnect**, **Tài khoản AkaPay**.
4. Với các nguồn nhận tệp (Người dùng tải lên, Email, AkaConnect), chọn **Định dạng chấp nhận** (XML, PDF, Ảnh) và **Dung lượng tối đa mỗi tệp** (5, 10 hoặc 15 MB).
5. Bật **Kiểm tra trên Cổng HĐĐT** ("Tự động kiểm tra sau khi tải lên" / "sau khi nhận") ở các nguồn cần tra cứu tình trạng hóa đơn và người bán ngay khi nhận.
6. Chọn **Tần suất đồng bộ** cho Email, AkaConnect và AkaPay (Mỗi 5/15/30 phút, Mỗi giờ), và đặt **Lịch tải** cho **Tải định kỳ từ Cổng HĐĐT**.
7. Bấm **Lưu thay đổi**. Thông báo "Đã lưu cấu hình nguồn hóa đơn" hiện ra.

## Kết quả

[Cài đặt nguồn](#kết-quả) — Nguồn hóa đơn Người dùng tải lên đang bật, nên người dùng tải được tệp hóa đơn lên trang Quản lý hóa đơn.

**Kiểm tra:** Ở Quản lý hóa đơn không có cảnh báo "Nguồn tải lên đang tắt. Bật lại trong Quản trị › Hóa đơn đầu vào" và có thẻ nguồn "Người dùng tải lên" với nút Tải lên. Với quản trị viên: ở Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào, thẻ "Người dùng tải lên" hiện "Đang bật".

Mặc định nguồn này bật. Đây là thiết lập chung cho cả tổ chức, không đặt riêng theo đơn vị. Người dùng thường không tự bật được; cần quản trị viên.

## Khắc phục sự cố

- Nơi chọn đơn vị nhận hóa đơn: [Phạm vi thiết lập nguồn](overview.md#phạm-vi-thiết-lập-nguồn).
- Bật nguồn chưa đủ để nhận hóa đơn qua email, Cổng HĐĐT, AkaConnect, Autonomous Payment Agent: còn phải khai báo hòm thư hoặc tài khoản, xem [Thêm hòm thư](connect-mailbox.md#thêm-hòm-thư), [Cổng hóa đơn điện tử](connect-tax-portal.md), [AkaConnect](connect-akaconnect.md), [Pipeline APA](connect-apa.md).

## Lưu ý

- **[Phạm vi thiết lập nguồn](overview.md#phạm-vi-thiết-lập-nguồn)** — Thiết lập nguồn áp dụng cho cả tổ chức; đơn vị nhận được chọn riêng cho từng hòm thư, kết nối hoặc tài khoản.

## Liên quan

- [Tải hóa đơn lên](../invoices/upload.md) — Ở Quản lý hóa đơn, bấm Tải lên trên thẻ Người dùng tải lên, chọn tệp XML/PDF/ảnh hoặc zip rồi bấm Tải lên; hệ thống tự đọc từng hóa đơn.
