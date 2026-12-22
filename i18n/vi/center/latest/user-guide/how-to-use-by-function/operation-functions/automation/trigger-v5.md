---
id: trigger-v5
title: "Trigger (v5.0.0.4+)"
sidebar_label: "Trigger (v5.0.0.4+)"
sidebar_position: 7
description: "Hướng dẫn sử dụng tính năng Trigger trên akaBot Center từ phiên bản v5.0.0.4 và v5.0.0.5+, bao gồm điều kiện đa giá trị, tìm kiếm lịch đang hoạt động, cảnh báo Agent Pool và Lịch sử Trigger."
displayed_sidebar: centerSidebar
---

# Trigger (v5.0.0.4+)

:::info Phiên bản cũ hơn
Bạn đang sử dụng akaBot Center **trước phiên bản v5.0.0.4**? Xem tài liệu [Trigger (Phiên bản cũ)](./trigger.md).
:::

**Trigger** giúp akaBot Center tự động phản ứng khi có sự kiện xảy ra trong hệ thống tự động hóa — ví dụ như gửi email cảnh báo khi tác vụ lỗi, tự động chạy lại tác vụ thất bại, khởi chạy tác vụ ngay khi có dữ liệu mới vào Queue, hoặc cảnh báo đội vận hành khi có quá nhiều mục đang chờ trong Agent Pool.

akaBot Center hỗ trợ ba loại Trigger:

| Loại Trigger | Đối tượng theo dõi | Ví dụ sử dụng phổ biến |
| --- | --- | --- |
| **Task** | Thay đổi trạng thái tác vụ (`Running`, `Pending`, `Stopping`, `Failed`, `Successful`, `Stopped`) hoặc tác vụ chờ/chạy quá thời gian quy định | Gửi email khi tác vụ lỗi, tự động chạy lại tác vụ thất bại, dừng tác vụ bị treo, khởi chạy tác vụ kế tiếp hoặc gọi hệ thống bên ngoài |
| **Queue** | Dữ liệu mới được thêm vào một Queue cụ thể | Tự động chạy tác vụ hoặc quy trình ngay khi có mục dữ liệu mới xuất hiện trong Queue |
| **Agent Pool** | Số lượng mục hàng đợi đạt ngưỡng cấu hình trên một hoặc nhiều Agent Pool | Gửi email cảnh báo khi số mục chờ hoặc lỗi vượt giới hạn mà không gửi cảnh báo lặp lại quá dày |

## Những thay đổi theo phiên bản

| Phiên bản | Điểm mới chính |
| --- | --- |
| **`v5.0.0.4`** | - **Chọn nhiều giá trị trong cùng một điều kiện (`Is one of`):** Cho phép chọn tối đa **2.000** giá trị trong một điều kiện (State, Agent, Agent Group, Workflow, Source hoặc Agent Pool) thay vì phải tạo nhiều Trigger tách rời.<br />- **Tóm tắt điều kiện gọn gàng hơn:** Hiển thị dễ đọc trên màn hình danh sách và hỗ trợ mở rộng/thu gọn (`+N Show more` / `Show less`) ở trang chi tiết Trigger. |
| **`v5.0.0.5`** | - **Lọc lịch đang hoạt động và tìm kiếm trực tiếp:** Khi chọn **Source = SCHEDULE**, danh sách tự động lọc các lịch đang hoạt động và hỗ trợ gõ tìm kiếm theo tên. Các Trigger cũ có chọn lịch đã ngừng hoạt động vẫn hiển thị đầy đủ khi xem hoặc chỉnh sửa.<br />- **Cảnh báo Timeout ổn định hơn:** Tự động phục hồi các cảnh báo quá giờ bị trễ và theo dõi độc lập cho từng trạng thái khi chọn đồng thời **Pending** và **Running**.<br />- **Gửi email thông minh và chống gửi trùng:** Email từ Trigger được gửi với tốc độ có kiểm soát (không gửi dồn cùng lúc) và được gửi lại tự động khi máy chủ mail tạm bận. Cảnh báo Agent Pool tuân thủ thời gian chờ **Alert Cooldown (Minutes)**, nên bạn không nhận email trùng lặp.<br />- **Queue Trigger an toàn hơn:** Mỗi mục dữ liệu mới trong Queue chỉ được một lần chạy Trigger xử lý, nên cùng một mục không bao giờ khởi chạy tác vụ trùng lặp.<br />- **Hành vi đúng khi số lần thử lại là 0:** Đặt **Maximum of retries** bằng `0` sẽ không tạo tác vụ chạy lại (trước đây giá trị `0` vẫn tự chạy lại tối đa 10 lần). |

