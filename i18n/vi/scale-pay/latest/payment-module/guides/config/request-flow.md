---
title: "Luồng đề nghị"
description: "Quản trị viên cấu hình tab Luồng đề nghị của một loại đề nghị: thêm trường, bước Bảng kê chi phí, bộ chứng từ, đối soát và phát hành."
id: request-flow
sidebar_label: Luồng đề nghị
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Luồng đề nghị

Tab **Luồng đề nghị** của một loại đề nghị quyết định người đề nghị phải điền gì, đính kèm chứng từ nào và chứng từ được kiểm tra theo quy tắc nào. Tài liệu này đi qua toàn bộ tab, từ thêm một trường đến phát hành.

> Tên công ty, trường, quy tắc và giá trị trong ảnh là dữ liệu mẫu. Số trong vòng tròn cam trên ảnh khớp với số trong ngoặc ở phần chữ ngay bên cạnh.

## Mục lục

1. [Trước khi bắt đầu](#1-trước-khi-bắt-đầu)
2. [Mở tab Luồng đề nghị](#2-mở-tab-luồng-đề-nghị)
3. [Làm việc với nhóm trường](#3-làm-việc-với-nhóm-trường)
4. [Thêm và chỉnh một trường](#4-thêm-và-chỉnh-một-trường)
5. [Bước Bảng kê chi phí](#5-bước-bảng-kê-chi-phí)
6. [Bộ chứng từ và đối soát](#6-bộ-chứng-từ-và-đối-soát)
7. [Bước Thanh toán, Quyết toán và Xem lại](#7-bước-thanh-toán-quyết-toán-và-xem-lại)
8. [Lưu và phát hành](#8-lưu-và-phát-hành)
9. [Ví dụ trọn vẹn](#9-ví-dụ-trọn-vẹn-thêm-số-hợp-đồng-cho-khoản-mua-theo-hợp-đồng)
10. [Xử lý lỗi thường gặp](#10-xử-lý-lỗi-thường-gặp)

---

## 1. Trước khi bắt đầu

**Quyền cần có:** vai trò **Vận hành** hoặc **Quản trị**. Vai trò Thành viên không thấy mục Cấu hình.

**Nên chuẩn bị trước:**

- Danh sách thông tin cần thu thập, thông tin nào bắt buộc.
- Các loại chứng từ và danh mục sẽ dùng (nhà cung cấp, khoản mục ngân sách…) đã có trong **Danh mục dùng chung**.
- Ở tab **Thiết lập**: **Loại** quyết định luồng có những bước nào, còn **Có hóa đơn** quyết định bước Bảng kê chi phí có phần hóa đơn hay không. Hãy đặt hai mục này trước.

**Các bước theo Loại:**

| Loại                 | Các bước người đề nghị đi qua                                       |
| -------------------- | ------------------------------------------------------------------- |
| Thanh toán           | Tổng quan → Bảng kê chi phí → Thanh toán → Xem lại                  |
| Tạm ứng              | Tổng quan → Bảng kê chi phí → Thanh toán → Xem lại                  |
| Thanh toán trả trước | Tổng quan → Bảng kê chi phí → Thanh toán → Xem lại                  |
| Thanh toán tạm ứng   | Tổng quan → Bảng kê chi phí → **Quyết toán** → Thanh toán → Xem lại |

Không thêm, bớt hay đổi thứ tự các bước này được. Bạn chỉ cấu hình nội dung bên trong từng bước.

**Thay đổi có hiệu lực khi nào?** Có ba mức, thiếu một mức là thay đổi chưa đến người dùng:

| Thao tác      | Ở đâu                  | Kết quả                                             |
| ------------- | ---------------------- | --------------------------------------------------- |
| **Áp dụng**   | Bảng Thuộc tính trường | Đưa chỉnh sửa vào trang, **chưa lưu**               |
| **Lưu**       | Thanh ở cuối trang     | Lưu vào bản nháp, đề nghị mới **chưa dùng** bản này |
| **Phát hành** | Góc phải đầu trang     | Tạo phiên bản dùng cho các đề nghị tạo mới          |

---

## 2. Mở tab Luồng đề nghị

1. Ở thanh bên, mục **Cấu hình**, chọn **Loại đề nghị** (1).
2. Bấm biểu tượng bút (2) ở dòng loại cần sửa. Để tạo loại mới, bấm **Thêm loại đề nghị**.

![Trang Loại đề nghị: (1) mục Loại đề nghị ở thanh bên, (2) biểu tượng bút để sửa loại TT](/static/img/luong-de-nghi-01-danh-sach-loai-de-nghi.png)

3. Chọn tab **Luồng đề nghị** (1 trong ảnh dưới).
4. Bấm vào một bước để mở. Mỗi lần chỉ một bước được mở, mở bước khác thì bước đang mở tự gập lại.

![Tab Luồng đề nghị: (1) tab đang chọn, (2) bước Tổng quan, (3) Bảng kê chi phí, (4) Thanh toán, (5) Xem lại](/static/img/luong-de-nghi-02-tab-luong-de-nghi.png)

| Bước                    | Cấu hình được                                                                        |
| ----------------------- | ------------------------------------------------------------------------------------ |
| (2) **Tổng quan**       | Thông tin chung của đề nghị: mục đích, người yêu cầu, đơn vị duyệt…                  |
| (3) **Bảng kê chi phí** | Thông tin chung bảng kê, trường của từng dòng chi phí, bộ chứng từ, quy tắc đối soát |
| (4) **Thanh toán**      | Hình thức thanh toán và thông tin người thụ hưởng                                    |
| (5) **Xem lại**         | Không có gì để cấu hình, bước này tổng hợp các bước trên                             |

Dòng nhỏ dưới tên bước cho biết bước đang có gì, ví dụ "13 trường · 2 chứng từ · 0 quy tắc". Khi đối soát đang tắt, số quy tắc luôn hiện là 0 dù các quy tắc vẫn được giữ.

---

## 3. Làm việc với nhóm trường

Mỗi bước gồm một hoặc nhiều **nhóm trường**, mỗi nhóm chứa các **trường**. Phần xem trước trông giống biểu mẫu mà người đề nghị sẽ thấy, nhưng không nhập liệu được. Bấm vào một trường là để sửa cấu hình của nó.

![Bước Tổng quan: (1) tay nắm kéo nhóm, (2) tên nhóm, (3) nút Thêm trường, (4) nút xóa nhóm, (5) một trường, (6) nhãn điều kiện hiển thị](/static/img/luong-de-nghi-03-buoc-tong-quan.png)

| Số  | Thành phần          | Cách dùng                                                                                           |
| --- | ------------------- | --------------------------------------------------------------------------------------------------- |
| (1) | Tay nắm             | Kéo để đổi thứ tự nhóm, hoặc chọn tay nắm rồi nhấn **Alt + ↑ / ↓**                                  |
| (2) | Tên nhóm            | Bấm vào tên rồi gõ tên mới                                                                          |
| (3) | **Thêm trường**     | Thêm trường vào cuối nhóm này, xem [mục 4](#4-thêm-và-chỉnh-một-trường)                             |
| (4) | Thùng rác           | Xóa cả nhóm cùng các trường bên trong. Nút mờ nghĩa là nhóm chứa trường hệ thống nên không xóa được |
| (5) | Trường              | Bấm để mở **Thuộc tính trường**. Dấu * đỏ là trường bắt buộc                                        |
| (6) | Nhãn **Hiện khi …** | Trường chỉ xuất hiện khi điều kiện này đúng                                                         |

### Thêm nhóm trường

1. Bấm **Thêm nhóm trường** (1) ở cuối danh sách nhóm.
2. Nhóm mới có tên "Nhóm trường mới". Bấm vào tên (2) và đặt lại, ví dụ "Thông tin mua hàng".
3. Bấm **Thêm trường** (3) để thêm các trường cần dùng.
4. Nhóm mới có sẵn một "Trường văn bản" (4). Bấm vào để sửa, hoặc xóa đi nếu không dùng.

![Nhóm trường vừa thêm: (1) Thêm nhóm trường, (2) tên nhóm, (3) Thêm trường, (4) trường văn bản có sẵn](/static/img/luong-de-nghi-04-them-nhom-truong.png)

Bước **Bảng kê chi phí** và **Thanh toán** có hai khu vực, nên nút ghi rõ nơi nhóm được thêm vào, ví dụ **Thêm nhóm trường vào Người thụ hưởng**.

### Xóa và hoàn tác

Xóa trường hoặc nhóm **không hỏi lại**. Một thông báo có nút **Hoàn tác** hiện ra để lấy lại. Nếu thông báo đã tắt và bạn chưa bấm **Lưu**, dùng **Bỏ chỉnh sửa chưa lưu** ở cuối trang, nhưng mọi chỉnh sửa chưa lưu khác cũng mất theo.

### Trường không xóa được

Hệ thống đọc các trường sau theo mã nên không cho xóa. Bạn vẫn đổi được nhãn của chúng.

| Bước            | Mã trường           | Dùng để                                                  |
| --------------- | ------------------- | -------------------------------------------------------- |
| Tổng quan       | `title`             | Hiển thị tên đề nghị ở danh sách và trang chi tiết       |
| Tổng quan       | `requesterId`       | Xác định người duyệt theo người đề nghị                  |
| Tổng quan       | `approvalOrgUnitId` | Xác định người duyệt theo đơn vị duyệt                   |
| Bảng kê chi phí | `taxTypeId`         | Tính tổng tiền thanh toán của hóa đơn từ tiền trước thuế |
| Thanh toán      | `paymentMethodId`   | Quyết định các bước tiếp theo của đề nghị                |

Các trường khác được đánh dấu là trường hệ thống cũng bị khóa xóa, với lý do "Trường hệ thống, không thể xóa."

---

## 4. Thêm và chỉnh một trường

### 4.1. Chọn loại trường

Bấm **Thêm trường** ở nhóm cần thêm, rồi chọn một mẫu trong hộp thoại **Chọn loại trường**. Trường mới nằm ở cuối nhóm.

![Hộp thoại Chọn loại trường với các mẫu: Văn bản, Bảng, Ghi chú, Số tiền, Ngày, Có / Không, Danh sách chọn, Nhà cung cấp, Khoản mục ngân sách, Tài khoản kế toán, Ngân hàng](/static/img/luong-de-nghi-05-chon-loai-truong.png)

| Mẫu                                                             | Dùng khi                            | Ví dụ              |
| --------------------------------------------------------------- | ----------------------------------- | ------------------ |
| Văn bản                                                         | Một dòng chữ                        | Số hợp đồng        |
| Ghi chú                                                         | Nhiều dòng chữ                      | Lý do mua gấp      |
| Số tiền                                                         | Giá trị tiền                        | Giá trị hợp đồng   |
| Ngày                                                            | Một ngày                            | Ngày ký hợp đồng   |
| Có / Không                                                      | Một ô đánh dấu                      | Đã nghiệm thu      |
| Danh sách chọn                                                  | Vài lựa chọn cố định do bạn tự nhập | Hình thức mua hàng |
| Nhà cung cấp, Khoản mục ngân sách, Tài khoản kế toán, Ngân hàng | Chọn từ danh mục dùng chung         | Nhà cung cấp       |
| Bảng                                                            | Nhiều dòng, nhiều cột               | Danh sách hàng mua |

Ngoài các mẫu trên, bạn đổi được **Loại trường** sau khi thêm sang **Số**, **Người dùng**, **Đơn vị** hoặc **Tính toán**. Loại **Tra cứu** cho chọn danh mục khác ở ô **Danh mục**.

### 4.2. Điền thuộc tính trường

Bấm vào trường vừa thêm để mở bảng **Thuộc tính trường**.

![Bảng Thuộc tính trường của Số hợp đồng: (1) Nhãn, (2) Mã lưu trữ, (3) Loại trường, (4) Giá trị mặc định, (5) Bắt buộc và Chỉ đọc, (6) Độ rộng, (7) Văn bản gợi ý, (8) Văn bản trợ giúp](/static/img/luong-de-nghi-06-thuoc-tinh-truong.png)

| Số  | Thuộc tính                | Ý nghĩa                                                                                                  |
| --- | ------------------------- | -------------------------------------------------------------------------------------------------------- |
| (1) | **Nhãn**                  | Tên trường mà người dùng thấy. Đổi lúc nào cũng được                                                     |
| (2) | **Mã lưu trữ**            | Tên hệ thống dùng để lưu dữ liệu. Không trùng trường khác trong cùng khu vực. **Khóa sau khi phát hành** |
| (3) | **Loại trường**           | Kiểu dữ liệu                                                                                             |
| (4) | **Giá trị mặc định**      | Giá trị điền sẵn khi tạo đề nghị. Một số loại trường không có mục này                                    |
| (5) | **Bắt buộc**, **Chỉ đọc** | Bắt buộc: phải điền mới nộp được. Chỉ đọc: hiện ra nhưng người dùng không sửa được                       |
| (6) | **Độ rộng**               | Nửa chiều rộng (hai trường một hàng) hoặc Toàn bộ chiều rộng                                             |
| (7) | **Văn bản gợi ý**         | Chữ mờ trong ô khi chưa nhập, ví dụ "VD: HD-2026-001"                                                    |
| (8) | **Văn bản trợ giúp**      | Dòng hướng dẫn nằm dưới ô                                                                                |
| –   | **Nhóm trường**           | Chuyển trường sang nhóm khác trong cùng khu vực (cuộn xuống để thấy)                                     |
| –   | **Điều kiện hiển thị**    | Xem [mục 4.4](#44-chỉ-hiện-trường-khi-cần)                                                               |

Xong thì bấm **Áp dụng**. Bấm **Đóng** khi đã sửa thì hệ thống hỏi lại trước khi bỏ thay đổi.

> **Đặt Mã lưu trữ ngay từ đầu.** Mã được tạo từ tên mẫu lúc thêm trường (ví dụ `truongVanBan`) và **không tự đổi theo Nhãn**. Hãy sửa thành tên có nghĩa như `soHopDong` trước lần phát hành đầu tiên. Sau đó mã bị khóa vì các đề nghị đã lưu dữ liệu theo mã này. Cũng nên đặt mã xong rồi mới dùng trường trong điều kiện hoặc quy tắc đối soát, vì những nơi đó trỏ tới mã cũ và không tự cập nhật.

> **Tránh để một trường vừa Bắt buộc vừa Chỉ đọc mà không có giá trị mặc định**, trừ các trường hệ thống tự điền: người dùng sẽ không điền được.

### 4.3. Danh sách chọn

Với loại **Danh sách chọn**, khai báo từng lựa chọn:

1. Bấm **Thêm lựa chọn** (3) cho mỗi dòng cần thêm.
2. Nhập **Giá trị** (1): mã lưu trong dữ liệu, ngắn, không dấu, không trùng nhau. Ví dụ `theo-hop-dong`.
3. Nhập **Nhãn** (2): chữ người dùng thấy. Ví dụ "Theo hợp đồng".
4. Đánh dấu **Bắt buộc** (4) nếu người dùng phải chọn.
5. Bấm **Áp dụng** (5).

![Khai báo lựa chọn cho trường Hình thức mua hàng: (1) cột Giá trị, (2) cột Nhãn, (3) Thêm lựa chọn, (4) Bắt buộc, (5) Áp dụng](/static/img/luong-de-nghi-07-danh-sach-lua-chon.png)

Kéo tay nắm ở đầu dòng để đổi thứ tự lựa chọn. Nếu đặt **Giá trị mặc định**, giá trị đó phải là một trong các lựa chọn.

Đổi từ Danh sách chọn, Tra cứu hoặc Bảng sang loại khác sẽ xóa các lựa chọn, danh mục hoặc cột đã khai báo. Hệ thống hỏi lại trước khi xóa.

### 4.4. Chỉ hiện trường khi cần

Dùng **Điều kiện hiển thị** để giấu trường cho đến khi nó có ý nghĩa. Ví dụ: chỉ hỏi "Số hợp đồng" khi "Hình thức mua hàng" là "Theo hợp đồng".

1. Mở trường cần giấu (Số hợp đồng), cuộn xuống **Điều kiện hiển thị**.
2. Chọn trường quyết định (1): Hình thức mua hàng.
3. Ở ô **Bằng** (2), chọn giá trị làm trường hiện ra: Theo hợp đồng.
4. Bấm **Áp dụng**. Để trường luôn hiện trở lại, bấm dấu **×** (3).

![Điều kiện hiển thị của Số hợp đồng: (1) trường quyết định Hình thức mua hàng, (2) giá trị Theo hợp đồng, (3) nút bỏ điều kiện](/static/img/luong-de-nghi-08-dieu-kien-hien-thi.png)

Trường mang nhãn "Hiện khi Hình thức mua hàng = Theo hợp đồng" (1). Khi rê chuột vào trường, góc phải hiện tay nắm để kéo và nút xóa (2). Thanh cuối trang nhắc bạn **Lưu** (3).

![Trường Số hợp đồng sau khi áp dụng: (1) nhãn điều kiện, (2) tay nắm và nút xóa, (3) nút Lưu](/static/img/luong-de-nghi-09-truong-sau-khi-ap-dung.png)

Quy tắc của điều kiện:

- Mỗi trường có **một** điều kiện, và chỉ so sánh **bằng**.
- Chọn được trường trong cùng khu vực, trường của các bước **trước đó**, hoặc thiết lập **Ngân sách › Theo dự án**. Không chọn được trường ở bước sau.
- Trường kiểu Bảng không dùng làm điều kiện được. Trường của từng dòng chi phí chỉ dùng được cho trường khác trong chính dòng đó.
- Trường bắt buộc đang bị ẩn thì không bắt người dùng điền.

### 4.5. Trường kiểu Bảng

Dùng **Bảng** khi người dùng cần nhập nhiều dòng cùng cấu trúc, ví dụ danh sách hàng mua.

1. Nhập **Tên cột** (1).
2. Chọn **Kiểu** của cột (2): Văn bản, Số, Tiền tệ, Ngày, Danh sách chọn, Tra cứu…
3. Đánh dấu **Bắt buộc** (3) nếu ô ở cột này phải có giá trị.
4. Bấm **Thêm cột** (4) để thêm cột tiếp theo.
5. Nếu muốn, cuộn xuống đặt **Nhãn nút thêm dòng**, ví dụ "Thêm mặt hàng". Để trống thì nút ghi "Thêm dòng".
6. Bấm **Áp dụng**.

![Khai báo cột cho bảng Danh sách hàng mua: (1) tên cột, (2) kiểu cột, (3) cột bắt buộc, (4) Thêm cột](/static/img/luong-de-nghi-10-truong-bang.png)

Giới hạn:

- Bảng chỉ đặt được ở Tổng quan, Thông tin chung bảng kê và Thanh toán. Không đặt được trong từng dòng chi phí hoặc Người thụ hưởng.
- Bảng phải có ít nhất một cột. Cột kiểu Tra cứu phải chọn danh mục.
- Mỗi bảng nhận tối đa 200 dòng.

---

## 5. Bước Bảng kê chi phí

Bước này có hai khu vực:

- **Thông tin chung bảng kê**: hỏi một lần cho cả bảng kê.
- **Từng dòng chi phí**: lặp lại ở mỗi khoản chi. **Mô tả chi phí** và **Tổng tiền** luôn có sẵn ở mỗi dòng nên bạn không cần tạo.

Thêm nhóm và trường giống như ở mục 3 và 4. Hai phần dưới đây chỉ có ở bước này.

### 5.1. Chia một khoản chi cho nhiều bộ phận

Bật **Cho phép nhiều dòng phân bổ** (1) ở nhóm chứa trường Khoản mục ngân sách (mặc định là nhóm "Phân bổ"). Khi đó một khoản chi chia được thành nhiều dòng, mỗi dòng có khoản mục ngân sách, bộ phận chịu chi phí và số tiền riêng. Tổng các dòng phải bằng số tiền của khoản chi.

![Nhóm Phân bổ: (1) công tắc Cho phép nhiều dòng phân bổ, (2) Thêm nhóm trường vào Từng dòng chi phí](/static/img/luong-de-nghi-11-phan-bo.png)

- Nhóm bật công tắc này phải có đủ hai trường **Khoản mục ngân sách** và **Bộ phận chịu chi phí**.
- Khi đã bật, hai trường này không dùng làm điều kiện trong tab Luồng phê duyệt được nữa.
- Dùng nút (2) để thêm nhóm mới vào mỗi dòng chi phí.

### 5.2. Dạng có và không có hóa đơn

Phần này chỉ hiện khi **Có hóa đơn** đang bật ở tab Thiết lập. Dòng chi phí có hóa đơn và dòng không có hóa đơn là hai biểu mẫu khác nhau. Ở cột bên phải (1), chọn mỗi nhóm hiện ở dạng nào:

![Phần Dạng có và không có hóa đơn: (1) ô chọn dạng cho từng nhóm Hóa đơn, Nhà cung cấp, Phân bổ](/static/img/luong-de-nghi-12-dang-hoa-don.png)

| Lựa chọn                     | Nhóm hiện ở              | Phù hợp với            |
| ---------------------------- | ------------------------ | ---------------------- |
| **Cả hai dạng**              | Mọi dòng chi phí         | Phân bổ                |
| **Chỉ khi có hóa đơn**       | Dòng có đính kèm hóa đơn | Hóa đơn, Nhà cung cấp  |
| **Chỉ khi không có hóa đơn** | Dòng không có hóa đơn    | Lý do không có hóa đơn |

Các trường nhận dữ liệu đọc từ hóa đơn (số, ngày, loại, ký hiệu hóa đơn) có ghi chú "Trường này nhận dữ liệu đọc từ hóa đơn." trong bảng thuộc tính. Bạn xóa được, nhưng dữ liệu đọc ra sẽ không còn chỗ hiển thị trên biểu mẫu.

---

## 6. Bộ chứng từ và đối soát

Phần này nằm ở cuối bước **Bảng kê chi phí**. Bấm **Bộ chứng từ & đối soát** (1) để mở.

![Phần Bộ chứng từ & đối soát: (1) tiêu đề để mở, (2) ô chọn loại chứng từ, (3) Bắt buộc, (4) Thêm loại chứng từ, (5) Bật đối soát](/static/img/luong-de-nghi-13-bo-chung-tu.png)

### 6.1. Khai báo bộ chứng từ

Đây là các chứng từ mà **mỗi khoản chi** phải kèm theo.

1. Bấm **Thêm loại chứng từ** (4).
2. Chọn loại ở ô (2). Danh sách lấy từ các loại chứng từ đang sử dụng trong danh mục, loại đã có ở dòng khác không hiện lại.
3. Đánh dấu **Bắt buộc** (3) nếu thiếu chứng từ này thì không được nộp.

Ô **Bắt buộc** mờ và luôn được đánh dấu nghĩa là một quy tắc đối soát bắt buộc đang dùng chứng từ đó. Muốn bỏ, hãy sửa quy tắc trước.

### 6.2. Bật đối soát

Bật **Bật đối soát** (5) để hệ thống kiểm tra chứng từ theo các quy tắc bên dưới trước khi đề nghị được gửi đi. Khi đã bật, mỗi khoản chi phải được đối soát xong mới nộp được đề nghị.

Tắt đi thì các quy tắc ẩn nhưng **vẫn được giữ**, bật lại là dùng tiếp.

Nếu công ty đối soát qua **Akabot Pay**, loại đề nghị phải có 2 đến 6 loại chứng từ, ít nhất một quy tắc bắt buộc và tối đa 20 quy tắc thì mới phát hành được.

### 6.3. Viết một quy tắc

1. Bấm **Thêm quy tắc**, nhập **Tên quy tắc** (1). Người dùng thấy tên này trong kết quả đối soát.
2. Ở ô hướng dẫn (2), viết điều cần kiểm tra bằng câu thông thường.
3. Gõ **@** ở chỗ cần một giá trị rồi chọn trong danh sách (3). Gõ tiếp để lọc, ví dụ `@hóa đơn tổng`. Nhấn **Enter** để chèn.

![Viết quy tắc đối soát: (1) tên quy tắc, (2) ô hướng dẫn đang gõ @hóa, (3) danh sách giá trị của chứng từ Hóa đơn](/static/img/luong-de-nghi-14-chen-bien.png)

Danh sách chia ba nhóm:

| Nhóm              | Gồm                                                             |
| ----------------- | --------------------------------------------------------------- |
| **Chứng từ**      | Chứng từ đã khai báo ở mục 6.1 và từng thông tin đọc được từ nó |
| **Đề nghị**       | Tổng tiền đề nghị và các trường của đề nghị                     |
| **Khoản chi này** | Giá trị của khoản chi đang được đối soát                        |

> **Phải chèn ít nhất một giá trị bằng @.** Bên kiểm tra chỉ thấy các giá trị mà quy tắc nêu, không thấy dữ liệu nào khác. Chữ gợi ý trong ô ghi "không bắt buộc", nhưng khi đối soát đang bật thì quy tắc thiếu hướng dẫn hoặc thiếu giá trị sẽ không phát hành được.

**Mẹo viết quy tắc:**

- Mỗi quy tắc kiểm tra một việc.
- Nêu rõ thế nào là đạt và không đạt.
- Chèn đúng thông tin cần so (ví dụ "Hóa đơn · Tổng tiền thanh toán") thay vì cả chứng từ.

**Ví dụ:**

| Tên quy tắc                            | Hướng dẫn (phần trong ngoặc vuông chèn bằng @)                                                                |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Tổng tiền hóa đơn khớp đề nghị         | Tổng tiền thanh toán trên [Hóa đơn · Tổng tiền thanh toán] phải bằng [Tổng tiền đề nghị]. Lệch thì không đạt. |
| Mã số thuế người bán khớp nhà cung cấp | Mã số thuế người bán [Hóa đơn · Mã số thuế người bán] phải trùng [Mã số thuế] của khoản chi.                  |

Ví dụ đầu phù hợp khi đề nghị chỉ có một khoản chi. Nếu có nhiều khoản, hãy so với **Tổng tiền** trong nhóm **Khoản chi này**, vì mỗi khoản được đối soát riêng.

### 6.4. Quản lý quy tắc

![Quy tắc đã viết xong: (1) Thêm quy tắc, (2) menu Thêm quy tắc dùng chung và Sao chép từ loại đề nghị, (3) Bắt buộc, (4) Chuyển thành dùng chung, (5) xóa quy tắc](/static/img/luong-de-nghi-15-them-quy-tac.png)

| Số  | Thao tác                               | Kết quả                                                                                                                     |
| --- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| (1) | **Thêm quy tắc**                       | Quy tắc riêng của loại đề nghị này                                                                                          |
| (2) | Mũi tên › **Thêm quy tắc dùng chung**  | Liên kết tới quy tắc ở trang **Quy tắc dùng chung**. Nội dung chỉ sửa được ở trang đó và áp dụng cho mọi loại đang liên kết |
| (2) | Mũi tên › **Sao chép từ loại đề nghị** | Chép các quy tắc bạn chọn từ loại khác. Quy tắc riêng thành bản sao độc lập, quy tắc dùng chung vẫn là liên kết             |
| (3) | **Bắt buộc**                           | Quy tắc không đạt thì không nộp được đề nghị                                                                                |
| (4) | **Chuyển thành dùng chung**            | Đưa quy tắc vào thư viện dùng chung và liên kết tới nó. **Lưu luôn** mọi thay đổi đang chờ trên trang                       |
| (5) | Thùng rác                              | Xóa quy tắc. Với quy tắc dùng chung thì chỉ gỡ liên kết                                                                     |

Trong một loại đề nghị, tên quy tắc không được trùng nhau.

### 6.5. Tra cứu hóa đơn trên hệ thống thuế

Bật công tắc **Tra cứu hóa đơn trên hệ thống thuế** (1) để kiểm tra hóa đơn của mỗi khoản chi trên hoadondientu.gdt.gov.vn. Đánh dấu **Bắt buộc** (2) nếu kết quả phải đạt.

![Tra cứu hóa đơn trên hệ thống thuế: (1) công tắc bật, (2) Bắt buộc](/static/img/luong-de-nghi-16-tra-cuu-hoa-don.png)

- Chỉ hiện khi đối soát đang bật, và chỉ áp dụng cho hóa đơn điện tử Việt Nam.
- Kiểm tra ba điều: người bán đang hoạt động, hóa đơn đã được thông báo phát hành, chữ ký số của bên bán. Kiểm tra chữ ký số cần tệp XML của hóa đơn.
- Bộ chứng từ phải có **Hóa đơn**. Nếu chưa có, hệ thống hỏi "Thêm hóa đơn vào bộ chứng từ?", bấm **Thêm và bật**. Xóa Hóa đơn khỏi bộ chứng từ thì tra cứu cũng tắt theo.

---

## 7. Bước Thanh toán, Quyết toán và Xem lại

### Thanh toán

![Bước Thanh toán: (1) nhóm Hình thức thanh toán, (2) nhóm Người thụ hưởng](/static/img/luong-de-nghi-17-buoc-thanh-toan.png)

- Khu vực **Thanh toán** (1): thông tin hỏi một lần cho cả đề nghị. Trường **Hình thức thanh toán** không xóa được.
- Khu vực **Người thụ hưởng** (2): lặp lại cho mỗi người nhận tiền.

Danh sách hình thức thanh toán và đối tượng thụ hưởng được phép chọn không nằm ở đây mà ở tab **Thiết lập**, mục **Thanh toán**.

### Quyết toán

Chỉ có ở loại **Thanh toán tạm ứng**. Bước này hiện bảng các khoản tạm ứng cố định nên không có gì để cấu hình.

### Xem lại

Tổng hợp các bước trên để người đề nghị kiểm tra trước khi nộp. Không có gì để cấu hình.

---

## 8. Lưu và phát hành

![Trang khi có thay đổi chưa lưu: (1) vấn đề cần sửa, (2) nhãn Chưa lưu, (3) chấm tròn trên tab có chỉnh sửa, (4) Bỏ chỉnh sửa chưa lưu, (5) Lưu, (6) nút Phát hành đang khóa](/static/img/luong-de-nghi-18-luu-va-van-de.png)

1. **Kiểm tra trạng thái.** Nhãn **Chưa lưu** (2) và chấm tròn trên tab (3) cho biết còn chỉnh sửa chưa lưu.
2. **Lưu.** Bấm **Lưu** (5). Muốn bỏ hết những gì chưa lưu thì bấm **Bỏ chỉnh sửa chưa lưu** (4), bản nháp đã lưu trước đó giữ nguyên.
3. **Sửa các vấn đề.** Nếu có dòng "N vấn đề cần sửa trước khi phát hành", bấm vào để mở danh sách rồi bấm từng vấn đề (1). Trang đưa bạn tới đúng chỗ cần sửa. Bạn vẫn lưu được khi còn vấn đề, nhưng chưa phát hành được. Sửa xong nhớ bấm **Lưu** lại.
4. **Phát hành.** Nút **Phát hành** (6) mở khóa khi đã lưu và không còn vấn đề. Bấm nút này.
5. **Xác nhận.** Bấm **Phát hành** (1 trong ảnh dưới). Thành công thì hiện "Đã phát hành vN."

![Hộp thoại xác nhận Phát hành loại đề nghị này: (1) nút Phát hành](/static/img/luong-de-nghi-19-phat-hanh.png)

**Phát hành ảnh hưởng tới đề nghị nào?**

| Đề nghị                   | Phiên bản sử dụng     |
| ------------------------- | --------------------- |
| Tạo mới sau khi phát hành | Phiên bản mới         |
| Bản nháp chưa nộp         | Phiên bản mới         |
| Đã nộp, đang xử lý        | Giữ phiên bản lúc nộp |
| Bị trả lại rồi nộp lại    | Giữ phiên bản cũ      |

Vì bản nháp chuyển sang phiên bản mới, người đang soạn dở có thể thấy thêm trường bắt buộc. Nên báo trước khi thay đổi lớn.

**Quay lại phiên bản cũ:** bấm **Lịch sử**, chọn phiên bản, bấm **Khôi phục**, rồi **Lưu** và **Phát hành**.

---

## 9. Ví dụ trọn vẹn: thêm Số hợp đồng cho khoản mua theo hợp đồng

**Yêu cầu:** người đề nghị chọn hình thức mua hàng. Nếu mua theo hợp đồng thì phải nhập số hợp đồng.

1. Mở **Cấu hình › Loại đề nghị**, bấm biểu tượng bút ở loại cần sửa, chọn tab **Luồng đề nghị**, mở bước **Tổng quan**.
2. Ở nhóm "Thông tin chung", bấm **Thêm trường › Danh sách chọn**. Bấm vào trường mới và điền:
   - Nhãn: `Hình thức mua hàng`
   - Mã lưu trữ: `hinhThucMuaHang`
   - Lựa chọn: `truc-tiep` – Mua trực tiếp, `theo-hop-dong` – Theo hợp đồng
   - Bắt buộc: có
3. Bấm **Áp dụng**.
4. Bấm **Thêm trường › Văn bản**. Bấm vào trường mới và điền:
   - Nhãn: `Số hợp đồng`
   - Mã lưu trữ: `soHopDong`
   - Bắt buộc: có
   - Văn bản gợi ý: `VD: HD-2026-001`
   - Văn bản trợ giúp: `Nhập số ghi trên trang đầu hợp đồng.`
   - Điều kiện hiển thị: Hình thức mua hàng, **Bằng** Theo hợp đồng
5. Bấm **Áp dụng**, rồi **Lưu**, rồi **Phát hành**.
6. **Kiểm tra lại:** tạo một đề nghị nháp của loại này.
   - Chọn "Mua trực tiếp": trường Số hợp đồng không hiện.
   - Chọn "Theo hợp đồng": trường hiện ra và bắt buộc điền.
   - Xóa bản nháp sau khi thử.

---

## 10. Xử lý lỗi thường gặp

### Thay đổi không có tác dụng

| Hiện tượng                                  | Nguyên nhân và cách xử lý                                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Sửa trường xong nhưng trang không đổi       | Chưa bấm **Áp dụng** trong bảng Thuộc tính trường                                                       |
| Đã lưu nhưng người dùng không thấy          | Chưa **Phát hành**. Nhãn đầu trang ghi "Có thay đổi chưa phát hành"                                     |
| Đề nghị đã nộp không có trường mới          | Đúng thiết kế: đề nghị đã nộp giữ phiên bản lúc nộp                                                     |
| Trường không hiện khi tạo đề nghị           | Kiểm tra **Điều kiện hiển thị**, và phần **Dạng có và không có hóa đơn** nếu là trường của dòng chi phí |
| Không sửa được Mã lưu trữ                   | Trường đã phát hành hoặc là trường hệ thống. Cần mã khác thì tạo trường mới                             |
| Không thấy phần Dạng có và không có hóa đơn | Bật **Có hóa đơn** ở tab Thiết lập                                                                      |
| Nút Phát hành bị mờ                         | Rê chuột để xem lý do: chưa lưu hoặc còn vấn đề cần sửa                                                 |

### Vấn đề chặn phát hành

| Thông báo                                                                             | Cách sửa                                                                        |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Thiếu trường bắt buộc của hệ thống: "…"                                               | Khôi phục trường đó từ phiên bản cũ trong **Lịch sử**                           |
| Có hai trường cùng mã "…"                                                             | Đổi Mã lưu trữ của một trường                                                   |
| Trường "…" chưa chọn danh mục để tra cứu.                                             | Mở trường, chọn **Danh mục**                                                    |
| Giá trị mặc định của "…" không nằm trong các lựa chọn.                                | Chọn lại giá trị mặc định hoặc để "Không có"                                    |
| Trường "…" phụ thuộc vào một trường không còn tồn tại.                                | Chọn lại hoặc bỏ **Điều kiện hiển thị**. Thường do đã xóa hay đổi mã trường kia |
| Trường "…" phụ thuộc vào một trường ở bước sau hoặc không so sánh được.               | Chọn trường ở cùng khu vực hoặc bước trước                                      |
| Bảng "…" chưa có cột nào.                                                             | Thêm ít nhất một cột                                                            |
| Mục "…" bật lặp nhưng thiếu trường khoản mục ngân sách hoặc bộ phận chịu chi phí.     | Thêm đủ hai trường, hoặc tắt **Cho phép nhiều dòng phân bổ**                    |
| Chứng từ bắt buộc phải có tên.                                                        | Chọn loại chứng từ cho dòng trống, hoặc xóa dòng                                |
| Có hai chứng từ cùng tên "…"                                                          | Xóa một dòng                                                                    |
| Chứng từ "…" được dùng trong quy tắc đối soát bắt buộc nên phải là chứng từ bắt buộc. | Thêm chứng từ đó vào bộ chứng từ                                                |
| Đang bật tra cứu hóa đơn với cơ quan thuế nhưng bộ chứng từ chưa có hóa đơn.          | Thêm **Hóa đơn** vào bộ chứng từ, hoặc tắt tra cứu                              |
| Quy tắc đối soát phải có tên.                                                         | Đặt tên, hoặc xóa quy tắc trống                                                 |
| Quy tắc đối soát "…" phải có hướng dẫn kiểm tra.                                      | Viết hướng dẫn cho quy tắc                                                      |
| Quy tắc đối soát "…" phải dùng ít nhất một biến…                                      | Gõ **@** và chèn ít nhất một giá trị                                            |
| Có hai quy tắc đối soát cùng tên "…"                                                  | Đổi tên một quy tắc                                                             |
| Quy tắc đối soát dùng chung "…" đã lưu trữ. Hãy gỡ liên kết này.                      | Gỡ liên kết, hoặc khôi phục quy tắc ở trang **Quy tắc dùng chung**              |

Danh sách vấn đề có thể gồm cả lỗi của tab **Thiết lập** và **Luồng phê duyệt**. Tên tab ghi ở đầu mỗi dòng.
