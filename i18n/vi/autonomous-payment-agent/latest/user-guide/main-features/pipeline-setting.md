---
id: pipeline-setting
title: Thiết lập Pipeline
sidebar_label: Thiết lập Pipeline
sidebar_position: 1
description: Cấu hình các quy tắc đối soát AP linh hoạt và động với pipeline của Autonomous Payment Agent, từ tạo quy trình đến phân phối outbound.
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Thiết lập Pipeline

Hướng dẫn này chỉ cho bạn cách xây dựng một pipeline đối soát trong Autonomous Payment Agent. Pipeline cho phép bạn cấu hình các quy tắc ánh xạ và đối soát linh hoạt, có tính động. Autonomous Payment Agent đã bao gồm một số pipeline phổ biến với cài đặt mặc định cơ bản, vì vậy bạn có thể bắt đầu nhanh chóng hoặc tùy chỉnh một pipeline hiện có cho phù hợp với doanh nghiệp của mình.

## Mở tab Pipeline

1. Trong thanh tiêu đề, nhấp vào **Pipeline**.
2. Bảng bên trái hiển thị các pipeline hiện có.
3. Bảng bên phải là workspace để tạo và chỉnh sửa pipeline.


![Mở Pipeline](/static/img/open_pipeline.png)

## Bước 1: Tạo pipeline

Bạn có thể bắt đầu một pipeline theo hai cách:

1. Nhấp vào **New** để xây dựng pipeline từ đầu.
2. **Clone** một pipeline hiện có và điều chỉnh theo nhu cầu của bạn.

Chọn **New** nếu bạn muốn toàn quyền kiểm soát ngay từ đầu. Chọn **Clone** nếu đã có một pipeline tương tự và bạn chỉ cần thay đổi một vài quy tắc.

![Tạo Pipeline](/static/img/create_pipeline.png)

## Bước 2: Thiết lập quy tắc

### Bước 2.1: Tạo workflow

Bắt đầu bằng cách xác định thông tin cơ bản cho pipeline:

- **Name**: nhãn rõ ràng cho pipeline.
- **Description**: giải thích pipeline này đối soát nội dung gì.
- **Workflow type**: chọn đối soát **2-way**, **3-way** hoặc **4-way**.
- **Documents**: chọn các loại tài liệu được sử dụng để đối soát.

![Tạo Pipeline](/static/img/workflow.png)

### Bước 2.2: Thiết lập inbound

Cấu hình cách Autonomous Payment Agent nhận và trích xuất dữ liệu từ từng loại tài liệu:

- **Source**: chọn nguồn dữ liệu cho từng loại tài liệu.

![Tạo Pipeline](/static/img/input_source.png)

- **Required fields for extraction**: chọn các trường Autonomous Payment Agent phải trích xuất từ từng tệp.

![Tạo Pipeline](/static/img/require_fields.png)

- **AI extraction engine**:
  - Chọn model.
  - Chọn các loại tệp được chấp nhận (CSV, PDF, image, v.v.).
  - Tùy chỉnh extraction prompt để cải thiện độ chính xác cho định dạng tài liệu của bạn.

![Tạo Pipeline](/static/img/ai_extraction_engine.png)

### Bước 2.3: Matching

Bước **Matching** xác định mỗi tài liệu thuộc nhà cung cấp nào, cách các tài liệu được ghép nối thành một bộ chứng từ (matching set) và cách so sánh dữ liệu giữa chúng. Bước này gồm ba phần: **Vendor identification**, **Auto mapping** và **Matching**.

#### Vendor identification

Vendor identification gắn mỗi tài liệu với một nhà cung cấp trong danh sách nhà cung cấp của bạn, dựa trên tên và mã số thuế nhà cung cấp in trên tài liệu. Bật toggle **Enabled** để sử dụng.

- **Auto-link from (%)**: khi độ tin cậy bằng hoặc cao hơn giá trị này, tài liệu được tự động gắn với nhà cung cấp (mặc định **95**).
- **Suggest from (%)**: khi độ tin cậy bằng hoặc cao hơn giá trị này nhưng thấp hơn ngưỡng auto-link, nhà cung cấp chỉ được gợi ý để người dùng xác nhận (mặc định **60**).
- **Candidates kept**: số nhà cung cấp gợi ý được giữ lại để người dùng chọn (mặc định **5**).
- **Learning**: khi **ON**, mỗi lần người dùng gán nhà cung cấp, tên hoặc mã số thuế in trên tài liệu sẽ được thêm vào nhà cung cấp đó, để lần sau các tài liệu tương tự được nhận diện tự động.

