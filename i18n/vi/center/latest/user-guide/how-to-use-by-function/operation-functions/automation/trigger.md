---
id: trigger
title: "Trigger"
sidebar_label: "Trigger"
sidebar_position: 5
description: "Tài liệu hướng dẫn sử dụng Trigger cho các phiên bản akaBot Center trước v5.0.0.4."
displayed_sidebar: centerSidebar
---
# Trigger

:::info Lưu ý phiên bản
Trang này mô tả tính năng **Trigger** cho các phiên bản akaBot Center **trước v5.0.0.4**.  
Nếu bạn đang sử dụng **akaBot Center từ v5.0.0.4 trở lên** (hỗ trợ chọn nhiều giá trị điều kiện, tìm kiếm lịch đang hoạt động, cảnh báo Agent Pool và cải tiến gửi email/timeout), vui lòng xem [Trigger (v5.0.0.4+)](./trigger-v5.md).
:::

Trigger giúp bạn tự động chạy Bot khi đáp ứng các điều kiện được cấu hình.

Bước 1: Nhấn nút **Create New** ở góc trên bên phải trang **Trigger** để tạo Trigger mới.

![image-20230528123104-2.png](/static/img/e28d03_image-20230528123104-2.png)

Nếu bạn đã có sẵn **Trigger**, nhấn biểu tượng 3 dấu chấm tại Trigger mong muốn và chọn **Edit** để cập nhật theo nhu cầu.

![image-20230528123209-3.png](/static/img/163bf9_image-20230528123209-3.png)

Bước 2: Biểu mẫu cấu hình sẽ hiển thị để bạn điền thông tin. Sau khi hoàn tất, nhấn **Save** để lưu lại.

![image-20230528123953-1.png](/static/img/69c064_image-20230528123953-1.png)

| | |
| --- | --- |
| **Trường thông tin** | **Mô tả** |
| Name | Nhập tên của Trigger |
| Component | Chọn thành phần trong danh sách thả xuống |
| Condition (nhấn nút dấu cộng để thêm, hoặc biểu tượng thùng rác để xóa) | |
| When | Chọn trong danh sách thả xuống:<br />- State: Trạng thái của tác vụ<br />- Agent<br />- Workflow<br />Sau đó chọn giá trị trong ô **Equal** |
| And | Chọn trong danh sách thả xuống:<br />- State: Trạng thái của tác vụ<br />- Agent<br />- Workflow<br />Sau đó chọn giá trị trong ô **Equal** |
| Activities (nhấn nút dấu cộng để thêm, hoặc biểu tượng thùng rác để xóa) | |
| Then | Chọn hành động trong danh sách thả xuống:<br />- Send Mail<br />- Start Task<br />- Stop Task<br />- Delete Task<br />- Start Process<br />- Stop Specific Task<br />- Retry<br />- Schedule |
| And | Chọn hành động trong danh sách thả xuống:<br />- Send Mail<br />- Start Task<br />- Stop Task<br />- Start Process<br />- Stop Specific Task<br />- Delete Task<br />- Retry<br />- Schedule |
