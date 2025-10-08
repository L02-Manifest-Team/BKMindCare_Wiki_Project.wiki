# 🧩 Business Model Canvas — BKMindCare

## 🎯 Overview  
**Project Name:** BKMindCare  
**Slogan:** *Your Mind, Our Care*  
**Description:**  
Ứng dụng tư vấn tâm lý 24/7 dành cho sinh viên Đại học Bách Khoa – ĐHQG TP.HCM.  
Ứng dụng kết nối sinh viên với chuyên gia tâm lý được xác thực bởi trường, đảm bảo tính **an toàn**, **bảo mật**, và **ẩn danh**.  
Người dùng có thể chọn hình thức **chat**, **call**, hoặc **video call**, đặt lịch linh hoạt và nhận đánh giá, theo dõi tiến triển tinh thần qua dashboard cá nhân.

---

## 🧱 Business Model Canvas

| **Key Partners** | **Key Activities** | **Key Resources** |
|------------------|--------------------|-------------------|
| - Phòng Y tế & Phòng Công tác Sinh viên (hỗ trợ xác thực chuyên gia)<br>- Các khoa Tâm lý hoặc CS (đảm bảo quy trình kỹ thuật & nghiệp vụ)<br>- Nhà cung cấp dịch vụ video/chat (Agora, Twilio)<br>- Các tổ chức tài trợ học đường, quỹ sức khỏe tinh thần | - Phát triển & duy trì ứng dụng (mobile + web)<br>- Xác thực & quản lý hồ sơ chuyên gia<br>- Kiểm duyệt nội dung & đảm bảo bảo mật<br>- Quản lý lịch tư vấn, đánh giá, thống kê<br>- Chăm sóc và hỗ trợ người dùng | - Đội phát triển phần mềm (backend, frontend, mobile)<br>- Hạ tầng lưu trữ & bảo mật (PostgreSQL, Redis, S3, TLS)<br>- Hệ thống xác thực chuyên gia & người dùng<br>- Hệ thống phân tích dữ liệu hành vi (Firebase/GA)<br>- Ngân sách và tài nguyên từ nhà trường/tài trợ |

| **Value Propositions** | **Customer Relationships** | **Channels** |
|------------------------|-----------------------------|---------------|
| - Ứng dụng duy nhất kết nối trực tiếp với **chuyên gia được xác thực bởi trường Bách Khoa**.<br>- Hỗ trợ **ẩn danh 24/7** với nhiều danh mục tư vấn (tình cảm, học tập, stress, trầm cảm...).<br>- **Hệ thống xếp hạng chuyên gia minh bạch** giúp người dùng lựa chọn phù hợp.<br>- Dashboard giúp sinh viên **theo dõi tiến triển tinh thần** và đánh giá sau tư vấn. | - Tự phục vụ qua app (onboarding + hướng dẫn rõ ràng)<br>- Chat hỗ trợ & đặt lịch trực tuyến<br>- Bộ phận hỗ trợ khẩn cấp khi có dấu hiệu khủng hoảng tâm lý<br>- Cộng đồng sinh viên & chuyên gia có kiểm duyệt | - App Store / Google Play<br>- Cổng thông tin nội bộ trường (portal, email)<br>- Các kênh mạng xã hội sinh viên (Facebook, Instagram, Zalo...)<br>- Hội thảo, CLB, sự kiện định hướng của trường |

| **Customer Segments** | **Cost Structure** | **Revenue Streams** |
|-----------------------|--------------------|---------------------|
| - **Primary:** Sinh viên Đại học Bách Khoa (18–25 tuổi).<br>- **Secondary:** Sinh viên các trường ĐHQG, giảng viên, nhân viên.<br>- **Tertiary:** Đơn vị giáo dục quan tâm hợp tác chăm sóc sức khỏe tinh thần. | - Chi phí phát triển, vận hành và bảo trì hệ thống<br>- Chi phí xác thực chuyên gia và kiểm duyệt hồ sơ<br>- Chi phí truyền thông và hỗ trợ người dùng<br>- Hạ tầng lưu trữ, video traffic, dữ liệu thống kê | - Tài trợ từ nhà trường / quỹ hỗ trợ học đường<br>- Gói **Premium** (ưu tiên đặt lịch, chọn chuyên gia, báo cáo chi tiết)<br>- Doanh thu từ workshop / sự kiện chia sẻ<br>- Hợp tác với phòng Y tế và tổ chức sức khỏe tâm thần |

---

## 💎 Unique Value Proposition (UVP)

> **BKMindCare giúp sinh viên Bách Khoa tiếp cận tư vấn tâm lý chuyên nghiệp, an toàn và ẩn danh 24/7 thông qua đội ngũ chuyên gia được trường xác thực và hệ thống xếp hạng minh bạch.**

### 🔍 Khác biệt so với các sản phẩm hiện có:

| **Đối thủ** | **Điểm mạnh** | **Điểm yếu** | **BKMindCare nổi bật ở** |
|--------------|----------------|---------------|---------------------------|
| **Woebot / Wysa (quốc tế)** | Ứng dụng chatbot AI, dễ sử dụng | Không có chuyên gia thật, nội dung tiếng Anh, không phù hợp văn hóa VN | Xác thực chuyên gia thật, nội dung tiếng Việt, kết nối trường học |
| **Youper / MindDoc** | Quản lý cảm xúc, gợi ý tự hỗ trợ | Thiếu tương tác người thật, chưa có xác minh | Kết nối chuyên gia và sinh viên thực tế, theo dõi tiến triển cá nhân |
| **Các nhóm hỗ trợ trên mạng xã hội** | Miễn phí, dễ tham gia | Thiếu kiểm duyệt, rủi ro bảo mật | Môi trường an toàn, ẩn danh, kiểm duyệt bởi nhà trường |

### 📈 KPI dự kiến kiểm chứng UVP (giai đoạn thử nghiệm)
- ≥ **200** phiên tư vấn thành công trong 3 tháng đầu  
- ≥ **60%** người dùng đánh giá ≥ 4/5 sao  
- ≥ **50%** người dùng báo cáo “cải thiện tinh thần rõ rệt” (qua khảo sát trước & sau)  
- **D7 retention ≥ 30%**

---


