---
title: "Tạo đề nghị thanh toán"
description: "Người dùng muốn lập một đề nghị thanh toán mới và lưu thành bản nháp."
id: create-draft
sidebar_label: Tạo đề nghị thanh toán
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Tạo đề nghị thanh toán

Người dùng muốn lập một đề nghị thanh toán mới và lưu thành bản nháp.

**Khi nào sử dụng:**

- Người dùng cần thanh toán một khoản và muốn lập đề nghị.

**Trong trang này:**

- [Bắt đầu đề nghị](#bắt-đầu-đề-nghị)
- [Điền đề nghị](#điền-đề-nghị)

## Bắt đầu đề nghị

Bấm Tạo đề nghị thanh toán, điền bước Tổng quan rồi Tiếp tục để tới Bảng kê chi phí.

Bắt đầu một đề nghị mới từ đầu, điền thông tin, chi phí và hình thức thanh toán. Cách khác để bắt đầu: chọn hóa đơn trong Quản lý hóa đơn rồi bấm [Tạo ĐNTT](../invoices/create-request.md) (mỗi hóa đơn là một khoản chi điền sẵn), hoặc nhờ trợ lý AI ([Tạo đề nghị bằng trợ lý](../assistant/create-draft.md)).

### Các bước

1. Bấm **Tạo đề nghị thanh toán** ở đầu trang (mở loại đề nghị mặc định); mũi tên bên cạnh mở danh sách các loại đề nghị đang bật để tìm và chọn (dữ liệu mẫu: Thanh toán, Tạm ứng, Hoàn ứng, Thanh toán trả trước, Thanh toán khác; danh sách thực tế do quản trị viên cấu hình). Một bản nháp được tạo ngay.

   ![Đầu trang Đề nghị của tôi: (1) nút Tạo đề nghị thanh toán và danh sách loại đề nghị mở từ mũi tên bên cạnh (Thanh toán, Tạm ứng, Hoàn ứng, Thanh toán trả trước, Thanh toán khác)](/static/img/start-draft-button-payment-module.webp)

2. Ở bước **1 Tổng quan**, nhập **Mục đích yêu cầu** (2); kiểm tra **Người yêu cầu** (là bạn), **Đơn vị duyệt** (đơn vị của bạn), **Đối tượng thanh toán** (đã điền sẵn) và các trường khác như Ngày yêu cầu, Số chứng từ, Công ty, Kỳ ngân sách, Thời hạn thanh toán, Mô tả yêu cầu. Đơn vị duyệt cũng là Bộ phận chịu chi phí mặc định của các dòng chi phí.

   ![Bước 1 Tổng quan của bản nháp: (2) ô Mục đích yêu cầu; Người yêu cầu, Đơn vị duyệt, Kỳ ngân sách và Đối tượng thanh toán đã điền sẵn; (3) nút Tiếp tục](/static/img/start-draft-overview-payment-module.webp)

3. Bấm **Tiếp tục** (3) để sang bước **2 Bảng kê chi phí**.

### Kết quả

**Đang mở một đề nghị nháp** — Một đề nghị đang ở trạng thái Bản nháp trong quy trình tạo và đã có số chứng từ.

**Kiểm tra:** Trang "Tạo đề nghị thanh toán" hiển thị số chứng từ (ví dụ TT.19102026.00001) và nhãn "Bản nháp" ở góc phải thanh Quy trình tạo.

Đề nghị nháp được tạo ngay khi bạn mở trang Tạo đề nghị thanh toán; chưa nộp thì vẫn là Bản nháp.

## Điền đề nghị

Sau khi mở đề nghị mới, thêm chi phí ở Bảng kê chi phí, điền thanh toán rồi đến bước Xem lại.

### Các bước

1. Ở bước **2 Bảng kê chi phí**, bấm **Thêm chi phí** để thêm dòng thủ công, hoặc mũi tên bên cạnh: [Chi phí từ hóa đơn](add-invoice-expense.md), [Nhập bộ chứng từ](import-bundle.md), [Phân bổ hàng loạt](apply-expense-defaults.md). Có thể đính kèm cho cả đề nghị bằng [Chứng từ dùng chung](add-documents.md).

   ![Bước 2 Bảng kê chi phí: (1) nút Thêm chi phí và menu mũi tên bên cạnh với Thêm từ hóa đơn, Nhập bộ chứng từ, Đối soát hàng loạt, Áp dụng cho tất cả chi phí, Kiểm tra ngân sách](/static/img/create-draft-expenses-payment-module.webp)

2. Với dòng thêm thủ công, nhập **Mô tả chi phí** và **Tổng tiền**; mở dòng để kiểm tra mục **Phân bổ**: **Khoản mục ngân sách** (điền sẵn theo dòng đầu tiên hoặc khoản mục đang hoạt động đầu tiên), **Bộ phận chịu chi phí** (điền sẵn theo Đơn vị duyệt), **Dự án chịu chi phí** (chỉ khi ngân sách quản lý theo dự án), Cán bộ nhân viên. Đính kèm hóa đơn bằng **Đính kèm hóa đơn**.

3. Bấm **Tiếp tục**. Bản nháp tự lưu khi bạn sửa (nhãn "Đang lưu..." rồi "Đã lưu" cạnh tên loại đề nghị).

4. Ở bước **3 Thanh toán**, chọn **Hình thức thanh toán** (4) trong các hình thức loại đề nghị cho phép (Chuyển khoản, Tiền mặt, Bù trừ công nợ; mặc định Chuyển khoản).

   ![Bước 3 Thanh toán: (4) ô Hình thức thanh toán, (5) nút Điền theo bảng kê trên bảng Người thụ hưởng, (6) dòng Tổng người thụ hưởng và nút Tiếp tục](/static/img/create-draft-payment-payment-module.webp)

5. Điền bảng **Người thụ hưởng**: bấm **Điền theo bảng kê** (5) để tạo sẵn một dòng cho mỗi bên nhận từ các chi phí, hoặc **Thêm người thụ hưởng**; biểu tượng sách ở đầu dòng chọn tài khoản đã lưu trong danh bạ thanh toán. Chuyển khoản cần Số tài khoản, Tên người nhận, Tên ngân hàng và Số tiền; Tiền mặt và Bù trừ công nợ cần Tên người nhận, Số CMND/CCCD và Số tiền.

6. Kiểm tra **Tổng người thụ hưởng** bằng **Tổng chi phí** rồi bấm **Tiếp tục** (6).

7. Ở bước **4 Xem lại** (nhãn "Sẵn sàng nộp"), đọc mục **Kiểm tra** (từng chi phí và chứng từ bắt buộc), bản xem trước "Giấy đề nghị thanh toán" và **Bộ hồ sơ**; nếu loại đề nghị có đối soát, bước này tự đối soát các chi phí có tệp mà chưa đối soát hoặc đã đổi. Có thể **Tạo bảng kê** hoặc **Tải lên bản đã sửa** nếu loại đề nghị dùng bảng kê Excel. Nộp đề nghị ở [Gửi đề nghị](submit.md).

### Kết quả

**Đề nghị nháp sẵn sàng nộp** — Ở bước Xem lại, đề nghị hiện trạng thái "Sẵn sàng nộp" và không còn điểm kiểm tra nào chặn.

**Kiểm tra:** Mở đề nghị ở bước **Xem lại** (bước 4): nhãn góc phải thanh Quy trình tạo ghi "Sẵn sàng nộp" và nút "Nộp đề nghị" bấm được (không có dòng "Vẫn còn điểm kiểm tra chưa được xử lý.").

![Thanh Quy trình tạo ở bước 4 Xem lại: bốn bước đã xong và nhãn Sẵn sàng nộp được đánh dấu](/static/img/draft-ready.webp)

Mọi bước đã hợp lệ: có chi phí, người thụ hưởng khớp tổng chi phí, đủ chứng từ bắt buộc và (nếu loại đề nghị đối soát) đã đối soát xong.

### Khắc phục sự cố

- Báo "Vui lòng sửa các trường được đánh dấu trước khi tiếp tục": xem [Kiểm tra từng bước](#kiểm-tra-từng-bước).
- Dòng báo "Hóa đơn này đã có ở dòng …": một hóa đơn chỉ được thanh toán một lần; gỡ hóa đơn trùng.

## Kiểm tra từng bước

Mỗi bước của quy trình tạo có trường bắt buộc; không đủ thì bấm Tiếp tục sẽ báo "Vui lòng sửa các trường được đánh dấu".

Trường bắt buộc do cấu hình loại đề nghị quyết định; dưới đây là loại "Thanh toán" theo dữ liệu mẫu.

- **Bước 1 Tổng quan**: bắt buộc Mục đích yêu cầu, Người yêu cầu, Đơn vị duyệt, Đối tượng thanh toán.
- **Bước 2 Bảng kê chi phí**: cần ít nhất một dòng chi phí. Mỗi dòng bắt buộc Mô tả chi phí, Tổng tiền, Khoản mục ngân sách, Bộ phận chịu chi phí, và Dự án chịu chi phí khi ngân sách quản lý theo dự án. Dòng có hóa đơn còn bắt buộc Loại hóa đơn, Số hóa đơn, Loại thuế, Tổng tiền thanh toán. Một hóa đơn không được nằm ở hai dòng ("Hóa đơn này đã có ở dòng …"). Thiếu chứng từ bắt buộc ("Thiếu chứng từ bắt buộc: …") hoặc quy tắc đối soát bắt buộc không đạt cũng chặn Tiếp tục; đối soát đang chạy thì không chặn ở bước này (chỉ chặn khi nộp). Với loại đề nghị chia một chi phí thành nhiều dòng phân bổ: mỗi dòng phân bổ cần khoản mục, bộ phận (và dự án nếu bắt buộc), số tiền lớn hơn 0, không trùng tổ hợp, và tổng các dòng phân bổ bằng số tiền chi phí.
- **Bước 3 Thanh toán**: bắt buộc Hình thức thanh toán và ít nhất một người thụ hưởng. Chuyển khoản cần Số tài khoản, Tên người nhận, Tên ngân hàng, Số tiền; với hình thức không dùng tài khoản ngân hàng (Tiền mặt, Bù trừ công nợ), phải có Tên người nhận, Số CMND/CCCD, Số tiền. Tổng người thụ hưởng phải bằng tổng chi phí: bước 3 hiện "Tổng tiền người thụ hưởng phải bằng tổng chi phí." và nút **Nộp đề nghị** ở bước 4 bị khóa với cùng lý do.
- **Bước 4 Xem lại** chỉ mở khi bước 3 hợp lệ; khi đủ điều kiện, nhãn trạng thái hiện "Sẵn sàng nộp". Điều kiện nộp: [Điều kiện gửi duyệt](submit.md#điều-kiện-gửi-duyệt).

## Liên quan

- [Nhân bản đề nghị](clone-request.md) — Ở Đề nghị của tôi, bấm biểu tượng sao chép (Nhân bản) ở dòng để mở bản nháp mới từ đề nghị cũ, nhất là đề nghị đã bị từ chối.
