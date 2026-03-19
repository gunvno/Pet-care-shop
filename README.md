# 🐾 Pet Care Shop

> Hệ thống quản lý cửa hàng thú cưng — bao gồm Website khách hàng, Trang quản trị CMS và Backend API.

## 📁 Cấu trúc dự án

```
Pet_care_shop/
├── pet_shop_React/      # 🛒 Website khách hàng (React)
├── CMS_Pet_Shop/        # 📊 Trang quản trị CMS (React + Vite)
└── pet_shop_nhom20/     # ⚙️ Backend API (Spring Boot)
```

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| **Frontend (Khách hàng)** | React 18, Bootstrap 5, React Router 6, Axios, React Query |
| **Frontend (CMS Admin)** | React 19, Vite, TailwindCSS 4, TypeScript, ApexCharts, i18n |
| **Backend API** | Spring Boot 3.5, Java 21, Spring Security (JWT/OAuth2), JPA/Hibernate |
| **Cơ sở dữ liệu** | MySQL |
| **Lưu trữ ảnh** | Cloudinary |
| **API Docs** | Swagger (SpringDoc OpenAPI) |
| **Khác** | MapStruct, Lombok, ModelMapper, Thymeleaf (email template), Apache POI (Excel) |

## 🚀 Hướng dẫn cài đặt

### Yêu cầu

- **Node.js** >= 18
- **Java** 21
- **Maven** >= 3.9
- **MySQL** >= 8.0

---

### 1. Backend — `pet_shop_nhom20`

```bash
cd pet_shop_nhom20

# Tạo file cấu hình (sao chép từ mẫu hoặc tự tạo)
# Chỉnh sửa: src/main/resources/application.properties
# Cấu hình: MySQL, Cloudinary, Mail, JWT secret, ...

# Chạy ứng dụng
./mvnw spring-boot:run
```

> API mặc định chạy tại: `http://localhost:8080`
> Swagger UI: `http://localhost:8080/swagger-ui.html`

---

### 2. Frontend khách hàng — `pet_shop_React`

```bash
cd pet_shop_React
npm install
npm start
```

> Chạy tại: `http://localhost:3000`

---

### 3. CMS Admin — `CMS_Pet_Shop`

```bash
cd CMS_Pet_Shop
npm install

# Tạo file .env với nội dung:
# VITE_CLOUDINARY_UPLOAD_PRESET=your_preset
# VITE_CLOUDINARY_CLOUD_NAME=your_cloud_name

npm run dev
```

> Chạy tại: `http://localhost:5173`

## 📌 Tính năng chính

### 🛒 Website khách hàng
- Xem danh sách sản phẩm, chi tiết sản phẩm
- Giỏ hàng & thanh toán
- Đăng ký / Đăng nhập (JWT)
- Quản lý địa chỉ giao hàng
- Nhận nuôi thú cưng (Adopt)

### 📊 CMS Admin
- Dashboard thống kê
- Quản lý sản phẩm (CRUD, upload ảnh Cloudinary)
- Quản lý đơn hàng
- Quản lý người dùng
- Quản lý nhận nuôi thú cưng
- Xuất dữ liệu Excel
- Đa ngôn ngữ (i18n)

### ⚙️ Backend API
- RESTful API
- Xác thực & phân quyền JWT + OAuth2
- Upload ảnh qua Cloudinary
- Gửi email (xác nhận, quên mật khẩu, nhận nuôi)
- Swagger API Documentation
- Caching (Caffeine)

## 👥 Nhóm phát triển

**Nhóm 20** — Đồ án môn học

## 📄 License

Dự án phục vụ mục đích học tập.