## Phân quyền sử dụng

Người dùng cần thuộc một Đơn vị tổ chức (Organization Unit — OU) để xem hoặc quản lý Trigger. Dữ liệu Trigger và lịch sử thực thi luôn được giới hạn trong phạm vi OU của người dùng.

| Thao tác | Quyền cần có |
| --- | --- |
| Xem danh sách, chi tiết và lịch sử Trigger | Trigger — **View** |
| Tạo mới hoặc sao chép Trigger | Trigger — **Create** |
| Chỉnh sửa Trigger | Trigger — **Edit** |
| Kích hoạt hoặc tạm dừng Trigger | Schedule — **Edit** |
| Xóa Trigger hoặc bản ghi lịch sử | Trigger — **Delete** |
| Xem và tìm kiếm Lịch chạy trong điều kiện Source | Schedule — **View** |

## Quản lý Trigger

![Tổng quan danh sách Triggers](/static/img/center-trigger-list.png)

1. Mở mục **Automation** **`(1)`** trên thanh điều hướng bên trái và chọn tab **Triggers** **`(2)`**.
2. Dùng ô **Search** **`(3)`** để tìm Trigger theo tên.
3. Nhấn **`+ Create New`** **`(4)`** để tạo Trigger mới.
4. Tại từng dòng, sử dụng nhóm biểu tượng **Action** **`(5)`**:
   - **Xem chi tiết (biểu tượng con mắt):** Mở trang thông tin chi tiết và **Trigger History**.
   - **Tùy chọn khác (`...`):** Chọn **Edit** (chỉnh sửa), **Clone** (nhân bản Trigger với cấu hình sẵn có), **Activated / Deactivated** (bật hoặc tắt Trigger), hoặc **Delete** (xóa).
   - Có thể tích chọn nhiều dòng ở cột checkbox bên trái để xóa hàng loạt.
5. Theo dõi thông tin qua các cột **`(6)`**: **Name**, **Component** (`Task`, `Queue` hoặc `Agent Pool`), **Conditions**, **Activities**, **Status** (`Activated` / `Deactivated`) và **Created date**.

## Cấu hình điều kiện (Conditions)

Một Task Trigger hoạt động theo một trong hai cách:

- **Trigger tức thời (Immediate):** kích hoạt ngay khi tác vụ chuyển sang một trong các trạng thái đã kết thúc được chọn (`Stopping`, `Failed`, `Successful`, `Stopped`).
- **Trigger theo Timeout:** kích hoạt khi tác vụ ở trạng thái `Running` hoặc `Pending` lâu hơn **Timeout (m)** bạn đã đặt.

Quy tắc về điều kiện:

- Nhiều dòng điều kiện được kết nối theo logic **Và** (**When** ở dòng đầu tiên, **And** ở các dòng tiếp theo) — **tất cả** các dòng đều phải thỏa mãn để Trigger kích hoạt.
- Trong cùng một điều kiện, khi chọn từ 2 giá trị trở lên, nhãn sẽ tự đổi từ **Equal** sang **Is one of** — chỉ cần khớp **một trong các** giá trị đã chọn (tối đa **2.000** giá trị, hỗ trợ từ **`v5.0.0.4`**).

### Task Trigger — Bộ tạo nhiều điều kiện

![Tạo điều kiện cho Task Trigger](/static/img/center-trigger-create-conditions.png)

1. Nhập **Name** (từ `2` đến `125` ký tự, không trùng lặp trong cùng OU) và chọn **Component = Task** **`(1)`**.
2. Ở dòng điều kiện đầu tiên **`(2)`**, chọn **State** và chọn một hoặc nhiều trạng thái (ví dụ `Running` và `Pending`, hiển thị là **Is one of `2 selected`**).
3. Khi chọn các trạng thái đang xử lý (`Running` hoặc `Pending`), nhập **Timeout (m)** **`(3)`** theo số phút (ví dụ `15` sẽ kích hoạt Trigger nếu tác vụ ở trạng thái đó quá 15 phút).
   - Khi chọn các trạng thái đã kết thúc (`Stopping`, `Failed`, `Successful`, `Stopped`), bạn có thể thiết lập khung giờ trong ngày (**From**, **To** và **Time Zone**).
   - *Lưu ý:* Không thể kết hợp trạng thái đang xử lý (`Running`, `Pending`) với trạng thái đã kết thúc trong cùng một Trigger.
