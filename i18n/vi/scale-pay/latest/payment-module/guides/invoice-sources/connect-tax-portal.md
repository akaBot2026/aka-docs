---
title: "Cổng hóa đơn điện tử"
description: "Quản trị viên muốn hệ thống tự tải hóa đơn đầu vào của một mã số thuế từ Cổng hóa đơn điện tử Tổng cục Thuế theo lịch."
id: connect-tax-portal
sidebar_label: Cổng hóa đơn điện tử
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Cổng hóa đơn điện tử

Quản trị viên muốn hệ thống tự tải hóa đơn đầu vào của một mã số thuế từ Cổng hóa đơn điện tử Tổng cục Thuế theo lịch.

**Khi nào sử dụng:**

- Công ty muốn mọi hóa đơn mua vào trên Cổng HĐĐT tự về hệ thống mà không chờ nhà cung cấp gửi.
- Quản trị viên muốn tải định kỳ hóa đơn của một mã số thuế từ Cổng HĐĐT.

**Quyền cần có:** admin

Mỗi tài khoản Cổng HĐĐT là một tài khoản tra cứu của một mã số thuế. Bạn chọn đơn vị nhận khi thêm tài khoản.

## Các bước

1. Mở **Quản trị** → **Cấu hình hóa đơn** → **Hóa đơn đầu vào**.
2. Ở thẻ **Tải định kỳ từ Cổng HĐĐT**, bật công tắc nếu đang **Đã tắt**.
3. Đặt **Lịch tải** (Hằng ngày, 2 lần mỗi ngày, Hằng tuần (thứ Hai)) và giờ ở ô **lúc**; **Phạm vi mỗi lần tải** (Chỉ hôm nay, 3, 7 hoặc 30 ngày gần nhất); **Loại hóa đơn** (Có mã của CQT, Không có mã, Khởi tạo từ máy tính tiền); **Ký hiệu mẫu số hóa đơn** (1–9). Bấm **Lưu thay đổi**.
4. Dưới **Tài khoản Cổng HĐĐT**, bấm **Thêm tài khoản**. Hộp thoại **Thêm tài khoản Cổng HĐĐT** mở ra (tài khoản tra cứu trên hoadondientu.gdt.gov.vn).
5. Ở **Đơn vị nhận**, chọn đơn vị sở hữu mã số thuế này:
   - Để trống (**Tất cả đơn vị**): hóa đơn vào **Chưa phân bổ** và được gán thủ công cho một đơn vị; xem [Phân bổ hóa đơn](../invoices/allocate-unit.md).
   - Chọn một đơn vị: hóa đơn nhận qua kênh này tự động thuộc đơn vị đó.
6. Nhập **Tên đơn vị** (tên theo đăng ký thuế, không bắt buộc), **Tên đăng nhập cổng** (thường là MST) và **Mật khẩu**.
7. Bấm **Kiểm tra kết nối** và chờ "Kết nối thành công", rồi bấm **Thêm**. Tài khoản hiện trong danh sách với trạng thái Chưa tải, Đang tải, Đã tải, Tải một phần, Lỗi xác thực hoặc Không kết nối được (kèm thời điểm tải lần cuối và lỗi gần nhất nếu có).
8. Muốn tải ngay không chờ lịch, vào **Quản lý hóa đơn** và bấm **Đồng bộ ngay** trên nguồn **Tải định kỳ từ Cổng HĐĐT** (chỉ quản trị viên và người vận hành thấy nút này; lệnh chạy cho mọi tài khoản Cổng HĐĐT của tổ chức đang không tải).

## Khắc phục sự cố

- "Lỗi xác thực" hoặc "Tài khoản bị khóa": kiểm tra lại tên đăng nhập và mật khẩu trên hoadondientu.gdt.gov.vn. "Không kết nối được": Cổng HĐĐT không phản hồi, thử lại sau.
- "Tên đăng nhập cổng này đã được khai báo.": tài khoản đã có, dùng **Sửa** để đổi mật khẩu (để trống để giữ nguyên).
- **Đồng bộ ngay** bỏ qua tài khoản đang **Lỗi xác thực** (nút bị mờ khi mọi tài khoản đều lỗi); sửa mật khẩu trước. "Không bắt đầu được đồng bộ": nguồn đang tắt hoặc lỗi tạm thời.

## Lưu ý

- **[Phạm vi thiết lập nguồn](overview.md#phạm-vi-thiết-lập-nguồn)** — Thiết lập nguồn áp dụng cho cả tổ chức; đơn vị nhận được chọn riêng cho từng hòm thư, kết nối hoặc tài khoản.

## Liên quan

- [Cài đặt nguồn](configure.md) — Ở Quản trị → Cấu hình hóa đơn → Hóa đơn đầu vào, bật/tắt từng nguồn, chỉnh định dạng, dung lượng, kiểm tra trên Cổng HĐĐT và tần suất đồng bộ rồi bấm Lưu thay đổi.
