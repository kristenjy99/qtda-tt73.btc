# 📖 Hướng dẫn sử dụng

Tài liệu hướng dẫn lập bộ mẫu biểu quyết toán bằng công cụ này. Nếu chưa mở được app, xem [Hướng dẫn cài đặt](INSTALL.md).

> ⚠️ Công cụ chỉ hỗ trợ soạn thảo. Hãy đối chiếu với Thông tư 73/2026/TT-BTC, Nghị định 193/2026/NĐ-CP (được app viện dẫn) và hướng dẫn của cơ quan thẩm tra trước khi ký, nộp hồ sơ.

## Mục lục
1. [Làm quen giao diện](#1-làm-quen-giao-diện)
2. [Quy trình nhanh (7 bước)](#2-quy-trình-nhanh-7-bước)
3. [Chọn loại hồ sơ](#3-chọn-loại-hồ-sơ)
4. [Hướng dẫn nhập từng trang](#4-hướng-dẫn-nhập-từng-trang)
5. [Các mẫu do cơ quan quản lý/thẩm tra lập (09–12)](#5-các-mẫu-do-cơ-quan-quản-lýthẩm-tra-lập-0912)
6. [Kiểm tra số liệu](#6-kiểm-tra-số-liệu)
7. [Xuất Excel và Word](#7-xuất-excel-và-word)
8. [Lưu, mở lại và làm việc nhiều lần](#8-lưu-mở-lại-và-làm-việc-nhiều-lần)
9. [Mẹo nhập liệu](#9-mẹo-nhập-liệu)
10. [Câu hỏi thường gặp](#10-câu-hỏi-thường-gặp)

---

## 1. Làm quen giao diện

**Thanh trên cùng**

| Nút | Công dụng |
|---|---|
| **Dữ liệu mới** | Xoá toàn bộ dữ liệu đang nhập để bắt đầu hồ sơ mới. |
| **Nạp dữ liệu mẫu** | Nạp một dự án giả định (cải tạo trụ sở) để xem app hoạt động. Thay thế dữ liệu đang nhập. |
| **Mở file (.json / .xlsx)** | Nạp lại file dữ liệu `.json`, hoặc file Excel đã xuất từ chính công cụ này, để sửa tiếp. |
| **Lưu file dữ liệu (.json)** | Tải về file `.json` chứa toàn bộ số liệu đã nhập (dùng để sao lưu/chuyển máy). |
| **Xuất Excel** | Chuyển sang trang xuất file và tạo ngay file Excel các mẫu đã chọn. |
| **Xuất Word** | Chuyển sang trang xuất file để chọn mẫu Word cần xuất. |

> 🔒 **Hai lần bấm để xác nhận:** *Dữ liệu mới* và *Nạp dữ liệu mẫu* sẽ hiện thông báo đỏ ở đầu trang; bấm **lại đúng nút đó** (trong khoảng 6 giây) mới thực hiện. Điều này tránh xoá nhầm.

**Menu bên trái** gồm các trang nhập liệu theo thứ tự:
`Thông tin chung → Nguồn vốn → Giải ngân → Chi phí → Tài sản → Vật tư tồn → Công nợ → Văn bản → Thuyết minh → Mẫu 09 → Mẫu 10 → Mẫu 11 → Mẫu 12 → Kiểm tra & xuất file`

**Tiêu đề mỗi trang** có các thẻ *Mẫu xx* cho biết dữ liệu trang đó được dùng ở mẫu nào. Trong trang *Thông tin chung*, mỗi ô cũng ghi rõ dùng cho mẫu nào, và có gợi ý (hint) giải thích cách ghi.

**Tự lưu:** mọi thay đổi được tự lưu vào trình duyệt ngay khi bạn gõ. Vẫn nên lưu file `.json` định kỳ.

## 2. Quy trình nhanh (7 bước)

1. Bấm **Nạp dữ liệu mẫu** để xem thử, rồi **Dữ liệu mới** khi bắt đầu hồ sơ thật.
2. Trang **Thông tin chung:** chọn *Loại hồ sơ* và điền thông tin dự án.
3. Nhập lần lượt các trang **Nguồn vốn → Giải ngân → Chi phí → Tài sản → Vật tư tồn → Công nợ → Văn bản → Thuyết minh**.
4. (Nếu cần) nhập thêm **Mẫu 09–12**.
5. Vào **Kiểm tra & xuất file**, xử lý các dòng ✗ đỏ cho tới khi khớp.
6. Chọn mẫu cần xuất, bấm **Xuất Excel** / **Xuất Word**.
7. **Lưu file dữ liệu (.json)** để cất giữ; rà soát, ký, nộp hồ sơ.

## 3. Chọn loại hồ sơ

Ở trang *Thông tin chung* → **Loại hồ sơ**:

| Loại | Dùng khi | Bộ mẫu |
|---|---|---|
| **A** | Dự án hoàn thành hoặc dừng **có khối lượng thi công, lắp đặt** | Mẫu **01, 02, 03, 04, 05, 06, 07** |
| **B** | Quy hoạch, chuẩn bị đầu tư, hoặc dừng **chưa có khối lượng** (chỉ có hợp đồng tư vấn, khảo sát, lập báo cáo) | Mẫu **03, 07, 08** |

Với loại B, các trang **Tài sản** và **Vật tư tồn** bị làm mờ trong menu (không dùng).

Ô **Đối tượng quyết toán** quyết định cột gốc để so sánh chi phí:
- *Dự án / dự án thành phần / tiểu dự án độc lập* → so với **tổng mức đầu tư**;
- *Công trình / hạng mục độc lập* → so với **dự toán**.

## 4. Hướng dẫn nhập từng trang

### 4.1 Thông tin chung
Thông tin dùng chung cho phần đầu, chữ ký và mô tả dự án của mọi mẫu. Các ô chính:

| Nhóm | Ô nhập |
|---|---|
| Hồ sơ | Loại hồ sơ, Đối tượng quyết toán, Cấp trên (cơ quan chủ quản góc trái), Tên chủ đầu tư |
| Dự án | Tên dự án, Mã dự án, Tổng mức đầu tư, Tên + tổng mức dự án thành phần (nếu có), Tên công trình + dự toán (nếu có), Địa điểm |
| Thời gian | Ngày khởi công, Ngày hoàn thành (theo biên bản nghiệm thu), **Ngày khóa sổ** / ngày văn bản cho phép dừng |
| Khác | Cơ quan thanh toán (Kho bạc), Địa danh, Ngày lập báo cáo, Số báo cáo, Người lập biểu, Thủ trưởng chủ đầu tư |

Lưu ý: số liệu giải ngân, công nợ được tính **đến ngày khóa sổ**. Để trống *Ngày lập báo cáo* thì biểu ghi "ngày ... tháng ... năm ..." để điền tay.

### 4.2 Nguồn vốn
Mỗi **nguồn vốn cụ thể là một dòng** (ví dụ "Vốn ngân sách tỉnh năm 2025"). Cột:

| Cột | Ý nghĩa |
|---|---|
| Nhóm nguồn | 7 lựa chọn: vốn đầu tư công (NSTW / NSĐP / nguồn thu hợp pháp khác), vốn chi thường xuyên (NSTW / NSĐP), vốn NSNN khác ngoài phạm vi đầu tư công, vốn khác. App tự xếp vào 4 nhóm theo mẫu. |
| Tên nguồn vốn cụ thể | Hiển thị ở dòng "+ ..." dưới nhóm. |
| Tổng mức đầu tư/dự toán được duyệt | Cơ cấu nguồn vốn trong tổng mức đầu tư (hoặc dự toán) duyệt lần cuối. |
| Số vốn được giao | Lũy kế kế hoạch vốn đã giao các năm. |
| Số vốn đã giải ngân | Lũy kế đến ngày khóa sổ (gồm thanh toán khối lượng + tạm ứng chưa thu hồi); **phải khớp Mẫu 03**. |
| Quyết toán được duyệt, Được phép tất toán | *Chỉ dùng cho dự thảo Mẫu 10* (cơ quan thẩm tra điền). Để trống = lấy số đã giải ngân. |

### 4.3 Giải ngân (Mẫu 03)
Mỗi dòng là **một nhóm nguồn vốn trong một năm**. Nhập cho cả hai phía:

- **CĐT** (chủ đầu tư, theo giấy rút vốn/đề nghị thanh toán): vốn được giao, thanh toán khối lượng hoàn thành (KLHT), tạm ứng.
- **KB** (Kho bạc, theo sổ Kho bạc): vốn được giao, thanh toán KLHT, tạm ứng.

Cột **Chênh lệch (8−4)** tự tính = (KB KLHT + KB tạm ứng) − (CĐT KLHT + CĐT tạm ứng); mục tiêu là **bằng 0**. Nếu lệch, ghi lý do ở cột *Ghi chú*. Biểu tự cộng lũy kế từ khởi công và chi tiết từng năm.

Phần II (nhận xét, giải thích chênh lệch, kiến nghị, thủ trưởng cơ quan thanh toán) **do Kho bạc ghi** — chủ đầu tư có thể để trống.

### 4.4 Chi phí (Mẫu 04 → Mẫu 01, 08, 10)
Mỗi **gói thầu / hợp đồng / khoản chi là một dòng**. Chọn **Khoản mục** trong 7 loại cố định:

`I. Bồi thường, hỗ trợ, tái định cư · II. Xây dựng · III. Thiết bị · IV. Quản lý dự án · V. Tư vấn · VI. Chi phí khác · VII. Dự phòng`

Chi phí thẩm tra, phê duyệt quyết toán, bảo hiểm, lệ phí thuộc *Chi phí khác*. Khoản mục *Quản lý dự án* và *Dự phòng* ghi gộp một dòng.

| Cột | Cách nhập |
|---|---|
| Nội dung / gói thầu / số hợp đồng | Tên gói thầu kèm số, ngày hợp đồng. |
| Tổng mức đầu tư (cột 3), Dự toán (cột 4) | Giá trị được duyệt lần cuối. |
| **Giá trị đề nghị quyết toán (cột 5)** | Qua hợp đồng: tổng quyết toán A-B. Không qua hợp đồng: số thực chi hợp lệ trong định mức. Hợp đồng không có nghiệm thu: **0**. |
| Nguyên nhân tăng, giảm (cột 6) | **Bắt buộc** khi cột 5 khác cột 3/4; nêu căn cứ cụ thể. |
| Được duyệt (Mẫu 10) | Chỉ cho dự thảo Mẫu 10; trống = bằng giá trị đề nghị. |

Phía dưới là **chi phí được phép không tính vào giá trị tài sản**: *Thiệt hại do bất khả kháng* và *Chi phí không tạo nên tài sản* (cần có biên bản/căn cứ theo hướng dẫn trong ô).

**Giá trị tài sản hình thành = Tổng chi phí đề nghị quyết toán − (thiệt hại + chi phí không tạo tài sản).**

### 4.5 Tài sản (Mẫu 05, chỉ loại A)
Mỗi dòng một tài sản: tên/ký hiệu/quy mô, đơn vị tính, số lượng, **giá đơn vị** (đã gồm chi phí chung phân bổ), ngày đưa vào sử dụng, đơn vị tiếp nhận. **Tổng nguyên giá = số lượng × giá đơn vị** tự tính. Tổng nguyên giá phải bằng *giá trị tài sản hình thành* ở trang Chi phí.

### 4.6 Vật tư tồn (Mẫu 06, chỉ loại A)
Vật tư, vật liệu, thiết bị tồn đọng theo sổ kế toán và biên bản kiểm kê tại ngày khóa sổ. Chọn **Nhóm**: *I. Giao đơn vị tiếp nhận* hoặc *II. Xử lý theo quy định*. Nếu không có thì **để trống**, biểu tự ghi "Không có".

### 4.7 Công nợ (Mẫu 07)
Mỗi **nhà thầu / đơn vị / cá nhân đã nhận tiền hoặc có giá trị quyết toán là một dòng**:
- *Giá trị đề nghị quyết toán* — khớp dòng tương ứng ở trang Chi phí (không nghiệm thu = 0);
- *Số vốn đã giải ngân* — thanh toán khối lượng cộng tạm ứng đã chi cho đối tượng đó.

**Phải thu** = đã giải ngân − đề nghị (nếu dương); **Phải trả** = đề nghị − đã giải ngân (nếu dương). Hai cột này tự tính.

### 4.8 Văn bản (Mẫu 02, mục I Mẫu 08)
Danh sách văn bản xếp **theo thứ tự thời gian**. Chọn **Nhóm**: *I. Văn bản pháp lý*, *II. Hợp đồng, phụ lục*, *III. Kết luận thanh tra, kiểm toán*. Nhập tên văn bản, **ký hiệu** (không ghi chữ "Số", ví dụ `101/QĐ-UBND`), **ngày ban hành**, cơ quan ban hành/các bên ký, ghi chú.

Với **hồ sơ loại B**, trang còn có các dòng cố định của Mẫu 08 (quyết định phê duyệt dự án/dự toán, chủ trương, đề cương, dự toán chi phí, văn bản phê duyệt, **văn bản cho phép dừng**). Để trống thì biểu ghi "Không có".

### 4.9 Thuyết minh (phần V Mẫu 01, phần III Mẫu 08)
Các ô văn bản tự do: thuận lợi/khó khăn; thay đổi quy mô, thiết kế, chi phí…; thực hiện kết luận thanh tra, kiểm toán; nhận xét chấp hành trình tự thủ tục; quản lý vốn, tài sản; kiến nghị. Để trống các mục "thay đổi", "thanh tra" thì biểu tự ghi "Không có".

## 5. Các mẫu do cơ quan quản lý/thẩm tra lập (09–12)

Các trang này chỉ cần dùng khi bạn là đơn vị lập các mẫu đó; chủ đầu tư có thể chuẩn bị trước.

| Mẫu | Nội dung | Ai lập |
|---|---|---|
| **09** | Kết quả tổng quyết toán **dự án quan trọng quốc gia** (đơn vị triệu đồng; nhập theo từng dự án thành phần, các dòng cùng nhóm tự cộng) | Đơn vị đầu mối tổng hợp |
| **10** | **Dự thảo quyết định phê duyệt quyết toán** (căn cứ, điều khoản, nơi nhận, trách nhiệm thi hành; lấy số "được duyệt" từ trang Nguồn vốn và Chi phí, trống = theo đề nghị; công nợ trống = lấy từ Mẫu 07) | Cơ quan chủ trì thẩm tra |
| **11** | **Báo cáo tình hình quyết toán vốn đầu tư công trong năm** (đơn vị tỷ đồng). Chỉ nhập các dòng chi tiết; **dòng tổng và cột 3 tự tính**. Có tuỳ chọn *Trong năm không phát sinh* → văn bản ghi "không có phát sinh", không kèm biểu | Cơ quan thẩm tra, UBND cấp xã, bộ/cơ quan trung ương, UBND cấp tỉnh |
| **12** | **Phiếu giao nhận hồ sơ quyết toán** (bên giao/bên nhận, danh mục hồ sơ đã nộp, thiếu, đề nghị bổ sung, thời hạn hoàn chỉnh). Ngày ký phiếu là ngày nhận hồ sơ | Cơ quan thẩm tra lập khi nhận hồ sơ trực tiếp |

## 6. Kiểm tra số liệu

Vào trang **Kiểm tra & xuất file**. Phần đầu liệt kê các phép đối chiếu, mỗi dòng ✓ (xanh, khớp) hoặc ✗ (đỏ, lệch, kèm số cụ thể hai vế):

| Phép kiểm tra | Nguồn số liệu |
|---|---|
| Giải ngân của chủ đầu tư **khớp** Kho bạc | Trang Giải ngân |
| Vốn đã giải ngân ở Nguồn vốn **khớp** lũy kế Mẫu 03 (và từng nhóm nguồn) | Nguồn vốn ↔ Giải ngân |
| Mẫu 07: tổng "đã giải ngân" **khớp** lũy kế Mẫu 03 | Công nợ ↔ Giải ngân |
| Mẫu 07: tổng "giá trị đề nghị" **khớp** tổng chi phí đề nghị quyết toán | Công nợ ↔ Chi phí |
| Tổng chi phí đề nghị quyết toán **không vượt** tổng mức đầu tư/dự toán được duyệt | Chi phí |
| Mẫu 05: tổng nguyên giá **khớp** giá trị tài sản hình thành (loại A) | Tài sản ↔ Chi phí |
| Giá trị tài sản hình thành **không âm** | Chi phí |

Kết quả cập nhật ngay khi bạn sửa số liệu. **Nên xử lý hết ✗ trước khi xuất file**, nhưng app vẫn cho xuất khi còn lệch (ví dụ khi lệch có giải trình hợp lệ).

> Các phép kiểm tra chỉ đối chiếu nội bộ số liệu đã nhập; không thay thế việc rà soát chứng từ gốc.

## 7. Xuất Excel và Word

Ở phần **Chọn mẫu xuất** có bảng 12 mẫu với hai cột đánh dấu **Excel** và **Word**. **Dòng tô đậm** là bộ mẫu bắt buộc theo loại hồ sơ đã chọn; Mẫu 09–12 chọn thêm nếu cần. Đổi *Loại hồ sơ* thì danh sách chọn được đặt lại theo mặc định.

**Xuất Excel**
- Một file `.xlsx`, **mỗi mẫu một sheet**, tên file `Quyet_toan_TT73_<tên dự án>.xlsx`.
- Có **công thức** tổng cộng, chênh lệch, công nợ; file đặt tính lại khi mở.
- Kèm **sheet ẩn `_DATA`** chứa dữ liệu nhập để có thể **Mở file** nạp lại sau này. Không xoá sheet này nếu muốn mở lại.
- ⚠️ Sửa tay trực tiếp trong Excel sẽ **không** được nạp lại; muốn sửa số liệu hãy sửa trong công cụ rồi xuất lại.

**Xuất Word**
- Mỗi mẫu một file `Mau_<số>_QTDA_<tên dự án>.docx`.
- Chọn *Mỗi mẫu một file .docx riêng* hoặc *Gom các file .docx vào một file .zip*.
- Nút **Word** ở cuối mỗi dòng tải ngay riêng mẫu đó.

Cần Internet để tải thư viện tạo file (hoặc cấu hình [chạy offline](INSTALL.md#5-chạy-hoàn-toàn-offline-tuỳ-chọn)). Trình duyệt có thể hỏi quyền tải nhiều file — hãy cho phép.

## 8. Lưu, mở lại và làm việc nhiều lần

| Muốn | Làm |
|---|---|
| Tiếp tục ở lần mở sau | App **tự lưu** vào trình duyệt; mở lại đúng cách/đúng trình duyệt là còn nguyên. |
| Sao lưu / chuyển sang máy khác | **Lưu file dữ liệu (.json)** → ở máy mới bấm **Mở file** chọn file đó. |
| Sửa tiếp từ file Excel đã xuất | **Mở file** chọn file `.xlsx` do công cụ xuất ra. |
| Làm nhiều dự án | Mỗi dự án lưu một file `.json` riêng (tên file lấy theo tên dự án); mở file tương ứng khi cần. App chỉ giữ **một** bản nháp tại một thời điểm. |
| Bắt đầu hồ sơ mới | Lưu `.json` hồ sơ cũ → **Dữ liệu mới** (bấm hai lần). |

⚠️ Xoá dữ liệu duyệt web, đổi trình duyệt hoặc đổi cách mở có thể làm mất bản nháp tự lưu → hãy lưu file `.json` định kỳ. Mở file sẽ **thay thế** dữ liệu đang nhập.

## 9. Mẹo nhập liệu

- **Số tiền** nhập theo đồng, có thể gõ dấu chấm ngăn cách hàng nghìn và dấu phẩy thập phân kiểu Việt Nam (ví dụ `1.520.000.000`).
- Nhập **theo thứ tự menu** từ trên xuống để các trang sau đã có dữ liệu đối chiếu.
- Mỗi gói thầu/hợp đồng ở trang Chi phí nên có **một dòng tương ứng** ở trang Công nợ cùng giá trị đề nghị.
- Rê chuột vào **tiêu đề cột** trong bảng để xem gợi ý cách điền (tooltip).
- Ghi **ngày** bằng ô chọn ngày; ký hiệu văn bản **không** ghi chữ "Số".
- Dùng nút **×** cuối dòng để xoá dòng; dùng **Nạp dữ liệu mẫu** để xem ví dụ điền đúng.
- Lưu file `.json` ngay sau khi hoàn tất nhập và sau mỗi lần sửa lớn.

## 10. Câu hỏi thường gặp

**Dữ liệu dự án của tôi có bị gửi đi đâu không?**
Không. Mọi xử lý diễn ra trong trình duyệt. Chỉ có 3 thư viện mã nguồn mở được tải về từ CDN.

**Dùng bản GitHub Pages thì người khác có thấy số liệu của tôi không?**
Không. GitHub chỉ cung cấp file app; số liệu nằm trên máy bạn.

**App có cho nhập nhiều dự án cùng lúc không?**
Không, mỗi lần một dự án. Hãy lưu từng dự án thành file `.json` riêng.

**Vì sao không xuất được file?**
Thường do không tải được thư viện từ CDN (mất mạng/bị chặn) hoặc chưa chọn mẫu nào ở cột Excel/Word. Xem [Xử lý sự cố](INSTALL.md#8-xử-lý-sự-cố).

**Mở lại file Excel báo không có dữ liệu của công cụ?**
Chỉ file `.xlsx` do công cụ xuất (còn sheet ẩn `_DATA`) mới mở lại được. Dùng file `.json` để chắc chắn.

**Kiểm tra báo ✗ nhưng tôi biết số liệu đúng?**
Phép kiểm tra chỉ so các tổng đã nhập. Rà lại từng trang (đặc biệt Giải ngân, Nguồn vốn, Công nợ); nếu lệch có lý do hợp lệ thì ghi giải trình ở cột *Ghi chú*/phần thuyết minh.

**Báo lỗi hoặc đề xuất cải tiến ở đâu?**
Mở một **Issue** trên trang GitHub của dự án (không đính kèm số liệu dự án thật).
