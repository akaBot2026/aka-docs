---
title: "Kho kiến thức"
description: "Hướng dẫn về Kho kiến thức."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Kho kiến thức

Hướng dẫn về Kho kiến thức.

## Tạo kho kiến thức cho agent

Tạo kho kiến thức, nạp tài liệu và cho agent dùng để trả lời theo dữ liệu của doanh nghiệp.

**Khi nào sử dụng:**

- Người dùng muốn agent trả lời dựa trên tài liệu, chính sách hoặc FAQ của công ty
- Người dùng có bộ tài liệu và cần biến nó thành dữ liệu cho agent tra cứu

Sau khi tạo, [thêm dữ liệu](overview.md) vào kho và
[gắn kho vào agent](attach-to-agent.md).

- [Tạo kho kiến thức](create.md) — Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer).

## Thêm dữ liệu vào kho kiến thức

Nạp tài liệu vào kho kiến thức bằng tải tệp lên, Google Drive hoặc thu thập web, rồi đồng bộ.

**Khi nào sử dụng:**

- Người dùng muốn thêm tệp PDF, Word, Excel… vào kho kiến thức
- Tài liệu nằm trên Google Drive hoặc một trang web và cần cập nhật định kỳ
- Tài liệu trong kho bị lỗi hoặc đã cũ và cần đồng bộ lại

Tải tệp lên phù hợp cho tài liệu có sẵn trên máy. Nguồn Google Drive và thu thập web phù hợp khi dữ liệu thay đổi và cần
đồng bộ lại.

- [Tải lên tài liệu vào kho kiến thức](upload-documents.md) — Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline.
- [Thêm nguồn dữ liệu cho kho kiến thức](add-source.md) — Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập.
- [Đồng bộ kho kiến thức](sync.md) — Lấy dữ liệu mới từ các nguồn hoặc xử lý lại toàn bộ tài liệu của kho kiến thức.

## Kiểm tra câu trả lời của kho kiến thức

Hỏi thử kho kiến thức để xem nó tìm đúng nội dung chưa trước khi agent dùng.

**Khi nào sử dụng:**

- Agent trả lời sai và người dùng nghi kho kiến thức thiếu dữ liệu
- Người dùng vừa nạp tài liệu và muốn kiểm tra kết quả tìm kiếm

Kiểm tra chạy truy vấn RAG trực tiếp trên kho kiến thức, không qua agent.

- [Kiểm tra câu trả lời của kho kiến thức](test.md) — Đặt câu hỏi thử cho kho kiến thức và xem câu trả lời cùng nội dung tìm được.

## Cho agent dùng kho kiến thức

Gắn một kho kiến thức vào agent để agent trả lời dựa trên tài liệu trong kho.

**Khi nào sử dụng:**

- Kho kiến thức đã có tài liệu và người dùng muốn agent dùng nó
- Người dùng muốn đổi kho kiến thức mà agent đang dùng

Agent dùng kho kiến thức qua một tham số loại Cơ sở tri thức: Lập trình viên khai báo tham số trong Studio, IT Operator
chọn kho kiến thức cho tham số đó trong Control Room.

- [Chọn kho kiến thức cho agent đã triển khai](attach-to-agent.md) — Gán kho kiến thức vào tham số Cơ sở tri thức của agent, khi triển khai hoặc trong tab Cấu hình.

## Các thao tác khác

- [Thêm tham số Cơ sở tri thức cho agent](add-parameter.md) — Trong Studio, khai báo tham số loại Cơ sở tri thức để người triển khai chọn kho kiến thức cho agent.
- [Chọn thư mục Google Drive làm nguồn](source-google-drive.md) — Cấu hình nguồn Google Drive bằng một tài khoản Google đã liên kết và thư mục cần đồng bộ.
- [Thu thập trang web làm nguồn](source-web-crawl.md) — Cấu hình nguồn thu thập web bằng danh sách URL và số trang tối đa.
