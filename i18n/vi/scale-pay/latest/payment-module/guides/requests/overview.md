---
title: "Đề nghị"
description: "Tạo đề nghị thanh toán, thêm chi phí và chứng từ, kiểm tra ngân sách rồi gửi phê duyệt."
id: overview
sidebar_label: Đề nghị
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Đề nghị

Tạo đề nghị thanh toán, thêm chi phí và chứng từ, kiểm tra ngân sách rồi gửi phê duyệt.

## Các trang trong mục này

- [Tạo đề nghị thanh toán](create-draft.md) — Người dùng muốn lập một đề nghị thanh toán mới và lưu thành bản nháp.
- [Chi phí từ hóa đơn](add-invoice-expense.md) — Người dùng có hóa đơn (XML, PDF, ảnh) hoặc hóa đơn đã có trong Quản lý hóa đơn và muốn mỗi hóa đơn thành một dòng chi phí đã điền sẵn.
- [Nhập bộ chứng từ](import-bundle.md) — Người dùng có nhiều hóa đơn và chứng từ kèm theo và muốn tạo các dòng chi phí cùng lúc.
- [Chứng từ dùng chung](add-documents.md) — Người dùng muốn đính kèm hợp đồng, báo giá hoặc thông báo thanh toán dùng chung cho mọi dòng chi phí của đề nghị.
- [Phân bổ hàng loạt](apply-expense-defaults.md) — Người tạo muốn mọi dòng chi phí của đề nghị dùng chung Khoản mục ngân sách, Bộ phận chịu chi phí (và Dự án) mà không chọn từng dòng.
- [Kiểm tra ngân sách](check-budget.md) — Người dùng muốn biết đề nghị đang soạn có vượt ngân sách đã phân bổ không.
- [Gửi đề nghị](submit.md) — Người tạo đã điền xong và muốn nộp đề nghị cho người duyệt.
- [Đề nghị bị trả lại](resubmit-returned.md) — Người tạo có đề nghị bị trả lại và muốn sửa rồi nộp lại cho người duyệt.
- [Nhân bản đề nghị](clone-request.md) — Người tạo có đề nghị bị từ chối (không sửa được) và muốn lập lại từ nội dung cũ.

## Giới hạn khi tải chứng từ

Thêm từ hóa đơn tối đa 50 hóa đơn mỗi lần; nhập bộ chứng từ tối đa 50 tệp và 100 MB; tệp tải cho trợ lý tối đa 10 MB.

**Thêm từ hóa đơn**: tab Tải lên nhận .xml, .pdf, .docx và ảnh, tối đa 50 tệp mỗi lần; các tệp vượt quá bị bỏ qua và hộp thoại báo "Tối đa 50 hóa đơn mỗi lần; đã bỏ qua N tệp." Tab Chọn từ danh sách cũng chọn tối đa 50 hóa đơn mỗi lần. **Nhập bộ chứng từ**: .pdf, .docx, .xml, .png, .jpg, .jpeg, .webp, .gif, .zip; tối đa 50 tệp và tổng 100 MB, vượt thì nút Nhập bị khóa ("Tối đa 50 tệp mỗi lần nhập…", "Bộ chứng từ lớn hơn 100 MB…"). **Trợ lý AI**: mỗi tệp tối đa 10 MB; mỗi người giữ tối đa 50 tệp chưa đính kèm: khi đầy, tệp cũ nhất của các cuộc trò chuyện khác bị xóa để nhường chỗ, còn cuộc trò chuyện đã giữ đủ 50 tệp thì không tải thêm được; tệp tự xóa sau 24 giờ (mặc định). Đọc PDF và ảnh cần mô hình AI được cấu hình; hóa đơn XML đọc được không cần mô hình.