4. Nhấn nút **`+`** màu đỏ **`(4)`** để thêm các dòng điều kiện **And** khác (như **Workflow**, **Agent**, **Agent Group** hoặc **Source**), hoặc nhấn biểu tượng thùng rác để xóa dòng.

| Điều kiện | Cách hoạt động | Quy tắc và lưu ý |
| --- | --- | --- |
| **State** | Theo dõi một hoặc nhiều trạng thái tác vụ (`Running`, `Pending`, `Stopping`, `Failed`, `Successful`, `Stopped`). | Không được trộn lẫn trạng thái đang xử lý (`Running`, `Pending`) và trạng thái đã kết thúc. |
| **Agent** | Khớp với tác vụ chạy trên một hoặc nhiều Agent được chọn. | Không thể dùng đồng thời với **Agent Group**. |
| **Agent Group** | Khớp với tác vụ thuộc một hoặc nhiều Agent Group được chọn. | Không thể dùng đồng thời với **Agent**. |
| **Workflow** | Khớp với một hoặc nhiều Workflow được chọn. | Nếu có chọn thêm **Agent Group**, mọi Workflow được chọn phải thuộc ít nhất một trong các Agent Group đó. |
| **Source** | Khớp với tác vụ theo cách được khởi chạy: từ **SCHEDULE** (tác vụ tự chạy theo lịch) hoặc từ một **TRIGGER** khác (tác vụ do một Trigger khác khởi chạy). | Để trống ô **Value** nếu muốn khớp với *mọi* lịch chạy hoặc *mọi* Trigger. |

### Lọc lịch đang hoạt động trong Source *(Mới từ `v5.0.0.5`)*

![Tìm kiếm lịch đang hoạt động trong Source](/static/img/center-trigger-source-schedule.png)

1. Thêm dòng điều kiện **Source** và chọn **`SCHEDULE`** **`(1)`**.
2. Mở danh sách **Value** và nhập từ khóa vào ô **Search** **`(2)`** để tìm nhanh các lịch đang hoạt động theo tên.
3. Chọn một hoặc nhiều lịch từ danh sách **`(3)`** (hoặc dùng **Check all** / **Clear all**).

:::tip Mục không còn hoạt động hoặc đã bị xóa
Khi mở lại một Trigger cũ có tham chiếu tới lịch chạy đã ngừng hoạt động, lịch đó vẫn hiển thị đầy đủ để bạn dễ theo dõi. Nếu đối tượng đã bị xóa khỏi hệ thống, màn hình sẽ hiển thị dạng `#id (deleted)`.
:::

### Queue Trigger

- Chọn **Component = Queue**.
- Chọn một **Queue** cần theo dõi (**When Queue Equal**). Mỗi Queue Trigger theo dõi **một** Queue duy nhất và tự động chạy hành động **Start task** hoặc **Start Process** mỗi khi có mục dữ liệu mới vào Queue.

### Agent Pool Trigger

![Tạo Agent Pool Trigger](/static/img/center-trigger-agent-pool.png)

1. Chọn **Component = Agent Pool** **`(1)`**.
2. Chọn một hoặc nhiều **Agent Pool** và chọn các trạng thái mục hàng đợi cần đếm trong **Queue Status** (`New`, `InProgress`, `Successful`, `Failed`) **`(2)`**. Nếu chọn nhiều trạng thái, hệ thống sẽ cộng tổng số mục của các trạng thái đó.
3. Nhập **Queue Item Threshold** (số lượng tối thiểu để kích hoạt cảnh báo, mặc định `5`) và **Alert Cooldown (Minutes)** (thời gian chờ tối thiểu giữa hai lần gửi cảnh báo, mặc định `10`) **`(3)`**.
4. Nhấn nút **Notify** tại hành động **Send Mail** **`(4)`** để cấu hình nội dung email cảnh báo.

## Cấu hình hành động (Activities)

![Cấu hình Activities cho Trigger](/static/img/center-trigger-activities.png)

Bạn có thể cấu hình một hoặc nhiều hành động (**Then** ở dòng đầu, **And** ở các dòng tiếp theo). Khi Trigger kích hoạt, tất cả hành động đã cấu hình sẽ được thực thi:

