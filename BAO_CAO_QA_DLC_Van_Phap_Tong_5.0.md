# Báo cáo QA — DLC Vạn Pháp Tông 5.0 (dùng cùng 《Đạo Uyên》v5.5.7)

- **File gốc:** `DLC Vạn Pháp Tông 5.0.json` (World Info, 166 entry; 109 entry có điều kiện `@@if`, 1 entry có EJS).
- **File kết quả:**
  - `DLC_Van_Phap_Tong_5.0_da_sua.json`
  - nhật ký từng chỗ sửa: `DLC_Van_Phap_Tong_5.0_nhat_ky_sua.txt`
- **Thẻ đi kèm đã sửa thêm:** `Dao_Uyen_v5.5.7_da_sua.json`.
- **Nguyên nhân chung:** phần lớn lỗi do bản dịch máy đụng vào code JS:
  - tên thuộc tính bị tách thành nhiều chữ;
  - ngoặc trong regex bị vỡ;
  - tên đường dẫn biến bị dịch mỗi chỗ một kiểu;
  - các logic vốn viết cho chữ Hán (tách lấy chữ đầu tiên, cắt 3 ký tự) không còn đúng với tiếng Việt.

## Đã kiểm bằng công cụ

- **Phân tích cú pháp (acorn):** toàn bộ 109 điều kiện `@@if` và khối EJS.
  - Trước khi sửa: 21 khối hỏng.
  - Sau khi sửa: 0.
- **Biên dịch EJS (`ejs`):** 0 lỗi.
- **Chạy thật toàn bộ điều kiện và EJS:** giả lập `getvar` với hai kịch bản — trong tông vào kỳ Biện Kinh, và ngoài tông. Không có lỗi khi chạy.
  - Trong tông, đúng kỳ Biện Kinh: entry 80 in ra đúng `「Vạn Pháp Biện Kinh Đại Hội」…`.
  - Ở ngoài tông: chỉ 4 điều kiện bật, đều là điều kiện không phụ thuộc vị trí.
- **Đối chiếu đường dẫn `getvar`:** 44 đường dẫn, so với schema Zod của thẻ.
- **Kiểm schema mới bằng zod 4:** nhánh `Vạn Pháp Tông` được giữ; khi MOD tắt thì nhánh không tự sinh ra.

---

## [Hạng mục 0]

**[BLOCKER] [Cắt xén]**

- **[Vị trí]** `WB uid=80`, dòng `@@if`.
- **[Mô tả lỗi]** Bản dịch chèn `\n\n` vào giữa mảng `"names":[`. Điều kiện bị cắt làm hai dòng, nửa sau rơi xuống thành văn bản thường.
- **[Đề xuất sửa]** Nối lại thành một dòng. — ĐÃ SỬA

## [Hạng mục 1]

**[BLOCKER] [Cú pháp EJS]** — *đây chính là lỗi trong ảnh chụp màn hình*

- **[Vị trí]** `WB uid=80` "[Thông báo hiện trường: Kỳ họp cố định Vạn Pháp Tông]", khối `<%- … %>`.
- **[Mô tả lỗi]** `e.ĐánhGiáBáoCáoThi đấu===true`: tên thuộc tính có dấu cách nên JS báo `missing ) after argument list`. Lỗi này lặp lại cả trong `@@if` của cùng entry.
- **[Đề xuất sửa]** Đổi thành `e["ĐánhGiáBáoCáoThi đấu"]`. — ĐÃ SỬA

---

**[BLOCKER] [Cú pháp `@@if`]**

- **[Vị trí và mô tả lỗi]** 20 entry khác:
  - **Tên thuộc tính có dấu cách** (`e.Vai Trò Tham Gia`, `meeting?.Địa Điểm`, `p.Thân Mật`…): uid 12, 70, 88, 93, 102, 103, 104, 108, 109, 110, 111, 112, 159.
  - **Thiếu `)` cuối điều kiện:** uid 8, 40, 72.
  - **Thừa `)`:** uid 106.
  - **Regex hỏng:**
    - uid 0: nhóm `Huyền Cơ(?: … Thiên Cơ(?: …)` chưa đóng;
    - uid 83: `Đỉnh Thiên Cơ [q]u khu)?` thừa ngoặc.
  - Điều kiện hỏng thì entry không bao giờ được bật.
