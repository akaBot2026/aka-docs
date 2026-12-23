---
id: google-user-data-privacy-notice
title: Thông báo về Quyền riêng tư đối với Dữ liệu Người dùng Google
sidebar_label: Thông báo về Quyền riêng tư đối với Dữ liệu Người dùng Google
sidebar_position: 1
description: Cách Akabot truy cập, sử dụng, lưu trữ, chia sẻ và xóa dữ liệu nhận được qua đăng nhập bằng Google và các kết nối Google.
displayed_sidebar: legalSidebar
---

# Thông báo về Quyền riêng tư đối với Dữ liệu Người dùng Google

Thông báo này giải thích cách FPT IS COMPANY LIMITED ("Akabot", "chúng tôi") truy cập, sử dụng, lưu trữ và chia sẻ dữ liệu người dùng Google trong Akabot Suite. Thông báo này bổ sung cho [Chính sách Quyền riêng tư và Xử lý Dữ liệu](../privacy-and-data-processing-policy.md). Nếu hai văn bản có nội dung khác nhau về dữ liệu người dùng Google, Mục 10.1 của Chính sách Quyền riêng tư và Xử lý Dữ liệu được áp dụng.

Thông báo này áp dụng cho hai tính năng:

- **Đăng nhập bằng Google**, dùng để xác định danh tính của bạn.
- **Kết nối Google** trong Integration Service, cho phép các quy trình tự động của công ty bạn làm việc với Gmail, Lịch, Drive, Trang tính và Tài liệu.

Thông báo này áp dụng khi các tính năng trên sử dụng ứng dụng khách OAuth của Google do Akabot vận hành. Nếu công ty bạn sử dụng ứng dụng khách OAuth hoặc tài khoản dịch vụ riêng, các điều khoản về quyền riêng tư của công ty bạn cũng được áp dụng.

## 1. Dữ liệu chúng tôi truy cập

**Đăng nhập bằng Google** sử dụng `openid`, `profile` và `email`: mã định danh tài khoản Google, địa chỉ email, tên và hồ sơ cơ bản của bạn, bao gồm tên miền Google Workspace nếu có.

**Kết nối Google** chỉ truy cập dữ liệu dưới đây sau khi bạn kết nối tài khoản. Google hiển thị các quyền trước, và bạn có thể từ chối một số quyền. Các hành động có thể thực hiện phụ thuộc vào quyền bạn cấp. Kết nối cũng sử dụng `openid` và `email` để xác định tài khoản được kết nối.

| Kết nối | Quyền của Google | Quy trình tự động có thể làm gì |
| --- | --- | --- |
| Gmail | `https://mail.google.com/` | Đọc, tìm kiếm, gửi, trả lời, chuyển tiếp, gắn nhãn, di chuyển và xóa email, kể cả xóa vĩnh viễn; tạo thư nháp; đọc tệp đính kèm |
| Gmail (tùy chọn) | `calendar.events` | Đọc, tạo, cập nhật và xóa sự kiện trên lịch, phản hồi lời mời |
| Gmail (tùy chọn) | `calendar.calendarlist.readonly` | Liệt kê các lịch trong danh sách lịch của bạn |
| Gmail (tùy chọn) | `gmail.settings.basic` | Bật hoặc tắt trả lời tự động |
| Gmail (tùy chọn) | `drive.readonly` | Đọc tệp trên Drive để đính kèm vào email |
| Google Drive | `drive` | Tìm kiếm, đọc, tải lên, tải xuống, sao chép, di chuyển, chia sẻ và xóa tệp và thư mục, quản lý quyền truy cập và nhãn |
| Google Drive (tùy chọn) | `drive.labels.readonly` | Liệt kê các nhãn của Drive |
| Google Trang tính | `spreadsheets` | Đọc, tạo, chỉnh sửa và xóa nội dung trong bảng tính |
| Google Trang tính | `drive.metadata.readonly` | Tìm và liệt kê bảng tính |
| Google Trang tính (tùy chọn) | `drive.file` | Làm việc với các tệp Drive được dùng với Akabot, bao gồm chuyển bảng tính vào thùng rác hoặc xóa vĩnh viễn |
| Google Trang tính (tùy chọn) | `drive` | Làm việc với bảng tính trong mọi thư mục Drive |
| Google Tài liệu | `documents` | Đọc, tạo và chỉnh sửa tài liệu |
| Google Tài liệu (tùy chọn) | `drive.metadata.readonly` | Tìm và liệt kê tài liệu |
| Google Tài liệu (tùy chọn) | `drive.file` | Xuất, sao chép và chuyển vào thùng rác các tài liệu được dùng với Akabot |
| Google Tài liệu (tùy chọn) | `drive` | Làm việc với tài liệu không do Akabot tạo và trong mọi thư mục Drive |

