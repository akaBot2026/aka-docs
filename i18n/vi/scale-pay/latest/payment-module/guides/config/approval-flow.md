---
title: "Luồng phê duyệt"
description: "Quản trị viên cấu hình tab Luồng phê duyệt của một loại đề nghị: thêm bước duyệt, chọn người duyệt, rẽ nhánh theo điều kiện, tự động duyệt hoặc từ chối và phát hành."
id: approval-flow
sidebar_label: Luồng phê duyệt
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Luồng phê duyệt

Tab **Luồng phê duyệt** của một loại đề nghị quyết định ai duyệt, theo thứ tự nào, và khi nào đề nghị rẽ sang hướng khác. Tài liệu này đi qua toàn bộ tab, từ thêm một bước duyệt đến phát hành.

> Tên người, nhóm, bước và số tiền trong ảnh là dữ liệu mẫu. Số trong vòng tròn cam trên ảnh khớp với số trong ngoặc ở phần chữ ngay bên cạnh.

## Mục lục

1. [Trước khi bắt đầu](#1-trước-khi-bắt-đầu)
2. [Mở tab Luồng phê duyệt](#2-mở-tab-luồng-phê-duyệt)
3. [Thêm, sắp xếp và xóa bước](#3-thêm-sắp-xếp-và-xóa-bước)
4. [Công việc: bước do người duyệt](#4-công-việc-bước-do-người-duyệt)
5. [Điều kiện: rẽ nhánh](#5-điều-kiện-rẽ-nhánh)
6. [Tự động duyệt và Tự động từ chối](#6-tự-động-duyệt-và-tự-động-từ-chối)
7. [Sao chép luồng từ loại khác](#7-sao-chép-luồng-từ-loại-khác)
8. [Lưu và phát hành](#8-lưu-và-phát-hành)
9. [Ví dụ trọn vẹn](#9-ví-dụ-trọn-vẹn-khoản-từ-50-triệu-phải-qua-ban-giám-đốc)
10. [Xử lý lỗi thường gặp](#10-xử-lý-lỗi-thường-gặp)

---

## 1. Trước khi bắt đầu

**Quyền cần có:** vai trò **Vận hành** hoặc **Quản trị**.

**Nên chuẩn bị trước:**

- **Nhóm phê duyệt** ở **Quản trị › Nhóm phê duyệt**, mỗi nhóm có ít nhất một thành viên.
- **Trưởng đơn vị** của từng đơn vị ở **Quản trị › Cơ cấu tổ chức**, nếu định giao bước cho trưởng đơn vị.
- Các trường sẽ dùng trong điều kiện hoặc để chọn người duyệt, ở tab **Luồng đề nghị**.

**Bốn loại bước:**

| Loại bước           | Việc nó làm                                                 |
| ------------------- | ----------------------------------------------------------- |
| **Công việc**       | Chờ một người duyệt, trả lại hoặc từ chối                   |
| **Điều kiện**       | So sánh dữ liệu của đề nghị rồi đi theo nhánh CÓ hoặc KHÔNG |
| **Tự động duyệt**   | Duyệt đề nghị ngay và kết thúc luồng                        |
| **Tự động từ chối** | Từ chối đề nghị ngay và kết thúc luồng                      |

**Thay đổi có hiệu lực khi nào?** Có ba mức, thiếu một mức là thay đổi chưa đến người dùng:

| Thao tác      | Ở đâu              | Kết quả                                             |
| ------------- | ------------------ | --------------------------------------------------- |
| **Áp dụng**   | Bảng cài đặt bước  | Đưa chỉnh sửa vào trang, **chưa lưu**               |
| **Lưu**       | Thanh ở cuối trang | Lưu vào bản nháp, đề nghị mới **chưa dùng** bản này |
| **Phát hành** | Góc phải đầu trang | Tạo phiên bản dùng cho các đề nghị nộp sau đó       |

---

## 2. Mở tab Luồng phê duyệt

1. Ở thanh bên, mục **Cấu hình**, chọn **Loại đề nghị**.
2. Bấm biểu tượng bút ở dòng loại cần sửa.
3. Chọn tab **Luồng phê duyệt** (1).

![Tab Luồng phê duyệt: (1) tab đang chọn, (2) một bước, (3) nút thêm bước, (4) Cài đặt bước, (5) Xóa bước, (6) Sao chép từ…](/static/img/luong-phe-duyet-01-tab-luong-phe-duyet.png)

| Số  | Thành phần       | Cách dùng                                                               |
| --- | ---------------- | ----------------------------------------------------------------------- |
| (2) | Một bước         | Đọc là "\{tên bước\} xác nhận bởi \{người duyệt\}". Bấm vào để mở cài đặt   |
| (3) | Dấu **+**        | Thêm bước vào đúng vị trí này, xem [mục 3](#3-thêm-sắp-xếp-và-xóa-bước) |
| (4) | **Cài đặt bước** | Mở cài đặt. Nút này và nút xóa hiện ra khi rê chuột vào dòng            |
| (5) | **Xóa bước**     | Xóa bước khỏi luồng                                                     |
| (6) | **Sao chép từ…** | Lấy luồng của loại khác, xem [mục 7](#7-sao-chép-luồng-từ-loại-khác)    |

Đề nghị chạy từ **Bắt đầu** xuống **Kết thúc**, lần lượt từng bước. Bước sau chỉ mở khi bước trước đã xong. Qua hết các bước thì đề nghị được duyệt.

---

## 3. Thêm, sắp xếp và xóa bước

### Thêm bước

1. Bấm dấu **+** (1) ở vị trí cần chèn.
2. Chọn loại bước: **Công việc** (2), **Điều kiện** (3), **Tự động duyệt** (4) hoặc **Tự động từ chối** (5).
3. Bảng cài đặt của bước mới tự mở. Điền xong bấm **Áp dụng**.

![Menu thêm bước: (1) dấu +, (2) Công việc, (3) Điều kiện, (4) Tự động duyệt, (5) Tự động từ chối](/static/img/luong-phe-duyet-02-them-buoc.png)

### Đổi thứ tự

Kéo biểu tượng ở đầu dòng lên hoặc xuống. Dùng bàn phím: chọn biểu tượng đó rồi nhấn **Alt + ↑ / ↓**.

Bước chỉ di chuyển được trong cùng một danh sách. Muốn đưa bước từ luồng chính vào một nhánh (hoặc ngược lại), hãy xóa rồi tạo lại ở nơi mới.

### Xóa và hoàn tác

Xóa bước **không hỏi lại**. Xóa một Điều kiện là xóa luôn mọi bước trong hai nhánh của nó. Bấm **Hoàn tác** (1) trên thông báo, hoặc nhấn **Ctrl+Z**, để lấy lại.

![Thông báo Đã xóa bước: (1) nút Hoàn tác](/static/img/luong-phe-duyet-12-hoan-tac.png)

---

## 4. Công việc: bước do người duyệt

![Cài đặt bước Kiểm tra hợp đồng: (1) Tên bước, (2) Người duyệt, (3) Người theo dõi, (4) Chữ ký phê duyệt, (5) Thời gian phản hồi, (6) Trường bổ sung, (7) Thiết lập nâng cao, (8) Áp dụng](/static/img/luong-phe-duyet-03-cai-dat-cong-viec.png)

| Số  | Mục                    | Ý nghĩa                                                                                            |
| --- | ---------------------- | -------------------------------------------------------------------------------------------------- |
| (1) | **Tên bước**           | Bắt buộc. Hiện trên tiến trình, trong lịch sử và ở ô ký của đơn in, nên đặt ngắn gọn và rõ vai trò |
| (2) | **Người duyệt**        | Ai được duyệt bước này, xem [mục 4.1](#41-chọn-người-duyệt)                                        |
| (3) | **Người theo dõi**     | Người và nhóm được mở xem đề nghị khi luồng đến bước này. Họ không duyệt và không nhận thông báo   |
| (4) | **Chữ ký phê duyệt**   | Xem [mục 4.2](#42-chữ-ký-phê-duyệt)                                                                |
| (5) | **Thời gian phản hồi** | Hạn xử lý, xem [mục 4.3](#43-thời-gian-phản-hồi)                                                   |
| (6) | **Trường bổ sung**     | Câu hỏi dành cho người duyệt, xem [mục 4.4](#44-trường-bổ-sung)                                    |
| (7) | **Thiết lập nâng cao** | Hai tùy chọn ít dùng, xem [mục 4.5](#45-thiết-lập-nâng-cao)                                        |

Xong thì bấm **Áp dụng** (8).

### 4.1. Chọn người duyệt

![Các cách chọn người duyệt: (1) Nhóm người dùng, (2) Trưởng đơn vị của người đề nghị, (3) Trưởng đơn vị duyệt, (4) Người được chọn trên biểu mẫu](/static/img/luong-phe-duyet-04-chon-nguoi-duyet.png)

| Số  | Lựa chọn                            | Ai duyệt                                                          | Phù hợp với                       |
| --- | ----------------------------------- | ----------------------------------------------------------------- | --------------------------------- |
| (1) | **Nhóm người dùng**                 | Bất kỳ **một** thành viên nào của nhóm. Một người duyệt là đủ     | Kế toán thanh toán, Ban giám đốc  |
| (2) | **Trưởng đơn vị của người đề nghị** | Người đứng đầu đơn vị của người đề nghị. Đây là lựa chọn mặc định | Bước duyệt đầu tiên               |
| (3) | **Trưởng đơn vị duyệt**             | Người đứng đầu đơn vị ghi ở trường Đơn vị duyệt                   | Đề nghị gửi sang đơn vị khác      |
| (4) | **Người được chọn trên biểu mẫu**   | Người mà người đề nghị chọn khi tạo đề nghị                       | Người phụ trách thay đổi từng lần |

- Với (1), chọn tiếp nhóm ở ô bên dưới. Dòng nhỏ dưới ô cho biết nhóm có bao nhiêu người. Dòng này màu đỏ nghĩa là nhóm trống hoặc không còn tồn tại.
- Lựa chọn (4) mờ khi biểu mẫu chưa có trường phù hợp. Vào tab **Luồng đề nghị**, bước **Tổng quan**, thêm một trường loại **Người dùng**, rồi quay lại chọn trường đó. Trường **Người yêu cầu** là trường hệ thống nên không dùng được.
- Cần cả hai người cùng duyệt? Tạo hai bước Công việc liên tiếp, vì một bước chỉ cần một người.

> **Nếu không tìm được người duyệt** (nhóm trống, đơn vị chưa có trưởng), đề nghị vẫn nộp được nhưng dừng ở bước đó với trạng thái "Không có người duyệt". Khi bạn thêm thành viên vào nhóm hoặc đặt trưởng đơn vị, đề nghị tự chạy tiếp.

### 4.2. Chữ ký phê duyệt

| Lựa chọn              | Kết quả                                                                                        |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| **Theo loại đề nghị** | Dùng thiết lập chữ ký chung ở tab **Thiết lập**. Trong ngoặc ghi thiết lập đó đang bật hay tắt |
| **Bắt buộc**          | Bước này luôn phải ký                                                                          |
| **Không bắt buộc**    | Bước này không cần ký, kể cả khi loại đề nghị đang bật                                         |

Người ký cần có sẵn ảnh chữ ký và mật khẩu ký trong hồ sơ cá nhân. Hãy nhắc họ thiết lập trước khi phát hành.

### 4.3. Thời gian phản hồi

Nhập số **ngày làm việc** kể từ khi bước mở, có thể nhập nửa ngày như 0,5 hoặc 1,5. Bên cạnh ô hiện số giờ tương ứng. Để trống nếu không có hạn.

Người duyệt được nhắc **một lần** khi đã qua 75% thời gian. Quá hạn thì hệ thống không gửi thêm thông báo và không tự duyệt.

### 4.4. Trường bổ sung

Dùng khi người duyệt phải cung cấp thông tin mà người đề nghị không biết, ví dụ số tiền thực duyệt.

1. Mở **Trường bổ sung**, bấm **Thêm trường** (5).
2. Nhập **Tiêu đề** (1) và chọn **Kiểu** (2).
3. Bấm nút **Sửa** (3) để đặt thêm: bắt buộc, giá trị mặc định, văn bản gợi ý, trợ giúp, độ rộng. Với Danh sách chọn, khai báo lựa chọn ở đây. Với Tra cứu, chọn danh mục ở đây. Bấm **Lưu** trong hộp thoại.
4. Bấm thùng rác (4) để xóa trường.

![Trường bổ sung Số tiền duyệt: (1) Tiêu đề, (2) Kiểu, (3) Sửa, (4) Xóa, (5) Thêm trường](/static/img/luong-phe-duyet-05-truong-bo-sung.png)

- Trường bắt buộc phải điền thì mới **duyệt** được. Trả lại và từ chối thì không cần.
- Dùng được mọi kiểu trừ **Tính toán** và **Bảng**.
- **Mã lưu trữ** được tạo từ tiêu đề đầu tiên và giữ nguyên khi bạn đổi tiêu đề. Có thể sửa mã trong hộp thoại.

### 4.5. Thiết lập nâng cao

![Thiết lập nâng cao: (1) Bỏ qua khi người duyệt là người đề nghị, (2) Điều chỉnh phân bổ ngân sách](/static/img/luong-phe-duyet-06-thiet-lap-nang-cao.png)

| Số  | Tùy chọn                                    | Khi bật                                                                                             |
| --- | ------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| (1) | **Bỏ qua khi người duyệt là người đề nghị** | Bước tự được bỏ qua khi người **duy nhất** có thể duyệt chính là người đề nghị                      |
| (2) | **Điều chỉnh phân bổ ngân sách**            | Người duyệt sửa được khoản mục ngân sách và bộ phận chịu chi phí ngay ở bước này, không cần trả lại |

> **Cẩn thận với (1):** nếu mọi bước đều bị bỏ qua, đề nghị được duyệt ngay khi nộp mà không ai xem. Nên giữ ít nhất một bước không bật tùy chọn này, ví dụ bước Kế toán.

---

## 5. Điều kiện: rẽ nhánh

### 5.1. Tạo điều kiện

![Điều kiện Trên 50 triệu: (1) Tên bước, (2) dữ liệu cần so sánh, (3) phép so sánh, (4) giá trị, (5) VÀ / HOẶC, (6) Áp dụng](/static/img/luong-phe-duyet-07-dieu-kien.png)

1. Bấm **+**, chọn **Điều kiện**.
2. Nhập **Tên bước** (1), mô tả ngắn điều kiện, ví dụ "Trên 50 triệu".
3. Chọn dữ liệu (2): **Tổng tiền** hoặc một trường của đề nghị.
4. Chọn phép so sánh (3) và nhập giá trị (4).
5. Cần thêm vế thì bấm **VÀ** (mọi vế đều đúng) hoặc **HOẶC** (chỉ cần một vế đúng) (5).
6. Bấm **Áp dụng** (6).

| Kiểu dữ liệu                                          | Phép so sánh                                                       |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| Số, tiền, ngày, tính toán                             | bằng, khác, nhỏ hơn, nhỏ hơn hoặc bằng, lớn hơn, lớn hơn hoặc bằng |
| Danh sách chọn, tra cứu, người dùng, đơn vị, có/không | bằng, khác                                                         |
| Văn bản                                               | bằng, khác, bỏ trống                                               |

Một điều kiện chỉ dùng **một** kiểu nối cho mọi vế. Để đổi từ VÀ sang HOẶC, xóa bớt cho còn một vế rồi thêm lại. Cần kết hợp cả hai thì đặt một Điều kiện khác vào trong nhánh.

### 5.2. Thêm bước vào nhánh

![Điều kiện trên luồng: (1) dòng điều kiện, (2) nhánh CÓ chứa bước Ban giám đốc duyệt, (3) nhánh KHÔNG để trống](/static/img/luong-phe-duyet-08-nhanh-co-khong.png)

1. Bấm vào dòng điều kiện (1) để mở hoặc gập hai nhánh. Để sửa điều kiện, rê chuột vào dòng rồi bấm **Cài đặt bước**.
2. Bấm **+** trong nhánh **CÓ** (2) để thêm việc cần làm khi điều kiện đúng.
3. Bấm **+** trong nhánh **KHÔNG** (3) để thêm việc cần làm khi điều kiện sai. Để trống nghĩa là đi tiếp.

Sau khi xong một nhánh, đề nghị quay về luồng chính và chạy bước nằm dưới điều kiện. Phải có ít nhất một nhánh có bước.

### 5.3. Điều kiện được tính thế nào

- Điều kiện được tính **khi luồng đi đến nó**, theo dữ liệu của đề nghị lúc đó.
- Với trường của từng dòng chi phí hoặc từng người thụ hưởng, điều kiện chỉ đúng khi **mọi dòng** đều thỏa. Muốn xét cả đề nghị, dùng **Tổng tiền**.
- Trường kiểu Bảng không dùng được.
- Khi đang bật **Cho phép nhiều dòng phân bổ**, hai trường Khoản mục ngân sách và Bộ phận chịu chi phí không dùng được.

---

## 6. Tự động duyệt và Tự động từ chối

Hai bước này kết thúc đề nghị ngay, không chờ ai. Thường đặt trong một nhánh của điều kiện.

![Cài đặt Tự động duyệt: (1) Tên bước, (2) Lý do, (3) Người theo dõi, (4) Áp dụng](/static/img/luong-phe-duyet-09-tu-dong-duyet.png)

1. Nhập **Tên bước** (1).
2. Nhập **Lý do** (2) để giải thích vì sao đề nghị được duyệt hoặc bị từ chối tự động.
3. Thêm **Người theo dõi** (3) nếu cần, rồi bấm **Áp dụng** (4).

Không đặt được bước nào **phía sau** trong cùng danh sách. Nếu có, trang báo "Bước này sẽ không bao giờ chạy: đề nghị đã kết thúc ở bước trên." và không cho phát hành.

> Tự động duyệt bỏ qua cả các bước nằm **dưới** điều kiện ở luồng chính. Hãy đặt các bước ai cũng phải qua (ví dụ Kế toán trưởng) **phía trên** điều kiện.

---

## 7. Sao chép luồng từ loại khác

1. Bấm **Sao chép từ…** ở góc phải tab.
2. Chọn loại nguồn (1) và xem trước luồng (2).
3. Đọc dòng bên dưới. Dòng này báo mọi trường đều dùng được, hoặc liệt kê những gì không có trên loại đang sửa. Bạn cần sửa các mục đó sau khi chép.
4. Bấm **Sao chép quy trình** (3). Khi được hỏi "Thay thế quy trình hiện tại?", bấm **Thay thế**.

![Hộp thoại Sao chép quy trình duyệt: (1) loại nguồn, (2) luồng sẽ sao chép, (3) nút Sao chép quy trình](/static/img/luong-phe-duyet-11-sao-chep-luong.png)

Luồng cũ bị thay **toàn bộ**. Bạn hoàn tác được cho đến khi bấm **Lưu**. Hai loại không liên kết với nhau: sửa loại nguồn sau này không ảnh hưởng đến bản sao.

---

## 8. Lưu và phát hành

![Trang khi có thay đổi chưa lưu: (1) vấn đề cần sửa, (2) nhãn Chưa lưu, (3) Bỏ chỉnh sửa chưa lưu, (4) Lưu, (5) nút Phát hành đang khóa](/static/img/luong-phe-duyet-10-luu-va-van-de.png)

1. Nhãn **Chưa lưu** (2) và chấm tròn trên tab cho biết còn chỉnh sửa chưa lưu.
2. Bấm **Lưu** (4). Muốn bỏ hết phần chưa lưu thì bấm **Bỏ chỉnh sửa chưa lưu** (3).
3. Nếu có danh sách vấn đề, bấm từng vấn đề (1) để đến chỗ cần sửa. Sửa xong bấm **Lưu** lại.
4. Bấm **Phát hành** (5) khi nút mở khóa, rồi xác nhận.

| Đề nghị                | Luồng sử dụng         |
| ---------------------- | --------------------- |
| Bản nháp, đề nghị mới  | Phiên bản mới         |
| Đã nộp, đang duyệt     | Giữ phiên bản lúc nộp |
| Bị trả lại rồi nộp lại | Giữ phiên bản cũ      |

Đổi thành viên trong **Nhóm phê duyệt** hoặc trưởng đơn vị thì không cần phát hành lại.

---

## 9. Ví dụ trọn vẹn: khoản từ 50 triệu phải qua Ban giám đốc

**Yêu cầu:** mọi đề nghị qua trưởng đơn vị, kế toán thanh toán và kế toán trưởng. Từ 50 triệu trở lên thì thêm Ban giám đốc.

1. Mở **Cấu hình › Loại đề nghị**, bấm biểu tượng bút, chọn tab **Luồng phê duyệt**.
2. Tạo ba bước **Công việc** theo thứ tự:

   | Tên bước           | Người duyệt                         | Thời gian phản hồi |
   | ------------------ | ----------------------------------- | ------------------ |
   | Phụ trách đơn vị   | Trưởng đơn vị của người đề nghị     | 1                  |
   | Kế toán thanh toán | Nhóm người dùng: Kế toán thanh toán | 1,5                |
   | Kế toán trưởng     | Nhóm người dùng: Kế toán trưởng     | 1                  |

3. Bấm **+** ở cuối, chọn **Điều kiện**. Tên: `Trên 50 triệu`. Nếu: **Tổng tiền**, **lớn hơn hoặc bằng**, `50.000.000`. Bấm **Áp dụng**.
4. Trong nhánh **CÓ**, bấm **+ › Công việc**. Tên: `Ban giám đốc duyệt`. Người duyệt: Nhóm người dùng, Ban giám đốc. Chữ ký phê duyệt: **Bắt buộc**. Bấm **Áp dụng**.
5. Để trống nhánh **KHÔNG**.
6. Bấm **Lưu**, rồi **Phát hành**.
7. **Kiểm tra lại** bằng hai đề nghị thử:
   - 49.000.000: được duyệt xong sau bước Kế toán trưởng.
   - 50.000.000: dừng ở bước Ban giám đốc duyệt.

---

## 10. Xử lý lỗi thường gặp

### Luồng chạy không như mong đợi

| Hiện tượng                                         | Nguyên nhân và cách xử lý                                                                                         |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Đề nghị đứng ở "Không có người duyệt"              | Nhóm trống hoặc đơn vị chưa có trưởng. Bổ sung ở **Nhóm phê duyệt** hoặc **Cơ cấu tổ chức**, đề nghị tự chạy tiếp |
| Đề nghị đang duyệt không theo luồng mới            | Đúng thiết kế: đề nghị đã nộp giữ phiên bản lúc nộp                                                               |
| Điều kiện theo dòng chi phí không đúng như dự kiến | Điều kiện chỉ đúng khi mọi dòng đều thỏa. Dùng **Tổng tiền** để xét cả đề nghị                                    |
| Đề nghị được duyệt ngay khi nộp                    | Mọi bước đều bị bỏ qua do **Bỏ qua khi người duyệt là người đề nghị**, hoặc luồng đi vào **Tự động duyệt**        |
| Người duyệt không ký được                          | Người đó chưa có ảnh chữ ký hoặc mật khẩu ký trong hồ sơ                                                          |
| Không chọn được "Người được chọn trên biểu mẫu"    | Thêm trường loại **Người dùng** ở bước Tổng quan của tab Luồng đề nghị                                            |

### Vấn đề chặn phát hành

| Thông báo                                                              | Cách sửa                                                                |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Quy trình duyệt phải có ít nhất một bước.                              | Thêm một bước                                                           |
| Mỗi bước duyệt phải có tên…                                            | Mở bước chưa có tên và nhập **Tên bước**                                |
| Bước "…" được giao cho một nhóm không còn tồn tại.                     | Mở bước và chọn nhóm khác                                               |
| Bước "…" có nhóm theo dõi không còn tồn tại.                           | Bỏ nhóm đó khỏi **Người theo dõi**                                      |
| Bước "…" được giao cho một trường không còn tồn tại.                   | Chọn lại trường, hoặc đổi cách chọn người duyệt                         |
| Bước "…" được giao cho trường "…", không phải là trường chọn người.    | Chọn một trường loại **Người dùng**                                     |
| Bước "…" được giao cho trường "…", một trường hệ thống không thể dùng… | Chọn một trường loại Người dùng khác                                    |
| Bước "…" có trường bổ sung chưa đặt tên.                               | Nhập Tiêu đề, hoặc xóa trường                                           |
| Trường "…" của bước "…" chưa có lựa chọn nào.                          | Bấm **Sửa** ở trường bổ sung đó và thêm lựa chọn                        |
| Trường "…" của bước "…" chưa chọn danh mục.                            | Bấm **Sửa** ở trường bổ sung đó và chọn danh mục                        |
| Bước "…" có hai trường bổ sung trùng mã "…".                           | Bấm **Sửa** ở một trường và đổi Mã lưu trữ                              |
| Điều kiện "…" chưa có vế nào hoàn chỉnh.                               | Chọn đủ dữ liệu, phép so sánh và giá trị                                |
| Điều kiện "…" có vế chưa hoàn chỉnh.                                   | Điền nốt vế còn thiếu, hoặc xóa vế đó                                   |
| Điều kiện "…" không có nhánh nào, nên không quyết định điều gì.        | Thêm bước vào nhánh CÓ hoặc KHÔNG, hoặc xóa điều kiện                   |
| Điều kiện "…" so sánh với trường "…" không còn tồn tại.                | Chọn lại trường. Thường do trường đã bị xóa hoặc đổi mã ở Luồng đề nghị |
| … trường này là bảng và không dùng được trong điều kiện.               | Chọn trường khác                                                        |
| … chi phí đang bật phân bổ nhiều dòng…                                 | Chọn trường khác, hoặc tắt **Cho phép nhiều dòng phân bổ**              |
| Sau bước "…" không thể có bước nào khác: đề nghị đã kết thúc ở đó.     | Xóa hoặc chuyển các bước nằm sau Tự động duyệt / Tự động từ chối        |

---

**Xem thêm:** [Luồng đề nghị](request-flow.md) · [Biểu mẫu đề nghị thanh toán](payment-request-form.md)
