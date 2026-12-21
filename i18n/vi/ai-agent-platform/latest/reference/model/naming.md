---
title: "Quy tắc nhà cung cấp và mô hình AI"
description: "Tên nhà cung cấp và tên mô hình phải duy nhất; tên mô hình không chứa khoảng trắng; mô hình embedding cần số chiều."
id: naming
sidebar_label: "Quy tắc nhà cung cấp và mô hình AI"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc nhà cung cấp và mô hình AI

Tên nhà cung cấp và tên mô hình phải duy nhất; tên mô hình không chứa khoảng trắng; mô hình embedding cần số chiều.

**Mức độ yêu cầu:** Bắt buộc

Nhà cung cấp:

- **Tên** là bắt buộc ("Tên là bắt buộc"). **ID Nhà Cung Cấp** được tạo từ tên; trùng thì báo
  "Provider … already exists in shared models".

Mô hình AI:

- **Tên mô hình** bắt buộc và không được chứa khoảng trắng ("Tên mô hình không được chứa khoảng trắng").
- **Tên hiển thị** bắt buộc. Phải chọn ít nhất một **Loại** ("Phải chọn ít nhất một loại mô hình").
- Loại **Text embedding** cần **Chiều** lớn hơn 0 ("Chiều là bắt buộc cho mô hình loại TEXT_EMBEDDING").
- Giá không được âm.
- Trùng tên mô hình trong cùng nhà cung cấp: "Mô hình AI đã tồn tại".
- Không đổi được **Tên mô hình** sau khi tạo.

## Được dùng trong các hướng dẫn

- [Thêm mô hình AI cho nhà cung cấp](../../guides/model/add-model.md) — Khai báo một mô hình (ví dụ gpt-4o-mini hoặc mô hình embedding) thuộc một nhà cung cấp.
- [Thêm nhà cung cấp mô hình AI](../../guides/model/add-provider.md) — Tạo nhà cung cấp mô hình AI (ví dụ OpenAI) và gắn API key cho nó.
