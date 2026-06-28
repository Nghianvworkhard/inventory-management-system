# IMS Frontend - Giao Diện Quản Lý Kho Hàng (Inventory Management System)

Dự án **IMS Frontend** là giao diện người dùng (User Interface) của hệ thống Quản lý Kho hàng doanh nghiệp. Được xây dựng trên nền tảng **React 19**, **TypeScript** và **Vite** siêu tốc, kết hợp với thư viện UI **Material UI (MUI v9)** cao cấp, ứng dụng mang đến trải nghiệm trực quan, mượt mà, chuyên nghiệp và tối ưu hóa tối đa năng suất vận hành kho.

---

## Tính Năng Chính (Key Features)

- **Trang Dashboard Tổng Quan:**
  - Biểu thị trực quan tình trạng hàng hóa: Tổng số mặt hàng, số lượng tồn kho, giá trị tồn kho hiện tại.
  - Các thống kê nhanh về các đơn nhập/xuất kho gần đây, danh sách sản phẩm cảnh báo sắp hết hàng.
- **Quản lý Kho & Danh mục Sản phẩm:**
  - Danh sách sản phẩm với bộ lọc nâng cao (lọc theo danh mục, trạng thái tồn kho, nhà cung cấp).
  - Thêm, sửa, xóa (CRUD) thông tin sản phẩm và phân nhóm sản phẩm thông minh.
  - Quản lý mã SKU, đơn vị tính và định mức tồn kho tối thiểu.
- **Quy trình Xuất / Nhập Kho (Inbound & Outbound Management):**
  - Giao diện lập phiếu nhập kho (nhập từ nhà cung cấp) và phiếu xuất kho (bán hàng hoặc luân chuyển).
  - Tìm kiếm và thêm nhanh sản phẩm vào phiếu, tự động tính toán tổng tiền và thuế suất.
  - Bộ lọc trạng thái phiếu: Nháp (Draft), Đang xử lý (Pending), Hoàn thành (Completed), Đã hủy (Cancelled).
- **Quản lý Đối tác & Khách hàng:**
  - Danh bạ quản lý thông tin nhà cung cấp và khách hàng mua hàng.
  - Lịch sử nhập hàng/mua hàng chi tiết của từng đối tác.
- **Hệ thống Xác thực & Bảo mật:**
  - Đăng nhập bảo mật qua JWT, tự động lưu trữ trạng thái đăng nhập.
  - Phân quyền giao diện (Role-based UI access limit): Ẩn/hiện tính năng tương ứng với quyền tài khoản (Admin, Manager, Staff).

---

## Kiến Trúc Công Nghệ (Technology Stack)

* **Thư viện chính:** [React](https://react.dev/) (v19.x) & [TypeScript](https://www.typescriptlang.org/)
* **Công cụ xây dựng (Bundler):** [Vite](https://vite.dev/) (Tối ưu hóa thời gian biên dịch & Hot Module Replacement)
* **Giao diện & UI System:** [Material UI (MUI)](https://mui.com/material-ui/) (v9.x) - Thư viện UI chuẩn doanh nghiệp, nhất quán, hỗ trợ Responsive tốt
* **Quản lý State:** [Zustand](https://github.com/pmndrs/zustand) (v5.x) - Giải pháp quản lý state gọn nhẹ, tối ưu hiệu năng
* **Quản lý Định tuyến:** [React Router DOM](https://reactrouter.com/) (v7.x)
* **Kết nối API:** [Axios](https://axios-http.com/) (Xử lý các request HTTP, cấu hình Interceptor tự động thêm Bearer Token vào header)

---

## Cấu Trúc Thư Mục Nguồn (Source Folder Structure)

frontend/
├── src/
│   ├── app/                # Cấu hình cốt lõi (Router, Global Store, API Axios client)
│   │   ├── router.tsx      # Quản lý danh sách các route của ứng dụng
│   │   └── store.ts        # Global state store sử dụng Zustand
│   ├── assets/             # Chứa hình ảnh, logo, fonts, v.v.
│   ├── components/         # Các UI Components tái sử dụng (Buttons, Modals, Tables, Forms)
│   ├── constants/          # Các biến hằng số, cấu hình tĩnh (URL, Roles, Configs)
│   ├── hooks/              # Custom Hooks hỗ trợ xử lý logic tái sử dụng
│   ├── layouts/            # Các khung giao diện chính (Ví dụ: DashboardLayout, AuthLayout)
│   ├── pages/              # Các trang giao diện chính (Dashboard, Products, Inbound, Login, v.v.)
│   ├── services/           # Các dịch vụ gọi API (ProductService, AuthService, OrderService)
│   ├── types/              # Khai báo kiểu dữ liệu TypeScript (Interfaces, Types)
│   ├── utils/              # Các hàm bổ trợ định dạng ngày tháng, tiền tệ, helpers
│   ├── App.tsx             # Component gốc của ứng dụng
│   ├── index.css           # File styles cơ sở toàn cục
│   └── main.tsx            # Điểm khởi chạy React app
├── public/                 # Các tài nguyên tĩnh công cộng (favicon, manifest)
└── vite.config.ts          # Cấu hình Vite project

---

## Hướng Dẫn Cài Đặt & Chạy Local (Installation Guide)

### 1. Yêu cầu Hệ thống
* **Node.js**: Khuyến nghị phiên bản LTS (>= v18.x.x)
* **NPM** hoặc **Yarn**

### 2. Cài đặt các gói thư viện

# Di chuyển vào thư mục frontend và cài đặt dependencies
$ npm install

### 3. Cấu hình biến môi trường
Tạo file `.env.local` hoặc `.env` từ file mẫu `.env.example`:

# Trên Windows (PowerShell)
$ cp .env.example .env.local

Chỉnh sửa địa chỉ kết nối đến Backend API của bạn:
VITE_API_URL=http://localhost:3000


### 4. Khởi chạy Ứng dụng

# Chạy dự án ở chế độ phát triển (Development Mode)
$ npm run dev

# Biên dịch mã nguồn tối ưu cho môi trường Production
$ npm run build

# Xem thử bản dựng production (Preview Mode)
$ npm run preview

Mặc định ứng dụng sẽ khởi chạy tại: `http://localhost:5173/`

---

## Quy Chuẩn Phát Triển UI/UX (Development Guidelines)

- **Tính tương thích (Responsiveness):** Tất cả các trang và component được phát triển trên MUI phải đảm bảo tương thích tốt trên cả Mobile, Tablet và Desktop (sử dụng MUI Grid/Stack và Breakpoints).
- **Tối ưu hóa mã nguồn (Optimization):** Sử dụng các component nhỏ gọn, áp dụng Lazy Loading cho các Route để giảm dung lượng file build ban đầu.
- **Tiêu chuẩn Thiết kế (Design Tokens):** Không viết mã màu tùy tiện, sử dụng bảng màu và Typography được kế thừa trực tiếp từ hệ thống Theme của Material UI.

---

## Bản Quyền & Giấy Phép (License)

Dự án được phân phối dưới giấy phép **MIT**. Vui lòng tạo Pull Request nếu có bất kỳ đóng góp hoặc nâng cấp nào.
