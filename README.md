# 🏠 Room Renting Management System (Web Nâng Cao)

> Hệ thống quản lý và tìm kiếm phòng trọ dành cho sinh viên và chủ trọ. Đồ án môn **Lập trình Web và Ứng dụng Nâng cao**, Khoa Công nghệ Thông tin, Trường Đại học Sài Gòn.

---

## 📌 Giới thiệu

**Room Renting System** kết nối trực tiếp **Chủ nhà trọ** và **Người thuê phòng (sinh viên)**. Hệ thống giúp tìm kiếm, đăng tin và quản lý phòng trọ nhanh chóng, minh bạch.

### 🎯 Chức năng chính

**Người thuê (Tenant / Student)**
- 🔍 Tìm kiếm và lọc phòng theo khu vực, giá, diện tích, tiện ích.
- 🗺️ Xem chi tiết phòng: hình ảnh, giá điện/nước, vị trí, thông tin liên hệ.
- 💬 Bình luận và đánh giá bài đăng.
- ⭐ Lưu tin yêu thích.

**Chủ trọ (Landlord)**
- 📝 Đăng tin, chỉnh sửa, ẩn/hiện tin đăng.
- 💰 Nạp tiền và thanh toán phí đăng tin.

**Quản trị viên (Admin)**
- 👥 Quản lý tài khoản người dùng, nhân viên và phân quyền.
- 🚫 Kiểm duyệt tin đăng và bình luận.
- 📊 Thống kê, quản lý hóa đơn thanh toán và bảng giá.

---

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Backend | PHP 8.2+, Laravel 12, Laravel Sanctum, Spatie Permission |
| Frontend | PHP (render trang), HTML5, CSS3, JavaScript thuần |
| Cơ sở dữ liệu | MySQL 8 |
| Môi trường local | Laragon (Apache + MySQL + PHP) |

Cấu trúc thư mục:
```
RoomRenting-Advanced-Web-Project/
├── backend/     # Laravel API
└── frontend/    # Giao diện PHP (admin và client)
```

---

## 🚀 Hướng dẫn cài đặt (Getting Started)

Phần này viết cho người cài lần đầu trên Windows với Laragon. Làm theo đúng thứ tự.

### 1. Yêu cầu

