---
title: "Mô hình AI"
description: "Cài đặt AI có hai mô hình độc lập: Mô hình xử lý chứng từ (đọc hóa đơn, tách bộ chứng từ, kiểm tra quy tắc đối soát) và Mô hình trợ lý (trả lời trong khung chat trợ lý)."
id: ai-models
sidebar_label: Mô hình AI
sidebar_position: 9
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Mô hình AI

Cài đặt AI có hai mô hình độc lập: **Mô hình xử lý chứng từ** (đọc hóa đơn, tách bộ chứng từ, kiểm tra quy tắc đối soát) và **Mô hình trợ lý** (trả lời trong khung chat trợ lý). Mỗi mô hình có thể dùng Autonomous Payment Agent - Payment module AI (khuyến nghị, không cần key) hoặc nhà cung cấp AI riêng của tổ chức, và hai mô hình có thể khác nhau.

**Khi nào sử dụng:**

- Công ty muốn chứng từ chỉ gửi tới nhà cung cấp AI mà họ đã ký hợp đồng.
- Đọc hóa đơn hoặc đối soát báo lỗi vì key hoặc mô hình AI riêng không còn dùng được.
- Quản trị viên muốn việc đọc hóa đơn và đối soát chạy trên tài khoản OpenAI, Anthropic hoặc Gemini của công ty.
- Công ty muốn nội dung chat chỉ gửi tới nhà cung cấp AI của mình.
- Trợ lý báo mô hình AI không chạy được hoặc chưa cấu hình.
- Quản trị viên muốn trợ lý suy nghĩ kỹ hơn với câu hỏi khó, hoặc trả lời nhanh và rẻ hơn.

**Trong trang này:**

