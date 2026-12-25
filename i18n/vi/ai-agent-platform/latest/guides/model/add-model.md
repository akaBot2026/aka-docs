---
title: "Thêm mô hình AI cho nhà cung cấp"
description: "Khai báo một mô hình (ví dụ gpt-4o-mini hoặc mô hình embedding) thuộc một nhà cung cấp."
id: add-model
sidebar_label: "Thêm mô hình AI cho nhà cung cấp"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Thêm mô hình AI cho nhà cung cấp

Khai báo một mô hình (ví dụ gpt-4o-mini hoặc mô hình embedding) thuộc một nhà cung cấp.

**Quyền cần có:** Lập trình viên

## Trước khi bắt đầu

- **[Quy tắc nhà cung cấp và mô hình AI](../../reference/model/naming.md)**\
  Tên nhà cung cấp và tên mô hình phải duy nhất; tên mô hình không chứa khoảng trắng; mô hình embedding cần số chiều.

## Các bước

1. Trong Studio, mở **Mô hình AI → Nhà cung cấp** và nhấn vào thẻ nhà cung cấp.
2. Trên trang danh sách mô hình của nhà cung cấp, nhấn **Tạo mô hình AI**.

   ![Danh sách mô hình AI của một nhà cung cấp: thẻ mô hình với loại Text to text hoặc Text embedding; nút Tạo mô hình AI được đánh dấu](/static/img/ai-agent-platform/studio/model-list.webp)
3. Nhập **Tên mô hình** đúng mã của nhà cung cấp (ví dụ "gpt-4o-mini", không có khoảng trắng) và **Tên hiển thị**.
4. Chọn **Loại** (chọn được nhiều loại, mặc định "Text to text"). Có các loại: Text to text, Text embedding, Rerank,
   Image to text, Video to text, Text to image, Image to image, Text to video, Speech to text, Speech to speech.
   Thường dùng "Text to text" cho mô hình trò chuyện, "Text embedding" cho kho kiến thức. Với Text embedding, nhập
   **Chiều** (ví dụ 1536).
5. Tùy chọn: nhập **Mô tả**, **Thẻ**, và mục **Hiệu suất & Chi phí** (giá /1M, **Cửa sổ ngữ cảnh**, **Tốc độ**).
6. Nhấn nút lưu (chỉ bấm được khi form hợp lệ). Hệ thống báo "Mô hình AI đã được tạo".

## Xử lý lỗi

- "Mô hình AI đã tồn tại": mô hình cùng tên đã có trong nhà cung cấp này.
- "Dữ liệu mô hình không hợp lệ": kiểm tra lại các trường bắt buộc ([quy tắc](../../reference/model/naming.md)).

## Điều kiện cần kiểm tra

- [Nhà cung cấp mô hình AI đã cấu hình xác thực](../../troubleshooting/model/provider-has-credential.md) — Nhà cung cấp mô hình AI đã gắn một credential loại API key để gọi được mô hình.

## Kết quả

- [Có mô hình AI loại văn bản](../../troubleshooting/model/text-model-available.md) — Ít nhất một mô hình loại "Text to text" tồn tại, để chọn được trong mục Mô hình khi thiết kế agent.
- [Có mô hình embedding](../../troubleshooting/model/embedding-model-available.md) — Ít nhất một mô hình loại "Text embedding" tồn tại, để dùng cho kho kiến thức và kho vector.

## Tính năng sử dụng

- [Studio – xây dựng agent và workflow](../access/features/studio.md) — Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

## Được dùng trong các hướng dẫn

- [Có mô hình embedding](../../troubleshooting/model/embedding-model-available.md) — Ít nhất một mô hình loại "Text embedding" tồn tại, để dùng cho kho kiến thức và kho vector.
- [Có mô hình AI loại văn bản](../../troubleshooting/model/text-model-available.md) — Ít nhất một mô hình loại "Text to text" tồn tại, để chọn được trong mục Mô hình khi thiết kế agent.
