# Sự sáng tạo trong tư tưởng Hồ Chí Minh về độc lập dân tộc

Bản trình chiếu xây dựng bằng React và Vite.

## Chuẩn bị trên máy trình chiếu

1. Cài Node.js và npm. Tại thư mục chứa package.json, chạy `npm install`.
2. Chạy `npm run dev` và truy cập URL Local do Vite in ra.
3. Kiểm tra ảnh và chữ trên màn hình sẽ dùng. Đặc biệt chú ý ảnh dọc, chú thích dài và tiêu đề nhiều dòng.
4. Nếu phòng học có mạng yếu, thử tải lại khi ngắt mạng ngoài. Phông chữ Google có thể chuyển sang phông dự phòng. Kiểm tra lại vị trí xuống dòng.

## Kiểm tra bản phát hành

```sh
npm run lint
npm run build
npm run preview
```

Giữ terminal đang chạy trong lúc xem. Nếu giao diện trống, kiểm tra đường dẫn tài nguyên trong Network và thử lại bằng URL preview thay vì mở trực tiếp tệp HTML.

Lệnh `npm run deploy` đưa thư mục dist lên GitHub Pages. Chỉ dùng khi muốn xuất bản bản build đã kiểm tra.
