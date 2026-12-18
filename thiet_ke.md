# Thiết kế bài S1 - Vườn rau cộng đồng Luống Xanh

## 1. Bảng màu

| Vai trò | Mã HEX | Nền đặt lên | Tỷ lệ tương phản (DevTools) |
|---|---|---|---|
| Nền trang | `#f4fbf4` | — | — |
| Chữ chính (`body`, `p`, `li`, `td`, `th`) | `#111c14` | `#f4fbf4` | 16,63 : 1 |
| Màu chính (`h1`, `h2`, `nav a`) | `#14532d` | `#f4fbf4` | 8,66 : 1 |
| Màu nhấn (`.harvest-item`) | `#8f2d00` | `#f4fbf4` | 7,84 : 1 |
| Chữ phụ (`footer p`) | `#425245` | `#f4fbf4` | 7,90 : 1 |
| Liên kết trong bài (`main a`) | `#0b4f8a` | `#f4fbf4` | 7,98 : 1 |

## 2. Kiểu chữ

- Phông chữ: `Arial, Helvetica, sans-serif` (phông có sẵn trên máy, nét rõ khi đọc ngoài trời).
- Cỡ chữ và chiều cao dòng: chữ thân bài `18px`, `line-height: 1.6`; `h1` `28px`; `h2` `22px`.

## 3. Bảng quy tắc

| Bộ chọn | Số phần tử khớp | Mục đích |
|---|---|---|
| `body` | 1 | Nền trang, màu chữ chính, phông, cỡ chữ 18px, chiều cao dòng 1.6 |
| `h1, h2` | 5 | Màu chính `#14532d`, chiều cao dòng `1.3` |
| `h1` | 1 | Cỡ chữ `28px` |
| `h2` | 4 | Cỡ chữ `22px` |
| `nav a` | 3 | Màu chính `#14532d`, chữ đậm, bỏ gạch chân |
| `.harvest-item` | 3 | Màu nhấn `#8f2d00`, chữ đậm cho các dòng thu hoạch |
| `main a` | 1 | Màu xanh dương `#0b4f8a`, gạch chân để dễ nhận ra liên kết |
| `th` | 2 | Căn lề trái cho tiêu đề bảng |
| `footer p` | 1 | Màu chữ phụ `#425245`, in nghiêng |

## 4. Bảng tự kiểm

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Chữ chính đọc rõ ngoài trời (>= 7 : 1) | Bảng chọn màu, ngăn Styles | `#111c14` trên `#f4fbf4`: 16,63 : 1 (Đạt) |
| Màu nhấn dòng thu hoạch nổi bật (>= 7 : 1) | Bảng chọn màu, ngăn Styles | `#8f2d00` trên `#f4fbf4`: 7,84 : 1 (Đạt) |
| Chân trang đọc rõ (>= 4,5 : 1) | Bảng chọn màu, ngăn Styles | `#425245` trên `#f4fbf4`: 7,90 : 1 (Đạt) |
| Cỡ chữ thân bài từ 18 px, dùng phông hệ thống | Ngăn Computed | `font-size: 18px`, `line-height: 28.8px`, `Arial` (Đạt) |
| Hiển thị trên điện thoại 390 px | DevTools Device Mode (390 px) | Chữ rõ, không cuộn ngang (Đạt) |
