---
title: "Yêu cầu gói kỹ năng"
description: "Kỹ năng phải là tệp .zip tối đa 50 MB, chứa SKILL.md có name và description trong frontmatter."
id: package
sidebar_label: "Yêu cầu gói kỹ năng"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Yêu cầu gói kỹ năng

Kỹ năng phải là tệp .zip tối đa 50 MB, chứa SKILL.md có name và description trong frontmatter.

> Ngừng sử dụng.

**Mức độ yêu cầu:** Bắt buộc

- Chỉ nhận tệp `.zip` ("Only .zip files are allowed"), tối đa 50 MB.
- Tệp zip phải đọc được ("Invalid zip file: cannot be parsed").
- Phải có tệp `SKILL.md` ("Invalid skill zip: missing SKILL.md file").
- Frontmatter của `SKILL.md` phải có `name` và `description`.
- Kỹ năng trùng tên: hệ thống hỏi 'Kỹ năng "…" đã tồn tại. Bạn có muốn ghi đè không?'.

## Được dùng trong các hướng dẫn

- [Tải lên kỹ năng](../../guides/skill/upload.md) — Tải gói kỹ năng (.zip có SKILL.md) lên Studio. Hiện chưa thể gắn kỹ năng vào agent hoặc workflow.
