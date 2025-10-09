## 🌱 MVP Features

### 🎯 Mục tiêu lựa chọn
Các tính năng MVP (Minimum Viable Product) được lựa chọn dựa trên **ma trận Impact–Effort**, nhằm:
- Tập trung vào **những tính năng có tác động cao nhất đến người dùng** (đặc biệt là sinh viên Bách Khoa).
- Đồng thời **có mức độ triển khai kỹ thuật khả thi** trong giai đoạn đầu.
- Mục tiêu của MVP: **xác nhận nhu cầu thực tế**, **đo lường mức độ chấp nhận**, và **xây dựng niềm tin ban đầu** giữa người dùng với ứng dụng.

---

### 📊 Impact–Effort Matrix

<img width="640" height="361" alt="image" src="https://github.com/user-attachments/assets/95577c49-89db-4fd9-b8e0-4417b32e677a" />

---

### 💬 1. Chat ẩn danh với chuyên gia
**Lý do chọn:**  
- Đây là **tính năng có tác động tâm lý mạnh nhất** — giúp sinh viên dễ dàng chia sẻ cảm xúc thật mà không sợ bị phán xét.  
- **Giá trị cốt lõi** của ứng dụng nằm ở niềm tin và sự an toàn mà nó mang lại.  
- Việc triển khai kỹ thuật (chat real-time + ẩn danh) có thể thực hiện sớm bằng **Firebase hoặc WebSocket**.  

**Tác động:** Xây dựng lòng tin, tăng tỷ lệ giữ chân người dùng.  
**Nỗ lực:** Trung bình.  

---

### 🗓️ 2. Đặt lịch với chuyên gia tâm lý
**Lý do chọn:**  
- Giúp sinh viên chuyển từ trò chuyện tạm thời sang **tư vấn chuyên sâu có lộ trình**.  
- Cung cấp **giá trị thực tế và bền vững** – không chỉ giải tỏa cảm xúc, mà còn hướng tới trị liệu dài hạn.  
- Dễ tích hợp với **calendar API** và **thông báo tự động** trong giai đoạn MVP.

**Tác động:** Cao – tăng niềm tin, gắn kết chuyên gia & sinh viên.  
**Nỗ lực:** Trung bình.  

---

### 📆 3. Check-in cảm xúc hằng ngày
**Lý do chọn:**  
- Tính năng **đơn giản nhưng duy trì thói quen sử dụng** ứng dụng mỗi ngày.  
- Giúp người dùng **tự nhận thức và theo dõi cảm xúc** theo thời gian.  
- Dữ liệu này cũng hỗ trợ cho chuyên viên trong việc phân tích tình trạng tâm lý.  

**Tác động:** Trung bình.  
**Nỗ lực:** Thấp – có thể thực hiện bằng form hoặc biểu tượng cảm xúc chọn nhanh.  

---

## ✅ Tổng kết lý do lựa chọn
Ba tính năng trên được chọn làm **MVP** vì:
1. **Tập trung giải quyết vấn đề cốt lõi** của sinh viên Bách Khoa – khó chia sẻ, áp lực tâm lý cao, cần môi trường an toàn.  
2. **Chi phí và thời gian triển khai hợp lý**, có thể hoàn thiện trong các sprint đầu.  
3. **Tạo nền tảng để mở rộng về sau**: các tính năng khác (forum, AI nâng cao) sẽ phát huy tối đa khi đã có dữ liệu và người dùng thật.  
