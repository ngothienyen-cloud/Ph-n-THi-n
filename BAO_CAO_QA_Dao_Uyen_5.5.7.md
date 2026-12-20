# Báo cáo QA — 《Đạo Uyên》v5.5.7

- **File gốc:** `Đạo Uyên v5.5.7.json` (chara_card_v3; 355 entry WB, 24 regex, 5 script Trợ lý Tavern).
- **File kết quả:** `Dao_Uyen_v5.5.7_da_sua.json`
- **Kiến trúc thẻ:**
  - Biến: Zod Schema (`TH_SCRIPT[1] "ZOD"`) + `[initvar]` YAML (WB id=231).
  - World Info: điều phối bằng EJS `getwi` (WB id=93, 155).
  - Giao diện: dùng `regex_scripts` (HTML/JS).
  - Đây là thẻ dịch từ tiếng Trung sang tiếng Việt.

## Đã kiểm bằng công cụ

- JSON hợp lệ, không có ký tự `\ufffd`.
- `node --check` toàn bộ JS:
  - 5 TH script;
  - khối `<script>` trong RX6, RX7, RX8, RX9, RX19 và `first_mes`.
- 24 `findRegex` đều biên dịch được.
- `[initvar]` parse YAML được.
- 16 lời gọi `getwi` đều khớp `comment` duy nhất.
- Schema đã sửa chạy thử bằng zod 4.6.7 + lodash.

---

## [Hạng mục 0] Không phát hiện lỗi.

## [Hạng mục 1] Không phát hiện lỗi.

## [Hạng mục 2] Không phát hiện lỗi.

## [Hạng mục 3]

**[MAJOR] [Đối chiếu tên biến]**

- **[Vị trí]** `REGEX[19] "MVU.MOD"` so với `TH_SCRIPT[1] "ZOD"` (`Nhân Vật Chính.Khí Vận`) và `WB id=227`.
- **[Mô tả lỗi]**
  - Giao diện đọc `t["Số Lần Còn Lại"] ?? t["Số lần còn lại"]` để hiện số lần dùng còn lại của khí vận.
  - Schema `Khí Vận` không khai báo key này, và `z.object` mặc định sẽ strip key lạ.
  - Quy tắc cũng không yêu cầu AI ghi key này.
  - Hậu quả: ô này luôn hiện "không giới hạn", kể cả với khí vận chủ động có giới hạn số lần.
- **[Đề xuất sửa]** — ĐÃ SỬA
  - Schema: thêm `"Số Lần Còn Lại": safeString().prefault('')`. Key viết thường như `số lần còn lại` vẫn được `makeKeyNormalizer` chuẩn hóa về đúng tên.
  - WB id=227: thêm `Số Lần Còn Lại` vào `type` của Khí Vận, kèm một dòng `check` hướng dẫn AI ghi key này.

## [Hạng mục 4]

**[MINOR] [Giá trị mặc định]**

- **[Vị trí]** `WB id=229` (Tông Môn) so với `WB id=231` `[initvar]` và Schema.
- **[Mô tả lỗi]**
  - `"chưa chỉ định thì giữ nguyên tán tu"`: giá trị khởi tạo là `Không`, nên không có "tán tu" nào để giữ nguyên.
  - Chỉ dẫn này mâu thuẫn với WB id=227 (`Khi không có tông môn thì điền tán tu`).
- **[Đề xuất sửa]** Đổi thành `chưa chỉ định thì ghi "Tán tu"`. — ĐÃ SỬA

## [Hạng mục 5] Không phát hiện lỗi.

## [Hạng mục 6]

**[MAJOR] [Logic JS]**

- **[Vị trí]** `REGEX[7] "Tạo nhân vật khởi đầu2 (MVU.MOD)"`, hàm `resetMvuToDefaults()` và `initMvuDefaults()`.
- **[Mô tả lỗi]**
  - Hàm `_.set` ghi đè toàn bộ `stat_data.Thế Giới` bằng một object thiếu `Hồi Chiêu Chạm Trán`.
  - Schema lấp key bị thiếu bằng `prefault(0)`, trong khi `[initvar]` đặt giá trị `15`.
  - Hậu quả: sau khi người chơi bấm quay lại ở màn tạo nhân vật, hồi chiêu chạm trán về 0, nên chạm trán động có thể xảy ra ngay lượt đầu.
- **[Đề xuất sửa]** Thêm `"Hồi Chiêu Chạm Trán": 15,` vào cả hai object mặc định. — ĐÃ SỬA

---

**[MINOR] [Mâu thuẫn quy tắc]**

- **[Vị trí]** `WB id=227` so với `WB id=229`.
- **[Mô tả lỗi]**
  - Động Hướng: id=227 ghi `tối đa duy trì đồng thời 2 sự kiện lớn`, còn id=229 ghi `Duy trì 2~3 sự kiện` / `maintain 2~3 linked events`.
  - Tuyệt Sắc Bảng: id=227 ghi `2~3 mục`, còn id=229 ghi `Bắt buộc thay đổi hai mục` / `pick 2 DIFFERENT`.
- **[Đề xuất sửa]** Thống nhất về **2** cho cả hai, theo quy tắc chi tiết ở id=227. — ĐÃ SỬA

## [Hạng mục 7]

**[MINOR] [Văn bản]**

- **[Vị trí]** `data.description` (và `description` ở gốc).
- **[Mô tả lỗi]** Từ `lỗ đít` lặp hai lần trong cùng một danh sách liệt kê.
- **[Đề xuất sửa]** Bỏ lần lặp thứ hai. — ĐÃ SỬA

---

## Ghi chú — không tính là lỗi

- **Chữ Hán còn trong RX8, RX9, RX19 và WB 287–289, 323–324:**
  - đó là bảng tra song ngữ (`labelMap`, `__DY_KEY_PAIRS`, `__ZH`, `RX_NONE`…) hoặc dòng `Nguyên tác tiếng Trung` cố ý giữ lại;
  - không hiện lên giao diện.
- **Tên nút của `TH_SCRIPT[0] "MVU"` bằng tiếng Trung:** đó là nút của thư viện MVU bên ngoài, cố ý giữ nguyên.
- **`Biểu Cảm` trong Ngọc Giản bị Schema strip:** không mất dữ liệu, vì sticker đã được nhúng vào `Nội Dung` dưới dạng `<!--yj-sticker:…-->` và giao diện đọc lại từ đó.
- **RX13, 14, 17, 18 (Tiên Giới) bị tắt:** khớp với công tắc Tiên Giới (WB id=155) đang tắt, nên là thiết kế, không phải lỗi.
