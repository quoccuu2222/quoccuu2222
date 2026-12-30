# Xin chào, mình là Quốc (`@quoccuu2222`)

Mình là lập trình viên quan tâm đến **Full-stack Web / Mobile**, **Data Engineering & Machine Learning**, và **IoT**.

## Kỹ năng & Công nghệ

- **Backend & Web:** C#, ASP.NET MVC 5, .NET Framework 4.8, SignalR, FastAPI, Flask, REST API, JWT
- **Mobile:** Flutter, Dart
- **Data & AI:** Python, PySpark, Hadoop HDFS, MapReduce, XGBoost, scikit-learn, pandas, NumPy, Node2Vec
- **Database:** SQL Server (T-SQL)
- **IoT / Embedded:** C++, ESP32, DHT22, Blynk Cloud, PlatformIO, Wokwi
- **Frontend & Tools:** HTML, CSS, JavaScript, Git/GitHub

## Dự án nổi bật

### 1. [QL_KhamChuaBenhNgoaiTru](https://github.com/quoccuu2222/QL_KhamChuaBenhNgoaiTru) *(Dự án nhóm — 21 commits)*
Hệ thống quản lý khám chữa bệnh ngoại trú gồm **Web ASP.NET MVC 5**, **SQL Server**, **Flutter Mobile (`app_kcb`)** và **AI FastAPI (Node2Vec)** gợi ý thuốc.

**Đóng góp chính của mình** (fork từ [`LeBao403/QL_KhamChuaBenhNgoaiTru`](https://github.com/LeBao403/QL_KhamChuaBenhNgoaiTru)):
- Xây dựng **mô hình AI gợi ý thuốc từ bệnh** (nâng cấp 3 trường hợp gợi ý) và giao diện gợi ý thuốc-thuốc.
- Phát triển **module Bác sĩ**: giao diện khám bệnh, validation chỉ số sinh hiệu, bắt buộc nhập triệu chứng/bệnh/số lượng, luồng chỉ định CLS nhiều phòng và bảng xem lịch sử khám.
- Phát triển chức năng **Home / Đăng nhập**, **Quản lý thuốc (Admin)** và sửa lỗi luồng **thanh toán một phần** (`CT_HD_DT`).
- Sửa lỗi **API Mobile / JWT** và tinh chỉnh giao diện ứng dụng **Flutter**.

### 2. [FlightDelay-BigData-Analytics](https://github.com/quoccuu2222/FlightDelay-BigData-Analytics)
Hệ thống phân tích dữ liệu lớn và dự đoán chuyến bay bị trễ kết hợp **Hadoop HDFS**, **PySpark**, **MapReduce**, **XGBoost** và **Flask**.
- Web UI quản lý HDFS (duyệt file, upload, tạo thư mục, download/nén zip, xóa).
- Phân tích PySpark: tỷ lệ chuyến bay trễ theo sân bay (Top 10), tỷ trọng 5 nguyên nhân độ trễ, `word_count`, `line_count`.
- Pipeline **XGBoost 2 giai đoạn**: dự đoán khả năng trễ (`DepDelay > 15` phút) và phân loại nguyên nhân chính (`Carrier`, `Weather`, `NAS`, `Security`, `LateAircraft`).

### 3. [Cam_Bien_Nhiet_Do_Do_Am](https://github.com/quoccuu2222/Cam_Bien_Nhiet_Do_Do_Am)
Hệ thống IoT giám sát nhiệt độ và độ ẩm theo thời gian thực với **ESP32**, **DHT22**, **Blynk Cloud** và mô phỏng **Wokwi** (PlatformIO).
- Đọc và gửi dữ liệu nhiệt độ/độ ẩm mỗi 2 giây, kiểm tra lỗi cảm biến.
- Tự động bật cảnh báo khi nhiệt độ vượt ngưỡng `40°C` (`V3`) và hỗ trợ điều khiển từ ứng dụng Blynk (`V2`).

---

📫 *Liên hệ:* Bạn có thể kết nối trực tiếp qua [GitHub](https://github.com/quoccuu2222).