- [Chọn mô hình chứng từ](#chọn-mô-hình-chứng-từ)
- [Chọn mô hình trợ lý](#chọn-mô-hình-trợ-lý)

## Chọn mô hình chứng từ

Quản trị viên muốn chọn mô hình AI đọc hóa đơn, tách bộ chứng từ và kiểm tra quy tắc đối soát: Autonomous Payment Agent - Payment module AI hoặc tài khoản AI của công ty.

Mô hình này chạy mọi việc AI trên chứng từ (đọc hóa đơn, tách bộ chứng từ, đối soát); mô hình của trợ lý chat đặt riêng.

### Các bước

1. Ở thanh bên, mục **Quản trị**, mở **Cài đặt AI** (chỉ quản trị viên, trên máy tính) và chọn tab **Xử lý chứng từ** (1).

   ![Trang Cài đặt AI: (1) mục Cài đặt AI ở thanh bên và tab Xử lý chứng từ; thẻ Mô hình xử lý chứng từ với (2) hai lựa chọn Autonomous Payment Agent - Payment module AI (Khuyến nghị) và Nhà cung cấp AI của bạn, nút Lưu](/static/img/set-document-model-payment-module.webp)

2. Ở thẻ **Mô hình xử lý chứng từ**, chọn **Autonomous Payment Agent - Payment module AI** (khuyến nghị, không cần key) hoặc **Nhà cung cấp AI của bạn** (2).

3. Nếu chọn nhà cung cấp riêng: chọn **Nhà cung cấp** (OpenAI, Anthropic, Google Gemini, DeepSeek, Alibaba Qwen), chọn hoặc nhập mã ở ô **Mô hình** (mô hình phải đọc được ảnh) và nhập **API key**; chỉ dùng **Nâng cao** → **Base URL** cho máy chủ tương thích OpenAI hoặc proxy.

4. Bấm **Lưu**. Với nhà cung cấp riêng, trang hiện "Đang kiểm tra … Có thể mất một, hai phút."; khi qua kiểm tra, mô hình được áp dụng ("Đã áp dụng mô hình.").

### Khắc phục sự cố

- "… chưa vượt qua kiểm tra. Mô hình hiện tại vẫn được dùng.": đọc lý do ở từng mục **Kết nối**, **Đọc ảnh**, **Trả lời có cấu trúc** (hoặc **Kiểm tra** khi quá trình kiểm tra không hoàn tất), sửa key, mã mô hình hoặc Base URL rồi **Lưu** lại (không cần nhập lại key). Xem [Mô hình AI riêng](#mô-hình-ai-riêng).

## Chọn mô hình trợ lý

Quản trị viên muốn chọn mô hình AI trả lời trong khung chat của trợ lý và mức độ suy nghĩ của nó.

Mô hình của trợ lý độc lập với mô hình xử lý chứng từ; mô hình riêng phải hỗ trợ gọi công cụ (tool calling).

### Các bước

1. Ở thanh bên, mục **Quản trị**, mở **Cài đặt AI** (chỉ quản trị viên, trên máy tính) và chọn tab **Trợ lý** (1).

   ![Trang Cài đặt AI: (1) mục Cài đặt AI ở thanh bên và tab Trợ lý; thẻ Mô hình của trợ lý với (2) hai lựa chọn Autonomous Payment Agent - Payment module AI (Khuyên dùng) và Nhà cung cấp AI của bạn, nút Lưu; bên dưới là các mục Hướng dẫn cho trợ lý và Cách hiển thị trợ lý](/static/img/set-assistant-model-payment-module.webp)

2. Ở thẻ **Mô hình của trợ lý** (có thể khác với AI xử lý chứng từ), chọn **Autonomous Payment Agent - Payment module AI** (khuyên dùng) hoặc **Nhà cung cấp AI của bạn** (2).

3. Nếu chọn nhà cung cấp riêng: chọn **Nhà cung cấp**, chọn hoặc nhập **Mô hình** (phải gọi được công cụ) và nhập **API key**. Muốn đổi **Mức độ suy nghĩ** (Mặc định (theo nhà cung cấp), Thấp, Trung bình, Cao) thì mở **Nâng cao**; mục này chỉ có với OpenAI không đặt Base URL, Anthropic và Google Gemini.

4. Bấm **Lưu**. Với nhà cung cấp riêng, nút hiện "Đang kiểm tra mô hình…"; mô hình chỉ được lưu khi qua kiểm tra.

### Khắc phục sự cố

- Khung viền đỏ ở cuối thẻ ghi lý do (ví dụ "Mô hình này không gọi được công cụ…" hoặc "API key bị từ chối…"): sửa rồi bấm **Lưu** lại. Xem [Mô hình AI riêng](#mô-hình-ai-riêng).

## Mô hình AI riêng

Mô hình riêng phải qua kiểm tra mới được áp dụng; key không hiển thị lại; nhà cung cấp lỗi thì tính năng AI dừng, không tự chuyển sang Autonomous Payment Agent - Payment module AI.

Áp dụng cho "Nhà cung cấp AI của bạn" ở cả **Mô hình xử lý chứng từ** và **Mô hình của trợ lý** (Cài đặt AI). Hai mô hình đặt riêng, có thể khác nhau.

- **Không tự chuyển sang Autonomous Payment Agent - Payment module AI**: nếu nhà cung cấp gặp sự cố hoặc từ chối key, các tính năng AI dừng cho tới khi được khắc phục (đọc hóa đơn, tách bộ chứng từ, đối soát; hoặc khung chat của trợ lý).
- **Kiểm tra trước khi áp dụng**: bấm **Lưu** là chạy kiểm tra. Mô hình xử lý chứng từ phải qua **Kết nối**, **Đọc ảnh** và **Trả lời có cấu trúc** (có thể mất một đến hai phút); mô hình của trợ lý phải gọi được công cụ. Không qua thì mô hình đang dùng vẫn được giữ và trang ghi lý do (key bị từ chối, mã mô hình không tồn tại, hết hạn mức, không kết nối được…).
- **API key**: được mã hóa trước khi lưu, không ai đọc lại được, kể cả quản trị viên. Khi đã có key, trang chỉ ghi "Đã lưu một key"; để trống ô key là giữ key cũ, chỉ nhập khi muốn thay.
- **Base URL** (mục Nâng cao): chỉ dùng cho điểm cuối (endpoint) tương thích OpenAI hoặc máy chủ proxy, phải là HTTPS; PDF được gửi tới đó dưới dạng ảnh từng trang.
- **Mức độ suy nghĩ** của trợ lý chỉ có với OpenAI (không đặt Base URL), Anthropic và Google Gemini.

## Liên quan

- [Tạo đề nghị bằng trợ lý](../assistant/create-draft.md) — Mở Trợ lý AI, chọn kỹ năng /hoa-don, /ban-ke hoặc /nhap-tay, thả hóa đơn hoặc bản kê, trả lời biểu mẫu và bấm Đồng ý ở thẻ xác nhận.