1. **Send Mail** **`(1)`**: Nhấn **Notify** để nhập **Send To**, **Subject** và **Body** (có thể chèn các biến nội dung động bên dưới).
2. **Retry** **`(2)`**: Nhập **Maximum of retries** (từ `0` đến `10.000`). Từ **`v5.0.0.5`**, giá trị `0` sẽ **không** tạo tác vụ chạy lại.
3. **Call API** **`(3)`**: Nhấn **Config** để nhập đường dẫn **API**, phương thức **Method** (`GET`, `POST`, `PUT`, `DELETE`), **Headers**, **Retry Count** và tùy chọn **Data transformation script**.
4. **Start task** **`(4)`**: Chọn **Agent** và **Workflow**, sau đó dùng nút **`+`** màu đỏ để thêm hành động khác nếu cần.

### Danh sách đầy đủ các hành động

| Hành động | Task | Queue | Agent Pool | Thông tin cấu hình |
| --- | :---: | :---: | :---: | --- |
| **Send Mail** | Có | — | Có | **Send To**, **Subject**, **Body** (qua nút **Notify**). |
| **Start task** | Có | Có | — | **Agent** (bắt buộc với Task; tùy chọn với Queue) và **Workflow** (bắt buộc). |
| **Stop task** | Có | — | — | Dừng tác vụ vừa kích hoạt Trigger. |
| **Stop specific task** | Có | — | — | Chọn **Agent**, **Workflow**, hoặc cả hai (bắt buộc ít nhất một trường). |
| **Delete task** | Có | — | — | Xóa tác vụ vừa kích hoạt Trigger. *(Tự động ẩn nếu điều kiện State có `Running`.)* |
| **Retry** | Có | — | — | **Maximum of retries** (`0`–`10.000`; `0` là không chạy lại). |
| **Schedule** | Có | — | — | Chọn **Schedule** và hành động (**Enable** hoặc **Disable**). |
| **Start Process** | Có* | Có* | — | Chọn **Process Name** đã xuất bản. *(Chỉ hiển thị khi Process Builder được bật.)* |
| **Call API** | Có | — | — | Đường dẫn **API**, **Method**, **Headers**, **Retry Count**, tùy chọn **Data transformation script** (qua nút **Config**). |

### Biến nội dung động cho Email

Khi soạn tiêu đề hoặc nội dung trong **Send Mail**, bạn có thể chèn các biến sau để hệ thống tự động điền thông tin thực tế khi gửi:

**Cho Task Trigger:**

| Biến | Được thay bằng |
| --- | --- |
| `${jobId}` | ID của tác vụ |
| `${jobState}` | Trạng thái của tác vụ (ví dụ `Failed`) |
| `${startTime}` / `${endTime}` | Thời điểm tác vụ bắt đầu / kết thúc |
| `${workFlowId}` / `${workFlowName}` / `${workFlowVersion}` | ID, tên và phiên bản của Workflow |
| `${agentId}` / `${agentName}` / `${agentGroupName}` | ID và tên của Agent, tên Agent Group chứa Agent đó |
| `${jobKey}`, `${errorAndOtherInfo}`, `${schedulesName}`, `${userName}` | Các thông tin khác về tác vụ, lịch chạy và người dùng |

**Cho Agent Pool Trigger:**

| Biến | Được thay bằng |
| --- | --- |
| `${agentPoolName}` / `${agentPoolKey}` | Tên và key của Agent Pool |
| `${queueName}` | Tên Queue |
| `${status}` / `${totalItem}` | Trạng thái Queue đang đếm và tổng số mục |

## Xem chi tiết và Lịch sử Trigger

![Trang chi tiết Trigger và Trigger History](/static/img/center-trigger-detail-history.png)

Nhấn biểu tượng **Xem (con mắt)** ở bất kỳ Trigger nào để mở trang chi tiết:

1. **Thông tin chung** **`(1)`**: Hiển thị **Name**, **Component** và công tắc trạng thái **Activated**.
2. **CONDITIONS** **`(2)`**: Liệt kê toàn bộ điều kiện đã cấu hình. Nếu chọn nhiều giá trị, nhấn **`+N Show more`** / **`Show less`** để xem đầy đủ hoặc thu gọn.
3. **ACTIVITIES** **`(3)`**: Hiển thị các hành động đã cài đặt cùng nút **Back** và menu **`...`** (**Edit**, **Clone**, **Activated / Deactivated**, **Delete**).
4. **Trigger History** **`(4)`**: Ghi nhận mọi lần Trigger chạy gồm **Created date**, **Status** (`Successful`, `Failed`, `Pending`...) và chi tiết kết quả ở cột **Automation**. Có thể tích chọn để xóa các bản ghi lịch sử cũ.

