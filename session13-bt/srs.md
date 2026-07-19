# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
# Smart E-Shop (Shop AI)

**Project:** Smart E-Shop (Shop AI)  
**Customer:** TechNova Electronics  
**Author:** Thọ - System Analysis & Design  
**Version:** 1.0

---

# 1. Giới thiệu

## 1.1 Mục đích

Tài liệu này mô tả đặc tả yêu cầu phần mềm (Software Requirements Specification - SRS) cho hệ thống Smart E-Shop của công ty TechNova.

Hệ thống được xây dựng nhằm thay thế phương thức quản lý bán hàng bằng Excel và sổ sách sang nền tảng Web Service hiện đại, hỗ trợ bán hàng trực tuyến, quản lý sản phẩm, quản lý người dùng và thống kê doanh thu.

---

## 1.2 Phạm vi

Hệ thống cho phép:

- Khách hàng đăng ký tài khoản
- Đăng nhập hệ thống
- Xem sản phẩm
- Thêm sản phẩm vào giỏ hàng
- Thanh toán đơn hàng
- Quản lý sản phẩm
- Quản lý người dùng
- Phân quyền nhân viên
- Thống kê doanh thu

---

# 2. Phân tích tác nhân (Actors)

## 2.1 Customer (Khách hàng)

### Vai trò

Là người sử dụng hệ thống để mua sắm trực tuyến.

### Trách nhiệm

- Đăng ký tài khoản
- Đăng nhập
- Xem danh sách sản phẩm
- Xem chi tiết sản phẩm
- Thêm sản phẩm vào giỏ hàng
- Thanh toán đơn hàng

---

## 2.2 Staff (Nhân viên kho)

### Vai trò

Quản lý dữ liệu sản phẩm trong hệ thống.

### Trách nhiệm

- Thêm sản phẩm
- Chỉnh sửa sản phẩm
- Xóa sản phẩm

Không được phép:

- Quản lý người dùng
- Xem thống kê doanh thu

---

## 2.3 Manager (Quản lý)

### Vai trò

Là người có quyền quản trị cao nhất trong hệ thống.

### Trách nhiệm

- Quản lý sản phẩm
- Xem báo cáo doanh thu
- Phân quyền nhân viên
- Quản lý người dùng

---

# 3. Phân tích yêu cầu chức năng (Functional Requirements)

## 3.1 Chức năng dùng chung

| Mã | Tên chức năng | Tác nhân | Mô tả | Độ ưu tiên |
|-----|---------------|----------|-------|------------|
| FR01 | Đăng ký tài khoản | Customer | Tạo tài khoản mới | Cao |
| FR02 | Đăng nhập | Customer, Staff, Manager | Đăng nhập hệ thống | Cao |
| FR03 | Đăng xuất | Customer, Staff, Manager | Kết thúc phiên làm việc | Trung bình |

---

## 3.2 Chức năng của Customer

| Mã | Tên chức năng | Tác nhân | Mô tả | Độ ưu tiên |
|-----|---------------|----------|-------|------------|
| FR04 | Xem sản phẩm | Customer | Hiển thị danh sách sản phẩm | Cao |
| FR05 | Xem chi tiết sản phẩm | Customer | Hiển thị thông tin chi tiết | Cao |
| FR06 | Thêm vào giỏ hàng | Customer | Thêm sản phẩm cần mua | Cao |
| FR07 | Quản lý giỏ hàng | Customer | Cập nhật số lượng hoặc xóa sản phẩm | Cao |
| FR08 | Thanh toán | Customer | Đặt mua sản phẩm | Cao |

---

## 3.3 Chức năng của Staff

| Mã | Tên chức năng | Tác nhân | Mô tả | Độ ưu tiên |
|-----|---------------|----------|-------|------------|
| FR09 | Thêm sản phẩm | Staff | Tạo sản phẩm mới | Cao |
| FR10 | Cập nhật sản phẩm | Staff | Chỉnh sửa thông tin sản phẩm | Cao |
| FR11 | Xóa sản phẩm | Staff | Xóa sản phẩm khỏi hệ thống | Cao |

---

## 3.4 Chức năng của Manager

