# 🧾 Công cụ lập mẫu biểu quyết toán – TT 73/2026/TT-BTC

Ứng dụng web **một file** (`index.html`) giúp chủ đầu tư / ban quản lý dự án nhập số liệu **một lần** và tự động lập bộ **12 mẫu biểu quyết toán vốn đầu tư dự án** theo Thông tư 73/2026/TT-BTC, xuất ra **Excel** (có công thức) và **Word**, kèm bước **kiểm tra đối chiếu số liệu** trước khi nộp hồ sơ.

> 🌐 **Dùng online:** `https://kristenjy99.github.io/qtda-tt73.btc/`

> ⚠️ **Lưu ý pháp lý:** đây là công cụ hỗ trợ soạn thảo, **không thay thế** văn bản quy phạm pháp luật và ý kiến của cơ quan thẩm tra. Người dùng chịu trách nhiệm rà soát số liệu và đối chiếu với các văn bản được app viện dẫn (Thông tư 73/2026/TT-BTC, Nghị định 193/2026/NĐ-CP) trước khi ký, nộp.

## ✨ Tính năng chính

- **Nhập một lần, ra nhiều mẫu:** thông tin chung, nguồn vốn, giải ngân, chi phí, tài sản, vật tư tồn, công nợ, văn bản, thuyết minh được dùng chung cho các mẫu 01–12.
- **Hai loại hồ sơ:** *Loại A* (dự án hoàn thành/dừng có khối lượng thi công, lắp đặt → Mẫu 01–07) và *Loại B* (quy hoạch, chuẩn bị đầu tư, dừng chưa có khối lượng → Mẫu 03, 07, 08).
- **12 mẫu biểu:** Mẫu 01–08 (hồ sơ của chủ đầu tư), Mẫu 09–12 (do cơ quan quản lý/thẩm tra lập: tổng quyết toán dự án quan trọng quốc gia, dự thảo quyết định phê duyệt, báo cáo tình hình quyết toán trong năm, phiếu giao nhận hồ sơ).
- **Kiểm tra số liệu tự động:** giải ngân chủ đầu tư ↔ Kho bạc, nguồn vốn ↔ Mẫu 03, công nợ ↔ chi phí, tài sản ↔ chi phí, đề nghị quyết toán ≤ tổng mức đầu tư/dự toán…
- **Xuất file:** Excel (mỗi mẫu một sheet, có công thức tổng, chênh lệch, công nợ) và Word (.docx, từng mẫu hoặc gom .zip).
- **Lưu & mở lại:** lưu file dữ liệu `.json`; hoặc mở lại chính file Excel đã xuất để sửa tiếp.
- **Có dữ liệu mẫu** để làm quen.

## 🚀 Chạy nhanh

1. Tải về: **Code → Download ZIP**, giải nén.
2. Nhấp đúp **`index.html`** (Chrome/Edge/Firefox).
3. Bấm **Nạp dữ liệu mẫu** để xem thử, hoặc **Dữ liệu mới** để bắt đầu.

> 🌐 Cần **Internet** khi xuất Excel/Word (app tải 3 thư viện ExcelJS, docx, JSZip từ CDN). Muốn chạy hoàn toàn offline: xem [Hướng dẫn cài đặt](docs/INSTALL.md#5-chạy-hoàn-toàn-offline-tuỳ-chọn).

## 📚 Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [📥 Hướng dẫn cài đặt](docs/INSTALL.md) | Các cách chạy, yêu cầu, chạy offline, cập nhật, xử lý sự cố. |
| [📖 Hướng dẫn sử dụng](docs/USER_GUIDE.md) | Quy trình lập hồ sơ từng bước, ý nghĩa từng trang nhập liệu, kiểm tra số liệu, xuất file, câu hỏi thường gặp. |

## 🔒 Dữ liệu & quyền riêng tư

- Số liệu nhập vào được xử lý **hoàn toàn trên trình duyệt** của bạn và tự lưu vào LocalStorage (khoá `qtda73_v1`); **không có máy chủ**, không gửi số liệu đi đâu.
- Trình duyệt chỉ tải thư viện mã nguồn mở từ CDN (không gửi dữ liệu của bạn).
- Dùng bản GitHub Pages **không** đưa dữ liệu dự án lên GitHub.
- ⚠️ Đừng commit file `.json`/`.xlsx`/`.docx` chứa số liệu dự án thật vào repo (đã chặn trong `.gitignore`).

## 📁 Cấu trúc dự án

```
.
├── index.html          # Toàn bộ ứng dụng (HTML + CSS + JavaScript)
├── README.md
├── LICENSE
├── .gitignore
├── .nojekyll
└── docs/
    ├── INSTALL.md
    └── USER_GUIDE.md
```

## 🧩 Thư viện sử dụng (tải từ CDN)

| Thư viện | Phiên bản | Công dụng |
|---|---|---|
| [ExcelJS](https://github.com/exceljs/exceljs) | 4.4.0 | Tạo/đọc file Excel |
| [docx](https://github.com/dolanmiu/docx) | 8.5.0 | Tạo file Word |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | Gom các file Word thành .zip |

## 📄 Giấy phép

[MIT](LICENSE)