## Quy tắc kiểm tra hợp lệ

Khi lưu Trigger, akaBot Center sẽ kiểm tra các quy tắc sau:

- **Tên không trùng lặp:** Độ dài từ `2` đến `125` ký tự và không trùng với Trigger khác trong cùng OU.
- **Không trùng loại điều kiện:** Mỗi loại điều kiện (**State**, **Workflow**, **Agent**, **Agent Group**, **Source**) chỉ được dùng tối đa một lần trong một Trigger.
- **Agent và Agent Group:** Chỉ được chọn **Agent** hoặc **Agent Group**, không dùng cả hai cùng lúc.
- **Nhóm trạng thái:** Không thể kết hợp trạng thái đang xử lý (`Running`, `Pending`) với trạng thái đã kết thúc (`Stopping`, `Failed`, `Successful`, `Stopped`).
- **Thứ tự khung giờ:** Thời gian **From** không được lớn hơn thời gian **To**.
- **Khớp Workflow và Agent Group:** Nếu chọn cả hai, mọi Workflow được chọn phải thuộc một trong các Agent Group đã chọn.
- **Số lượng giá trị tối đa:** Mỗi điều kiện đa giá trị hỗ trợ tối đa **2.000** giá trị.
- **Giới hạn Queue:** Mỗi **Queue** Trigger chỉ theo dõi tối đa **1** Queue.
- **Stop Specific Task:** Cần chọn ít nhất **Agent** hoặc **Workflow**.

## Câu hỏi thường gặp và Xử lý sự cố

### Tại sao không thấy một Lịch chạy trong danh sách Source?
Từ **`v5.0.0.5`**, điều kiện **Source = SCHEDULE** mặc định chỉ hiển thị các lịch **đang hoạt động**. Hãy kiểm tra xem lịch đã được bật chưa, hoặc nhập tên lịch vào ô **Search** ngay trong danh sách thả xuống.

### Tại sao Retry Trigger không tạo tác vụ chạy lại?
Hãy kiểm tra 3 điểm sau:
1. **Maximum of retries** phải từ `1` trở lên (từ **`v5.0.0.5`**, đặt `0` đồng nghĩa không chạy lại).
2. Agent đích hiện không bận chạy một tác vụ `Pending` hoặc `Running` khác.
3. Giấy phép (license) của Agent và Workflow còn hiệu lực (nếu lỗi license, nguyên nhân sẽ được ghi rõ trong **Trigger History**).

### Tại sao email cảnh báo Agent Pool không gửi ngay ở lần tăng đột biến thứ hai?
Agent Pool Trigger áp dụng thời gian chờ **Alert Cooldown (Minutes)** và chặn gửi trùng khi email cảnh báo trước đó vẫn đang được gửi đi. Kiểm tra **Trigger History** để xem mốc thời gian gửi cảnh báo gần nhất.

### Tại sao một Task Trigger tức thời lại báo `Failed` kèm thông báo `SKIPPED`?
Khi hệ thống quá tải kéo dài và sự kiện tác vụ bị trễ hơn **30 phút** (mặc định), Trigger *tức thời* (Trigger kích hoạt khi tác vụ đổi trạng thái) sẽ được bỏ qua có chủ đích để tránh chạy hành động đã lỗi thời. Trigger theo *Timeout* (Trigger chờ tác vụ ở một trạng thái quá lâu) không bị bỏ qua bởi cơ chế này.

### Tại sao Timeout cho trạng thái Pending không kích hoạt với lịch bị hoãn ngày lễ?
Nếu lượt chạy của một Schedule rơi vào ngày lễ và tác vụ bị hoãn sang ngày làm việc tiếp theo, kiểm tra Timeout sẽ bỏ qua tác vụ đó cho đến khi đến giờ bắt đầu mới. Các tác vụ đang ở trạng thái yêu cầu dừng cũng được bỏ qua.

### Điều gì xảy ra nếu máy chủ gửi email tạm thời gián đoạn?
Email từ Trigger được gửi chạy nền kèm cơ chế tự động thử lại và điều tiết tốc độ. Các lỗi gián đoạn tạm thời của máy chủ mail sẽ được hệ thống tự động thử gửi lại mà không làm chậm quá trình chạy tác vụ.
