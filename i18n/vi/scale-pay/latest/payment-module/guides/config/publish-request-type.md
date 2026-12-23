---
title: "Xuất bản & khôi phục loại đề nghị"
description: "Quản trị viên muốn tạo hoặc thay đổi một loại đề nghị và đưa vào sử dụng."
id: publish-request-type
sidebar_label: Xuất bản & khôi phục loại đề nghị
sidebar_position: 5
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Xuất bản & khôi phục loại đề nghị

Quản trị viên muốn tạo hoặc thay đổi một loại đề nghị và đưa vào sử dụng.

**Khi nào sử dụng:**

- Quản trị viên muốn đổi luồng phê duyệt của một loại đề nghị.
- Quản trị viên muốn tạo mới hoặc cập nhật một loại đề nghị.
- Một lần phát hành làm hỏng luồng phê duyệt và cần quay lại bản trước.
- Quản trị viên muốn quay lại một phiên bản đã phát hành trước đó.

**Trong trang này:**

- [Xuất bản loại đề nghị](#xuất-bản-loại-đề-nghị)
- [Khôi phục phiên bản](#khôi-phục-phiên-bản)

## Xuất bản loại đề nghị

Mở loại đề nghị, chỉnh các tab, bấm Lưu rồi Phát hành; phát hành lỗi thì hiện danh sách vấn đề cần sửa.

Đặt tên, luồng phê duyệt và cách hoạt động của loại đề nghị rồi phát hành phiên bản mới.

### Các bước

1. Ở thanh bên, mục **Cấu hình**, mở **Loại đề nghị** (1).

   ![Trang Loại đề nghị: (1) mục Loại đề nghị ở thanh bên, (2) nút Thêm loại đề nghị cạnh Nhập từ JSON; bảng Mã, Tên, Loại, Số bước, Sử dụng, Mặc định, Phiên bản với biểu tượng bút để sửa](/static/img/request-type-list-payment-module.webp)

2. Bấm vào một loại để sửa, hoặc **Thêm loại đề nghị** (2) (hay **Nhập từ JSON**) để tạo mới; **Nhân bản** để sao một loại có sẵn.

3. Tab **Thiết lập** (dải tab, 3): chỉnh Định danh (Mã và Tên bắt buộc), Phạm vi sử dụng và Cách hoạt động (hình thức thanh toán, đối tượng thụ hưởng, Kiểm tra ngân sách, Yêu cầu chữ ký phê duyệt, Cam kết hoàn thành, mẫu Excel Bảng kê chi phí). Không đổi được ô **Loại** khi loại đề nghị đã có đề nghị ("Không thể đổi loại khi đã có đề nghị.").

   ![Trang sửa loại đề nghị TT · Thanh toán: nhãn Đã phát hành v1, nút Lịch sử, (8) nút Phát hành; (3) dải tab Thiết lập, Luồng đề nghị, Luồng phê duyệt, Biểu mẫu đề nghị thanh toán; tab Thiết lập mở ở mục Định danh](/static/img/request-type-editor-payment-module.webp)

4. Tab **Luồng đề nghị** (dải tab, 3): mỗi bước của người đề nghị (Tổng quan, Bảng kê chi phí, Thanh toán, Xem lại) mở ra để chỉnh; bước Bảng kê chi phí có các nhóm trường, "Bộ chứng từ bắt buộc" (mỗi loại chứng từ có ô **Bắt buộc**; chứng từ mà một quy tắc đối soát bắt buộc dùng thì luôn bắt buộc) và mục **Đối soát** với công tắc **Bật đối soát**, nút **Thêm quy tắc**, **Thêm quy tắc dùng chung** và **Sao chép từ loại đề nghị** (quy tắc dùng chung: [Quy tắc đối chiếu dùng chung](manage-reconciliation-rule.md)).

5. Tab **Luồng phê duyệt** (dải tab, 3): sắp xếp các bước (mỗi bước giao cho một nhóm phê duyệt và phải có tên); có thể **Sao chép từ…** loại khác. Ở **Thiết lập nâng cao** của một bước, bật **Bỏ qua khi người duyệt là người đề nghị** hoặc **Điều chỉnh phân bổ ngân sách** (người duyệt bước đó được sửa phân bổ, xem [Phân bổ khi phê duyệt](../approvals/adjust-allocation.md)).

6. Tab **Biểu mẫu đề nghị thanh toán** (dải tab, 3): thiết kế biểu mẫu in; tab này có nút **Lưu** riêng cho bố cục.

7. Bấm **Lưu** ở đầu trang để ghi các chỉnh sửa đang giữ tạm (trang báo "Có thay đổi chưa phát hành" khi bản nháp khác bản đã phát hành). **Hủy thay đổi** đưa loại về phiên bản đã phát hành gần nhất và không hoàn tác được.

8. Bấm **Phát hành** (8) và xác nhận "Phát hành loại đề nghị này?": bản nháp thành phiên bản dùng cho các đề nghị tạo mới, đề nghị đang xử lý giữ phiên bản cũ. Thành công hiện "Đã phát hành vN."; nếu không, hiện "Chưa thể phát hành loại đề nghị này." kèm danh sách vấn đề, mỗi vấn đề chỉ rõ tab cần sửa.

### Khắc phục sự cố

- Phát hành bị từ chối: xem [Điều kiện xuất bản](#điều-kiện-xuất-bản); không có phiên bản nào được ghi. Muốn quay lại bản cũ: [Khôi phục phiên bản](#khôi-phục-phiên-bản).

## Khôi phục phiên bản

Quản trị viên muốn lấy lại cấu hình loại đề nghị từ một phiên bản đã phát hành.

Khôi phục sau khi một thay đổi gây lỗi.

### Các bước

1. Ở **Cấu hình** → **Loại đề nghị**, mở loại cần khôi phục.

2. Bấm **Lịch sử** ở góc trên bên phải; ngăn "Lịch sử phiên bản" liệt kê các bản đã phát hành (v16, v15, …) kèm người phát hành và thời gian.

   ![Ngăn Lịch sử phiên bản: mỗi bản đã phát hành ghi phiên bản, thời gian và người phát hành, với (3) nút Khôi phục](/static/img/request-type-history.webp)

3. Bấm **Khôi phục** (3) ở phiên bản muốn quay lại. Việc này chỉ nạp nội dung phiên bản đó vào bản nháp (thay các chỉnh sửa chưa lưu) và hiện "Đã khôi phục phiên bản N. Lưu rồi phát hành để áp dụng."; chưa tạo phiên bản nào.

4. Kiểm tra lại các tab, bấm **Lưu**, rồi **Phát hành** (xác nhận) để phiên bản khôi phục thành phiên bản mới được dùng cho các đề nghị tạo mới.

### Khắc phục sự cố

- "Không tải được phiên bản này. Hãy thử lại.": nạp phiên bản thất bại, bản nháp giữ nguyên.
- Phát hành lại vẫn phải qua kiểm tra: xem [Điều kiện xuất bản](#điều-kiện-xuất-bản). Chỉ muốn bỏ chỉnh sửa chưa phát hành thì dùng **Hủy thay đổi**.

## Điều kiện xuất bản

Phát hành không thành công kèm danh sách vấn đề theo tab (Thiết lập, Luồng đề nghị, Luồng phê duyệt); phát hành khi loại đề nghị không có thay đổi thì không tạo phiên bản mới.

Việc kiểm tra chỉ diễn ra khi bấm Phát hành; trình sửa không báo lỗi trước. Khi không phát hành được, trang hiện "Chưa thể phát hành loại đề nghị này." và không ghi phiên bản nào. Các nhóm vấn đề chính:

- **Thiết lập**: Mã và Tên không được trống; mã không trùng loại khác; Mẫu số chứng từ phải chứa `{NNNNN}` ("Mẫu số chứng từ phải chứa `{NNNNN}` để mỗi đề nghị có một số riêng.").
- **Luồng phê duyệt**: ít nhất một bước; mỗi bước có tên, mã không trùng; nhóm hoặc trường chọn người được giao phải còn tồn tại; trường bổ sung của bước phải có tên, lựa chọn hoặc danh mục; điều kiện phải có vế hoàn chỉnh và ít nhất một nhánh; không có bước nào sau bước kết thúc.
- **Luồng đề nghị**: chứng từ bắt buộc phải có tên, không trùng và đã chọn loại chứng từ; bật tra cứu hóa đơn thì bộ chứng từ phải có hóa đơn; quy tắc đối soát có tên không trùng và hướng dẫn kiểm tra dùng ít nhất một biến hợp lệ; chứng từ mà quy tắc bắt buộc dùng phải là chứng từ bắt buộc (hệ thống tự đánh dấu khi phát hành); quy tắc dùng chung đã lưu trữ hoặc đã xóa phải được gỡ liên kết; không thiếu trường hệ thống, không trùng mã trường; trường phụ thuộc phải trỏ tới trường hoặc thiết lập ngân sách có thật; mục lặp phải có trường khoản mục ngân sách và bộ phận chịu chi phí.

Khi đối soát chạy qua Autonomous Payment Agent còn có giới hạn riêng: 2 đến 6 loại chứng từ, ít nhất một quy tắc bắt buộc, tối đa 20 quy tắc. Phát hành khi không có gì thay đổi so với phiên bản mới nhất không tạo phiên bản mới mà giữ nguyên phiên bản đó.

## Liên quan

- [Nhóm phê duyệt](../admin/manage-approval-group.md) — Ở Nhóm phê duyệt, bấm Thêm nhóm phê duyệt, rồi thêm hoặc bớt thành viên.
