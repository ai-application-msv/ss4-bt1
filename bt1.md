Đáp án lựa chọn: Phương án B

Sự hiện diện và vai trò của từng thành phần trong Phương án B:

Role (Vai trò): "Hãy đóng vai trò là một Java Senior Developer."

Vai trò: Kích hoạt tư duy Clean Code và định hướng AI sử dụng các tiêu chuẩn thiết kế phần mềm chuyên nghiệp khi tái cấu trúc.

Goal (Mục tiêu): "Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

Vai trò: Đưa ra chỉ thị hành động cực kỳ rõ ràng kèm theo phương pháp giải quyết cụ thể (guard clauses). AI không cần phải tự đoán xem "làm thế nào để code đẹp hơn".

Context (Ngữ cảnh) & Constraint (Ràng buộc): "Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11."

Vai trò: Đây là "tấm khiên" an toàn cho dự án. Ràng buộc này ngăn AI không được phép tự ý thay đổi tên hàm, tham số hoặc kiểu trả về (tránh việc lỗi toàn bộ các module khác đang gọi đến hàm này). Đồng thời, việc chỉ định phiên bản Java 11 giúp đảm bảo tính tương thích của cú pháp.

Format (Định dạng): "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Vai trò: Giúp người dùng ngay lập tức có được đoạn mã sẵn sàng để sao chép (copy-paste) và dễ dàng nắm bắt tư duy tái cấu trúc thông qua phần giải thích.

Phân tích lý do loại trừ các phương án còn lại
Phương án A: "Tái cấu trúc code Java trên để nó đẹp hơn."

Nhược điểm: Hoàn toàn thiếu Vai trò, Ràng buộc và Định dạng. Từ "đẹp hơn" (better/cleaner) là một khái niệm mang tính chủ quan.

Nguy cơ: AI có thể hiểu "đẹp hơn" theo một cách khác với bạn (ví dụ: gộp tất cả if-else thành một biểu thức Toán học dài ngoằng hoặc dùng Toán tử 3 ngôi - Ternary operator lồng nhau). Kết quả là mã nguồn có thể ngắn hơn nhưng lại càng khó đọc và khó bảo trì hơn. AI cũng có thể tự ý đổi tên biến khiến mã nguồn không còn tích hợp được vào hệ thống cũ.

Phương án C: "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

Nhược điểm: Đây là một lỗi sai kinh điển về "ép buộc công cụ sai mục đích". Đoạn mã gốc chỉ xử lý các luồng điều kiện số học và logic boolean đơn thuần, hoàn toàn không dính dáng đến cấu trúc dữ liệu dạng mảng (Array) hay tập hợp (Collection/List).

Nguy cơ: Nếu bạn ép AI dùng Java Stream API cho một bài toán không dành cho nó, AI sẽ bị rơi vào tình trạng "ảo giác" (hallucination) để cố gắng chiều ý bạn. Kết quả sinh ra sẽ là một đoạn mã cực kỳ cồng kềnh, tối nghĩa, sử dụng các thủ thuật (hacky) đi ngược lại hoàn toàn với nguyên lý Clean Code, đồng thời làm giảm hiệu năng thực thi của ứng dụng.