- **[Đề xuất sửa]**
  - Đổi sang dạng ngoặc vuông `e["…"]`.
  - Thêm hoặc bớt ngoặc cho cân.
  - Sửa regex theo bản đúng ở các entry anh em. — ĐÃ SỬA (danh sách đầy đủ trong nhật ký)

## [Hạng mục 2] Không phát hiện lỗi.

## [Hạng mục 3]

**[MAJOR] [Thẻ xóa nhánh biến của MOD]**

- **[Vị trí]** Thẻ `TH_SCRIPT[1] "ZOD"`.
- **[Mô tả lỗi]**
  - MOD ghi các nhánh `/Vạn Pháp Tông/Hoạt Động`, `/Danh Lục`, `/Nhập Môn`…
  - Schema không khai báo `Vạn Pháp Tông`, nên `z.object` xóa toàn bộ nhánh này sau mỗi lượt.
- **[Đề xuất sửa]** — ĐÃ SỬA
  - Thêm `"Vạn Pháp Tông": z.record(z.string(), z.any()).catch({}).optional()` và đưa khóa này vào `TOP_LEVEL_KEYS`.
  - `TH_SCRIPT[2]`: thêm `Vạn Pháp Tông` vào `MOD_ROOTS` và `RECORDS`.

---

**[MAJOR] [Đường dẫn sai so với schema]**

- **uid 80, 88, 93, 97:** tham số thời gian (`nowText`) lại nhận `Thế Giới.Địa Điểm Hiện Tại` → đổi thành `Thời Gian Hiện Tại`.
- **uid 102:** `Thế Giới.Hiện Tại Thời Gian` → `Thời Gian Hiện Tại`.
- **uid 79, 101, 102:** `stat_data.Cơ Duyên` / `stat_data.Cơ Hội` → `stat_data.Cơ Ngộ`.
- **uid 12:** `Nhân Vật Chính.Linh căn` → `Linh Căn`.
- **uid 104:** `Đạo lữ` → `Đạo Lữ`.
- **uid 159:** 7 lời gọi `getvar` thiếu tiền tố `stat_data.`. Riêng `Cục Diện Thánh Vị Vạn Pháp` → `stat_data.Sự Kiện.Cục Diện Thánh Vị Vạn Pháp`.
- **uid 104, 108, 109, 110, 111:** độ thân thiết của Đạo Lữ được đọc bằng `Thân Mật` / `Thân mật` / `Mật` / `Hảo Cảm` / `Độ Thân Mật`, nhưng schema đặt tên trường là `Thân Thiết` → đổi về `Thân Thiết`.

— ĐÃ SỬA

## [Hạng mục 4]

**[MAJOR] [Bộ đọc ngày không khớp định dạng thời gian của thẻ]**

- **[Vị trí]** 12 hàm `parse` trong uid 77, 79, 80 (2 hàm), 84, 86, 88, 93, 95, 97, 101, 102.
- **[Mô tả lỗi]**
  - Bộ đọc dùng thứ tự kiểu Trung Quốc: `3726 năm·5 tháng 6 ngày`.
  - Thẻ dạy AI ghi `Nhị Thập Lục Nguyên Hội lịch·Năm 3726·Ngày 6 tháng 5·…`.
  - Hậu quả: `parse` luôn trả `null`, nên mọi điều kiện theo lịch đều tắt.
- **[Đề xuất sửa]** — ĐÃ SỬA
  - Đặt trước mỗi regex một bước chuẩn hóa: `Năm Y·Ngày D tháng M` → định dạng riêng mà bộ đọc đó cần (giữ đúng kiểu có hoặc không có dấu cách).
  - Chuỗi đã đúng định dạng thì giữ nguyên.

