---
title: "Quy tắc tên và phiên bản workflow"
description: "Tên workflow duy nhất; phiên bản mới phải là semver lớn hơn phiên bản hiện tại; phiên bản đã phát hành không sửa được."
id: versioning
sidebar_label: "Quy tắc tên và phiên bản workflow"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Quy tắc tên và phiên bản workflow

Tên workflow duy nhất; phiên bản mới phải là semver lớn hơn phiên bản hiện tại; phiên bản đã phát hành không sửa được.

**Mức độ yêu cầu:** Bắt buộc

- Trùng tên workflow: 'A workflow with the name "…" already exists'.
- **Phiên bản mới** phải là semver hợp lệ ("Invalid version format. Please use semantic versioning (e.g. 1.0.0).") và
  lớn hơn phiên bản hiện tại.
- Phiên bản của workflow đã phát hành không sửa hay xóa được. Không xóa được phiên bản hiện tại.
- Lưu trữ workflow không thể hoàn tác.

## Được dùng trong các hướng dẫn

- [Tạo workflow](../../guides/workflow/create.md) — Tạo workflow mới từ đầu hoặc nhập từ tệp JSON, rồi mở trình xây dựng workflow.
- [Lưu phiên bản workflow](../../guides/workflow/save-version.md) — Lưu thiết kế hiện tại thành phiên bản mới; lần lưu đầu tiên phát hành workflow.
