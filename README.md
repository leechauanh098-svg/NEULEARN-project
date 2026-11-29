# NEULEARN

NEULEARN là ứng dụng học tập trực tuyến giúp người học tìm môn học, mở bài giảng PDF, theo dõi lịch sử và thời gian học. Giảng viên có thể quản lý môn học và học liệu; quản trị viên có thêm chức năng quản lý tài khoản và phân quyền.

## Chức năng chính

- Đăng nhập bằng email/mật khẩu hoặc tài khoản Microsoft (Azure).
- Gửi email khôi phục và đặt lại mật khẩu.
- Tìm kiếm môn học, bài giảng và chương học.
- Xem bài giảng PDF và theo dõi tài liệu đã truy cập.
- Xem thống kê thời gian học và tài liệu đã mở theo ngày.
- Mở trang quản lý tài khoản từ avatar, đổi tên hiển thị và truy cập nhanh tài liệu/thống kê.
- Giảng viên: tạo môn học, nhập danh sách môn, tải lên một hoặc nhiều PDF, chỉnh sửa và xóa nội dung do mình quản lý.
- Giảng viên và quản trị viên: tải file JSON đề luyện code trong màn hình Quản lý học liệu; đề hợp lệ được phát hành theo môn học và thay thế phiên bản cũ.
- Quản trị viên: quản lý hồ sơ người dùng, vai trò, môn học và học liệu.

## Công nghệ và kiến trúc

- **Frontend:** React 19 và Next.js 16; giao diện được build thành static export trong thư mục `out/`.
- **Backend:** Flask phục vụ giao diện đã build và các API nghiệp vụ tại `/api/`.
- **Dữ liệu và xác thực:** Supabase Auth, Postgres và Storage. Các thao tác dữ liệu/học liệu được thực hiện qua Flask; Supabase Auth trên trình duyệt tiếp tục xử lý đăng nhập, phiên đăng nhập, OAuth và khôi phục mật khẩu.

## Yêu cầu

- Python 3.10 trở lên.
- Node.js và npm.
- Một Supabase project đã cấu hình Auth và Storage.

## Cài đặt

Mở PowerShell tại thư mục dự án:

```powershell
npm install
python -m pip install -r requirements.txt
npm run setup:env
```

Mở `.env.local` và điền thông tin Supabase:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://qukycxhhfwqgjfhqpmye.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_gelufWlp7_5Ir55qWt3Dig_TQRDXmnT
```

Thông tin lấy trong **Supabase Dashboard -> Project Settings -> API**.

Nếu dùng chung dữ liệu project, áp dụng các file `.sql` trong `supabase/migrations` theo thứ tự tên file trong Supabase SQL Editor.

## Chạy bằng Flask

```powershell
npm run build
python app.py
```

Mở <http://127.0.0.1:5000>.

Sau khi thay đổi giao diện, chạy lại `npm run build`. Sau khi thay đổi Flask, dừng server bằng `Ctrl+C` rồi chạy lại `python app.py`.

## Chạy giao diện Next.js khi phát triển

Mở hai terminal tại thư mục dự án.

Terminal 1:

```powershell
python app.py
```

Terminal 2:

```powershell
npm run dev
```

Mở URL Next.js được terminal hiển thị, thường là <http://localhost:3000>.

## Kiểm tra

```powershell
python -m unittest discover -s tests -v
npm exec -- tsc --noEmit
npm run build
```

## Cấu hình tùy chọn

Nếu Flask không chạy tại `http://127.0.0.1:5000`, thêm địa chỉ Flask vào `.env.local`:

```dotenv
NEXT_PUBLIC_FLASK_API_URL=http://127.0.0.1:5000
```

Để thay host hoặc port Flask:

```powershell
$env:FLASK_HOST="127.0.0.1"
$env:FLASK_PORT="5000"
python app.py
```

## Bảo mật

- Không commit `.env.local`.
- Không sử dụng service-role key trong trình duyệt.
- Chỉ cấu hình khóa bí mật trên máy chủ tin cậy.
