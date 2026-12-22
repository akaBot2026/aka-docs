---
title: "Gửi đề nghị"
description: "Người tạo đã điền xong và muốn nộp đề nghị cho người duyệt."
id: submit
sidebar_label: Gửi đề nghị
sidebar_position: 8
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Gửi đề nghị

Người tạo đã điền xong và muốn nộp đề nghị cho người duyệt.

**Khi nào sử dụng:**

- Người dùng đã soạn xong đề nghị và muốn nộp.

Đưa đề nghị từ bản nháp vào quy trình phê duyệt.

## Trước khi bắt đầu

- **[Kiểm tra từng bước](create-draft.md#kiểm-tra-từng-bước)** — Mỗi bước của quy trình tạo có trường bắt buộc; không đủ thì bấm Tiếp tục sẽ báo "Vui lòng sửa các trường được đánh dấu".
- **Đề nghị nháp đã sẵn sàng nộp.** Nếu chưa, xem [Bắt đầu đề nghị](create-draft.md#bắt-đầu-đề-nghị) và [Điền đề nghị](create-draft.md#điền-đề-nghị).

## Các bước

1. Mở đề nghị nháp ở bước **4 Xem lại** và kiểm tra trạng thái "Sẵn sàng nộp" (1) (nếu chưa đủ điều kiện, trang ghi "Vẫn còn điểm kiểm tra chưa được xử lý.").

   ![Bước 4 Xem lại: (1) nhãn Sẵn sàng nộp, (2) mục Kiểm tra với từng chi phí, (3) nút Nộp đề nghị](/static/img/submit-review-payment-module.webp)

2. Đọc mục **Kiểm tra** (2) và xử lý mọi điểm chặn như thiếu chứng từ bắt buộc ("Thiếu chứng từ bắt buộc: …"), chưa đối soát ("Chưa đối soát. Hãy đính kèm chứng từ và đối soát.") hoặc đang đối soát ("Đang đối soát. Hãy gửi khi đối soát xong.").

3. Bấm **Nộp đề nghị** (3).

4. Hệ thống kiểm tra lại điều kiện, gắn đề nghị với các hóa đơn lấy từ Quản lý hóa đơn, đặt hạn "Cam kết xong trước" theo lịch làm việc, mở bước duyệt đầu tiên, báo cho người duyệt và niêm phong phiếu thanh toán.

5. Trang hiện "Đã nộp đề nghị" và chuyển sang trang chi tiết đề nghị, nơi tải được bộ hồ sơ đã niêm phong. Nếu loại đề nghị có nhánh tự duyệt hoặc tự từ chối thì đề nghị có thể được duyệt hoặc từ chối ngay khi nộp.

## Khắc phục sự cố

- Hiện "Không nộp được đề nghị" hoặc bị chặn: xem [Điều kiện gửi duyệt](#điều-kiện-gửi-duyệt). Nộp lần hai bị từ chối vì đề nghị không còn là bản nháp.

## Điều kiện gửi duyệt

Không nộp được nếu biểu mẫu chưa đủ, hóa đơn trùng, thiếu chứng từ bắt buộc, chưa đối soát xong, hoặc (ở mức Chặn) vượt ngân sách.

Máy chủ trả về mã lỗi cụ thể; giao diện kiểm tra theo cùng quy tắc ở bước Xem lại.

- **Biểu mẫu** (mã lỗi API `FORM_INCOMPLETE`): thiếu câu trả lời bắt buộc (kể cả Dự án chịu chi phí khi ngân sách theo dự án), không có chi phí hoặc người thụ hưởng, phân bổ chia nhiều dòng không khớp số tiền, hoặc cùng một hóa đơn ở hai dòng chi phí.
- **Chứng từ** (mã lỗi API `BUNDLE_INCOMPLETE`): thiếu mục chứng từ bắt buộc hoặc quy tắc đối soát bắt buộc chưa đạt; khi loại đề nghị có đối soát, chi phí chưa từng đối soát (hoặc không có tệp), đang đối soát, đối soát lỗi, hoặc đã sửa sau lần đối soát cuối (kết quả cũ bị bỏ qua) cũng chặn. Hóa đơn lấy từ Quản lý hóa đơn được tính là đã đính kèm vào mục chứng từ hóa đơn.
- **Ngân sách** (mã lỗi API `BUDGET_OVERRUN`): chỉ chặn khi Kiểm tra ngân sách của loại đề nghị đặt là **Chặn**; mức **Cảnh báo** chỉ hiện hộp thoại với nút "Vẫn gửi".
- **Quyết toán tạm ứng** (mã lỗi API `CLAIM_EXCEEDS_ADVANCE`): số tiền đề nghị quyết toán vượt số tạm ứng còn lại.
- **Loại đã tắt** (mã lỗi API `REQUEST_TYPE_DISABLED`): loại đề nghị đã bị tắt thì không nộp được đề nghị mới.
- **Tổng tiền**: tổng người thụ hưởng phải bằng tổng chi phí; giao diện khóa **Nộp đề nghị** và báo "Tổng tiền người thụ hưởng phải bằng tổng chi phí."
- **Khi lưu bản nháp**: một chi phí chỉ có một hóa đơn (mã lỗi API `MULTIPLE_INVOICES`), và hóa đơn không được là chứng từ chung (mã lỗi API `SHARED_INVOICE`).

Chỉ người tạo nộp được, từ bản nháp hoặc đề nghị đã bị trả lại.

## Liên quan

- [Đề nghị từ hóa đơn](../invoices/create-request.md) — Tích các hóa đơn Sẵn sàng ở Quản lý hóa đơn, bấm Tạo ĐNTT, chọn Loại yêu cầu và bấm Tạo ĐNTT; mỗi hóa đơn thành một khoản chi trong bản nháp.
