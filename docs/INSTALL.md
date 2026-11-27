# 📥 Hướng dẫn cài đặt

Công cụ **không cần cài đặt**: chỉ là một file `index.html` chạy trên trình duyệt.

## Mục lục
1. [Yêu cầu](#1-yêu-cầu)
2. [Cách 1 — Dùng bản online (GitHub Pages)](#2-cách-1--dùng-bản-online-github-pages)
3. [Cách 2 — Tải về và mở trực tiếp](#3-cách-2--tải-về-và-mở-trực-tiếp)
4. [Cách 3 — Clone bằng Git / server cục bộ](#4-cách-3--clone-bằng-git--server-cục-bộ)
5. [Chạy hoàn toàn offline (tuỳ chọn)](#5-chạy-hoàn-toàn-offline-tuỳ-chọn)
6. [Cập nhật phiên bản mới](#6-cập-nhật-phiên-bản-mới)
7. [Gỡ cài đặt](#7-gỡ-cài-đặt)
8. [Xử lý sự cố](#8-xử-lý-sự-cố)

---

## 1. Yêu cầu

| Hạng mục | Yêu cầu |
|---|---|
| Hệ điều hành | Windows, macOS, Linux |
| Trình duyệt | Chrome, Edge, Firefox hoặc Safari bản mới (khuyến nghị Chrome/Edge) |
| Internet | **Cần khi xuất Excel/Word** (tải thư viện từ CDN). Nhập liệu thì không cần. Có thể chạy offline hoàn toàn — xem mục 5. |
| Phần mềm đọc file xuất | Microsoft Excel/Word hoặc LibreOffice |

## 2. Cách 1 — Dùng bản online (GitHub Pages)

Mở: `https://kristenjy99.github.io/qtda-tt73.btc/`

Có thể thêm vào Bookmark để mở nhanh.

## 3. Cách 2 — Tải về và mở trực tiếp

1. Trang repo → **Code → Download ZIP**.
2. Giải nén vào một thư mục cố định (ví dụ `D:\QuyetToan`).
3. Nhấp đúp `index.html` (hoặc chuột phải → *Open with* → trình duyệt).

## 4. Cách 3 — Clone bằng Git / server cục bộ

```bash
git clone https://github.com/kristenjy99/qtda-tt73.btc.git
cd qtda-tt73.btc
# (tuỳ chọn) chạy server cục bộ
python -m http.server 8000
```
Mở `index.html` trực tiếp, hoặc truy cập http://localhost:8000.

> ⚠️ Mỗi cách mở (file trực tiếp / GitHub Pages / localhost) được trình duyệt coi là một nơi lưu dữ liệu khác nhau. App tự lưu bản nháp vào LocalStorage, nên hãy dùng nhất quán một cách; muốn chuyển cách mở thì **Lưu file dữ liệu (.json)** ở nơi cũ rồi **Mở file** ở nơi mới.

## 5. Chạy hoàn toàn offline (tuỳ chọn)

Mặc định `index.html` nạp 3 thư viện từ CDN. Để dùng không cần Internet:

1. Tải 3 file (khi còn mạng) và đặt vào thư mục `libs/` cạnh `index.html`:

| Lưu thành | Tải từ |
|---|---|
| `libs/exceljs.min.js` | https://cdn.jsdelivr.net/npm/exceljs@4.4.0/dist/exceljs.min.js |
| `libs/docx.umd.js` | https://cdn.jsdelivr.net/npm/docx@8.5.0/build/index.umd.js |
| `libs/jszip.min.js` | https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js |

2. Mở `index.html` bằng trình soạn thảo văn bản và sửa 3 dòng `<script src=...>` ở đầu file thành:

```html
<script src="libs/exceljs.min.js"></script>
<script src="libs/docx.umd.js"></script>
<script src="libs/jszip.min.js"></script>
```

3. Mở lại `index.html`, thử **Xuất Excel**. Nếu không còn báo "Chưa tải được thư viện" là thành công.

> Khi đưa bản offline lên GitHub nhớ commit cả thư mục `libs/`.

## 6. Cập nhật phiên bản mới

- **GitHub Pages:** tải lại trang (`Ctrl + F5`).
- **File tải về:** ghi đè `index.html` bằng bản mới (nếu đã sửa sang thư viện offline, sửa lại 3 dòng `<script>` như mục 5).
- **Git:** `git pull`.

Trước khi cập nhật, nên bấm **Lưu file dữ liệu (.json)** để có bản dự phòng.

## 7. Gỡ cài đặt

Xoá thư mục chứa `index.html`. Muốn xoá cả bản nháp tự lưu: bấm **Dữ liệu mới** trong app (bấm hai lần để xác nhận), hoặc xoá dữ liệu trang trong cài đặt trình duyệt.

## 8. Xử lý sự cố

| Vấn đề | Cách xử lý |
|---|---|
| Báo *"Chưa tải được thư viện ExcelJS / Word / .zip, kiểm tra kết nối mạng"* | Kiểm tra Internet/tường lửa chặn `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`; hoặc làm theo mục 5 để chạy offline. |
| Mở app thấy trống, mất số liệu đang nhập | Có thể bạn mở bằng cách khác/trình duyệt khác. Mở lại đúng cách cũ hoặc **Mở file** `.json` đã lưu. |
| Nút *Dữ liệu mới / Nạp dữ liệu mẫu* không phản hồi | Đây là thao tác nguy hiểm nên app yêu cầu **bấm lần thứ hai** (trong vòng ~6 giây) để xác nhận; thông báo đỏ ở đầu trang sẽ hiện. |
| *"File Excel này không chứa dữ liệu của công cụ"* | Chỉ mở lại được file Excel **do chính công cụ này xuất** (có sheet ẩn `_DATA`). File Excel tự làm/đã bị lưu lại bằng phần mềm khác có thể mất sheet ẩn → dùng file `.json`. |
| *"File .json không hợp lệ"* | File bị sửa tay/hỏng; dùng bản lưu khác. |
| Trình duyệt chặn tải nhiều file Word | Chọn *Gom các file .docx vào một file .zip* ở trang xuất file, hoặc cho phép tải nhiều file. |
| Số trong Excel hiển thị khác | Cần mở bằng Excel/LibreOffice để tính công thức (file đặt tính lại khi mở). Bật *Enable Editing* nếu mở ở chế độ Protected View. |
| Font tiếng Việt lệch | Cài font **Times New Roman** (app dùng font này cho biểu mẫu). |