#### Auto mapping

Auto mapping ghép nối các tài liệu riêng lẻ (PO, phiếu nhập kho, hóa đơn...) thành một bộ chứng từ. Bật toggle **Enabled** để sử dụng.

Tài liệu được ghép nối qua **3 level**, theo thứ tự. Tài liệu được ghép bởi level đầu tiên tìm thấy kết quả; nếu một level không tìm thấy, hệ thống chuyển sang level tiếp theo đang bật. Bạn có thể bật/tắt từng level.

| Level | Cách ghép nối tài liệu |
|---|---|
| 1. Reference number | Các tài liệu có in cùng số PO, số hóa đơn hoặc số GR. |
| 2. AI header comparison | Các tài liệu có thông tin chung: cùng nhà cung cấp, số tiền và ngày gần khớp. |
| 3. AI line-item comparison | So sánh các dòng hàng khi các level trên không tìm thấy kết quả (sắp ra mắt). |

Các liên kết do người dùng tạo hoặc chấp nhận luôn được giữ nguyên (**Confirmed by a person**). Liên kết hiển thị bằng đường nét đứt màu vàng là gợi ý đang chờ bạn quyết định.

**Level 1: Reference number (Reference Detection)**

Các tài liệu được ghép nối khi có cùng số tham chiếu. Chọn **Key scope**:

- **Global Key Mapping**: một khóa dùng để ghép nối tất cả tài liệu trong bộ. Chọn **Mapping key**, ví dụ **PO Number** (đáng tin cậy nhất).
- **Pairwise Mapping**: đặt khóa riêng cho từng cặp loại tài liệu, ví dụ ghép Invoice ↔ Purchase Order bằng số PO và Invoice ↔ Goods Receipt bằng số GR.

Mỗi quy tắc hoạt động theo cả hai chiều: khi một trong hai tài liệu được đưa vào, hệ thống sẽ tìm tài liệu còn lại. Tài liệu có số in trên đó không khớp với tài liệu nào chỉ nhận được gợi ý, không bao giờ được ghép tự động.

Nhấn **Preview** để kiểm tra cách các tài liệu sẽ được ghép nối với khóa đã chọn.

![Tạo Pipeline](/static/img/mapping_rule.png)

**Level 2: AI header comparison**

Khi tài liệu không thể ghép nối bằng số tham chiếu, AI so sánh thông tin header giữa các tài liệu. Kết quả phụ thuộc vào số tài liệu phù hợp:

- **Chỉ một tài liệu phù hợp**: các tài liệu được ghép nối tự động.
- **Nhiều tài liệu phù hợp**: tối đa số ứng viên đã cấu hình (1–10) được giữ lại làm gợi ý để người dùng chọn.
- **Không có tài liệu phù hợp**: tài liệu chưa được ghép. Hệ thống sẽ tìm lại khi có tài liệu mới, hoặc người dùng có thể ghép thủ công.

Trong **Rules**, thiết lập điều kiện cho từng cặp loại tài liệu. Các quy tắc mặc định:

- **Invoice ↔ Purchase Order**: cùng nhà cung cấp · tổng tiền chênh lệch trong khoảng ±0.5% · ngày PO tối đa 180 ngày trước ngày hóa đơn.
- **Invoice ↔ Goods Receipt**: cùng nhà cung cấp · tổng tiền chênh lệch trong khoảng ±0.5% · ngày GR tối đa 180 ngày trước ngày hóa đơn.

Nhấn **Add rule** để thêm quy tắc, hoặc **Restore defaults** để quay về quy tắc mặc định.

**Level 3: AI line-item comparison**

AI so sánh các dòng hàng của tài liệu, như mô tả hàng hóa, số lượng và đơn giá, để ghép nối tài liệu khi số tham chiếu và thông tin header không đủ.

:::note
AI line-item comparison sắp ra mắt và hiện chưa khả dụng.
:::

#### Matching

Sau khi tài liệu được ghép thành bộ, quy tắc đối soát so sánh các trường giữa các tài liệu ở hai cấp độ:

- **Header level**: đối soát các trường cấp cao như tên người bán, tên người mua, mã số thuế người bán, mã số thuế người mua...
- **Line item level**: đối soát các trường chi tiết như số lượng, đơn giá hoặc số tiền thuế.

Ở mỗi cấp độ, bạn có thể thêm hoặc xóa các trường cần đối soát.

