---
title: "Tra cứu hóa đơn định kỳ"
description: "Quản trị viên cấu hình Tra cứu định kỳ để hệ thống tự tra cứu lại hóa đơn đã nhận trên cổng thuế, ghi lại thay đổi và báo khi hóa đơn bị thay thế, điều chỉnh hoặc hủy."
id: periodic-invoice-lookup
sidebar_label: Tra cứu hóa đơn định kỳ
sidebar_position: 16
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Tra cứu hóa đơn định kỳ

Một hóa đơn hợp lệ lúc nhận vẫn có thể bị người bán thay thế, điều chỉnh hoặc hủy sau đó. **Tra cứu định kỳ** tự tra cứu lại các hóa đơn đã nhận trên cổng thuế theo chu kỳ, ghi lại thay đổi và báo cho người đang dùng hóa đơn đó trong đề nghị thanh toán (ĐNTT).

> Tên công ty, mã số thuế, email và hóa đơn trong ảnh là dữ liệu mẫu. Số trong vòng tròn cam trên ảnh khớp với số trong ngoặc ở phần chữ ngay bên cạnh.

## Mục lục

1. [Trước khi bắt đầu](#1-trước-khi-bắt-đầu)
2. [Bật tra cứu định kỳ](#2-bật-tra-cứu-định-kỳ)
3. [Chọn hóa đơn cần tra cứu](#3-chọn-hóa-đơn-cần-tra-cứu)
4. [Hóa đơn nào được tra cứu](#4-hóa-đơn-nào-được-tra-cứu)
5. [Theo dõi tiến độ và tra cứu ngay](#5-theo-dõi-tiến-độ-và-tra-cứu-ngay)
6. [Xem kết quả trên hóa đơn](#6-xem-kết-quả-trên-hóa-đơn)
7. [Thông báo khi hóa đơn đổi trạng thái](#7-thông-báo-khi-hóa-đơn-đổi-trạng-thái)
8. [Khi cổng thuế lỗi hoặc hết hạn mức](#8-khi-cổng-thuế-lỗi-hoặc-hết-hạn-mức)
9. [Ví dụ trọn vẹn](#9-ví-dụ-trọn-vẹn)
10. [Xử lý lỗi thường gặp](#10-xử-lý-lỗi-thường-gặp)

---

## 1. Trước khi bắt đầu

**Quyền cần có:** vai trò **Quản trị**. Vai trò Vận hành và thành viên không mở được trang này.

**Cần biết trước:**

- Cấu hình áp dụng cho **toàn tổ chức**, không riêng từng người hay từng đơn vị.
- Tính năng **tắt** theo mặc định.
- Mỗi lượt tra cứu, kể cả lượt thử lại, được tính vào hạn mức tra cứu thuế của gói đang dùng.
- Dùng máy tính. Trang không hỗ trợ điện thoại.

**Tra cứu định kỳ làm gì và không làm gì:**

| Có                                                 | Không                                                                                |
| -------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Cập nhật kết quả tra cứu cổng thuế trên hóa đơn    | Đổi trạng thái hóa đơn. Hóa đơn **Sẵn sàng** bị hủy sau đó vẫn hiện **Sẵn sàng**     |
| Ghi thay đổi vào **Lịch sử tra cứu**               | Sửa thông tin đã đọc từ hóa đơn (số, ngày, số tiền…)                                 |
| Báo cho người tạo và người đang duyệt ĐNTT có dùng | Sửa, trả lại hoặc dừng ĐNTT. Người nhận thông báo tự quyết định bước xử lý tiếp theo |

---

## 2. Bật tra cứu định kỳ

1. Vào **Quản trị › Cấu hình hóa đơn › Tra cứu định kỳ** (1).
2. Gạt công tắc (2) sang bật. Các dòng cài đặt hiện ra bên dưới.

![Trang Tra cứu định kỳ khi đang tắt: (1) mục Tra cứu định kỳ trong menu Cấu hình hóa đơn, (2) công tắc bật](/static/img/tra-cuu-dinh-ky-01-mo-trang.png)

3. Chỉnh các dòng cài đặt theo [mục 3](#3-chọn-hóa-đơn-cần-tra-cứu), rồi bấm **Lưu**.

> Gạt công tắc chưa có tác dụng cho đến khi bấm **Lưu**.

---

## 3. Chọn hóa đơn cần tra cứu

![Các dòng cài đặt: (1) Chu kỳ, (2) số ngày gần nhất, (3) Nguồn hóa đơn, (4) Tình trạng CQT, (5) Đơn vị áp dụng, (6) Bỏ chỉnh sửa chưa lưu, (7) Lưu](/static/img/tra-cuu-dinh-ky-02-cai-dat.png)

| Số  | Cài đặt                                       | Ý nghĩa                                                                                                        | Mặc định      |
| --- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------- |
| (1) | **Chu kỳ**                                    | Mỗi hóa đơn được tra cứu lại khoảng một lần trong mỗi chu kỳ. **Hằng tuần** = 7 ngày, **Hằng tháng** = 30 ngày | Hằng tuần     |
| (2) | **Tra cứu hóa đơn lập trong … ngày gần nhất** | Từ 1 đến 730 ngày, tính theo ngày lập. Hóa đơn không có ngày lập thì tính theo ngày nhận                       | 90            |
| (3) | **Nguồn hóa đơn**                             | Chỉ tra cứu hóa đơn đến từ các nguồn được chọn                                                                 | Tất cả nguồn  |
| (4) | **Tình trạng CQT**                            | **Hợp lệ**: hóa đơn Sẵn sàng. **Không hợp lệ**: hóa đơn Bị từ chối vì cổng thuế báo không hợp lệ               | Hợp lệ        |
| (5) | **Đơn vị áp dụng**                            | Để trống là mọi đơn vị. Chọn một đơn vị thì gồm cả các đơn vị trực thuộc                                       | Tất cả đơn vị |
| (6) | **Bỏ chỉnh sửa chưa lưu**                     | Quay về cấu hình đã lưu gần nhất                                                                               |               |
| (7) | **Lưu**                                       | Áp dụng cấu hình. Hiện thông báo "Đã lưu cấu hình nguồn hóa đơn"                                               |               |

**Lưu ý khi chỉnh:**

- Nhập số ngày ngoài khoảng 1–730 thì hệ thống tự đưa về giới hạn gần nhất khi bạn rời khỏi ô.
- **Nguồn hóa đơn** và **Tình trạng CQT** phải giữ ít nhất một lựa chọn. Lựa chọn cuối cùng bị khóa, không bỏ được.
- Chọn thêm **Không hợp lệ** khi muốn biết một hóa đơn từng bị từ chối nay đã hợp lệ trên cổng thuế hay chưa. Hóa đơn vẫn ở trạng thái Bị từ chối; bạn tự xem lại và xử lý.
- Rời trang khi chưa lưu, hệ thống hỏi "Bỏ các thay đổi chưa lưu?". Chọn **Tiếp tục chỉnh sửa** để ở lại.

**Nên chọn chu kỳ nào?**

| Tình huống                                         | Gợi ý                              |
| -------------------------------------------------- | ---------------------------------- |
| Thanh toán nhanh, cần phát hiện sớm hóa đơn bị hủy | **Hằng tuần**, 90 ngày             |
| Nhiều hóa đơn, hạn mức tra cứu có hạn              | **Hằng tháng**, giảm số ngày       |
| Cần rà lại hóa đơn cũ trước kỳ quyết toán          | **Hằng tháng**, tăng số ngày (365) |

Ước lượng số lượt dùng: _số hóa đơn trong phạm vi × số chu kỳ_. Ví dụ 300 hóa đơn, chu kỳ hằng tuần thì khoảng 1.300 lượt mỗi tháng; chu kỳ hằng tháng thì khoảng 300 lượt.

---

## 4. Hóa đơn nào được tra cứu

Hóa đơn phải **đủ thông tin để tra cứu**: mã số thuế người bán, ký hiệu và mẫu số, số hóa đơn, tổng tiền lớn hơn 0. Trong số đó, hệ thống tra cứu:

1. Hóa đơn khớp **tất cả** cài đặt ở mục 3: số ngày, nguồn, tình trạng và đơn vị.
2. Hóa đơn **Sẵn sàng** đang được dùng trong một ĐNTT đang duyệt, bị trả lại, đã duyệt hoặc đã thanh toán. Nhóm này **luôn được tra cứu**, dù nằm ngoài số ngày, nguồn hay đơn vị đã chọn.

**Không được tra cứu:**

- Hóa đơn chưa đọc xong, hoặc bị từ chối vì lý do khác (trùng, sai người mua…).
- Hóa đơn thiếu một trong các thông tin nêu trên.
- Tệp đính trực tiếp vào ĐNTT mà không gắn với hóa đơn nào trong danh sách **Hóa đơn**.

---

## 5. Theo dõi tiến độ và tra cứu ngay

Sau khi bật và lưu, cuối thẻ hiện tiến độ (1) và nút **Tra cứu ngay** (2).

![Cuối thẻ Tra cứu định kỳ: (1) tiến độ 5/6 đã tra cứu trong chu kỳ, 1 quá hạn, (2) nút Tra cứu ngay](/static/img/tra-cuu-dinh-ky-03-tien-do.png)

Ví dụ "5/6 đã tra cứu trong chu kỳ · 1 quá hạn" nghĩa là có 6 hóa đơn trong phạm vi, 5 hóa đơn đã được tra cứu trong 7 ngày qua, còn 1 hóa đơn chưa được tra cứu trong thời gian đó. Con số tự cập nhật khoảng 30 giây một lần.

**Lịch tự chạy như thế nào?** Hệ thống không tra cứu tất cả cùng lúc mà rải đều trong chu kỳ, hóa đơn lâu chưa tra cứu nhất làm trước. Hóa đơn quá hạn được làm bù dần, nên vài hóa đơn quá hạn ngay sau khi bật là bình thường.

### Tra cứu ngay

Dùng khi không muốn chờ lịch, ví dụ trước đợt thanh toán lớn.

1. Bấm **Tra cứu ngay**.
2. Thông báo (1) cho biết số hóa đơn đã đưa vào hàng đợi.
3. Nút đổi thành **Đang chạy: còn N hóa đơn** (2) và bị khóa cho đến khi chạy xong. Bạn có thể rời trang, việc tra cứu vẫn tiếp tục.

![Sau khi bấm Tra cứu ngay: (1) thông báo Đã đưa 5 hóa đơn vào hàng đợi tra cứu, (2) nút hiện Đang chạy: còn 5 hóa đơn](/static/img/tra-cuu-dinh-ky-04-dang-chay.png)

**Cần biết:**

- Hóa đơn vừa tra cứu trong **24 giờ** qua được bỏ qua. Vì vậy trong ảnh có 6 hóa đơn trong phạm vi nhưng chỉ 5 hóa đơn vào hàng đợi.
- **Tra cứu ngay** dùng cấu hình **đã lưu**. Nếu vừa chỉnh cài đặt, hãy bấm **Lưu** trước.
- Tốc độ được giới hạn để không quá tải cổng thuế. Theo mặc định, mỗi tổ chức tra cứu tối đa 10 hóa đơn mỗi phút, và các tổ chức dùng chung một giới hạn toàn hệ thống. Đơn vị vận hành hệ thống có thể đặt mức khác.
- Tắt tra cứu định kỳ rồi **Lưu** sẽ hủy phần còn lại của hàng đợi.

---

## 6. Xem kết quả trên hóa đơn

Mở hóa đơn từ danh sách **Hóa đơn**, hoặc bấm số hóa đơn trong [Nhật ký › Tra cứu cổng thuế](invoice-logs.md#6-tab-tra-cứu-cổng-thuế).

![Kết quả trên trang hóa đơn: (1) ba dòng Kết quả tra cứu cổng thuế, (2) Tra cứu lần cuối, (3) Lịch sử tra cứu](/static/img/tra-cuu-dinh-ky-05-ket-qua-tren-hoa-don.png)

| Số  | Thành phần                    | Nội dung                                                                                                                     |
| --- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| (1) | **Kết quả tra cứu cổng thuế** | Kết quả mới nhất về người bán, hóa đơn và chữ ký số                                                                          |
| (2) | **Tra cứu lần cuối**          | Thời điểm tra cứu gần nhất, kể cả khi kết quả không đổi                                                                      |
| (3) | **Lịch sử tra cứu**           | Lần tra cứu đầu tiên và mỗi lần kết quả **thay đổi**, kèm lý do chạy (Khi nhận hóa đơn, Định kỳ, Chạy ngay). Mới nhất ở trên |

Trong ảnh: hóa đơn mẫu được nhận ngày 28/11 với kết quả đạt. Lần tra cứu định kỳ ngày 12/12 phát hiện hóa đơn chuyển từ **Hóa đơn mới** sang **Hóa đơn đã bị hủy**.

Lần tra cứu không có thay đổi chỉ cập nhật **Tra cứu lần cuối**, không thêm dòng vào lịch sử.

---

## 7. Thông báo khi hóa đơn đổi trạng thái

![Khung Thông báo: (1) thông báo hóa đơn đã bị thay đổi trạng thái, (2) nút Xem ĐNTT, (3) thông báo cho quản trị viên khi không kết nối được Cổng thuế](/static/img/tra-cuu-dinh-ky-06-thong-bao.png)

### Cho người dùng hóa đơn (1)

**Khi nào gửi:**

- Hóa đơn chuyển sang **đã bị thay thế**, **đã bị điều chỉnh** hoặc **đã bị hủy**.
- Kết quả **Người bán** hoặc **Chữ ký số** chuyển từ **Đạt** sang **Chưa khớp**.

**Ai nhận:**

| Người nhận                | Khi ĐNTT đang ở                                     | Nút trên thông báo     |
| ------------------------- | --------------------------------------------------- | ---------------------- |
| Người tạo ĐNTT            | Đang duyệt, bị trả lại, đã duyệt hoặc đã thanh toán | **Xem ĐNTT**           |
| Người đang đến lượt duyệt | Đang duyệt                                          | **Xem ĐNTT cần duyệt** |

Bấm nút (2) để mở ĐNTT cùng hộp thoại xem hóa đơn. Hộp thoại này chỉ để xem.

Thông báo được gom và gửi mỗi giờ một lần, nên có thể đến sau lần tra cứu tối đa khoảng một giờ. Hóa đơn **chưa dùng** trong ĐNTT nào thì không ai nhận thông báo; xem thay đổi trong **Nhật ký**.

### Cho quản trị viên (3)

| Thông báo                                                  | Ý nghĩa                                                                               |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| "Tra cứu định kỳ không kết nối được Cổng thuế (N hóa đơn)" | N hóa đơn đã thử lại nhiều lần mà vẫn lỗi                                             |
| "Tra cứu định kỳ đang chậm hơn chu kỳ đã cấu hình"         | Có hóa đơn đã quá 1,5 chu kỳ chưa được tra cứu lại. Cần giảm phạm vi hoặc giãn chu kỳ |

Mỗi loại gửi tối đa một lần mỗi ngày. Mỗi người bật hoặc tắt từng loại trong tùy chọn thông báo cá nhân.

---

## 8. Khi cổng thuế lỗi hoặc hết hạn mức

| Tình huống                         | Hệ thống xử lý                                                                                                    |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Cổng thuế không trả lời            | Giữ nguyên kết quả cũ. Thử lại sau khoảng 5 phút, 30 phút và 2 giờ. Vẫn lỗi thì chờ lượt sau và báo quản trị viên |
| Chỉ một phần kết quả bị lỗi        | Phần có kết quả được cập nhật, phần lỗi giữ kết quả cũ                                                            |
| Hết hạn mức tra cứu thuế của gói   | Tạm dừng. Hàng đợi **Tra cứu ngay** được giữ lại và tự chạy tiếp khi gói được gia hạn hoặc nâng cấp               |
| Hóa đơn được sửa trong lúc tra cứu | Bỏ kết quả của lượt đó vì không còn khớp thông tin mới                                                            |

---

## 9. Ví dụ trọn vẹn

**Yêu cầu:** Công ty Mẫu muốn tra cứu lại hằng tuần các hóa đơn lập trong 60 ngày gần đây của Phòng Kỹ thuật, nhận qua email và cổng thuế, và chạy ngay một lượt trước đợt thanh toán.

1. Vào **Quản trị › Cấu hình hóa đơn › Tra cứu định kỳ**, gạt công tắc sang bật.
2. **Chu kỳ**: chọn **Hằng tuần**.
3. **Tra cứu hóa đơn lập trong**: nhập `60`.
4. **Nguồn hóa đơn**: bỏ chọn **Người dùng tải lên**, **AkaConnect**, **AkaPay**. Giữ **Email** và **Cổng thuế**.
5. **Tình trạng CQT**: giữ **Hợp lệ**.
6. **Đơn vị áp dụng**: chọn **Phòng Kỹ thuật**.
7. Bấm **Lưu**, chờ "Đã lưu cấu hình nguồn hóa đơn".
8. Xem tiến độ ở cuối thẻ để biết số hóa đơn trong phạm vi. Con số có thể lớn hơn dự kiến vì gồm cả hóa đơn đang dùng trong ĐNTT của đơn vị khác, xem [mục 4](#4-hóa-đơn-nào-được-tra-cứu).
9. Bấm **Tra cứu ngay**, chờ nút trở lại **Tra cứu ngay**.
10. **Kiểm tra lại:** mở **Nhật ký › Tra cứu cổng thuế**, lọc **Kích hoạt** = **Chạy ngay**. Danh sách chỉ có các hóa đơn có thay đổi; danh sách trống nghĩa là lượt này không phát hiện thay đổi nào.

---

## 10. Xử lý lỗi thường gặp

| Hiện tượng                                                             | Nguyên nhân và cách xử lý                                                                                                                                 |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Không thấy menu **Tra cứu định kỳ**                                    | Tài khoản không có vai trò Quản trị, hoặc tổ chức chưa bật tính năng hóa đơn                                                                              |
| Nút **Tra cứu ngay** bị mờ, bên cạnh ghi "Bật và lưu để tra cứu ngay." | Chưa bật, hoặc đã bật nhưng chưa **Lưu**                                                                                                                  |
| "Một lượt tra cứu ngay đang chạy."                                     | Người khác vừa bấm trước. Chờ lượt đó chạy xong                                                                                                           |
| "Tra cứu định kỳ đang tắt. Hãy lưu cài đặt rồi thử lại."               | Cấu hình đã lưu đang ở trạng thái tắt, có thể người khác vừa tắt. Tải lại trang, bật và **Lưu**                                                           |
| "Đã đưa 0 hóa đơn vào hàng đợi tra cứu"                                | Mọi hóa đơn trong phạm vi đã được tra cứu trong 24 giờ qua, hoặc không có hóa đơn nào trong phạm vi                                                       |
| Tiến độ là 0/0                                                         | Không có hóa đơn nào khớp. Tăng số ngày, thêm nguồn, xóa **Đơn vị áp dụng**, hoặc kiểm tra hóa đơn có đủ thông tin ở [mục 4](#4-hóa-đơn-nào-được-tra-cứu) |
| Số quá hạn không giảm                                                  | Cổng thuế đang lỗi, hết hạn mức, hoặc quá nhiều hóa đơn so với tốc độ cho phép. Giảm số ngày hoặc chuyển sang **Hằng tháng**                              |
| Hóa đơn đã bị hủy nhưng vẫn hiện **Sẵn sàng**                          | Đúng thiết kế: tra cứu định kỳ không đổi trạng thái hóa đơn. Xem **Lịch sử tra cứu** và xử lý ĐNTT liên quan                                              |
| Hóa đơn đổi trạng thái nhưng không có thông báo                        | Hóa đơn chưa dùng trong ĐNTT nào, chưa đến giờ gửi, hoặc người nhận đã tắt loại thông báo này                                                             |

---

**Xem thêm:** [Nhật ký hóa đơn](invoice-logs.md)
