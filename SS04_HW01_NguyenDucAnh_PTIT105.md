## BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)

### 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

### 2. Phân tích chi tiết phương án B
Phương án B hội tụ đầy đủ và chi tiết 5 thành phần cốt lõi của một Prompt chất lượng cao:

- **Vai trò (Role):** "Hãy đóng vai trò là một Java Senior Developer" ➔ Xác định rõ tư duy, trình độ, cách tiếp cận vấn đề của một kỹ sư phần mềm dày dặn kinh nghiệm, đảm bảo code sinh ra chuẩn Clean Code.
- **Mục tiêu (Objective):** "tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)" ➔ Chỉ rõ hành động cụ thể cần làm và đích danh kỹ thuật refactor cần áp dụng, không chung chung.
- **Ngữ cảnh (Context):** Được gắn với đoạn mã nguồn đầu vào (class `DiscountService` bị lồng `if-else` quá sâu cần xử lý).
- **Ràng buộc (Constraint):** "Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11" ➔ Yếu tố then chốt để ngăn chặn AI "ảo giác" tự ý thay đổi logic hoặc dùng cú pháp của phiên bản Java mới hơn (như Java 14+ switch expressions) không tương thích với dự án.
- **Định dạng đầu ra (Format):** "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt" ➔ Đảm bảo đầu ra chuẩn chỉnh, có thể copy-paste sử dụng ngay, và dev cũng có thể review lại phần giải thích.

### 3. Phân tích lý do loại trừ các phương án còn lại

**Phương án A:** *"Tái cấu trúc code Java trên để nó đẹp hơn."*
- **Nhược điểm:** Quá sơ sài, chung chung. Thiếu vắng hoàn toàn các yếu tố định hướng: Vai trò, Ràng buộc, Định dạng.
- **Nguy cơ:** Khái niệm "đẹp hơn" rất cảm tính và chủ quan đối với AI. AI có thể giải quyết bằng cách gộp tất cả điều kiện vào 1 dòng dài ngoằng, hoặc lạm dụng toán tử ba ngôi (ternary operator `? :`) khiến code trở nên rối mắt hơn cả ban đầu thay vì dùng guard clauses. Rủi ro thay đổi hành vi logic là rất cao do không có ràng buộc.

**Phương án C:** *"Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."*
- **Nhược điểm:** Mắc lỗi sai cơ bản về thiết kế phần mềm (Anti-pattern) và đưa ra chỉ dẫn kỹ thuật sai lệch cho AI.
- **Nguy cơ:** Java Stream API được thiết kế chuyên biệt để xử lý các luồng dữ liệu dạng tập hợp (Collections, Arrays, I/O...), **tuyệt đối không dùng** để thay thế logic rẽ nhánh điều kiện thông thường cho các biến nguyên thủy (như `String type, double amount`). Nếu ép buộc AI dùng Stream API, nó sẽ tạo ra những đoạn code "gượng ép", lố bịch, sai mục đích và gây suy giảm hiệu năng nghiêm trọng. Ngoài ra, mục tiêu "ngắn gọn nhất có thể" (code golf) thường đi ngược lại với nguyên lý Clean Code (dễ đọc, dễ bảo trì).
