# Phân tích vi phạm nguyên tắc S trong SOLID

Đoạn code đang xét đã vi phạm Single Responsibility Principle (SRP), một trong năm nguyên tắc nền tảng của SOLID.

Nội dung cốt lõi của SRP yêu cầu: một class hay một method chỉ nên đảm nhận duy nhất một trách nhiệm, tức là chỉ có một lý do để thay đổi.

Xét trong ngữ cảnh hiện tại, `TransactionService` được thiết kế để phụ trách phần nghiệp vụ giao dịch, bao gồm các công việc như:

- Xử lý các yêu cầu thanh toán
- Kiểm tra trạng thái và thông tin tài khoản
- Tiến hành giao dịch
- Phản hồi kết quả sau khi giao dịch hoàn tất

Vấn đề phát sinh khi đoạn code đo thời gian thực thi được nhúng thẳng vào trong method nghiệp vụ. Lúc này, `TransactionService` không còn chỉ làm nhiệm vụ giao dịch nữa, mà bị gánh thêm việc ghi log hiệu năng.

Hệ quả là một method duy nhất phải kiêm cả hai vai trò: vừa xử lý logic nghiệp vụ, vừa lo phần logging. Cách viết này khiến code trở nên rối rắm, các mối quan tâm bị trộn lẫn vào nhau và việc bảo trì về sau sẽ gặp nhiều khó khăn.
