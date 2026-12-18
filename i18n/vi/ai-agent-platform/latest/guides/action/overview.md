---
title: "Hành động"
description: "Hướng dẫn về Hành động."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Hành động

Hướng dẫn về Hành động.

## Thêm hành động Native cho agent

Tạo nhóm action Native và thêm action tự định nghĩa hoặc nhập từ manifest.

**Khi nào sử dụng:**

- Người dùng muốn thêm một action tự viết cho agent hoặc workflow
- Người dùng có tệp manifest JSON của action và muốn nhập vào hệ thống

Action Native được tổ chức theo nhóm. Tạo nhóm trước, sau đó thêm action vào nhóm.

- [Thêm hành động vào nhóm Native](add-native-action.md) — Thêm action vào một nhóm Native, bằng cách nhập tay hoặc nhập từ tệp manifest JSON.

## Kết nối MCP server để agent dùng thêm công cụ

Thêm công cụ từ một MCP server vào Studio để agent và workflow gọi được.

**Khi nào sử dụng:**

- Người dùng có một MCP server và muốn agent dùng các công cụ của nó
- Agent cần gọi hệ thống bên ngoài qua giao thức MCP

Mỗi MCP server được thêm thành một nhóm hành động. Các action đã chọn trở thành công cụ cho agent và workflow.

- [Kết nối MCP server](connect-mcp.md) — Thêm một MCP server làm nhóm hành động, kiểm tra kết nối và chọn các công cụ (action) cho agent dùng.

## Các thao tác khác

- [Khai báo action bằng tay](create-native-action.md) — Tạo một action mới trong nhóm Native bằng hộp thoại Thêm action.
- [Tạo nhóm hành động Native](create-native-group.md) — Tạo nhóm để chứa các action Native tự định nghĩa.
- [Nhập action từ manifest JSON](import-manifest.md) — Nhập action vào nhóm Native từ một tệp manifest JSON.
