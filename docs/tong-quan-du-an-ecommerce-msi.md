# TÀI LIỆU TỔNG QUAN ĐỒ ÁN CUỐI KHOÁ
## Xây dựng hệ thống Thương mại điện tử (E-commerce) cho hãng MSI

---

### 1. Thông tin chung
- **Tên đồ án:** Xây dựng hệ thống thương mại điện tử bán hàng cho hãng MSI (MSI E-commerce Platform)
- **Sinh viên thực hiện:** [Họ tên, MSSV]
- **Lớp / Môn học:** [Điền tên môn học]
- **Giảng viên hướng dẫn:** [Điền tên giảng viên]
- **Thời gian thực hiện:** [Điền mốc thời gian]

---

### 2. Lý do chọn đề tài
MSI (Micro-Star International) là hãng phần cứng máy tính nổi tiếng với các dòng sản phẩm laptop gaming, linh kiện PC (mainboard, VGA, nguồn, case) và thiết bị ngoại vi (chuột, bàn phím, tai nghe). Thị trường bán lẻ các sản phẩm công nghệ, đặc biệt là gaming gear, đang phát triển mạnh tại Việt Nam, kéo theo nhu cầu về một kênh bán hàng trực tuyến chuyên biệt, có khả năng trình bày chi tiết thông số kỹ thuật, so sánh sản phẩm và hỗ trợ khách hàng ra quyết định mua hàng.

Đồ án hướng đến việc xây dựng một hệ thống e-commerce mô phỏng kênh bán hàng chính thức của MSI, áp dụng các kiến thức đã học về phân tích thiết kế hệ thống, lập trình web/phần mềm, cơ sở dữ liệu và bảo mật ứng dụng.

---

### 3. Mục tiêu đồ án
- Xây dựng hệ thống cho phép khách hàng tìm kiếm, xem chi tiết và mua các sản phẩm của MSI (laptop, linh kiện, gaming gear) trực tuyến.
- Xây dựng phân hệ quản trị (admin) để quản lý sản phẩm, đơn hàng, khách hàng, khuyến mãi.
- Áp dụng quy trình phân tích – thiết kế – triển khai phần mềm theo mô hình [MVC / 3-layer / microservices...].
- Đảm bảo các yêu cầu phi chức năng cơ bản: hiệu năng, bảo mật, khả năng mở rộng.

---

### 4. Đối tượng sử dụng
| Đối tượng | Vai trò |
|---|---|
| Khách hàng (Customer) | Tìm kiếm, xem sản phẩm, đặt hàng, theo dõi đơn hàng, đánh giá sản phẩm |
| Quản trị viên (Admin) | Quản lý sản phẩm, danh mục, đơn hàng, khuyến mãi, người dùng |
| Nhân viên bán hàng/CSKH (tuỳ chọn) | Xử lý đơn hàng, hỗ trợ khách hàng |

---

### 5. Phạm vi hệ thống (Scope)
**Chức năng cho khách hàng:**
- Đăng ký / đăng nhập tài khoản
- Duyệt danh mục sản phẩm (laptop, mainboard, VGA, PSU, case, gaming gear...)
- Tìm kiếm & lọc sản phẩm theo thương hiệu dòng sản phẩm, giá, thông số kỹ thuật
- Xem chi tiết sản phẩm (hình ảnh, specs, đánh giá)
- Thêm vào giỏ hàng, thanh toán (đặt hàng)
- Theo dõi trạng thái đơn hàng
- Đánh giá, bình luận sản phẩm

**Chức năng cho quản trị viên:**
- Quản lý sản phẩm & danh mục (CRUD)
- Quản lý đơn hàng (xác nhận, xử lý, huỷ)
- Quản lý người dùng
- Quản lý khuyến mãi / mã giảm giá
- Thống kê báo cáo doanh thu (dashboard)

**Ngoài phạm vi (tuỳ chọn mở rộng sau):**
- Tích hợp cổng thanh toán thật (VNPay/Momo) — có thể làm ở mức mô phỏng (sandbox)
- Ứng dụng di động native

---

### 6. Công nghệ dự kiến sử dụng
> *Điền theo công nghệ nhóm/bạn chọn — ví dụ:*
- **Frontend:** ReactJS / Next.js, TailwindCSS
- **Backend:** Node.js (Express) hoặc Java Spring Boot
- **Cơ sở dữ liệu:** MySQL / PostgreSQL / MongoDB
- **Khác:** JWT (xác thực), Redis (cache), Docker (đóng gói & triển khai)

---

### 7. Kiến trúc tổng quan
Hệ thống được thiết kế theo mô hình [3-layer / Client-Server / Microservices], gồm:
- **Client (Frontend):** giao diện người dùng, giao tiếp với backend qua REST API
- **Server (Backend):** xử lý nghiệp vụ, xác thực, kết nối CSDL
- **Database:** lưu trữ dữ liệu sản phẩm, người dùng, đơn hàng

*(Sơ đồ kiến trúc / sơ đồ use-case / ERD sẽ bổ sung ở bản thiết kế chi tiết.)*

---

### 8. Kế hoạch thực hiện (dự kiến)
| Giai đoạn | Nội dung | Thời gian |
|---|---|---|
| 1 | Khảo sát yêu cầu, phân tích hệ thống | [Tuần 1-2] |
| 2 | Thiết kế CSDL, thiết kế UI/UX | [Tuần 3-4] |
| 3 | Phát triển chức năng khách hàng | [Tuần 5-7] |
| 4 | Phát triển chức năng quản trị | [Tuần 8-9] |
| 5 | Kiểm thử, hoàn thiện, viết báo cáo | [Tuần 10-12] |

---

### 9. Kết quả dự kiến đạt được
- Hệ thống web e-commerce hoạt động đầy đủ chức năng mua – bán cơ bản
- Báo cáo phân tích thiết kế (use-case, ERD, sơ đồ lớp/kiến trúc)
- Mã nguồn đầy đủ kèm hướng dẫn cài đặt, triển khai

---

*Lưu ý: Các mục in [ ] cần được điền cụ thể theo yêu cầu thực tế của môn học và lựa chọn công nghệ của nhóm trước khi gửi giảng viên.*