| Mã | Tên chức năng | Tác nhân | Mô tả | Độ ưu tiên |
|-----|---------------|----------|-------|------------|
| FR12 | Xem doanh thu | Manager | Thống kê doanh thu | Cao |
| FR13 | Quản lý người dùng | Manager | Quản lý danh sách nhân viên | Cao |
| FR14 | Phân quyền | Manager | Gán Role cho nhân viên | Cao |

---

# 4. Yêu cầu phi chức năng (Non-Functional Requirements)

| Mã | Tên | Mô tả | Tiêu chuẩn đo lường | Lý do quan trọng |
|-----|------|-------|---------------------|------------------|
| NFR01 | Bảo mật | Người dùng phải xác thực trước khi sử dụng chức năng | JWT Authentication, HTTPS, mật khẩu mã hóa BCrypt | Bảo vệ dữ liệu khách hàng |
| NFR02 | Phân quyền | Chỉ người có quyền mới được truy cập API | Spring Security RBAC, JWT Role | Ngăn truy cập trái phép |
| NFR03 | Hiệu năng | API phải phản hồi nhanh | Thời gian phản hồi < 2 giây với 10.000 request đồng thời | Đảm bảo trải nghiệm người dùng |
| NFR04 | Khả năng mở rộng | Hệ thống hỗ trợ số lượng lớn người dùng | Có thể scale ngang bằng Load Balancer | Phục vụ nhu cầu phát triển lâu dài |
| NFR05 | Độ sẵn sàng | Hệ thống hoạt động liên tục | Uptime ≥ 99.9% | Hạn chế gián đoạn dịch vụ |
| NFR06 | Toàn vẹn dữ liệu | Dữ liệu không bị mất hoặc sai lệch | Giao dịch sử dụng Transaction, ràng buộc khóa ngoại | Đảm bảo tính chính xác |
| NFR07 | Khả năng bảo trì | Mã nguồn dễ nâng cấp | Áp dụng Layered Architecture, DTO, Repository Pattern | Giảm chi phí bảo trì |
| NFR08 | Kiểm tra dữ liệu | Dữ liệu đầu vào phải hợp lệ | Bean Validation (@NotBlank, @Positive...) | Tránh dữ liệu không hợp lệ |
| NFR09 | Khả năng phục hồi | Hệ thống xử lý lỗi hợp lý | Exception Handler trả về JSON | Tăng trải nghiệm người dùng |
| NFR10 | Hiệu quả truy vấn CSDL | Hạn chế truy vấn dư thừa | FetchType.LAZY + EntityGraph giải quyết N+1 Query | Tăng tốc truy vấn |

---

# 5. Tóm tắt quyền của các tác nhân

| Chức năng | Customer | Staff | Manager |
|------------|----------|--------|----------|
| Đăng ký | ✔ | ✖ | ✖ |
| Đăng nhập | ✔ | ✔ | ✔ |
| Xem sản phẩm | ✔ | ✔ | ✔ |
| Quản lý giỏ hàng | ✔ | ✖ | ✖ |
| Thanh toán | ✔ | ✖ | ✖ |
| Thêm sản phẩm | ✖ | ✔ | ✔ |
| Sửa sản phẩm | ✖ | ✔ | ✔ |
| Xóa sản phẩm | ✖ | ✔ | ✔ |
| Quản lý người dùng | ✖ | ✖ | ✔ |
| Phân quyền | ✖ | ✖ | ✔ |
| Xem doanh thu | ✖ | ✖ | ✔ |

---

# 6. Kết luận

Qua quá trình phân tích yêu cầu từ khách hàng, hệ thống Smart E-Shop bao gồm ba nhóm tác nhân chính:

- Customer
- Staff
- Manager

Hệ thống đáp ứng:

- 14 yêu cầu chức năng (Functional Requirements)
- 10 yêu cầu phi chức năng (Non-Functional Requirements)

Các yêu cầu trên sẽ là cơ sở để xây dựng:

- Use Case Diagram
- ER Diagram
- Database Design
- Spring Security + JWT
- RESTful API
- Spring Boot Backend

đảm bảo đáp ứng đầy đủ nghiệp vụ của TechNova và phù hợp với mô hình phát triển Web Service hiện đại.