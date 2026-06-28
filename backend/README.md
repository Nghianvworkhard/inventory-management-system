# IMS Backend - Hệ Thống Quản Lý Kho Hàng (Inventory Management System)

Dự án **IMS Backend** là nền tảng API cung cấp nghiệp vụ quản trị kho hàng doanh nghiệp chuyên sâu. Dự án được xây dựng dựa trên kiến trúc Modular vững chắc của **NestJS**, kết hợp với **TypeScript** và cơ sở dữ liệu **PostgreSQL** để đảm bảo khả năng mở rộng (scalability), hiệu năng cao và độ ổn định lâu dài cho doanh nghiệp.

---

## Tính Năng Chính (Key Features)

- **Quản lý Hệ thống & Phân quyền (Authentication & Authorization):**
  - Xác thực người dùng qua mã hóa JSON Web Token (JWT) an toàn.
  - Phân quyền theo vai trò (Role-Based Access Control - RBAC) như: Quản trị viên (Admin), Quản lý kho (Warehouse Manager), Nhân viên (Staff).
- **Quản lý Danh mục & Sản phẩm (Inventory & Products):**
  - Quản lý thông tin chi tiết sản phẩm: mã SKU, đơn vị tính, giá bán, giá nhập, ảnh sản phẩm, danh mục sản phẩm.
  - Kiểm soát định mức tồn kho tối thiểu/tối đa, cảnh báo tự động khi sản phẩm sắp hết hàng.
- **Quản lý Đối tác & Nhà cung cấp (Suppliers & Customers):**
  - Lưu trữ thông tin nhà cung cấp, đối tác vận chuyển và khách hàng.
  - Theo dõi lịch sử giao dịch và công nợ cơ bản.
- **Quy trình Nhập/Xuất kho (Inbound & Outbound Logistics):**
  - Tạo và phê duyệt phiếu nhập kho (Purchase Orders / Inbound).
  - Tạo và phê duyệt phiếu xuất kho (Sales Orders / Outbound).
  - Cập nhật số lượng tồn kho tự động theo thời gian thực (Real-time stock adjustment) ngay khi giao dịch thành công.
- **Báo cáo & Thống kê (Reporting & Analytics):**
  - API thống kê giá trị tồn kho hiện tại, doanh thu xuất/nhập kho theo khoảng thời gian.
  - Thống kê sản phẩm bán chạy nhất, sản phẩm tồn kho lâu ngày.

---

## Kiến Trúc Công Nghệ (Technology Stack)

* **Framework chính:** [NestJS](https://nestjs.com/) (v11.x) - Progressive Node.js framework.
* **Cơ sở dữ liệu:** [PostgreSQL](https://www.postgresql.org/) (Hệ quản trị CSDL quan hệ tin cậy cho doanh nghiệp).
* **ORM:** [TypeORM](https://typeorm.io/) - Đồng bộ schema tự động, hỗ trợ tối ưu các truy vấn SQL phức tạp.
* **Xác thực:** [Passport.js](http://www.passportjs.org/) & [JWT](https://jwt.io/) (JSON Web Tokens) kết hợp mã hóa mật khẩu bằng `bcrypt`.
* **Kiểm định dữ liệu (Validation):** `class-validator` và `class-transformer` đảm bảo lọc và kiểm định dữ liệu nghiêm ngặt từ client gửi lên.

---

## Cấu Trúc Thư Mục Nguồn (Source Folder Structure)

backend/
├── src/
│   ├── common/             # Các middleware, interceptor, filter, decorator dùng chung
│   ├── config/             # Cấu hình hệ thống (database, app, jwt, cors, v.v.)
│   ├── database/           # Chứa các file cấu hình db, migrations và seed dữ liệu mẫu
│   │   ├── migrations/     # Các file migrations quản lý phiên bản database schema
│   │   └── seeds/          # Seed dữ liệu mặc định (Admin user, Roles, Mẫu sản phẩm)
│   ├── modules/            # Chứa các Module nghiệp vụ (Ví dụ: auth, users, products, orders)
│   ├── utils/              # Các hàm tiện ích hỗ trợ định dạng dữ liệu, helpers
│   ├── main.ts             # Điểm khởi chạy của ứng dụng (Application bootstrap)
│   └── app.module.ts       # Module gốc cấu hình luồng import chính của ứng dụng
├── test/                   # Thư mục kiểm thử (E2E Tests)
└── nest-cli.json           # Cấu hình NestJS CLI

---

## Hướng Dẫn Cài Đặt & Chạy Local (Installation Guide)

### 1. Yêu cầu Hệ thống
* **Node.js**: Phiên bản LTS mới nhất (Khuyến nghị >= v18.x.x)
* **PostgreSQL**: Phiên bản >= 14.x
* **NPM** hoặc **Yarn**

### 2. Tải mã nguồn và Cài đặt thư viện

# Cài đặt các thư viện phụ thuộc
$ npm install


### 3. Cấu hình biến môi trường
Tạo file `.env` từ file mẫu `.env.example`:
# Trên Windows (PowerShell)
$ cp .env.example .env

Sau đó, hãy cập nhật thông tin kết nối PostgreSQL của bạn vào file `.env`:
# Môi trường chạy dự án
NODE_ENV=development
PORT=3000

# Kết nối CSDL PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=your_password
DB_DATABASE=IMS_DB

# Cấu hình bảo mật JWT
JWT_SECRET=your_super_secret_key
JWT_EXPIRES_IN=1d

### 4. Chạy Ứng dụng
# Chế độ phát triển (Phát hiện thay đổi file và tải lại - Hot reload)
$ npm run start:dev

# Chế độ Production (Biên dịch và chạy trực tiếp phiên bản tối ưu hóa)
$ npm run build
$ npm run start:prod

Ứng dụng sẽ mặc định khởi chạy tại địa chỉ: `http://localhost:3000` (hoặc cổng mà bạn đã định nghĩa trong `.env`).

---

## Kiểm Thử Hệ Thống (Testing)

# Chạy Unit Tests
$ npm run test

# Chạy Integration / End-to-End (E2E) Tests
$ npm run test:e2e

# Đo lường độ bao phủ kiểm thử (Test Coverage)
$ npm run test:cov

---

## Hướng Dẫn Triển Khai (Deployment)

Dự án hỗ trợ biên dịch sang mã JavaScript thuần túy nằm trong thư mục `/dist` khi chạy lệnh `npm run build`. 
Bạn có thể dễ dàng triển khai ứng dụng trên các dịch vụ đám mây như **Docker**, **AWS EC2**, **Heroku**, **Vercel** hoặc bất kỳ hạ tầng Linux/Windows Server nào hỗ trợ chạy Node.js bằng cách sử dụng các trình quản lý tiến trình chuyên dụng như **PM2**:
# Khởi chạy ứng dụng production bằng PM2
$ pm2 start dist/main.js --name ims-backend

---

## Bản Quyền & Giấy Phép (License)

Dự án được phân phối dưới giấy phép **MIT**. Mọi đóng góp xin vui lòng tạo Pull Request hoặc liên hệ với ban quản trị hệ thống.
