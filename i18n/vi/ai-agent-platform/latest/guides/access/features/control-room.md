---
title: "Control Room – vận hành agent"
description: "Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator."
id: control-room
sidebar_label: "Control Room – vận hành agent"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Control Room – vận hành agent

Ứng dụng Control Room để triển khai, cấu hình, phân quyền và giám sát agent cùng dữ liệu, tích hợp và người dùng. Dành cho IT Operator.

**Quyền cần có:** IT Operator

Control Room (đường dẫn `/control-room`; nút chuyển ứng dụng trên đầu trang ghi "Cổng quản trị") dành cho vai trò **IT Operator** (`akb-it-operator`): "Quản lý và giám
sát các hoạt động trong phòng điều khiển."

Thanh bên gồm **Bảng điều khiển** và các nhóm:

- Quản lý agent: Agent của tôi, Mẫu agent, Lịch trình, Tích hợp chatbox
- Dữ liệu & Kiến thức: Kho kiến thức, Guardrails, Asset, Kho lưu trữ
- Tích hợp: Tài khoản liên kết, Điểm cuối Webhook, API Key
- Tổ chức: Quản lý nhóm, Quản lý người dùng
- Giám sát: Thống kê, Nhật ký kiểm toán

## Màn hình

- ![Trang Chi tiết trigger: bảng dữ liệu sự kiện đã nhận và Created At](/static/img/ai-agent-platform/control-room/trigger-detail.webp)
- ![Trang chi tiết người dùng, tab Chi tiết người dùng: ID, Email, Tên, Họ, Vai trò, Nhãn; tab Quyền Agent](/static/img/ai-agent-platform/control-room/user-detail.webp)
- ![Trang hồ sơ người dùng: Tên, Họ, Vai trò, Nhãn, Ngày tạo, Ngày cập nhật](/static/img/ai-agent-platform/control-room/profile.webp)

## Được dùng trong các hướng dẫn