Người tạo kết nối có thể xem các quyền được yêu cầu, thêm hoặc bỏ các quyền tùy chọn trước khi chuyển sang Google. Một số quyền tùy chọn được chọn sẵn.

Kết nối Gmail cũng cung cấp hành động gửi yêu cầu HTTP, mà quy trình tự động có thể dùng cho các yêu cầu khác trong phạm vi quyền đã cấp.

Google có thể mô tả một quyền rộng hơn các hành động nêu tại đây. Kết nối cũng có thể theo dõi các thay đổi, chẳng hạn như email, sự kiện trên lịch, tệp hoặc hàng mới trong bảng tính, để khởi chạy quy trình tự động do công ty bạn thiết lập. Chúng tôi không nhận được mật khẩu Google của bạn.

## 2. Cách chúng tôi sử dụng dữ liệu

Chúng tôi chỉ sử dụng dữ liệu người dùng Google để:

- đăng nhập cho bạn, tạo hoặc liên kết tài khoản của bạn, và cập nhật tên cùng địa chỉ email của bạn;
- tạo, kiểm tra và duy trì các kết nối mà bạn cho phép;
- thực hiện các hành động và trình kích hoạt do bạn hoặc công ty bạn cấu hình, kể cả khi bạn không đăng nhập;
- hiển thị lịch sử hoạt động và khắc phục lỗi;
- bảo vệ an toàn cho dịch vụ và tuân thủ pháp luật.

Chúng tôi không sử dụng dữ liệu người dùng Google để quảng cáo, đánh giá mức độ tín nhiệm tín dụng hoặc cho vay. Chúng tôi không sử dụng dữ liệu này để tạo, huấn luyện hoặc cải thiện các mô hình trí tuệ nhân tạo hoặc học máy.

## 3. Dữ liệu chúng tôi lưu trữ

- **Thông tin tài khoản:** mã định danh tài khoản Google, địa chỉ email và tên của bạn.
- **Thông tin xác thực của kết nối:** mã truy cập và mã làm mới, được mã hóa khi lưu trữ.
- **Lịch sử hoạt động:** dữ liệu đầu vào và kết quả của các hành động, và các sự kiện kích hoạt. Các dữ liệu này có thể chứa nội dung từ Google, chẳng hạn như nội dung email, thông tin tệp, giá trị trong bảng tính hoặc nội dung tài liệu.
- **Trạng thái trình kích hoạt:** thông tin cần thiết để phát hiện thay đổi; với Google Trang tính, thông tin này có thể bao gồm giá trị của vùng được theo dõi.
- **Nhật ký dịch vụ và nhật ký kiểm toán:** thông tin kỹ thuật, mã định danh tài khoản và thời điểm diễn ra sự kiện.

Các quy trình tự động của công ty bạn có thể lưu trữ dữ liệu ở nơi khác, thuộc quyền kiểm soát của công ty bạn.

## 4. Chia sẻ dữ liệu

Chúng tôi không bán dữ liệu người dùng Google. Chúng tôi chỉ chuyển dữ liệu này:

