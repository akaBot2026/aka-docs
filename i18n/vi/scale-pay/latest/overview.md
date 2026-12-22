---
id: overview
title: Automation Payment Agent
sidebar_label: Tổng quan
sidebar_position: 1
description: Tìm hiểu cách Automation Payment Agent đối soát chứng từ công nợ phải trả và quản lý đề nghị thanh toán từ lúc tạo đến khi xác nhận đã thanh toán.
displayed_sidebar: autonomousPaymentAgentSidebar
---

# **Automation Payment Agent**

Automation Payment Agent giúp doanh nghiệp tự động hóa toàn bộ quy trình công nợ phải trả. Hệ thống đối soát hóa đơn với đơn đặt hàng và hồ sơ thanh toán, đồng thời quản lý từng đề nghị thanh toán từ lúc tạo đến khi xác nhận đã thanh toán.

Bạn không cần kiến thức kỹ thuật để sử dụng Automation Payment Agent. Hãy bắt đầu với các thiết lập cơ bản, sau đó chọn phân hệ phù hợp với công việc của bạn. Dùng **AP Matching** để tự động đối soát chứng từ và **Payment** để lập, duyệt và ghi nhận thanh toán.

## Các phân hệ

| Phân hệ | Dùng để làm gì | Ai sử dụng |
| --- | --- | --- |
| **AP Matching** | Tự động ánh xạ và đối soát hóa đơn, đơn đặt hàng và chứng từ thanh toán. | Nhóm phụ trách công nợ phải trả |
| **Payment** | Quản lý toàn bộ vòng đời của đề nghị thanh toán, từ lúc tạo đến khi xác nhận đã thanh toán. | Nhân viên, người duyệt và kế toán |

## Automation Payment Agent hoạt động như thế nào

### AP Matching

1. Bạn đăng ký tài khoản và đăng nhập.
2. Bạn thiết lập pipeline với các quy tắc đối soát và quy trình xử lý chứng từ.
3. Bạn tải hóa đơn, đơn đặt hàng và chứng từ thanh toán lên hoặc nhập chúng từ các nguồn khác.
4. Automation Payment Agent tự động ánh xạ và đối soát chứng từ.
5. Nhóm phụ trách xem lại kết quả đối soát, xử lý ngoại lệ và xuất kết quả.

### Payment

1. Hóa đơn đầu vào được nhận từ tệp người dùng tải lên, email, cổng hóa đơn điện tử, AkaConnect hoặc phân hệ AP Matching.
2. Nhân viên lập đề nghị thanh toán từ hóa đơn, lập mới hoặc dùng trợ lý AI, rồi đính kèm chứng từ hỗ trợ. Ngân sách được phân bổ và kiểm tra ngay trong lúc lập đề nghị.
3. Nhân viên nộp đề nghị theo quy trình phê duyệt của tổ chức.
4. Người duyệt xem các đề nghị được giao và phê duyệt hoặc từ chối.
5. Kế toán thực hiện, đối soát và ghi nhận khoản thanh toán.
6. Khoản thanh toán được xác nhận và đề nghị được đóng.

## Lộ trình bắt đầu

Nếu bạn mới sử dụng, hãy bắt đầu tại đây.

- [Đăng ký tài khoản](./user-guide/getting-started/account-registration.md) để tạo tài khoản và đăng nhập.

**Nếu bạn đối soát chứng từ công nợ phải trả**, hãy làm theo thứ tự sau.

1. [Thiết lập pipeline](./user-guide/main-features/pipeline-setting.md) để cấu hình quy tắc và logic đối soát.
2. [Tải chứng từ lên](./user-guide/main-features/documents.md) để thêm hóa đơn, đơn đặt hàng và chứng từ thanh toán.
3. [Tự động ánh xạ và đối soát](./user-guide/main-features/auto-mapping-matching.md) để chạy đối soát tự động giữa hóa đơn, đơn đặt hàng và hồ sơ thanh toán, rồi xử lý ngoại lệ.

**Nếu bạn lập đề nghị thanh toán**, hãy làm theo thứ tự sau.

1. [Tải hóa đơn lên](./payment-module/guides/invoices/upload.md) để thêm hóa đơn cần thanh toán.
2. [Tạo đề nghị từ hóa đơn](./payment-module/guides/invoices/create-request.md) để bắt đầu từ hóa đơn đó. Bạn cũng có thể [lập đề nghị thanh toán mới](./payment-module/guides/requests/create-draft.md) hoặc [lập đề nghị bằng trợ lý AI](./payment-module/guides/assistant/create-draft.md).
3. [Phân bổ ngân sách](./payment-module/guides/budget/allocate.md) để xác định ngân sách dùng cho đề nghị.
4. [Nộp đề nghị thanh toán](./payment-module/guides/requests/submit.md) để gửi đề nghị đi phê duyệt.
5. [Tìm một đề nghị](./payment-module/guides/tracking/find-request.md) để theo dõi trạng thái.

**Nếu bạn duyệt đề nghị thanh toán**, hãy dùng các trang sau.

1. [Duyệt đề nghị được giao](./payment-module/guides/approvals/approve-task.md) để xem và ra quyết định đối với các đề nghị được giao cho bạn.
2. [Tìm một đề nghị](./payment-module/guides/tracking/find-request.md) để tra cứu đề nghị và lịch sử xử lý.
