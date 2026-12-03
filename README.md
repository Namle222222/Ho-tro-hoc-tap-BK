# Hỗ trợ Học Tập BK (HCMUT)

Nền tảng kết nối nhóm học tập cho sinh viên Trường Đại học Bách Khoa - ĐHQG-HCM.

## Hướng dẫn chạy & Đưa lên mạng (Deploy)

1. Giải nén thư mục này và mở bằng **VS Code**.
2. Mở Terminal tại thư mục dự án và chạy:
   ```bash
   npm install
   npm run dev
   ```
3. Mở trình duyệt tại `http://localhost:3000` để xem trước trang web.
4. Để mọi người truy cập công khai trên Internet:
   - Đẩy thư mục này lên **GitHub**.
   - Đăng nhập [vercel.com](https://vercel.com), chọn **Import Project** từ GitHub và bấm **Deploy**.
   - Nếu kết nối cơ sở dữ liệu thật, chạy file `supabase/schema.sql` trong Supabase SQL Editor và thêm 2 biến môi trường từ `.env.example` vào Vercel.
