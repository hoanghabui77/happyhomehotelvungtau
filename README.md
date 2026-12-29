# Happy Home Hotel Vũng Tàu — Trang Đặt Phòng Trực Tuyến

Trang đặt phòng trực tiếp cho **Happy Home Hotel** (C34 Hoàng Cầm, Phường 2, Vũng Tàu), kết nối đồng bộ 2 chiều với Google Sheet PMS qua Google Apps Script.

## Cấu trúc thư mục
- `index.html`: Trang đặt phòng đầy đủ (tìm phòng trống, lịch & bảng giá trong tuần/cuối tuần theo tháng, đồng bộ PMS 2 chiều).
- `images/`: Toàn bộ 20 hình ảnh thực tế chất lượng gốc các hạng phòng (`Superior Trệt`, `Superior`, `Deluxe Ban Công`) và ảnh bìa.
- `.nojekyll`: Giúp GitHub Pages xuất bản trang tĩnh nhanh chóng, không bị lỗi đường dẫn.

## Bật GitHub Pages
1. Vào **Settings → Pages** trong repository này.
2. Mục **Source** chọn **Deploy from a branch** → nhánh **`main`** → thư mục **`/ (root)`** → bấm **Save**.
3. Đợi khoảng 1 phút để nhận đường link chính thức `https://<ten-tai-khoan>.github.io/<ten-repo>/`.