- **Laragon Full** (tải tại [laragon.org](https://laragon.org/download)), đã bao gồm Apache, MySQL, PHP, Composer.
- **PHP ≥ 8.2** (chọn trong Laragon: `Menu → PHP → Version`).
- **Git** (tùy chọn, có thể tải ZIP từ GitHub).
- **Node.js LTS** (tùy chọn, chỉ cần để build asset).

### 2. Bật các extension PHP

Mở `Menu → PHP → php.ini`, bỏ dấu `;` đầu các dòng sau nếu đang bị comment:
```ini
extension=curl
extension=fileinfo
extension=mbstring
extension=openssl
extension=pdo_mysql
extension=zip
extension=intl
```

Tìm `upload_tmp_dir` và đặt thành thư mục tmp của Laragon (tạo sẵn thư mục này):
```ini
upload_tmp_dir = "C:\laragon\tmp"
```

Tìm `display_errors` và đặt:
```ini
display_errors = Off
```

Lưu file, rồi bấm **Stop All → Start All** trong Laragon.

### 3. Lấy source code

Mở Terminal của Laragon:
```bat
cd C:\laragon\www
git clone https://github.com/ThanhPham2k5/RoomRenting-Advanced-Web-Project.git rr
move rr\backend C:\laragon\www\backend
move rr\frontend C:\laragon\www\frontend
rmdir /s /q rr
```

Kết quả phải có:
```
C:\laragon\www\backend
C:\laragon\www\frontend
```

> ⚠️ Hai thư mục phải đặt tên đúng `backend` và `frontend`. Laragon dựa vào tên thư mục để tạo host `backend.test` và `frontend.test`, mà mã nguồn gọi trực tiếp các host này.

### 4. Trỏ Document Root về `backend\public`

Nếu mở `http://backend.test` bị 404 hoặc hiện danh sách file, vào `Menu → Apache → Switch Document Root` và chọn `C:\laragon\www\backend\public`, sau đó Stop All → Start All.

### 5. Tạo database

Trong Laragon bấm **Database** để mở phpMyAdmin (user `root`, mật khẩu để trống), tạo database mới:
- Tên: `roomrenting`
- Bảng mã: `utf8mb4_unicode_ci`

### 6. Tạo file `.env` cho backend

```bat
cd C:\laragon\www\backend
copy .env.example .env
```

Mở `backend\.env` và sửa từng dòng không ghi đè toàn bộ file:
```ini
APP_NAME=RoomRenting
APP_URL=http://backend.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=roomrenting
DB_USERNAME=root
DB_PASSWORD=

FILESYSTEM_DISK=public
```

### 7. Cài thư viện và khởi tạo dữ liệu

Trong `C:\laragon\www\backend`, chạy lần lượt:
```bat
composer install
php artisan key:generate
php artisan migrate:fresh --seed
php artisan storage:link
```

Nếu có Node.js (không bắt buộc):
```bat
npm install
npm run build
```

> `migrate:fresh --seed` xóa toàn bộ dữ liệu cũ và tạo lại dữ liệu mẫu. Chỉ chạy khi cài lần đầu hoặc khi muốn reset.

### 8. Chạy tác vụ định kỳ (schedule)

Một số tác vụ như trừ phí đăng tin hằng tháng cần chạy liên tục. Mở Terminal của Laragon, trong `backend`:
```bat
cd C:\laragon\www\backend
powershell
while ($true) { php artisan schedule:run; Start-Sleep -Seconds 60 }
```
Để cửa sổ này mở trong lúc sử dụng hệ thống.

### 9. Khởi động

Laragon → **Start All**, rồi mở trình duyệt:
- Admin: `http://frontend.test/pages/admin/`
- Khách: `http://frontend.test/pages/client/`

### 10. Tài khoản mẫu

| Vai trò | Tên đăng nhập | Mật khẩu |
|---|---|---|
| Admin | `admin` | `Admin@123456` |
| Quản lý bài đăng | `post_manager` | `Post@123456` |
| Khách hàng | `annguyen` | `An@123456` |

Các tài khoản khác nằm trong `backend/database/seeders/AccountSeeder.php`.

---

## ⚠️ Lưu ý cho lập trình viên

**Token API đang viết cứng trong frontend.** Một số trang gọi API bằng Bearer token được ghi trực tiếp trong mã nguồn, token này không còn hợp lệ sau khi chạy `migrate:fresh --seed`. Để tìm các chỗ cần sửa:
```bat
cd C:\laragon\www\frontend
findstr /s /n "Bearer" *.php
```
Lấy token mới bằng cách gửi POST tới `http://backend.test/api/login/user` (body: `username`, `password`) rồi thay vào các vị trí tìm được. Không commit token thật lên GitHub.

**Host được cố định:** frontend gọi API qua `http://backend.test`. Nếu đổi tên thư mục hoặc host, cần sửa lại trong mã nguồn frontend.

---

## 🔧 Xử lý lỗi thường gặp

| Triệu chứng | Nguyên nhân và cách xử lý |
|---|---|
| `could not find driver` | Chưa bật `pdo_mysql` trong `php.ini`. Bật rồi restart Laragon. |
| `backend.test` không mở được | Thư mục không tên `backend`, hoặc chưa Reload Laragon. |
| 404 hoặc hiện danh sách file ở `backend.test` | Document Root chưa trỏ vào `backend\public`. |
| Trang trắng hoặc lỗi 500 | Xem `backend\storage\logs\laravel.log`. Thường do thiếu `APP_KEY` hoặc sai `.env`. |
| Không hiện ảnh | Chưa chạy `php artisan storage:link`. |
| Upload file lỗi | Kiểm tra `upload_tmp_dir` trong `php.ini`. |
| `php` không được nhận diện trong PowerShell | Mở Terminal từ Laragon, không dùng PowerShell mở riêng. |

---

## 📄 License

Dự án phát hành theo giấy phép MIT, xem file [LICENSE](LICENSE).
