# Hướng dẫn chạy NEULEARN

## Yêu cầu

- Python 3.10 trở lên
- Node.js và npm
- Một Supabase project đã cấu hình

## Cài đặt

Mở PowerShell tại thư mục dự án và chạy:

```powershell
npm install
python -m pip install -r requirements.txt
npm run setup:env
```

Mở `.env.local`, điền thông tin Supabase:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
```

Thông tin này có thể lấy trong **Supabase Dashboard → Project Settings → API**. Không commit `.env.local`.

## Chạy bằng Flask

```powershell
npm run build
python app.py
```

Mở <http://127.0.0.1:5000>.

Sau khi sửa giao diện, chạy lại `npm run build`. Sau khi sửa Flask, dừng server bằng `Ctrl+C` rồi chạy lại `python app.py`.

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

Nếu chạy Flask ở địa chỉ hoặc cổng khác, thêm vào `.env.local`:

```dotenv
NEXT_PUBLIC_FLASK_API_URL=http://127.0.0.1:5000
```

Thêm biến môi trường khi cần:

```powershell
$env:FLASK_HOST="127.0.0.1"
$env:FLASK_PORT="5000"
python app.py
```
