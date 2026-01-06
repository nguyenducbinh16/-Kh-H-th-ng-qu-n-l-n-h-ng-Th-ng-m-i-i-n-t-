# HỆ THỐNG QUẢN LÝ ĐƠN HÀNG THƯƠNG MẠI ĐIỆN TỬ
## 1. Giới thiệu
Dự án này được thực hiện nhằm vận dụng mô hình **Thực thể – Quan hệ (Entity Relationship Diagram – ERD)** 
để phân tích và thiết kế cơ sở dữ liệu cho một hệ thống bán hàng trực tuyến.

Hệ thống cho phép quản lý:
- Khách hàng
- Sản phẩm
- Đơn hàng
- Chi tiết đơn hàng
- Nhân viên xử lý đơn hàng

## 2. Mục tiêu
- Vận dụng mô hình ER để mô tả nghiệp vụ thương mại điện tử
- Phân biệt rõ các mối quan hệ **1–n** và **n–n**
- Chuẩn hóa dữ liệu, tránh dư thừa và sai lệch thông tin
- Làm nền tảng cho việc xây dựng cơ sở dữ liệu trong thực tế

## 3. Mô tả bài toán
Một website bán hàng trực tuyến cần quản lý các thông tin sau:
- Khách hàng đặt đơn hàng
- Mỗi đơn hàng có thể chứa nhiều sản phẩm
- Sản phẩm có thể xuất hiện trong nhiều đơn hàng
- Nhân viên chịu trách nhiệm xử lý đơn hàng

## 4. Các thực thể và thuộc tính

### 4.1. Customer (Khách hàng)
- CustomerID (PK)
- FullName
- Email
- Phone
- Address

### 4.2. Product (Sản phẩm)
- ProductID (PK)
- ProductName
- Price
- Description
- Category

### 4.3. Staff (Nhân viên)
- StaffID (PK)
- FullName
- Position
- HireDate

### 4.4. Order (Đơn hàng)
- OrderID (PK)
- OrderDate
- TotalAmount
- Status
- CustomerID (FK)
- StaffID (FK)

### 4.5. OrderDetail (Chi tiết đơn hàng)
- OrderID (PK, FK)
- ProductID (PK, FK)
- Quantity
- UnitPrice

## 5. Mối quan hệ giữa các thực thể

- Customer (1) —— (n) Order  
  → Một khách hàng có thể đặt nhiều đơn hàng

- Staff (1) —— (n) Order  
  → Một nhân viên xử lý nhiều đơn hàng

- Order (n) —— (n) Product  
  → Được tách thành bảng trung gian OrderDetail

## 6. Sơ đồ ERD
Sơ đồ ERD thể hiện đầy đủ:
- Các thực thể
- Mối quan hệ 1–n, n–n
- Khóa chính (PK) và khóa ngoại (FK)

## 7. Chuẩn hóa dữ liệu
Hệ thống được thiết kế đạt:
- Chuẩn 1NF
- Chuẩn 2NF
- Chuẩn 3NF

Đảm bảo:
- Không dư thừa dữ liệu
- Không phụ thuộc hàm không cần thiết
- Toàn vẹn dữ liệu và dễ mở rộng

## 8. Công cụ sử dụng
- Draw.io / Lucidchart / MySQL Workbench (vẽ ERD)
- GitHub (quản lý mã nguồn)

## 9. Kết luận
Dự án đã mô tả đầy đủ nghiệp vụ quản lý đơn hàng trong thương mại điện tử thông qua mô hình ERD, 
làm nền tảng cho việc xây dựng cơ sở dữ liệu và phát triển hệ thống trong thực tế.

📚 Môn học: Cơ sở dữ liệu  
🏫 Ngành: Công nghệ Thông tin
