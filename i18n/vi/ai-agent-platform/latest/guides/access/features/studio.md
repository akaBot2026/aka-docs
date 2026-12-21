---
title: "Studio – xây dựng agent và workflow"
description: "Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên."
id: studio
sidebar_label: "Studio – xây dựng agent và workflow"
sidebar_position: 3
displayed_sidebar: aiAgentPlatformSidebar
---

# Studio – xây dựng agent và workflow

Ứng dụng Studio để thiết kế agent, workflow, mô hình AI, hành động và mẫu form. Chỉ dành cho vai trò Lập trình viên.

**Quyền cần có:** Lập trình viên

Studio (đường dẫn `/studio`) gồm các mục: **Xây dựng agents**, **Xây dựng workflows**, **Thông tin xác thực**,
**Mô hình AI** (Nhà cung cấp, Mô hình AI), **Hành động** (MCP, Native) và **Mẫu form**.

Mọi mục trong Studio cần vai trò **Lập trình viên** (`akb-developer`). Người dùng không có vai trò này được
chuyển sang trang 403 "Truy cập bị từ chối".

## Màn hình

- ![Trang phiên bản agent: bảng Phiên bản, Mô tả, Nhật ký thay đổi, Cập nhật lúc](/static/img/ai-agent-platform/studio/agent-versions.webp)
- ![Trang Phiên bản Workflow: bảng Phiên bản, Mô tả, Nhật ký thay đổi, Ngày tạo](/static/img/ai-agent-platform/studio/workflow-versions.webp)
- ![Trang Danh sách nhóm hành động: thẻ nhóm, bộ lọc Nguồn, nút Thêm MCP Server và Thêm Nhóm Native](/static/img/ai-agent-platform/studio/action-groups.webp)

## Được dùng trong các hướng dẫn

- [Thêm hành động vào nhóm Native](../../action/add-native-action.md) — Thêm action vào một nhóm Native, bằng cách nhập tay hoặc nhập từ tệp manifest JSON.
- [Kết nối MCP server](../../action/connect-mcp.md) — Thêm một MCP server làm nhóm hành động, kiểm tra kết nối và chọn các công cụ (action) cho agent dùng.
- [Tạo nhóm hành động Native](../../action/create-native-group.md) — Tạo nhóm để chứa các action Native tự định nghĩa.
- [Tạo agent mới](../../agent/create.md) — Tạo một agent ở dạng bản nháp, chọn loại hội thoại hoặc làm việc, rồi mở trang thiết kế.
- [Thiết kế và lưu phiên bản agent](../../agent/design-and-save.md) — Viết Runbook, chọn mô hình AI và công cụ, rồi lưu thành phiên bản mới; lưu sẽ phát hành agent thành mẫu.
- [Kiểm thử agent](../../agent/test.md) — Chạy thử agent ngay trong Studio và xem kết quả ở tab Debug trước khi triển khai.
- [Tạo thông tin xác thực](../../credential/create.md) — Tạo credential (ví dụ API key) trong Studio để hệ thống kết nối với dịch vụ bên ngoài.
- [Tạo mẫu form](../../form-template/create.md) — Tạo mẫu form bằng trình kéo thả để dùng trong tác vụ thủ công và tham số của workflow.
- [Thêm tham số Cơ sở tri thức cho agent](../../knowledge/add-parameter.md) — Trong Studio, khai báo tham số loại Cơ sở tri thức để người triển khai chọn kho kiến thức cho agent.
- [Thêm mô hình AI cho nhà cung cấp](../../model/add-model.md) — Khai báo một mô hình (ví dụ gpt-4o-mini hoặc mô hình embedding) thuộc một nhà cung cấp.
- [Thêm nhà cung cấp mô hình AI](../../model/add-provider.md) — Tạo nhà cung cấp mô hình AI (ví dụ OpenAI) và gắn API key cho nó.
- [Tải lên kỹ năng](../../skill/upload.md) — Tải gói kỹ năng (.zip có SKILL.md) lên Studio. Hiện chưa thể gắn kỹ năng vào agent hoặc workflow.
- [Tạo workflow](../../workflow/create.md) — Tạo workflow mới từ đầu hoặc nhập từ tệp JSON, rồi mở trình xây dựng workflow.
- [Lưu phiên bản workflow](../../workflow/save-version.md) — Lưu thiết kế hiện tại thành phiên bản mới; lần lưu đầu tiên phát hành workflow.
- [Kiểm thử workflow](../../workflow/test.md) — Chạy thử workflow trong Studio với tham số đầu vào và xem kết quả ở tab Gỡ lỗi.
