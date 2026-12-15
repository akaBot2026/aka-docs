---
title: "Kiểm tra hóa đơn"
description: "Người dùng muốn biết vì sao hóa đơn chưa Sẵn sàng và xử lý: thử lại, nhập tay thông tin, hoặc ghi đè kết quả kiểm tra."
id: review-check
sidebar_label: Kiểm tra hóa đơn
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Kiểm tra hóa đơn

Người dùng muốn biết vì sao hóa đơn chưa Sẵn sàng và xử lý: thử lại, nhập tay thông tin, hoặc ghi đè kết quả kiểm tra.

**Khi nào sử dụng:**

- Hóa đơn báo Không phải hóa đơn hoặc Không hợp lệ trên cổng thuế nhưng người dùng biết nó đúng.
- Hóa đơn dừng ở Gián đoạn hoặc Cần nhập tay nên chưa chọn được để tạo đề nghị.
- Người dùng muốn sửa hoặc ghi đè hóa đơn bị lỗi ở bước phân loại, đọc dữ liệu hoặc kiểm tra trên Cổng HĐĐT.

**Trong trang này:**

- [Xử lý hóa đơn bị dừng](#xử-lý-hóa-đơn-bị-dừng)
- [Bỏ qua kết quả kiểm tra](#bỏ-qua-kết-quả-kiểm-tra)

## Hóa đơn Sẵn sàng

Hóa đơn đã qua các bước kiểm tra (hoặc được ghi đè, nhập tay) và ở trạng thái Sẵn sàng, chọn được để tạo ĐNTT.

**Kiểm tra:** Ở Quản lý hóa đơn, cột Trạng thái của hóa đơn hiện "Sẵn sàng" và ô chọn đầu dòng không bị khóa.

![Tiêu đề trang chi tiết hóa đơn với nhãn trạng thái Sẵn sàng được đánh dấu](/static/img/invoice-ready.webp)

Hóa đơn tự đi qua các trạng thái Đã nhận → Đang phân loại → Đang đọc → Đang tra cứu (chỉ khi nguồn bật Kiểm tra trên Cổng HĐĐT) → Sẵn sàng, không cần ai thao tác. Nếu dừng ở "Cần nhập tay", "Gián đoạn" hoặc "Bị từ chối" thì phải xử lý thủ công (nhập tay, **Thử lại** hoặc **Ghi đè**) mới chuyển sang Sẵn sàng.

## Xử lý hóa đơn bị dừng

Mở hóa đơn, xem bước kiểm tra nào dừng; bấm Thử lại khi Gián đoạn, hoặc nhập tay thông tin hóa đơn rồi Lưu khi Cần nhập tay.

Mỗi hóa đơn trải qua ba bước kiểm tra: Là hóa đơn, Đọc hóa đơn, Tra cứu cổng thuế. Hóa đơn dừng ở một bước thì phải được xử lý mới thành Sẵn sàng.

### Trước khi bắt đầu

- **[Quyền xem hóa đơn](find-invoice.md#quyền-xem-hóa-đơn)** — Hóa đơn tải lên thuộc đơn vị của người tải lên; hóa đơn từ Email, AkaConnect, Cổng HĐĐT hoặc pipeline APA thuộc đơn vị đã chọn cho hòm thư hoặc tài khoản đó, hoặc nằm ở **Chưa phân bổ** khi không chọn đơn vị nhận (**Tất cả đơn vị**) (xem [Phân bổ hóa đơn](allocate-unit.md)). Đơn vị đó và các đơn vị cấp trên xem được hóa đơn; quản trị viên và người vận hành xem được mọi đơn vị.

### Các bước

1. Ở **Quản lý hóa đơn**, rê chuột lên số hóa đơn để xem mục **Kiểm tra** (1): **Là hóa đơn**, **Đọc hóa đơn**, rồi **Tra cứu cổng thuế** (khi chưa có kết quả, đang tra cứu hoặc dừng ở bước này) hoặc từng dòng kết quả Cổng HĐĐT. Mỗi mục có một kết quả:

   - Cần xử lý: Cần nhập tay, Chưa khớp, Không kiểm tra được, Chưa kiểm tra được.
   - Đang chạy: Đang chờ, Đang chạy.
   - Xong: Đạt, Khớp một phần, Đã ghi đè, Không kiểm tra.

   ![Thẻ xem nhanh khi rê chuột lên số hóa đơn: Loại, Tệp, Thông tin từ nguồn và (1) mục Kiểm tra với Là hóa đơn: Đạt, Đọc hóa đơn: Đạt, Tra cứu cổng thuế: Không kiểm tra](/static/img/review-check-hover.webp)

2. Bấm vào dòng để mở hóa đơn. Khung kiểm tra ghi lý do dừng: "Không phải hóa đơn", "Không hợp lệ trên cổng thuế", hoặc "Dừng ở bước phân loại tệp / đọc hóa đơn / tra cứu cổng thuế", kèm **Kết quả tra cứu cổng thuế**.

3. Trạng thái **Gián đoạn**: bấm **Thử lại** để chạy lại bước đã dừng.

4. Trạng thái **Cần nhập tay** (hoặc Sẵn sàng nhưng đọc sai): sửa các trường ở thẻ **Thông tin hóa đơn**, **Thêm dòng** hàng hóa nếu cần, rồi bấm **Lưu**. Nếu nguồn của hóa đơn bật **Kiểm tra trên Cổng HĐĐT** (và hóa đơn chưa được nguồn xác thực sẵn), hóa đơn chuyển sang **Đang tra cứu** để tra cứu lại; nếu không, chuyển ngay sang **Sẵn sàng**.

5. Trạng thái **Bị từ chối**, hoặc bạn tin hóa đơn vẫn dùng được: ghi đè theo [Bỏ qua kết quả kiểm tra](#bỏ-qua-kết-quả-kiểm-tra).

### Khắc phục sự cố

- "Hóa đơn vừa thay đổi trạng thái. Đã tải lại.": hóa đơn đã chuyển bước trong lúc bạn xem; đọc lại trạng thái mới rồi thao tác lại.
- Lưu không đi tiếp và các ô bắt buộc bị tô đỏ: khi hóa đơn cần tra cứu trên Cổng HĐĐT, phải có đủ Mã số thuế người bán, Mẫu số hóa đơn, Ký hiệu hóa đơn, Số hóa đơn và Tổng tiền thanh toán (tên trường theo danh mục loại chứng từ Hóa đơn).
- Hóa đơn đã nằm trong một đề nghị thì không sửa được. Xem [Điều kiện tạo đề nghị](create-request.md#điều-kiện-tạo-đề-nghị).

## Bỏ qua kết quả kiểm tra

Trên hóa đơn Bị từ chối hoặc Gián đoạn, bấm Ghi đè, nhập lý do (không bắt buộc) và xác nhận; hóa đơn đi tiếp, người ghi đè và lý do được lưu.

### Các bước

1. Ở **Quản lý hóa đơn**, mở hóa đơn có trạng thái **Bị từ chối** hoặc **Gián đoạn**.
2. Trong khung kiểm tra, bấm **Ghi đè**. Hộp thoại **Ghi đè kết quả kiểm tra** mở ra.
3. Nhập **Lý do (không bắt buộc)**, tối đa 500 ký tự.
4. Bấm **Ghi đè**. Khung kiểm tra hiện nhãn **Đã ghi đè** "bởi … lúc …" và lý do; danh sách cũng có nhãn Đã ghi đè.
5. Xem trạng thái mới: nếu lý do là "Không phải hóa đơn" hoặc dừng ở bước phân loại, hóa đơn được đọc tiếp (Đang đọc); nếu lý do là "Không hợp lệ trên cổng thuế" hoặc dừng ở bước tra cứu, hóa đơn thành **Sẵn sàng**; nếu dừng ở bước đọc, hóa đơn thành **Cần nhập tay**, nhập tay theo [Xử lý hóa đơn bị dừng](#xử-lý-hóa-đơn-bị-dừng).
6. Sau khi ghi đè "Không phải hóa đơn", hệ thống đọc tệp như một hóa đơn; nếu không đọc được gì, hóa đơn vẫn có thể thành **Sẵn sàng** với **Thông tin hóa đơn** trống. Kiểm tra thẻ này, điền các trường rồi bấm **Lưu** trước khi tạo đề nghị.

### Khắc phục sự cố

- Người dùng xem được hóa đơn nào thì ghi đè được hóa đơn đó, không cần quyền riêng. Xem [Quyền xem hóa đơn](find-invoice.md#quyền-xem-hóa-đơn).
- Nút Ghi đè chỉ có khi hóa đơn Bị từ chối hoặc Gián đoạn; ở trạng thái khác thao tác bị từ chối và trang tải lại ("Hóa đơn vừa thay đổi trạng thái. Đã tải lại.").

## Liên quan

- [Tải hóa đơn lên](upload.md) — Ở Quản lý hóa đơn, bấm Tải lên trên thẻ Người dùng tải lên, chọn tệp XML/PDF/ảnh hoặc zip rồi bấm Tải lên; hệ thống tự đọc từng hóa đơn.
