---
title: "Triển khai agent"
description: "Hướng dẫn về Triển khai agent."
id: overview
sidebar_label: "Tổng quan"
sidebar_position: 1
displayed_sidebar: aiAgentPlatformSidebar
---

# Triển khai agent

Hướng dẫn về Triển khai agent.

## Triển khai agent cho tổ chức

Đưa một agent hoặc workflow đã xây dựng trong Studio vào chạy thật, để người dùng trò chuyện hoặc giao việc.

**Khi nào sử dụng:**

- Agent đã xây dựng xong trong Studio và cần đưa cho người dùng sử dụng
- Người dùng muốn tạo thêm một bản agent khác từ cùng một mẫu với cấu hình khác

Mẫu agent đến từ Studio. Triển khai tạo một agent chạy thật trong **Agent của tôi**; sau đó có thể
[phân quyền](grant-permission.md) để người dùng thấy agent trong Workspace.

- [Triển khai agent từ mẫu](from-template.md) — Tạo một agent chạy thật trong Agent của tôi từ mẫu agent đã phát hành, kèm cấu hình và guardrail.

## Đổi cấu hình agent đã triển khai

Sửa tham số cấu hình, tên hoặc trạng thái kích hoạt của agent đang chạy, và hoàn tác nếu cần.

**Khi nào sử dụng:**

- Agent đang chạy cần đổi tham số, ví dụ đổi kho kiến thức hoặc tài khoản liên kết
- Người dùng muốn tạm tắt một agent hoặc quay lại cấu hình trước

Mỗi lần cập nhật cấu hình tạo một phiên bản cấu hình mới, nên có thể quay lại phiên bản trước.

- [Chỉnh sửa cấu hình agent đã triển khai](configure.md) — Đổi tham số cấu hình của agent đang chạy, lưu thành phiên bản cấu hình mới, hoặc hoàn tác về phiên bản trước.

## Cấp quyền dùng agent cho người dùng hoặc nhóm

Chọn người dùng, nhóm hoặc hệ thống bên ngoài được phép dùng một agent đã triển khai.

**Khi nào sử dụng:**

- Người dùng không thấy agent trong Workspace
- Chỉ một phòng ban hoặc nhóm người nên dùng một agent
- Hệ thống bên ngoài cần gọi agent bằng API key

Agent chưa có quyền nào thì ai cũng dùng được. Thêm quyền đầu tiên sẽ giới hạn agent cho đúng những người được thêm.

- [Phân quyền truy cập agent](grant-permission.md) — Cho phép người dùng, nhóm hoặc hệ thống bên ngoài (API key) dùng một agent đã triển khai.

## Chạy một công việc cho agent làm việc

Giao cho agent làm việc một công việc với dữ liệu đầu vào, rồi theo dõi, chạy lại hoặc dừng nó.

**Khi nào sử dụng:**

- Người dùng muốn agent làm việc xử lý ngay một yêu cầu cụ thể
- Người dùng muốn chạy lại hoặc dừng một công việc của agent

Công việc cũng có thể bắt đầu tự động theo [lịch trình](../schedule/create.md) hoặc trigger.

- [Tạo công việc mới cho agent làm việc](create-task.md) — Chạy agent làm việc một lần với dữ liệu đầu vào nhập tay từ Control Room.

## Nâng cấp agent lên phiên bản mới

Cập nhật agent đã triển khai lên phiên bản mới nhất của mẫu sau khi Studio phát hành bản mới.

**Khi nào sử dụng:**

- Agent trong Studio vừa được lưu bản mới và agent đang chạy cần dùng bản đó
- Danh sách Agent của tôi hiện nhãn có phiên bản mới

Agent đã triển khai không tự cập nhật khi mẫu có phiên bản mới; IT Operator phải nâng cấp.

- [Nâng cấp agent lên phiên bản mới nhất của mẫu](upgrade.md) — Đưa agent đã triển khai lên phiên bản mới nhất của mẫu sau khi agent được lưu lại trong Studio.
