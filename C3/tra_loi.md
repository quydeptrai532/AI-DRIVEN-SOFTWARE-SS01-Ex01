# C3. Lý do chọn từng hàng trong bảng trường hợp

- **A 09:00 07/12 (`'T2,T4,T6'`):** Đây là mốc giờ hành chính chuẩn có đủ việc hôm nay (`T2`), việc ngày mai (`T4`, `T6`), việc đã xong (`T5`), việc quá hạn (`T1`), việc năm sau (`T7`) và việc không có hạn (`T8`), giúp bắt các bản sai quên kiểm tra `!t.done`, chỉ lấy hôm nay, chỉ lấy ngày mai hoặc thiếu chặn dưới ngày hôm nay.
- **B 06:30 07/12 (`'T2,T4,T6'`):** Chọn mốc sáng sớm trước 07:00 ngay trong cùng ngày 07/12 để làm lộ lỗi lấy ngày theo giờ UTC (chậm hơn giờ Việt Nam 7 tiếng nên bị lùi thành `06/12` và trả về `'T1,T2'` dù lúc 09:00 sáng vẫn ra đúng).
- **C 09:00 31/12 (`'T7'`):** Chọn ngày cuối tháng kiêm cuối năm để bắt bản sai tính ngày mai bằng cách cộng `1` trực tiếp vào số ngày (`2026-12-32`) hoặc lỗi không chuyển sang tháng/năm mới (`2027-01-01` của `T7`).
- **D 09:00 09/12 (`''`):** Chọn ngày không có việc nào đến hạn hôm nay hay ngày mai để kiểm tra kết quả rỗng `''` và bắt lỗi lọc lọt việc quá hạn (`T1`, `T2`, `T4`, `T6`) hoặc xử lý sai `due: null` (`T8`).
- **E 23:30 07/12 (`'T2,T4,T6'`):** Chọn mốc sát nửa đêm để bắt bản sai so sánh hạn với thời điểm giờ-phút hiện tại (bỏ sót `T2` vì đã qua 00:00) cũng như lỗi lệch sang ngày hôm sau theo giờ UTC ở múi giờ như New York.
