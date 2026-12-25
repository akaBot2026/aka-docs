---
title: "Kiểm tra câu trả lời của kho kiến thức"
description: "Đặt câu hỏi thử cho kho kiến thức và xem câu trả lời cùng nội dung tìm được."
id: test
sidebar_label: "Kiểm tra câu trả lời của kho kiến thức"
sidebar_position: 8
displayed_sidebar: aiAgentPlatformSidebar
---

# Kiểm tra câu trả lời của kho kiến thức

Đặt câu hỏi thử cho kho kiến thức và xem câu trả lời cùng nội dung tìm được.

**Quyền cần có:** IT Operator

## Các bước

1. Trong Control Room, mở **Kho kiến thức** và nhấn vào kho cần kiểm tra.
2. Nhấn **Kiểm tra**. Hộp thoại **Kiểm tra kho kiến thức** mở ra.

   ![Hộp thoại Kiểm tra kho kiến thức: ô Truy vấn RAG đã tích, ô Với metadata, nút Bộ lọc, ô Chọn model (GPT-4o mini); câu hỏi mẫu và câu trả lời do mô hình viết; ô nhập tin nhắn](/static/img/ai-agent-platform/control-room/knowledge-test-dialog.webp)
3. Chọn cách kiểm tra:
   - Để trống **Truy vấn RAG**: hệ thống trả về các đoạn tài liệu khớp với câu hỏi.
   - Tích **Truy vấn RAG** rồi chọn mô hình ở **Chọn model** (chỉ có mô hình loại Text to text): mô hình viết câu
     trả lời từ các đoạn tìm được.
4. Tùy chọn:
   - Tích **Với metadata** để hiện thông tin của tài liệu (nguồn, tên tệp…) dưới mỗi kết quả. Nên tích trước để biết
     tài liệu có những trường nào.
   - Nhấn **Bộ lọc** để chỉ tìm trong tài liệu có metadata thỏa điều kiện: nhập tên trường, chọn phép so sánh
     (=, !=, chứa chuỗi…) và giá trị. Bộ lọc vẫn có hiệu lực khi không tích **Với metadata**.
5. Nhập câu hỏi vào ô "Nhập tin nhắn của bạn..." và gửi.

## Xử lý lỗi

- Ô nhập và nút gửi bị khóa: đã tích **Truy vấn RAG** nhưng chưa chọn mô hình. Chọn mô hình ở **Chọn model**.

## Điều kiện cần kiểm tra

- [Tài liệu trong kho kiến thức đã đồng bộ](../../troubleshooting/knowledge/documents-synced.md) — Kho kiến thức có tài liệu ở trạng thái Đã đồng bộ, nên agent tra cứu được nội dung.

## Tính năng sử dụng

- [Control Room – vận hành agent](../access/features/control-room.md) — Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

