---
title: "Yêu cầu pipeline kho kiến thức"
description: "Pipeline phải có bước Indexer với mô hình embedding; không đổi pipeline hay đồng bộ mới khi đang có công việc xử lý."
id: pipeline
sidebar_label: "Yêu cầu pipeline kho kiến thức"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Yêu cầu pipeline kho kiến thức

Pipeline phải có bước Indexer với mô hình embedding; không đổi pipeline hay đồng bộ mới khi đang có công việc xử lý.

**Mức độ yêu cầu:** Bắt buộc

- **Tên** là bắt buộc (1–255 ký tự); mô tả tối đa 2000 ký tự.
- Pipeline cần bước **Indexer**: "Vui lòng thêm bước Indexer để hoàn thành pipeline".
- Indexer cần **Mô hình Embedding**: "Vui lòng chọn mô hình embedding cho bước Indexer".
- Không đổi được pipeline khi đang có công việc xử lý ("Cannot update pipeline while an ingression job is active").
- Không bắt đầu đồng bộ mới khi công việc trước chưa xong; nhấn **Hủy đồng bộ** trước.

## Được dùng trong các hướng dẫn

- [Tạo kho kiến thức](../../guides/knowledge/create.md) — Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer).
- [Đồng bộ kho kiến thức](../../guides/knowledge/sync.md) — Lấy dữ liệu mới từ các nguồn hoặc xử lý lại toàn bộ tài liệu của kho kiến thức.
