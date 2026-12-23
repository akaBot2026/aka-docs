---
title: "Biểu mẫu đề nghị thanh toán"
description: "Quản trị viên thiết kế biểu mẫu PDF của một loại đề nghị: thêm trường, chỉnh kiểu chữ, bảng chi phí, logo, sao chép biểu mẫu và phát hành."
id: payment-request-form
sidebar_label: Biểu mẫu đề nghị thanh toán
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Biểu mẫu đề nghị thanh toán

Tab **Biểu mẫu đề nghị thanh toán** quyết định tờ giấy đề nghị (PDF) của một loại đề nghị trông như thế nào: tiêu đề, logo, thông tin nào được in, bảng chi phí và ô ký. Tài liệu này đi qua toàn bộ trình thiết kế, từ thêm một trường đến phát hành.

> Tên công ty, trường và số tiền trong ảnh là dữ liệu mẫu. Số trong vòng tròn cam trên ảnh khớp với số trong ngoặc ở phần chữ ngay bên cạnh.

## Mục lục

1. [Trước khi bắt đầu](#1-trước-khi-bắt-đầu)
2. [Mở trình thiết kế](#2-mở-trình-thiết-kế)
3. [Thêm trường vào biểu mẫu](#3-thêm-trường-vào-biểu-mẫu)
4. [Chỉnh vị trí và kiểu chữ](#4-chỉnh-vị-trí-và-kiểu-chữ)
5. [Chữ cố định và chữ kèm giá trị](#5-chữ-cố-định-và-chữ-kèm-giá-trị)
6. [Bảng chi phí, người thụ hưởng và quy trình phê duyệt](#6-bảng-chi-phí-người-thụ-hưởng-và-quy-trình-phê-duyệt)
7. [Logo và hình ảnh](#7-logo-và-hình-ảnh)
8. [Sao chép biểu mẫu từ loại khác](#8-sao-chép-biểu-mẫu-từ-loại-khác)
9. [Lưu và phát hành](#9-lưu-và-phát-hành)
10. [Biểu mẫu sau khi nộp](#10-biểu-mẫu-sau-khi-nộp)
11. [Ví dụ trọn vẹn](#11-ví-dụ-trọn-vẹn-in-thêm-số-tiền-bằng-chữ)
12. [Xử lý lỗi thường gặp](#12-xử-lý-lỗi-thường-gặp)

---

## 1. Trước khi bắt đầu

**Quyền cần có:** vai trò **Vận hành** hoặc **Quản trị**.

**Nên làm trước:**

- Hoàn tất các trường ở tab **Luồng đề nghị** và bấm **Lưu**. Biểu mẫu chỉ in được những trường mà loại đề nghị có.
- Chuẩn bị tệp logo và tên đơn vị in ở đầu trang.
- Dùng máy tính màn hình rộng để dễ thao tác.

Mỗi loại đề nghị có sẵn một biểu mẫu mặc định, nên bạn chỉ cần sửa những chỗ khác biệt.

**Thay đổi có hiệu lực khi nào?**

| Thao tác         | Ở đâu                | Kết quả                                                                  |
| ---------------- | -------------------- | ------------------------------------------------------------------------ |
| **Lưu biểu mẫu** | Trong trình thiết kế | Lưu ngay vào bản nháp, **không cần** bấm Lưu của trang                   |
| **Phát hành**    | Góc phải đầu trang   | Tạo phiên bản mới. Từ lúc này các đề nghị nộp sau đó mới in theo mẫu mới |

---

## 2. Mở trình thiết kế

1. Vào **Cấu hình › Loại đề nghị**, bấm biểu tượng bút ở loại cần sửa.
2. Chọn tab **Biểu mẫu đề nghị thanh toán** (1). Bản xem trước (3) hiện ra với giá trị mẫu đặt trong dấu `<<…>>`.
3. Bấm **Chỉnh sửa biểu mẫu** (2).

![Tab Biểu mẫu đề nghị thanh toán: (1) tab đang chọn, (2) nút Chỉnh sửa biểu mẫu, (3) bản xem trước với giá trị mẫu](/static/img/bieu-mau-de-nghi-thanh-toan-01-tab-bieu-mau.png)

Trình thiết kế mở toàn màn hình:

![Trình thiết kế: (1) danh sách trường khả dụng, (2) nút thêm chữ, bảng, ảnh, (3) khung vẽ, (4) Danh sách trường, (5) Sao chép từ…, (6) Đặt lại, (7) Lưu biểu mẫu, (8) Đóng](/static/img/bieu-mau-de-nghi-thanh-toan-02-trinh-thiet-ke.png)

| Số  | Thành phần           | Dùng để                                                                                         |
| --- | -------------------- | ----------------------------------------------------------------------------------------------- |
| (1) | **Trường khả dụng**  | Các trường của loại đề nghị này. Bấm để thêm vào biểu mẫu                                       |
| (2) | Chữ, bảng, ảnh       | Kéo vào khung vẽ để thêm thành phần tự do                                                       |
| (3) | Khung vẽ             | Trang giấy A4. Viền hồng là lề 10 mm, không đặt nội dung vào đó                                 |
| (4) | **Danh sách trường** | Mọi thành phần đang có. Bấm để chọn, kéo để đổi thứ tự. Biểu tượng khóa là chữ hoặc ảnh cố định |
| (5) | **Sao chép từ…**     | Lấy biểu mẫu của loại khác, xem [mục 8](#8-sao-chép-biểu-mẫu-từ-loại-khác)                      |
| (6) | **Đặt lại**          | Quay về bản đã lưu gần nhất, bỏ mọi thay đổi sau đó                                             |
| (7) | **Lưu biểu mẫu**     | Lưu thiết kế vào bản nháp                                                                       |
| (8) | **Đóng**             | Về lại tab. Thay đổi chưa lưu vẫn được giữ cho đến khi bạn rời tab                              |

Thanh đen ở cuối khung vẽ dùng để phóng to, thu nhỏ, vừa chiều rộng, vừa chiều cao. Nút **…** dùng để thêm hoặc xóa trang.

---

## 3. Thêm trường vào biểu mẫu

1. Gõ tên trường vào ô tìm kiếm (1). Không cần gõ dấu, ví dụ `tong tien`. Tìm theo mã trường cũng được.
2. Bấm vào trường cần thêm (2).
3. Trường xuất hiện **bên dưới thành phần thấp nhất của trang 1** (3). Kéo nó đến vị trí mong muốn.

![Thêm trường Tổng tiền bằng chữ: (1) ô tìm kiếm, (2) trường vừa bấm đã chuyển sang mờ, (3) trường mới trên khung vẽ](/static/img/bieu-mau-de-nghi-thanh-toan-03-them-truong.png)

Trường đã có trên biểu mẫu thì mờ đi, rê chuột sẽ thấy "Đã có trên biểu mẫu.".

**Các nhóm trường:**

| Nhóm                  | Ví dụ                                                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Đề nghị**           | Mã đề nghị, Ngày lập, Tổng tiền, Tổng tiền bằng chữ, thông tin người đề nghị, số tiền đã tạm ứng / phải thanh toán / phải hoàn trả |
| **Tổng quan**         | Các trường ở bước Tổng quan                                                                                                        |
| **Thông tin chi phí** | Các trường ở phần Thông tin chung bảng kê                                                                                          |
| **Thanh toán**        | Hình thức thanh toán và các trường chung của bước Thanh toán                                                                       |
| **Phần lặp lại**      | Bảng Chi phí, Người thụ hưởng, Quy trình phê duyệt                                                                                 |

Trường thêm từ danh sách chỉ in **giá trị**, không in tên. Để có chữ đứng trước, xem [mục 5](#5-chữ-cố-định-và-chữ-kèm-giá-trị).

---

## 4. Chỉnh vị trí và kiểu chữ

Bấm vào một thành phần trên khung vẽ. Bảng bên phải chuyển thành **Sửa trường**.

![Sửa trường Người yêu cầu: (1) trường đang chọn, (2) nút xóa, (3) vị trí X và Y, (4) Rộng và Cao, (5) phông chữ, cỡ chữ, giãn chữ, (6) định dạng và căn lề](/static/img/bieu-mau-de-nghi-thanh-toan-04-thuoc-tinh-truong-chu.png)

| Số  | Mục                                     | Ý nghĩa                                                                                  |
| --- | --------------------------------------- | ---------------------------------------------------------------------------------------- |
| (1) | Trường đang chọn                        | Kéo để di chuyển, kéo các chấm xanh để đổi kích thước                                    |
| (2) | Dấu **×**                               | Xóa khỏi biểu mẫu. Dữ liệu của đề nghị không bị ảnh hưởng                                |
| (3) | **X**, **Y**                            | Khoảng cách tính bằng mm từ mép trái và mép trên trang. Dùng để căn thẳng hàng chính xác |
| (4) | **Rộng**, **Cao**                       | Kích thước khung chữ (mm)                                                                |
| (5) | **Phông chữ**, **Cỡ chữ**, **Giãn chữ** | Kiểu chữ                                                                                 |
| (6) | **Định dạng**                           | Gạch ngang, gạch chân, căn trái / giữa / phải / đều, căn trên / giữa / dưới              |
| –   | **Căn chỉnh**                           | Căn thành phần theo trang, hoặc căn nhiều thành phần với nhau khi chọn nhiều             |
| –   | **Tràn chữ**, **Tự co cỡ chữ**          | Cách xử lý khi nội dung dài hơn khung                                                    |

- **Không đổi Tên và Loại** của trường lấy từ danh sách. Hệ thống dùng tên này để tìm giá trị.
- Để khung rộng hơn nội dung dự kiến. Tên nhà cung cấp hoặc mục đích thanh toán thật thường dài hơn giá trị mẫu.
- Để quay lại Danh sách trường, bấm nút ba gạch ở góc trái bảng.

---

## 5. Chữ cố định và chữ kèm giá trị

### Chữ kèm giá trị

Một khung chữ có thể chứa cả chữ và giá trị. Giá trị viết trong hai dấu ngoặc nhọn: `{{mã trường}}`.

1. Thêm trường từ danh sách, ví dụ **Tổng tiền bằng chữ**. Khung hiện `{{request.totalInWords}}`.
2. Bấm đúp vào khung để sửa chữ.
3. Gõ thêm phần chữ, giữ nguyên phần trong ngoặc: `Bằng chữ: {{request.totalInWords}}`.
4. Bấm ra ngoài để kết thúc.

![Khung chữ đã sửa: (1) Bằng chữ: đứng trước giá trị tổng tiền bằng chữ](/static/img/bieu-mau-de-nghi-thanh-toan-05-nhan-va-bien.png)

Một khung có thể chứa nhiều giá trị, ví dụ `{{request.id}} ngày {{request.createdAt}}`. Đừng tự đoán mã: hãy thêm trường từ danh sách rồi chép phần trong ngoặc.

### Chữ cố định

Để sửa chữ có sẵn như tiêu đề, tên đơn vị, lời cam đoan: chọn khung, đánh dấu **Cho phép sửa** nếu chưa sửa được, bấm đúp và gõ chữ mới.

Để thêm chữ mới: kéo nút chữ ở thanh bên trái khung vẽ vào trang, bấm đúp và gõ nội dung.

> **Gõ xong hãy bỏ đánh dấu Cho phép sửa.** Khung chữ không có `{{…}}` mà vẫn đánh dấu Cho phép sửa được hiểu là ô chờ dữ liệu, nên **in ra trống** dù trên khung vẽ vẫn thấy chữ. Khung có `{{…}}` thì không bị ảnh hưởng.

---

## 6. Bảng chi phí, người thụ hưởng và quy trình phê duyệt

Ba bảng này nằm trong nhóm **Phần lặp lại**. Mỗi dòng dữ liệu in thành một dòng của bảng, và bảng tự sang trang khi dài.

| Bảng                    | Cột mặc định                                         | Mỗi dòng là                        |
| ----------------------- | ---------------------------------------------------- | ---------------------------------- |
| **Chi phí**             | Mô tả chi phí, Tổng tiền                             | Một khoản chi                      |
| **Người thụ hưởng**     | Số tài khoản, Tên người nhận, Tên ngân hàng, Số tiền | Một người nhận tiền                |
| **Quy trình phê duyệt** | STT, Nội Dung, Chữ ký                                | Một bước duyệt. Ba cột này cố định |

Trường kiểu **Bảng** mà bạn tạo ở Luồng đề nghị cũng được thêm từ danh sách như một bảng.

### Chọn cột hiển thị

1. Bấm vào bảng (1) trên khung vẽ.
2. Ở bảng **Sửa trường**, cuộn xuống cuối tới mục **Cột hiển thị**.
3. Đánh dấu cột cần in (2), bỏ đánh dấu cột không cần.
4. Bấm **↑ / ↓** (3) để đổi thứ tự cột.

![Chọn cột cho bảng Chi phí: (1) bảng đang chọn, (2) ô đánh dấu cột Khoản mục ngân sách, (3) nút đổi thứ tự](/static/img/bieu-mau-de-nghi-thanh-toan-06-cot-cua-bang.png)

- Thêm hoặc bớt cột thì các cột **chia đều lại** chiều rộng. Hãy chọn đủ cột trước, rồi mới bấm đúp vào bảng và kéo vạch giữa các cột để chỉnh độ rộng.
- Không nên in quá nhiều cột trên khổ A4 dọc. Bốn đến năm cột là dễ đọc.
- Khoản chi có nhiều dòng phân bổ thì mỗi phân bổ in một dòng chữ trong cùng ô.

### Các mục khác của bảng

| Mục                                           | Dùng để                                                      |
| --------------------------------------------- | ------------------------------------------------------------ |
| **Hiện tiêu đề**                              | In dòng tên cột                                              |
| **Lặp tiêu đề mỗi trang**                     | In lại tên cột ở trang sau. Nên bật khi bảng có thể dài      |
| **Kiểu bảng**, **Kiểu tiêu đề**, **Kiểu cột** | Viền, màu, cỡ chữ, căn ngang từng cột. Cột tiền nên căn phải |

> Đừng dùng nút bảng ở thanh bên trái để in dữ liệu của đề nghị. Bảng tạo bằng nút đó không gắn với dữ liệu nên bị báo không khả dụng. Hãy thêm bảng từ danh sách trường khả dụng.

---

## 7. Logo và hình ảnh

**Đổi logo:**

1. Bấm vào logo trên khung vẽ.
2. Đánh dấu **Cho phép sửa**.
3. Bấm đúp vào logo, rồi bấm nút **x** nhỏ ở góc trên bên trái của ảnh để bỏ ảnh cũ.
4. Bấm vào ô trống và chọn tệp ảnh mới.
5. Chỉnh **Rộng**, **Cao**. **Cách co ảnh** quyết định ảnh vừa khung thế nào.

**Thêm ảnh khác:** kéo nút ảnh ở thanh bên trái khung vẽ vào trang rồi chọn tệp.

Ảnh lớn được tự thu nhỏ khi lưu, vẫn đủ nét để in.

---

## 8. Sao chép biểu mẫu từ loại khác

1. Bấm **Sao chép từ…** trong trình thiết kế.
2. Chọn loại nguồn (1).
3. Đọc phần kiểm tra (2): các trường mà loại đang sửa không có, nên sẽ để trống khi in.
4. Bấm **Sao chép biểu mẫu** (3).

![Hộp thoại Sao chép biểu mẫu: (1) loại nguồn, (2) ba trường sẽ để trống, (3) nút Sao chép biểu mẫu](/static/img/bieu-mau-de-nghi-thanh-toan-07-sao-chep-bieu-mau.png)

Thiết kế trên khung vẽ bị thay **toàn bộ** nhưng chưa được lưu. Nếu có trường không dùng được, cảnh báo (1) liệt kê mã của chúng. Xóa các khung đó cùng nhãn đi kèm, hoặc bấm **Đặt lại** (2) để quay về thiết kế cũ.

![Sau khi sao chép: (1) cảnh báo Một số trường không khả dụng, (2) nút Đặt lại](/static/img/bieu-mau-de-nghi-thanh-toan-08-truong-khong-kha-dung.png)

Cảnh báo này **không chặn** lưu hay phát hành, nên hãy xử lý hết trước khi phát hành.

---

## 9. Lưu và phát hành

1. Bấm **Lưu biểu mẫu**. Thông báo "Đã lưu biểu mẫu đề nghị thanh toán." hiện ra.
2. Bấm **Đóng** và xem lại bản xem trước. Với biểu mẫu nhiều trang, cuộn xem hết.
3. Nhãn đầu trang ghi "Có thay đổi chưa phát hành" (1). Bấm **Phát hành** (2) rồi xác nhận.

![Sau khi lưu biểu mẫu: (1) nhãn Có thay đổi chưa phát hành, (2) nút Phát hành](/static/img/bieu-mau-de-nghi-thanh-toan-09-phat-hanh.png)

Phát hành áp dụng **mọi** thay đổi đã lưu của loại đề nghị, kể cả ở các tab khác.

Nếu rời tab khi chưa lưu, hệ thống hỏi "Bỏ các thay đổi chưa lưu của biểu mẫu đề nghị thanh toán?". Chọn **Tiếp tục chỉnh sửa** để quay lại lưu, hoặc **Rời đi không lưu** để bỏ.

---

## 10. Biểu mẫu sau khi nộp

- Khi đề nghị được nộp, hệ thống tạo tệp PDF theo biểu mẫu của **phiên bản lúc nộp** và niêm phong bằng chữ ký số.
- Tệp được tạo lại khi có người ký duyệt, khi điều kiện trong luồng phê duyệt được quyết định, và khi đề nghị bị trả lại được nộp lại.
- Ở bảng Quy trình phê duyệt, ô chữ ký in ảnh chữ ký cùng thời gian và tên người ký. Bước chưa chắc sẽ chạy có ghi "(nếu áp dụng)".
- Đề nghị đã nộp **không đổi theo mẫu mới** khi bạn phát hành phiên bản khác.
- Tải tệp bằng **Tải phiếu đã ký** ở trang chi tiết đề nghị. Người nhận kiểm tra tệp gốc ở trang **Xác thực chứng từ đã ký**, không cần đăng nhập.

---

## 11. Ví dụ trọn vẹn: in thêm số tiền bằng chữ

**Yêu cầu:** in "Bằng chữ: …" dưới dòng Tổng cộng, và thêm cột Khoản mục ngân sách vào bảng chi phí.

1. Mở **Cấu hình › Loại đề nghị**, bấm biểu tượng bút, chọn tab **Biểu mẫu đề nghị thanh toán**, bấm **Chỉnh sửa biểu mẫu**.
2. Gõ `tong tien` vào ô tìm kiếm, bấm **Tổng tiền bằng chữ**. Trường nằm ở cuối trang.
3. Bấm đúp vào khung vừa thêm, sửa thành `Bằng chữ: {{request.totalInWords}}`.
4. Kéo khung lên dưới dòng **Tổng cộng**. Nếu thiếu chỗ, kéo các phần bên dưới xuống trước.
5. Bấm vào bảng **Chi phí**, cuộn tới **Cột hiển thị**, đánh dấu **Khoản mục ngân sách**, dùng **↑** để đưa cột về giữa.
6. Bấm **Lưu biểu mẫu**, rồi **Đóng**. Kiểm tra bản xem trước: chữ không bị cắt, không đè lên nhau.
7. Bấm **Phát hành** và xác nhận.
8. **Kiểm tra lại:** nộp một đề nghị thử, mở phiếu và đối chiếu số tiền bằng chữ, cột khoản mục ngân sách.

---

## 12. Xử lý lỗi thường gặp

| Hiện tượng                                   | Nguyên nhân và cách xử lý                                                                                                                                                                                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Đã lưu nhưng đề nghị mới vẫn in mẫu cũ       | Chưa **Phát hành**                                                                                                                                                                                                                                     |
| Đề nghị đã nộp vẫn in mẫu cũ                 | Đúng thiết kế: đề nghị giữ phiên bản lúc nộp                                                                                                                                                                                                           |
| Cảnh báo "Một số trường không khả dụng"      | Trường đã bị xóa hoặc đổi mã ở Luồng đề nghị, hoặc chép từ loại khác. Xóa khung đó, hoặc thêm lại trường từ danh sách                                                                                                                                  |
| Chữ thấy trên khung vẽ nhưng in ra trống     | Khung chữ cố định đang đánh dấu **Cho phép sửa**. Bỏ đánh dấu                                                                                                                                                                                          |
| Trường in ra trống dù không có cảnh báo      | Người đề nghị không điền trường đó, hoặc trường đang bị ẩn theo điều kiện                                                                                                                                                                              |
| Chỗ cần bảng lại in ra số dòng               | Trường kiểu Bảng đang được đặt trong khung chữ. Xóa khung và thêm lại từ danh sách                                                                                                                                                                     |
| Không thấy trường vừa tạo trong danh sách    | Kiểm tra trường đã được **Áp dụng** và **Lưu** ở tab Luồng đề nghị, rồi mở lại trình thiết kế                                                                                                                                                          |
| Chữ bị cắt hoặc đè lên nhau                  | Tăng **Rộng**, **Cao**, đổi **Tràn chữ**, hoặc bật **Tự co cỡ chữ**                                                                                                                                                                                    |
| Độ rộng cột bị chia đều lại                  | Do vừa thêm hoặc bớt cột. Chỉnh lại độ rộng sau khi đã chọn đủ cột                                                                                                                                                                                     |
| Sửa hỏng, muốn quay lại                      | Chưa lưu: bấm **Đặt lại**. Đã lưu: bấm **Lịch sử** ở đầu trang, chọn phiên bản, bấm **Khôi phục**, rồi **Lưu** và **Phát hành**. Khôi phục áp dụng cho cả các tab khác, và không đưa được về biểu mẫu mặc định nếu phiên bản đó chưa từng sửa biểu mẫu |
| "Không thể lưu biểu mẫu đề nghị thanh toán." | Kiểm tra kết nối mạng rồi lưu lại. Nếu vừa thêm ảnh lớn, thử ảnh nhỏ hơn                                                                                                                                                                               |

---

**Xem thêm:** [Luồng đề nghị](request-flow.md) · [Luồng phê duyệt](approval-flow.md)