- cho người dùng được phép, quản trị viên, quy trình tự động và robot của công ty bạn. Một kết nối có thể được chia sẻ với người khác trong tổ chức của bạn; khi đó quy trình tự động của họ hoạt động với quyền truy cập bạn đã cấp;
- cho các dịch vụ mà công ty bạn lựa chọn trong quy trình tự động, chẳng hạn như một ứng dụng khác hoặc nhà cung cấp AI, để cung cấp tính năng mà bạn hoặc công ty bạn đã bật và với sự đồng ý cần thiết. Xem [Phụ lục Sử dụng và Xử lý Dữ liệu AI](../ai-services-and-data-processing-addendum.md);
- cho các nhà cung cấp dịch vụ lưu trữ hoặc vận hành Akabot Suite cho chúng tôi, theo nghĩa vụ bảo mật thông tin và bảo vệ dữ liệu;
- vì mục đích an ninh hoặc khi pháp luật yêu cầu;
- trong trường hợp sáp nhập, mua lại hoặc bán tài sản, sau khi có sự đồng ý rõ ràng trước đó của bạn.

Nhân sự của chúng tôi không đọc dữ liệu người dùng Google, trừ khi bạn xác nhận đồng ý cho xem dữ liệu cụ thể, việc đó là cần thiết vì mục đích an ninh hoặc để tuân thủ pháp luật, hoặc dữ liệu đã được tổng hợp và ẩn danh để phục vụ hoạt động nội bộ.

## 5. Sử dụng hạn chế (Limited Use)

Việc sử dụng thông tin nhận được từ các phạm vi quyền của Google Workspace sẽ tuân thủ [Chính sách Dữ liệu Người dùng của Dịch vụ API Google](https://developers.google.com/terms/api-services-user-data-policy), bao gồm các yêu cầu về Sử dụng hạn chế (Limited Use).

Tuyên bố gốc bằng tiếng Anh: "The use of information received from Google Workspace scopes will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements."

## 6. Bảo mật

Dữ liệu được mã hóa khi truyền, và thông tin xác thực của kết nối được mã hóa khi lưu trữ. Quyền truy cập được giới hạn theo nhu cầu công việc. Akabot kiểm thử bảo mật các sản phẩm của mình, bao gồm kiểm thử xâm nhập hằng năm và trước các bản phát hành lớn.

## 7. Lưu giữ và xóa dữ liệu

- **Kết nối:** việc xóa một kết nối sẽ xóa thông tin xác thực đã lưu của kết nối đó khỏi Integration Service. Lịch sử hoạt động trước đó không bị xóa cùng lúc.
- **Lịch sử hoạt động và sự kiện kích hoạt:** không bị xóa tự động sau một khoảng thời gian cố định; được xóa khi có yêu cầu như nêu bên dưới.
- **Nhật ký dịch vụ và nhật ký kiểm toán:** được lưu giữ trong thời gian cần thiết cho mục đích bảo mật, xử lý sự cố và tuân thủ pháp luật.
- **Thông tin tài khoản:** được lưu giữ trong thời gian tài khoản được sử dụng, và sau đó chỉ trong thời gian cần thiết để đáp ứng nghĩa vụ pháp lý hoặc giải quyết tranh chấp.
- **Bản sao lưu:** được xóa theo chu kỳ luân chuyển sao lưu thông thường.

Để yêu cầu truy cập, chỉnh sửa hoặc xóa dữ liệu người dùng Google, vui lòng liên hệ quản trị viên của công ty bạn hoặc support@akabot.com. Chúng tôi sẽ phản hồi trong thời gian hợp lý và theo quy định của pháp luật. Một số bản ghi có thể được lưu giữ khi pháp luật yêu cầu.

Bạn có thể gỡ bỏ quyền truy cập của Akabot bất cứ lúc nào tại https://myaccount.google.com/connections. Việc này ngăn truy cập tiếp theo nhưng không xóa dữ liệu đã lưu; vui lòng sử dụng thông tin liên hệ ở trên để yêu cầu xóa.

## 8. Thay đổi và liên hệ

Chúng tôi sẽ công bố các thay đổi trên trang này. Nếu thay đổi cách sử dụng dữ liệu người dùng Google, chúng tôi sẽ thông báo cho bạn và xin sự đồng ý trước khi sử dụng dữ liệu theo cách mới.

FPT IS COMPANY LIMITED
Quyền riêng tư: support@akabot.com
Trang web: https://akabot.com