Autonomous Payment Agent cũng cho phép bạn kiểm soát loại tài liệu nào tham gia vào từng phép so sánh. Ví dụ: bạn có thể chỉ so sánh **tax ID** giữa PO và hóa đơn mà không đưa tài liệu thanh toán vào.

![Tạo Pipeline](/static/img/matching_fields.png)

Bạn có thể áp dụng **global LLM engine** cho tất cả các trường đối soát. Đặc biệt, bạn cũng có thể tùy chỉnh engine và prompt cho từng trường riêng lẻ, giúp quy trình linh hoạt và có tính động.

![Tạo Pipeline](/static/img/customize_engine.png)

### Bước 2.4: Approval workflow

Chọn luồng phê duyệt mà hóa đơn đã đối soát sẽ đi qua, để đúng người phê duyệt.

Trong bước **Approval workflow**, bạn thấy các luồng phê duyệt đã gắn với pipeline. Nếu chưa gắn luồng nào, mọi hóa đơn sẽ đi vào **Default flow (fallback) — Invoice approval**, do **Owner** của tổ chức phê duyệt.

Để tạo hoặc chỉnh sửa luồng phê duyệt, nhấn **Manage approval flows**.

#### Tạo luồng phê duyệt

1. Nhấn **Manage approval flows** (hoặc vào **Admin** > **Approval Flows**).
2. Nhấn **New**.
3. Nhập **Name** cho luồng, ví dụ *High-value invoice approval*, rồi nhấn **Create**.
4. Trong trình chỉnh sửa luồng, thiết lập **Start Trigger**:
   - **Document type**: loại tài liệu kích hoạt luồng, ví dụ **Invoice**.
   - **Entry conditions**: các điều kiện hóa đơn đã đối soát phải thỏa mãn để vào luồng này. Tất cả điều kiện đều phải khớp (kết hợp bằng AND).
5. Thêm các bước phê duyệt. Với mỗi bước, chọn người phê duyệt:
   - **Role**: tất cả người dùng có vai trò đó, ví dụ **Owner**.
   - **Team**: thành viên của một team.
   - **Specific users**: những người dùng được chọn.
6. Publish luồng.
7. Quay lại bước **Approval workflow** của pipeline và gắn luồng mới vào pipeline.

Khi hóa đơn đã đối soát thỏa mãn điều kiện của một luồng đã gắn, hóa đơn sẽ đi theo luồng đó. Nếu không, hóa đơn đi vào luồng mặc định (fallback). Người phê duyệt sau đó phê duyệt hoặc từ chối kết quả trong [Quản lý matching set](./auto-mapping-matching.md).

### Bước 2.5: Thông báo

Cấu hình thời điểm và cách thức người dùng nhận thông báo:

- Các sự kiện kích hoạt như đối soát thành công, phát hiện ngoại lệ hoặc hoàn tất pipeline.
- Chọn các kênh thông báo như **in-app**, **email** hoặc các phương thức khác.

![Tạo Pipeline](/static/img/noti.png)

### Bước 2.6: Cấu hình outbound

Xác định nơi Autonomous Payment Agent phân phối các kết quả đã đối soát:

- Đẩy kết quả đến nhiều đích song song, chẳng hạn như ERP, phần mềm kế toán hoặc kho dữ liệu.
- Cung cấp **Pull API** để các hệ thống phụ trợ có thể lấy dữ liệu đã đối soát theo nhu cầu.

![Tạo Pipeline](/static/img/outbound.png)

### Bước 2.7: Xem xét và kích hoạt

Sau khi hoàn tất tất cả bước cấu hình, hãy xem xét từng cài đặt trước khi kích hoạt. Autonomous Payment Agent hiển thị bản tóm tắt workflow, cấu hình inbound, cấu hình matching, luồng phê duyệt, thông báo và cấu hình outbound. Xác nhận mọi thứ chính xác, sau đó kích hoạt pipeline.

![Tạo Pipeline](/static/img/review.png)

## Sau khi phát hành

Sau khi pipeline hoạt động, bạn vẫn có thể:
- **Archive** pipeline nếu không còn cần đến
- **Edit** pipeline để cập nhật quy tắc hoặc loại tài liệu.

## Việc cần làm tiếp theo

Nếu bạn đang thiết lập Autonomous Payment Agent lần đầu, hãy chuyển đến [Nhập tài liệu](./documents.md) tiếp theo để tìm hiểu cách thêm hóa đơn, đơn đặt hàng và tệp thanh toán.

Nếu muốn xem xét và quản lý các kết quả đã đối soát, hãy chuyển đến [Quản lý matching set](./auto-mapping-matching.md).
