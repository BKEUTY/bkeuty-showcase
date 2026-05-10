# NỘI DUNG POSTER ĐỒ ÁN TỐT NGHIỆP - HỆ THỐNG BKEUTY

---

## 1. THÔNG TIN CHUNG
*   **Mã đề tài:** [MÃ SỐ ĐỀ TÀI]
*   **Tên đề tài:** XÂY DỰNG HỆ THỐNG THƯƠNG MẠI ĐIỆN TỬ MỸ PHẨM DỰA TRÊN KIẾN TRÚC MICROSERVICES TÍCH HỢP TRÍ TUỆ NHÂN TẠO
*   **Giảng viên hướng dẫn:** [TÊN GVHD]
*   **Sinh viên thực hiện:** [HỌ TÊN SV 1 - MSSV] & [HỌ TÊN SV 2 - MSSV]

---

## 2. TỔNG QUAN HỆ THỐNG
Hệ thống BKeuty là nền tảng thương mại điện tử mỹ phẩm hiện đại, hướng đến tối ưu hóa quy trình nghiệp vụ và cá nhân hóa trải nghiệm người dùng dựa trên nền tảng Microservices và AI.

---

## 3. ĐẶT VẤN ĐỀ VÀ MỤC TIÊU
*   **Thách thức:** Giải quyết bài toán nhất quán dữ liệu trong hệ thống phân tán và nâng cao trải nghiệm mua sắm mỹ phẩm trực tuyến.
*   **Mục tiêu:** Xây dựng hệ thống ổn định, có khả năng mở rộng cao và hỗ trợ tư vấn sản phẩm thông minh thông qua trợ lý ảo.

---

## 4. CÁC CHỨC NĂNG TIÊU BIỂU
*   **Trợ lý ảo AI:** Tư vấn lộ trình chăm sóc da và gợi ý sản phẩm cá nhân hóa dựa trên tình trạng da của người dùng.
*   **Thanh toán tự động:** Tích hợp cổng thanh toán QR (**SePay**) với cơ chế xác thực giao dịch thời gian thực.
*   **Vận chuyển thông minh:** Liên kết đơn vị vận chuyển (**GHN**) để tự động hóa quy trình tính phí và theo dõi vận đơn.
*   **Quản trị chuyên sâu:** Hệ thống Dashboard phân tích doanh thu, quản lý kho hàng và báo cáo tăng trưởng trực quan.
*   **Trải nghiệm đa nền tảng:** Giao diện phản hồi chuẩn UX/UI, hỗ trợ đa ngôn ngữ và tối ưu hóa SEO.

---

## 5. GIẢI PHÁP CÔNG NGHỆ
*   **Kiến trúc:** Microservices triển khai trên nền tảng **AWS** với 10 dịch vụ độc lập.
*   **Quản lý giao dịch:** Áp dụng mô hình **Saga Choreography** qua **Apache Kafka** đảm bảo tính nhất quán dữ liệu liên dịch vụ.
*   **Lưu trữ:** Kết hợp **PostgreSQL** (Dữ liệu quan hệ), **MongoDB** (Dữ liệu phi cấu trúc) và **Redis** (Lưu trữ đệm).
*   **Bảo mật:** Quản lý định danh tập trung với **Keycloak** theo chuẩn OAuth2/OIDC.

---

## 6. KẾT QUẢ THỰC NGHIỆM
*   **Hiệu năng:** Thời gian phản hồi trung bình **~215ms** dưới tải 100 người dùng truy cập đồng thời.
*   **Độ tin cậy:** Cơ chế bù trừ giao dịch của Saga đảm bảo dữ liệu luôn nhất quán ngay cả khi có sự cố tại các nút dịch vụ.
*   **Ứng dụng:** Hoàn thiện luồng nghiệp vụ thực tế từ tìm kiếm, tư vấn AI đến thanh toán và giao hàng.

---

## 7. THÔNG TIN LIÊN HỆ & BẢN QUYỀN
*   **Mã QR:** [Link GitHub/Demo]
*   **Bản quyền:** © 2024 BKEUTY Project - Khoa Khoa học và Kỹ thuật Máy tính - ĐH Bách Khoa TP.HCM (HCMUT).

---

## 8. QUY CÁCH ĐẶT TÊN FILE NỘP
*   **MÃ ĐỀ TÀI_MSSV1-MSSV2.pdf**
