---
title: "Thu thập trang web làm nguồn"
description: "Cấu hình nguồn thu thập web bằng danh sách URL và số trang tối đa."
id: source-web-crawl
sidebar_label: "Thu thập trang web làm nguồn"
sidebar_position: 6
displayed_sidebar: aiAgentPlatformSidebar
---

# Thu thập trang web làm nguồn

Cấu hình nguồn thu thập web bằng danh sách URL và số trang tối đa.

## Các bước

1. Ở loại nguồn, chọn **Thu thập web**.

   ![Hộp thoại Tạo nguồn với loại Thu thập web: Tên, ô URLs và nút Thêm URL, Loại Thu thập, Chế độ Thu thập, mục Cài Đặt Nâng Cao; nút Hủy và Tạo](/static/img/ai-agent-platform/control-room/knowledge-source-web.webp)
2. Nhập **URLs** (nhấn **Thêm URL** để thêm nhiều địa chỉ).
3. Chọn **Loại Thu thập** (mặc định **Thông minh**):
   - **Thông minh**: thử tải nhanh bằng HTTP, tự chuyển sang trình duyệt nếu trang dùng nhiều JavaScript. Hợp với
     phần lớn trang web.
   - **Cổ điển**: chỉ dùng HTTP, nhanh với trang HTML tĩnh như tài liệu, blog.
   - **Nâng cao**: luôn dùng trình duyệt; dùng cho trang có nội dung tải động (SPA) hoặc cần tương tác.
   - **Thu thập AI**: đang phát triển.
4. Tùy chọn: chọn **Chế độ Thu thập**. **Không trạng thái** (mặc định) lấy song song từng trang, nhanh hơn;
   **Có trạng thái** lấy lần lượt trong cùng một phiên trình duyệt, dùng khi trang phụ thuộc bước trước (ví dụ đăng nhập).
5. Tùy chọn: mở **Cài Đặt Nâng Cao** để tinh chỉnh:

   ![Mục Cài Đặt Nâng Cao khi mở: Regex URL bao gồm, Regex URL loại trừ, Số Trang Tối đa 100, Init Script, Số Lần Thử Lại Tối đa 3, Độ Trễ Thử Lại 1000 ms, Timeout 30000 ms, Điều Kiện Chờ Trang](/static/img/ai-agent-platform/control-room/knowledge-source-web-advanced.webp)

   - **Regex URL bao gồm** / **Regex URL loại trừ**: chỉ lấy hoặc bỏ qua URL khớp mẫu, mỗi dòng một mẫu.
   - **Số Trang Tối đa** (mặc định 100): trang vượt quá sẽ bị bỏ qua.
   - **Số Lần Thử Lại Tối đa** (mặc định 3), **Độ Trễ Thử Lại** (mặc định 1000 ms), **Timeout** (mặc định 30000 ms):
     xử lý khi trang tải chậm hoặc lỗi.
   - **Init Script** (chỉ loại Thông minh/Nâng cao): JavaScript chạy trước khi tải trang, ví dụ để đóng popup cookie.
   - **Điều Kiện Chờ Trang** (chỉ loại Thông minh/Nâng cao): chờ trang có phần tử, chữ hoặc độ dài nội dung mong muốn
     rồi mới lấy nội dung.

## Xử lý lỗi

- "Vui lòng nhập URL": cần ít nhất một URL.

## Được dùng trong các hướng dẫn

- [Thêm nguồn dữ liệu cho kho kiến thức](add-source.md) — Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập.