---

**[MAJOR] [Bộ nhận diện vị trí — 96 bản sao]**

- **Lấy chữ đầu tiên:** 66 entry dùng `p.split(/\s+/,1)[0]` để lấy tên địa điểm. Cách này đúng với chữ Hán, nhưng với tiếng Việt chỉ còn chữ "Vạn" và không bao giờ khớp. → Dùng cả đoạn tên.
- **Cắt 3 ký tự:** 54 entry dùng `p.slice(3)`, đúng độ dài chữ `万法宗`. → Đổi thành `p.slice("Vạn Pháp Tông".length)`.
- **Ký tự tách đoạn có rác dịch thuật:** uid 94, 96, 158 viết `split(/[·・joon]/)`. → `split(/[·・]/)`.
- **Nhãn sai:**
  - uid 10: nhánh Hạ Phường bị dịch thành "Tiên thành Vạn Pháp Thiên Nghi", và mảng so sánh ghi `"Địa Điểm Hiện Tại"` thay cho `"Tiếp Dẫn Đăng Ký Điện"`;
  - uid 108: so sánh `"Tiếp dẫn đăng ký điện"` viết thường.
- **Danh sách địa danh:** thêm cờ `i` (không phân biệt hoa/thường) và đủ biến thể tên Tiên thành có trong MOD.
- **Kết quả:**
  - Trước khi sửa: 24/98 bản nhận ra địa điểm trong tông.
  - Sau khi sửa: 96/96 bản trả đúng nhãn mà entry gọi nó mong đợi.

— ĐÃ SỬA

## [Hạng mục 5] Không phát hiện lỗi.

## [Hạng mục 6] Không phát hiện lỗi.

## [Hạng mục 7] Không áp dụng (đã sửa ở hạng mục 3–4).

---

## CÒN TỒN ĐỌNG — CHƯA SỬA, cần bản gốc tiếng Trung

**[MAJOR] [Tên khóa dịch không thống nhất giữa các entry]**

- **[Mô tả lỗi]** Cùng một khóa gốc nhưng mỗi entry dịch một kiểu, nên code đọc một tên còn quy tắc dạy AI ghi tên khác:
  - **Nhánh Yên Vũ Yên:** 7 biến thể (`Yên Vũ Yên Vãng Lai` / `vãng lai` / `Qua lại` / `Giao Lưu` / `Giao lưu Yên Vũ Yên`…). Trường con cũng vậy: `Gặp Gỡ` / `hội_ngộ` / `Gặp mặt`; `Ghi Chép Quan Hệ` / `Quan Hệ Ghi Chép` / `Hồ Sơ Quan Hệ` / `Bản ghi quan hệ`.
  - **Sổ đệ tử:** `Danh Lục` / `Danh Tịch` / `Danh Mục` / `Tên Sách`.
  - **Trường của bản ghi `Hoạt Động`:** `ĐãXácNận` / `Đã Xác Nhận` / `Đã xác nhận` / `Đã Xác Minh` / `Đã xác thực`; `TrạngTháiCôngBố` / `Trạng Thái Thông Báo` / `Công Bố Trạng Thái`; `ĐãKiểmTraKếtThúc` / `Đã Xác Thực Kết Thúc` / `Đã Xác Minh Kết Thúc`…
  - **Địa danh** trong regex và trong văn bản thiết lập cũng lệch nhau (`Thiên Cơ` / `Thiên Ki` / `Thiên Khí` / `Thân Cơ`…).
- **[Vì sao chưa sửa]** Chọn tên nào làm chuẩn phải dựa vào khóa tiếng Trung gốc (ví dụ: 已确认 với 公告已确认 là hai khóa khác nhau). Đoán tên sẽ làm hỏng thêm.
- **[Đề xuất sửa]** Cung cấp file MOD gốc tiếng Trung. Khi đó lập bảng thuật ngữ 1:1 cho mọi khóa biến và địa danh, rồi áp đồng loạt vào code `@@if`/EJS lẫn văn bản quy tắc.
