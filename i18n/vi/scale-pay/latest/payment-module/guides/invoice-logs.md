---
title: "Nhật ký hóa đơn"
description: "Quản trị viên xem các nguồn hóa đơn có đồng bộ bình thường không, xử lý lần đồng bộ lỗi và theo dõi thay đổi kết quả tra cứu cổng thuế."
id: invoice-logs
sidebar_label: Nhật ký hóa đơn
sidebar_position: 17
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Nhật ký hóa đơn

Trang **Nhật ký** trả lời hai câu hỏi: các nguồn hóa đơn có đang lấy hóa đơn về bình thường không, và kết quả tra cứu cổng thuế của hóa đơn nào đã thay đổi.

> Tên công ty, mã số thuế, email và hóa đơn trong ảnh là dữ liệu mẫu. Số trong vòng tròn cam trên ảnh khớp với số trong ngoặc ở phần chữ ngay bên cạnh.

## Mục lục

1. [Trước khi bắt đầu](#1-trước-khi-bắt-đầu)
2. [Mở trang Nhật ký](#2-mở-trang-nhật-ký)
3. [Tab Đồng bộ nguồn](#3-tab-đồng-bộ-nguồn)
4. [Lọc nhật ký đồng bộ](#4-lọc-nhật-ký-đồng-bộ)
5. [Tìm và xử lý lần đồng bộ lỗi](#5-tìm-và-xử-lý-lần-đồng-bộ-lỗi)
6. [Tab Tra cứu cổng thuế](#6-tab-tra-cứu-cổng-thuế)
7. [Cài đặt thời gian giữ nhật ký](#7-cài-đặt-thời-gian-giữ-nhật-ký)
8. [Ví dụ trọn vẹn](#8-ví-dụ-trọn-vẹn)
9. [Xử lý lỗi thường gặp](#9-xử-lý-lỗi-thường-gặp)

---

## 1. Trước khi bắt đầu

**Quyền cần có:** vai trò **Quản trị**. Nhật ký hiện dữ liệu của **toàn tổ chức**, mọi đơn vị.

**Cần biết trước:**

- Trang chỉ để xem. Thêm nguồn hoặc sửa đăng nhập ở **Quản trị › Cấu hình hóa đơn › Hóa đơn đầu vào**. Nút **Đồng bộ ngay** nằm trên thẻ của từng nguồn ở trang **Hóa đơn**.
- Dùng máy tính, màn hình càng rộng càng dễ xem vì bảng có nhiều cột.
- Thời gian hiển thị theo múi giờ của tổ chức.

---

## 2. Mở trang Nhật ký

Vào **Quản trị › Cấu hình hóa đơn › Nhật ký** (1).

![Trang Nhật ký: (1) mục Nhật ký trong menu Cấu hình hóa đơn, (2) tab Đồng bộ nguồn, (3) tab Tra cứu cổng thuế, (4) nút Cài đặt nhật ký](/static/img/nhat-ky-hoa-don-01-mo-nhat-ky.png)

| Số  | Thành phần            | Dùng để                                                                         |
| --- | --------------------- | ------------------------------------------------------------------------------- |
| (2) | **Đồng bộ nguồn**     | Xem từng lần hệ thống lấy hóa đơn từ email, cổng thuế, AkaConnect, AkaPay       |
| (3) | **Tra cứu cổng thuế** | Xem lần tra cứu đầu tiên của mỗi hóa đơn và mỗi lần kết quả thay đổi            |
| (4) | **Cài đặt nhật ký**   | Chọn số ngày giữ nhật ký đồng bộ, xem [mục 7](#7-cài-đặt-thời-gian-giữ-nhật-ký) |

Màn hình hẹp không đủ chỗ cho mọi cột: cuộn ngang bảng để xem **Thời lượng** và **Lỗi**.

---

## 3. Tab Đồng bộ nguồn

Mỗi dòng là một lần đồng bộ **đã kết thúc**, mới nhất ở trên. Lần đang chạy chưa hiện.

![Bảng đồng bộ nguồn: (1) Kết thúc, (2) Tài khoản, (3) Trạng thái, (4) Tìm thấy / đã nhận / bỏ qua / lỗi, (5) Thời lượng, (6) Lỗi](/static/img/nhat-ky-hoa-don-03-bang-dong-bo.png)

| Số  | Cột                                   | Nội dung                                                                 |
| --- | ------------------------------------- | ------------------------------------------------------------------------ |
| (1) | **Kết thúc**                          | Thời điểm lần đồng bộ kết thúc                                           |
|     | **Nguồn**                             | Email, Cổng thuế, AkaConnect hoặc AkaPay                                 |
| (2) | **Tài khoản**                         | Hộp thư, mã số thuế hoặc tài khoản kết nối đã chạy                       |
|     | **Đơn vị**                            | Đơn vị gắn với tài khoản. Trống khi tài khoản không gắn riêng một đơn vị |
| (3) | **Trạng thái**                        | Kết quả chung, xem bảng bên dưới                                         |
| (4) | **Tìm thấy / đã nhận / bỏ qua / lỗi** | Bốn con số theo đúng thứ tự tên cột                                      |
| (5) | **Thời lượng**                        | Thời gian chạy, ví dụ `47s` hoặc `1m 40s`                                |
| (6) | **Lỗi**                               | Lý do lỗi. Nội dung dài bị cắt bớt, đưa chuột vào để đọc đầy đủ          |

### Trạng thái

| Trạng thái                     | Ý nghĩa                                                                  | Bạn cần làm gì                                                                                                                    |
| ------------------------------ | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| **Thành công** (xanh)          | Chạy xong, không có tệp lỗi                                              | Không cần làm gì                                                                                                                  |
| **Thành công một phần** (vàng) | Chạy xong nhưng có tệp không lấy được                                    | Đọc cột **Lỗi**, kiểm tra tệp đó ở nguồn. Cần gấp thì tải hóa đơn lên thủ công                                                    |
| **Đăng nhập thất bại** (đỏ)    | Nguồn từ chối tài khoản: sai mật khẩu, quyền truy cập hoặc mã đã hết hạn | Đăng nhập lại ở **Hóa đơn đầu vào**. Với **Email** và **Cổng thuế**, hệ thống **ngừng tự chạy** tài khoản này cho đến khi bạn sửa |
| **Không kết nối được** (đỏ)    | Nguồn không trả lời hoặc mạng lỗi                                        | Thường tự hết: hệ thống thử lại ở lần chạy kế tiếp. Lặp lại nhiều lần thì kiểm tra nguồn đó                                       |

### Bốn con số

Tính theo **tệp**. Với email là tệp đính kèm; một thư bị bỏ qua cả thư tính là một.

| Con số       | Ý nghĩa                                                                    |
| ------------ | -------------------------------------------------------------------------- |
| **Tìm thấy** | Tổng số tệp đã xử lý, bằng đã nhận + bỏ qua + lỗi                          |
| **Đã nhận**  | Đã gửi vào danh sách **Hóa đơn** để đọc                                    |
| **Bỏ qua**   | Đã nhận từ trước, hoặc không phải loại tệp cần lấy. Màu vàng khi lớn hơn 0 |
| **Lỗi**      | Không tải được. Màu đỏ khi lớn hơn 0                                       |

Ví dụ trong ảnh: `6 / 4 / 1 / 1` nghĩa là tìm thấy 6 tệp, nhận 4, bỏ qua 1, lỗi 1.

- `0 / 0 / 0 / 0` là bình thường: lần đó không có hóa đơn mới.
- Dấu `—` nghĩa là lần chạy không có số liệu, thường vì dừng trước khi đọc được tệp nào.
- **Đã nhận** chưa chắc thành hóa đơn dùng được: hệ thống còn kiểm tra trùng, đọc nội dung và kiểm tra hợp lệ ở bước sau. Xem kết quả cuối cùng trong danh sách **Hóa đơn**.
- Một lần lấy nhiều dữ liệu có thể được chia thành nhiều dòng liên tiếp.

---

## 4. Lọc nhật ký đồng bộ

![Thanh lọc: (1) Nguồn, (2) Tài khoản, (3) Trạng thái, (4) Đơn vị, (5) khoảng thời gian kết thúc, (6) tải lại](/static/img/nhat-ky-hoa-don-02-bo-loc.png)

| Số  | Bộ lọc         | Ghi chú                                                                                                           |
| --- | -------------- | ----------------------------------------------------------------------------------------------------------------- |
| (1) | **Nguồn**      | Chọn nguồn khác sẽ xóa lựa chọn ở **Tài khoản**                                                                   |
| (2) | **Tài khoản**  | Chỉ gồm tài khoản đã từng đồng bộ, kể cả tài khoản đã xóa. Khi đã chọn **Nguồn**, chỉ hiện tài khoản của nguồn đó |
| (3) | **Trạng thái** | Lọc theo bốn trạng thái ở [mục 3](#trạng-thái)                                                                    |
| (4) | **Đơn vị**     | Lọc theo đơn vị gắn với tài khoản                                                                                 |
| (5) | **Kết thúc**   | Khoảng ngày kết thúc                                                                                              |
| (6) | Tải lại        | Lấy dữ liệu mới nhất, giữ nguyên bộ lọc                                                                           |

Các bộ lọc kết hợp với nhau. **Xóa bộ lọc** xuất hiện khi có ít nhất một bộ lọc đang bật.

> Bộ lọc nằm trong địa chỉ trang. Sao chép địa chỉ gửi cho quản trị viên khác để họ mở đúng danh sách bạn đang xem.

---

## 5. Tìm và xử lý lần đồng bộ lỗi

Tình huống: kế toán báo mấy hôm nay không thấy hóa đơn gửi qua email.

1. Chọn **Nguồn** là **Email** (1).
2. Chọn **Trạng thái** là **Đăng nhập thất bại** (2).
3. Xem dòng mới nhất (3), đưa chuột vào cột **Lỗi** (4) để đọc đầy đủ lý do.

![Kết quả lọc: (1) nguồn Email, (2) trạng thái Đăng nhập thất bại, (3) trạng thái của dòng mới nhất, (4) lý do lỗi](/static/img/nhat-ky-hoa-don-04-tim-loi-dang-nhap.png)

4. Vào **Quản trị › Cấu hình hóa đơn › Hóa đơn đầu vào**, mở nguồn **Email** và đăng nhập lại hộp thư đó.
5. Mở trang **Hóa đơn**, bấm **Đồng bộ ngay** trên thẻ của nguồn **Email**, không cần chờ lịch.
6. Quay lại **Nhật ký**, bấm tải lại. Dòng mới nhất của hộp thư phải là **Thành công**.

Không có dòng **Đăng nhập thất bại** nào? Thử trạng thái **Không kết nối được**. Nếu mọi dòng đều **Thành công** với số đã nhận bằng 0 thì nguồn vẫn hoạt động; hãy kiểm tra hóa đơn đã thực sự được gửi đến hộp thư đó chưa.

---

## 6. Tab Tra cứu cổng thuế

Tab này ghi **lần tra cứu đầu tiên** của mỗi hóa đơn và **mỗi lần kết quả thay đổi**. Lần tra cứu có kết quả giống lần trước không hiện ở đây.

![Tab Tra cứu cổng thuế: (1) ô tìm theo số hóa đơn, (2) lọc Kích hoạt, (3) lọc Thời điểm, (4) số hóa đơn mở trang chi tiết, (5) thay đổi từ Hóa đơn mới sang Hóa đơn đã bị thay thế](/static/img/nhat-ky-hoa-don-05-tab-tra-cuu.png)

| Số  | Thành phần              | Ghi chú                                                                             |
| --- | ----------------------- | ----------------------------------------------------------------------------------- |
| (1) | **Tìm theo số hóa đơn** | Gõ một phần của số cũng được, ví dụ `004`                                           |
| (2) | **Kích hoạt**           | Lý do tra cứu, xem bảng bên dưới                                                    |
| (3) | **Thời điểm**           | Khoảng ngày tra cứu                                                                 |
| (4) | **Số hóa đơn**          | Bấm để mở hóa đơn, tại phần kết quả tra cứu. Dòng nhỏ bên dưới là mẫu số và ký hiệu |
| (5) | **Thay đổi**            | Kết quả trước → kết quả sau                                                         |

**Kích hoạt:**

| Giá trị              | Ý nghĩa                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Khi nhận hóa đơn** | Tra cứu lúc hóa đơn mới vào hệ thống                                                                           |
| **Định kỳ**          | Theo lịch của [Tra cứu định kỳ](periodic-invoice-lookup.md)               |
| **Chạy ngay**        | Quản trị viên bấm [Tra cứu ngay](periodic-invoice-lookup.md#tra-cứu-ngay) |

**Cách đọc cột Thay đổi:**

- Dòng chỉ có một giá trị, ví dụ "Hóa đơn: Hóa đơn mới", là lần tra cứu đầu tiên.
- Dòng có mũi tên, ví dụ "Hóa đơn: Hóa đơn mới → Hóa đơn đã bị thay thế", là một thay đổi.
- Tên dòng (Hóa đơn, Người bán, Chữ ký số) **màu đỏ** là thay đổi xấu cần chú ý: hóa đơn bị thay thế, điều chỉnh hoặc hủy; người bán hoặc chữ ký số từ **Đạt** thành **Chưa khớp**.

| Dòng          | Các giá trị có thể gặp                                                                                                 |
| ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Hóa đơn**   | Hóa đơn mới, Hóa đơn thay thế, Hóa đơn điều chỉnh, Hóa đơn đã bị thay thế, Hóa đơn đã bị điều chỉnh, Hóa đơn đã bị hủy |
| **Người bán** | Đạt, Khớp một phần, Chưa khớp, Không kiểm tra được                                                                     |
| **Chữ ký số** | Đạt, Khớp một phần, Chưa khớp, Không kiểm tra được                                                                     |

> Phân biệt **Hóa đơn thay thế** (hóa đơn mới, lập để thay cho hóa đơn khác) với **Hóa đơn đã bị thay thế** (hóa đơn cũ, đã có hóa đơn khác thay cho nó).

---

## 7. Cài đặt thời gian giữ nhật ký

1. Bấm **Cài đặt nhật ký** ở góc phải đầu trang.
2. Nhập số ngày vào **Giữ nhật ký đồng bộ (ngày)** (1), từ 7 đến 365. Mặc định là 90.
3. Bấm **Lưu** (2). Nút chỉ bấm được khi giá trị đã thay đổi.

![Hộp thoại Cài đặt nhật ký: (1) ô Giữ nhật ký đồng bộ (ngày) đang nhập 180, (2) nút Lưu](/static/img/nhat-ky-hoa-don-06-cai-dat-nhat-ky.png)

**Cần biết:**

- Chỉ áp dụng cho tab **Đồng bộ nguồn**. Lịch sử ở tab **Tra cứu cổng thuế** không bị xóa theo cài đặt này.
- Mục cũ hơn số ngày đã chọn được xóa mỗi ngày một lần và **không khôi phục được**. Trước khi giảm số ngày, hãy chắc chắn không còn cần nhật ký cũ.
- Tăng số ngày không lấy lại những mục đã xóa.
- Xóa nhật ký không ảnh hưởng đến hóa đơn đã nhận.
- Nhập ngoài khoảng 7–365, hệ thống tự đưa về giới hạn gần nhất.

---

## 8. Ví dụ trọn vẹn

**Yêu cầu:** đầu mỗi tuần, quản trị viên của Công ty Mẫu kiểm tra nhanh các nguồn hóa đơn và những hóa đơn có vấn đề trong tuần trước.

1. Vào **Quản trị › Cấu hình hóa đơn › Nhật ký**, tab **Đồng bộ nguồn**.
2. Chọn khoảng **Kết thúc** là 7 ngày vừa qua.
3. Lọc **Trạng thái** = **Đăng nhập thất bại**. Có dòng nào thì xử lý theo [mục 5](#5-tìm-và-xử-lý-lần-đồng-bộ-lỗi).
4. Đổi **Trạng thái** = **Không kết nối được**. Một vài dòng rải rác là bình thường. Cùng một tài khoản lỗi liên tục thì kiểm tra nguồn đó.
5. Đổi **Trạng thái** = **Thành công một phần**. Đọc cột **Lỗi**, lấy tệp bị lỗi và tải lên thủ công nếu cần.
6. Chuyển sang tab **Tra cứu cổng thuế**, chọn **Thời điểm** là 7 ngày vừa qua và **Kích hoạt** = **Định kỳ**.
7. Tìm các dòng có tên màu đỏ. Bấm số hóa đơn để xem chi tiết và báo cho người phụ trách.
8. **Kết quả cần đạt:** lần chạy mới nhất của mọi tài khoản là **Thành công**, và mỗi hóa đơn có thay đổi xấu đã có người xử lý.

---

## 9. Xử lý lỗi thường gặp

| Hiện tượng                                                          | Nguyên nhân và cách xử lý                                                                                                                                     |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Không thấy menu **Nhật ký**                                         | Tài khoản không có vai trò Quản trị, hoặc tổ chức chưa bật tính năng hóa đơn                                                                                  |
| "Chưa có lần đồng bộ nào"                                           | Chưa kết nối nguồn nào, nguồn chưa đến giờ chạy, hoặc bộ lọc quá hẹp. Bấm **Xóa bộ lọc**, rồi kiểm tra **Hóa đơn đầu vào**                                    |
| "Chưa có lượt tra cứu nào"                                          | Chưa có hóa đơn nào được tra cứu, hoặc bộ lọc quá hẹp                                                                                                         |
| "Không tải được nhật ký"                                            | Kiểm tra kết nối mạng rồi tải lại                                                                                                                             |
| Vừa bấm đồng bộ nhưng chưa thấy dòng mới                            | Lần đang chạy chưa hiện. Chờ chạy xong rồi bấm tải lại                                                                                                        |
| Tài khoản Email hoặc Cổng thuế không có dòng mới nữa                | Lần cuối có thể là **Đăng nhập thất bại**, hệ thống đang chờ bạn đăng nhập lại. Cũng có thể gói đã hết hạn mức hóa đơn hoặc dung lượng nên các nguồn tạm dừng |
| Đã nhận nhiều nhưng danh sách **Hóa đơn** có ít hơn                 | Một số tệp trùng với hóa đơn đã có, hoặc đang được đọc                                                                                                        |
| Tra cứu ngay xong nhưng tab **Tra cứu cổng thuế** không có dòng mới | Kết quả không thay đổi nên không ghi thêm. Xem **Tra cứu lần cuối** trên hóa đơn để xác nhận                                                                  |
| Không còn nhật ký đồng bộ cũ                                        | Đã quá số ngày giữ. Không khôi phục được; tăng số ngày để giữ lâu hơn từ nay về sau                                                                           |

---

**Xem thêm:** [Tra cứu định kỳ](periodic-invoice-lookup.md)