- [Tạo Asset](../../asset/create.md) — Lưu một giá trị dùng chung (chuỗi, số, đúng/sai, bí mật, JSON) để agent và workflow đọc khi chạy.
- [Xóa Asset](../../asset/delete.md) — Xóa một asset không còn dùng, sau khi chắc chắn không agent hay workflow nào cần nó.
- [Sửa giá trị Asset](../../asset/edit.md) — Đổi mô tả, nhãn hoặc giá trị của một asset có sẵn.
- [Tạo chatbox](../../chat-widget/create.md) — Tạo chatbox gắn với agent hội thoại, đặt origin được phép, chế độ hiển thị và giao diện.
- [Nhúng chatbox vào website](../../chat-widget/embed.md) — Lấy mã nhúng của chatbox và dán vào phần head của website.
- [Chỉnh sửa cấu hình agent đã triển khai](../../deploy/configure.md) — Đổi tham số cấu hình của agent đang chạy, lưu thành phiên bản cấu hình mới, hoặc hoàn tác về phiên bản trước.
- [Tạo công việc mới cho agent làm việc](../../deploy/create-task.md) — Chạy agent làm việc một lần với dữ liệu đầu vào nhập tay từ Control Room.
- [Triển khai agent từ mẫu](../../deploy/from-template.md) — Tạo một agent chạy thật trong Agent của tôi từ mẫu agent đã phát hành, kèm cấu hình và guardrail.
- [Phân quyền truy cập agent](../../deploy/grant-permission.md) — Cho phép người dùng, nhóm hoặc hệ thống bên ngoài (API key) dùng một agent đã triển khai.
- [Nâng cấp agent lên phiên bản mới nhất của mẫu](../../deploy/upgrade.md) — Đưa agent đã triển khai lên phiên bản mới nhất của mẫu sau khi agent được lưu lại trong Studio.
- [Tạo rào cản bảo vệ](../../guardrail/create.md) — Tạo guardrail chặn chủ đề cấm, nội dung độc hại, từ ngữ và thông tin nhạy cảm cho agent hội thoại.
- [Tạo API key](../../integration/create-api-key.md) — Tạo API key có phạm vi quyền cho hệ thống bên ngoài gọi API của nền tảng.
- [Tạo tài khoản liên kết](../../integration/create-connection.md) — Liên kết một tài khoản cụ thể (ví dụ Google) dựa trên thông tin xác thực, và ủy quyền nếu là OAuth.
- [Tạo điểm cuối webhook](../../integration/create-webhook.md) — Tạo URL webhook để hệ thống bên ngoài gửi sự kiện vào nền tảng, kèm xác thực và cấu hình phản hồi.
- [Thêm nguồn dữ liệu cho kho kiến thức](../../knowledge/add-source.md) — Thêm nguồn tự đồng bộ cho kho kiến thức, như thư mục Google Drive hoặc các trang web cần thu thập.
- [Chọn kho kiến thức cho agent đã triển khai](../../knowledge/attach-to-agent.md) — Gán kho kiến thức vào tham số Cơ sở tri thức của agent, khi triển khai hoặc trong tab Cấu hình.
- [Tạo kho kiến thức](../../knowledge/create.md) — Tạo kho kiến thức với pipeline xử lý tài liệu (Parser → Chunker → Transformer → Indexer).
- [Đồng bộ kho kiến thức](../../knowledge/sync.md) — Lấy dữ liệu mới từ các nguồn hoặc xử lý lại toàn bộ tài liệu của kho kiến thức.
- [Kiểm tra câu trả lời của kho kiến thức](../../knowledge/test.md) — Đặt câu hỏi thử cho kho kiến thức và xem câu trả lời cùng nội dung tìm được.
- [Tải lên tài liệu vào kho kiến thức](../../knowledge/upload-documents.md) — Tải tệp từ máy tính lên kho kiến thức; hệ thống tự xử lý tài liệu qua pipeline.
- [Sắp xếp và chỉnh thẻ trên Bảng điều khiển](../../monitor/arrange-dashboard.md) — Đổi thứ tự, tiêu đề, kích thước của thẻ, hoặc bỏ thẻ khỏi Bảng điều khiển.
- [Hỏi số liệu bằng ngôn ngữ tự nhiên](../../monitor/ask-statistics.md) — Đặt câu hỏi bằng lời ở chế độ Truy vấn tự nhiên để hệ thống tạo truy vấn và vẽ biểu đồ.
- [Xem metrics định sẵn của agent](../../monitor/metrics-statistics.md) — Chọn một metrics định sẵn cho agent ở chế độ Truy vấn metrics để xem biểu đồ ngay.
- [Ghim biểu đồ lên Bảng điều khiển](../../monitor/pin-to-dashboard.md) — Ghim thẻ kết quả từ Thống kê để nó hiện trên Bảng điều khiển của Control Room.
- [Vẽ biểu đồ số liệu của agent theo thời gian](../../monitor/raw-statistics.md) — Chọn agent, các key số liệu và khoảng thời gian để vẽ biểu đồ ở chế độ Truy vấn thô.
- [Xem nhật ký kiểm toán](../../monitor/view-audit-logs.md) — Lọc nhật ký kiểm toán theo loại thực thể, ngày và giờ, rồi xem chi tiết từng bản ghi.
- [Thêm người dùng trực tiếp](../../organization/add-user.md) — Tạo tài khoản người dùng với mật khẩu và vai trò, không cần gửi lời mời.
- [Tạo nhóm và thêm thành viên](../../organization/create-team.md) — Tạo nhóm người dùng để giao tác vụ thủ công và phân quyền agent theo nhóm.
- [Mời người dùng qua email](../../organization/invite-user.md) — Gửi lời mời qua email kèm vai trò; người dùng đã có tài khoản thì được thêm vai trò ngay.
- [Tạo lịch trình chạy agent](../../schedule/create.md) — Đặt agent tự chạy một lần vào thời điểm định trước hoặc lặp lại theo chu kỳ.
- [Thêm nội dung vào vector store](../../storage/add-vector-item.md) — Thêm một đoạn văn bản hoặc một tệp vào vector store để lập chỉ mục.
- [Tạo vector store](../../storage/create-vector-store.md) — Tạo kho vector với cách phân tích, chia đoạn và mô hình embedding để lập chỉ mục nội dung.
- [Xóa tệp khỏi Kho lưu trữ](../../storage/delete-files.md) — Xóa một tệp hoặc nhiều tệp đã chọn khỏi Kho lưu trữ.
- [Tìm, xem và tải xuống tệp](../../storage/find-file.md) — Lọc tệp theo người tải lên hoặc người xử lý, xem chi tiết và tải tệp xuống.
- [Kiểm tra tìm kiếm trong vector store](../../storage/test-vector-store.md) — Đặt câu hỏi để xem vector store trả về đoạn nội dung nào.
- [Tải tệp lên Kho lưu trữ](../../storage/upload-file.md) — Tải một tệp lên Kho lưu trữ và đặt thời gian hết hạn cho tệp.
