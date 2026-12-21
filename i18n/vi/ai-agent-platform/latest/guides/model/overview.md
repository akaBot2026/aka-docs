---
title: "Mô hình AI"
description: "Hướng dẫn về Mô hình AI."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Mô hình AI

Hướng dẫn về Mô hình AI.

## Thêm mô hình AI (trò chuyện hoặc embedding)

Khai báo mô hình AI cụ thể của một nhà cung cấp để chọn trong agent, workflow hoặc kho kiến thức.

**Khi nào sử dụng:**

- Người dùng muốn agent dùng một mô hình chưa có trong danh sách
- Kho kiến thức cần mô hình embedding cho bước Indexer

Agent chỉ chọn được mô hình loại Text to text. Kho kiến thức và kho vector cần mô hình loại Text embedding.

- [Thêm mô hình AI cho nhà cung cấp](add-model.md) — Khai báo một mô hình (ví dụ gpt-4o-mini hoặc mô hình embedding) thuộc một nhà cung cấp.

## Kết nối nhà cung cấp mô hình AI

Thêm nhà cung cấp như OpenAI kèm API key, để agent và kho kiến thức gọi được mô hình AI.

**Khi nào sử dụng:**

- Người dùng muốn dùng mô hình của OpenAI, Anthropic, Google… trong hệ thống
- Agent hoặc kho kiến thức báo chưa có mô hình nào để chọn

Mỗi mô hình AI thuộc về một nhà cung cấp. Nhà cung cấp giữ credential (API key) dùng để gọi mô hình.

- [Thêm nhà cung cấp mô hình AI](add-provider.md) — Tạo nhà cung cấp mô hình AI (ví dụ OpenAI) và gắn API key cho nó.

## Các thao tác khác

- [Tạo credential mới trong form nhà cung cấp](create-provider-credential.md) — Nhập API key ngay khi tạo nhà cung cấp; hệ thống tạo credential mới và gắn vào nhà cung cấp.
- [Chọn credential có sẵn cho nhà cung cấp](use-existing-credential.md) — Gắn một credential API key đã lưu vào nhà cung cấp mô hình AI.
