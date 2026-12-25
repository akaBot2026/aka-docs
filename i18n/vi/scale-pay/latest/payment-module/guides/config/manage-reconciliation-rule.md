---
title: "Quy tắc đối chiếu dùng chung"
description: "Quản trị viên muốn tạo hoặc sửa một quy tắc đối soát chứng từ một lần và dùng cho nhiều loại đề nghị."
id: manage-reconciliation-rule
sidebar_label: Quy tắc đối chiếu dùng chung
sidebar_position: 6
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Quy tắc đối chiếu dùng chung

Quản trị viên muốn tạo hoặc sửa một quy tắc đối soát chứng từ một lần và dùng cho nhiều loại đề nghị.

**Khi nào sử dụng:**

- Quản trị viên muốn đổi cách kiểm tra chứng từ cho mọi loại đề nghị cùng lúc.
- Quản trị viên muốn dùng lại một quy tắc đối soát cho nhiều loại đề nghị.

Quy tắc dùng chung nằm trong một thư viện: sửa một lần, áp dụng cho mọi loại đề nghị đang liên kết.

## Các bước

1. Ở thanh bên, mục **Cấu hình**, mở **Quy tắc dùng chung** (1) (chỉ người vận hành và quản trị viên, chỉ trên máy tính; bảng Mã, Tên, Đang dùng = số loại đề nghị, Trạng thái; tìm bằng ô **Tìm kiếm**, bật **Hiện quy tắc đã lưu trữ** để xem cả quy tắc đã lưu trữ).

   ![Trang Quy tắc dùng chung: (1) mục Quy tắc dùng chung ở thanh bên, ô Tìm kiếm, công tắc Hiện quy tắc đã lưu trữ và (2) nút Thêm quy tắc dùng chung; bảng Mã, Tên, Đang dùng, Trạng thái](/static/img/reconciliation-rule-list-payment-module.webp)

2. Bấm **Thêm quy tắc dùng chung** (2), hoặc **Sửa quy tắc dùng chung** ở dòng một quy tắc.

3. Nhập **Mã** (chỉ khi tạo mới; có gợi ý sẵn), **Tên** và **Hướng dẫn kiểm tra** (3); gõ `@` trong ô hướng dẫn để chèn biến của chứng từ hoặc của đề nghị (ví dụ "Mã số thuế người bán \{\{doc.invoice.sellerTaxCode\}\} phải trùng mã số thuế nhà cung cấp \{\{input.supplierTaxCode\}\}.").

   ![Hộp thoại Thêm quy tắc dùng chung: (3) các ô Mã (gợi ý rule-01), Tên và Hướng dẫn kiểm tra kèm gợi ý gõ @, (4) nút Lưu](/static/img/reconciliation-rule-dialog.webp)

4. Bấm **Lưu** (4). Nếu quy tắc đang được dùng, hộp thoại liệt kê các loại đề nghị bị ảnh hưởng; bấm **Lưu và áp dụng**.

5. Để ngừng dùng, bấm **Lưu trữ** ở dòng (quy tắc đang dùng sẽ hỏi lại); **Khôi phục** để dùng lại. Menu cạnh nút **Thêm quy tắc dùng chung** có **Xuất JSON** và **Nhập JSON** để chuyển quy tắc giữa các môi trường.

6. Để một loại đề nghị dùng quy tắc: mở loại đó ở [Xuất bản loại đề nghị](publish-request-type.md#xuất-bản-loại-đề-nghị) → tab **Luồng đề nghị** → bước Bảng kê chi phí → mục **Đối soát** (bật **Bật đối soát** nếu chưa bật) → **Thêm quy tắc dùng chung**, chọn quy tắc, bấm **Thêm N quy tắc**, rồi phát hành. Một quy tắc riêng có thể chuyển vào danh sách Quy tắc dùng chung bằng **Chuyển thành dùng chung**.

## Khắc phục sự cố

- Bị từ chối khi lưu (mã hoặc tên trùng, biến không có thật, người khác vừa sửa): xem [Điều kiện lưu quy tắc chung](#điều-kiện-lưu-quy-tắc-chung).

## Điều kiện lưu quy tắc chung

Mã 1–32 ký tự (chữ, số, _ . -) không đổi sau khi tạo; mã và tên không trùng; hướng dẫn phải dùng biến có thật; sửa áp dụng ngay cho mọi loại đề nghị đang liên kết.

- Chỉ người vận hành và quản trị viên quản lý quy tắc dùng chung.
- **Mã**: 1–32 ký tự, chỉ chữ, số, `_`, `.`, `-`; gợi ý sẵn mã tiếp theo; không sửa được sau khi tạo; mã của quy tắc đã lưu trữ vẫn được tính là đã dùng ("Mã quy tắc … đã được dùng.").
- **Tên** không trùng quy tắc dùng chung khác, kể cả quy tắc đã lưu trữ ("Tên quy tắc … đã được dùng."); khi đổi tên, không trùng quy tắc riêng của loại đề nghị đang liên kết ("Tên … trùng với quy tắc riêng của: …").
- **Tên** và **Hướng dẫn kiểm tra** bắt buộc; hướng dẫn phải dùng ít nhất một biến `{{input.…}}` hoặc `{{doc.…}}`; loại chứng từ và trường được nhắc tới phải có trong danh mục Loại chứng từ.
- Hai người cùng sửa: lần lưu sau không thành công ("Quy tắc … đã được sửa bởi người khác. Hãy tải lại rồi sửa tiếp.").
- Sửa một quy tắc đang dùng áp dụng ngay cho mọi loại đề nghị liên kết (hộp thoại hỏi lại "Lưu và áp dụng"). Lưu trữ quy tắc đang dùng: các loại đó vẫn đối soát theo quy tắc nhưng không phát hành được cho tới khi gỡ liên kết (xem [Điều kiện xuất bản](publish-request-type.md#điều-kiện-xuất-bản)).
- Khi nhập tệp JSON, quy tắc được khớp theo mã (đã có thì cập nhật, kể cả quy tắc đã lưu trữ; chưa có thì tạo). Cả tệp không nhập được khi có hai quy tắc cùng mã hoặc cùng tên, tên đã thuộc mã khác trong thư viện ("Tên quy tắc … đã được dùng bởi mã …"), hướng dẫn không hợp lệ, hoặc không phải bản xuất hợp lệ ("Tệp không phải bản xuất quy tắc dùng chung hợp lệ.").
