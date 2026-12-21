# Báo cáo QA: Đại lục Iselia 3.9

Phạm vi: lời mở đầu, regex, script và metadata được cập nhật lên 3.9. Worldbook là bản dịch của bạn, chỉ sửa các chỗ làm hỏng tính năng (liệt kê ở mục 3).

## 1. Kết quả theo QA Prompt (trạng thái sau khi sửa)

- `[Hạng mục 0]` Không phát hiện lỗi.
- `[Hạng mục 1]` Không phát hiện lỗi.
- `[Hạng mục 2]` Không phát hiện lỗi.
- `[Hạng mục 4]` Không phát hiện lỗi.
- `[Hạng mục 5]` Không phát hiện lỗi.
- `[Hạng mục 7]` Không phát hiện lỗi ở phần giao diện đang bật.

**[MAJOR] [Hạng mục 6]**
**[Vị trí]** Script 10 `世界状态` và script 13 `叙事减负自动化脚本`
**[Mô tả lỗi]** Hai script mới của 3.9 chỉ là trình nạp mã tiếng Trung từ mạng, đọc và ghi biến tiếng Trung. Đã TẮT để không phá biến tiếng Việt. Hệ quả: các bảng Hiện Trạng Các Nước, Cục Diện Bên Ngoài và Thời Không Song Song không có nguồn cập nhật tự động.
**[Đề xuất sửa]** Cần mã nguồn của hai script để Việt hóa rồi bật lại.

**[MAJOR] [Hạng mục 6]**
**[Vị trí]** Worldbook: 28, 33, 35–39, 42–48, 52, 54, 56, 58, 60, 62, 64, 66, 70, 71, 73–75, 77, 79, 80, 223, 298, 305
**[Mô tả lỗi]** Bản dịch còn là nội dung 3.7 nên thiếu các đoạn đổi theo năm, theo vị trí hoặc theo tuyến của 3.9. Không gây lỗi, nhưng nhân vật ở năm 1440 vẫn nhận mô tả của năm 1497, và mục luôn xuất bản đầy đủ.
**[Đề xuất sửa]** Dịch bổ sung các đoạn đó từ bản Trung 3.9:
  - thiếu khối "Lịch sử theo thời kỳ" (◆历史局势): 28, 29, 33, 35–39, 42–48;
  - thiếu bản rút gọn khi ở xa (远景简档): 29–32, 34, 40, 41, 43–50, 52–54, 56, 58, 60, 62, 64, 66, 69–71;
  - thiếu đoạn tuổi và giai đoạn của NPC theo năm: 298, 305; thiếu bản rút gọn: 223;
  - thiếu đoạn riêng cho Tiền Truyện hoặc IF: 70, 73–75, 77, 79, 80.

**[MAJOR] [Hạng mục 6]**
**[Vị trí]** Trang mở đầu (regex 22)
**[Mô tả lỗi]** Bản Trung 3.9 nạp trang này từ mạng. Bản Việt dùng trang 3.7 đã dịch, thêm công tắc Tiền Truyện và Quốc Độ Dưới Lòng Đất. Thay đổi khác của trang gốc 3.9, nếu có, chưa được đưa vào.
**[Đề xuất sửa]** Đối chiếu với mã nguồn trang gốc 3.9.

**[MINOR] [Hạng mục 3]**
**[Vị trí]** Tên riêng trong Worldbook
**[Mô tả lỗi]** Một tên có nhiều cách viết: Messalia (43 lần) / Mesalia (20), Walheim (15) / Valheim (2), Selana (4) / Selena (4), Đại Viêm Vương Triều / Long Triều, Mê Mê / Be Be / Mie Mie / Miên Miên. Mục 345 liệt kê 65 địa danh, bản Trung có 78.
**[Đề xuất sửa]** Chọn một cách viết rồi thay toàn bộ. Tên mục `[DLC] …` phải giữ khớp với trang mở đầu.

**[MINOR] [Hạng mục 3]**
**[Vị trí]** Lời mở đầu 2 (Tiên Dân Thức Tỉnh), `Tuổi`
**[Mô tả lỗi]** Giá trị `0 (Tuổi sinh lý…)` bị schema đổi thành `0`. Bản gốc cũng vậy.
**[Đề xuất sửa]** Ghi `20` nếu muốn thanh trạng thái hiện tuổi sinh lý.

## 2. Lỗi đã sửa ngoài Worldbook

| Mức | Hạng mục | Vị trí | Lỗi | Cách sửa |
|---|---|---|---|---|
| BLOCKER | 4 | 9 lời mở đầu | Ngày viết theo nhiều kiểu, mã đọc năm thất bại và quay về 1497 | Thống nhất `Thánh Quang Lịch Y Năm M Tháng D Ngày` |
| BLOCKER | 6 | Trang mở đầu, thanh trạng thái | 4 mục Tiền Truyện bật sẵn làm cờ Tiền Truyện tự bật, NPC chính tuyến bị ẩn | Tắt mặc định, thêm công tắc riêng ở tab Ⅷ |
| MAJOR | 3 | Trang mở đầu | Ghi tên lệch Worldbook: Oldenham, Urgat, Sylvanthir, Dorheim, 21 tên thần, Sa Đỉ Lạ | Đổi theo tên trong Worldbook |
| MAJOR | 5 | Trang mở đầu | `Thế lực/Hãn quốc Urgat/Mạch Lịch Sử` không tồn tại | `Thế Lực/Urgot/Mạch Lạc Lịch Sử` |
| MAJOR | 5 | Trang mở đầu, tuyến IF | Bộ lọc tắt luôn Trình kích hoạt kỷ nguyên, mục vốn có nhánh IF riêng ở 3.9 | Bỏ từ khóa đó khỏi bộ lọc |
| MAJOR | 3 | Schema | Cắt mất trường mới của 3.9 và `Hướng`, `Mức Độ Ảnh Hưởng` của tin tức | Bổ sung trường, cho phép giá trị lệch hoa thường |
| MAJOR | 3 | 9 lời mở đầu | 215 khóa biến không khớp schema | Đổi theo schema |
| MAJOR | 4 | Các bảng regex | Nhãn trong Worldbook lệch hoa thường hoặc khác từ nên ô trống (chủ soái, gắn kết, sinh mệnh cá thể, tiêu điểm…) | Thêm bộ chuẩn hóa nhãn |
| MAJOR | 2 | 27 regex | findRegex chỉ bắt thẻ tiếng Trung | Bắt cả thẻ tiếng Việt và tiếng Trung |
| MINOR | 6 | Khung nội dung | Địa danh dính chữ `VươngquốcAlbion` | Giữ khoảng trắng |
| MINOR | 3 | Thẻ địa điểm (regex 23) | `Walheim`, `Cảng Krohn` không có ảnh, chỉ `Valheim`, `Cảng Kroon` có | Thêm hai tên vào cùng ảnh |
| MINOR | 7 | Script 4, 14 | Câu dịch sai nghĩa | Dịch lại |

## 3. Thay đổi trên Worldbook (tệp gốc giữ nguyên)

| UID | Mục | Trước | Sau | Lý do |
|---|---|---|---|---|
| 0 | Thế Giới/Biên Niên Lục | `/Lịch Thánh Quang năm \d+/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)\s*(?:năm\s*)?\d+(?:\s*Năm)?/i` | mẫu ngày không khớp định dạng của initvar |
| 29 | Địa Điểm/Vulcan | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 30 | Địa điểm/Vân Trung Bí Cảnh | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 31 | Địa điểm/Di Tích Tiên Dân | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 32 | Địa Điểm/Kaitan | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 34 | Địa điểm/Eresson | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 40 | Địa điểm/Tẫn Uyên | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 41 | Địa điểm/Lục Hoa Chi Đình | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 43 | Địa điểm/Morgana | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 44 | Địa điểm/Arcana | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 45 | Địa điểm/Vương quốc Albion/Đông Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 46 | Địa điểm/Vương quốc Albion/Bắc Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 47 | Địa điểm/Vương quốc Albion/Nam Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 48 | Địa điểm/Vương quốc Albion/Tây Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 49 | Địa điểm/Sương Khung | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 50 | Địa điểm/Lân Hoang | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 52 | Thế lực/Hãn Quốc Urgot | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 53 | Thế Lực/Vulcan/Đế Quốc Chủng Thằn Lằn | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 54 | Thế lực/Hợp Chúng Thành Bang Calantia | `/Thánh Quang Lịch(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 54 | Thế lực/Hợp Chúng Thành Bang Calantia | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 56 | Thế lực/Dorrheim | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 58 | Thế lực/Đế quốc Oldenan | `/Thánh Quang Lịch(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 58 | Thế lực/Đế quốc Oldenan | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 60 | Thế lực/Niflheim | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 62 | Thế Lực/Silvantir | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 64 | Thế lực/Neretin | `/Thánh Quang Lịch(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 64 | Thế lực/Neretin | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 66 | Thế Lực/Bang Liên Ethel | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 69 | Thế lực/Vương quốc Albion | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 70 | Thế lực/Vương quốc Albion/Mạch lịch sử | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 71 | Thế lực/Vương quốc Albion/Bí khố | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 72 | Tổ chức/Công hội Mạo hiểm giả | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 74 | Tổ chức/Chư Thần Điện Thành Bang | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 75 | Tổ chức/Quân Thần Điện Đế Quốc | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 76 | Tổ chức/Cựu Nhật Chung Yên | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 77 | Tổ chức/Tháp Đồng Hồ | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 78 | Tổ chức/Cơ Giới Giáo Đoàn | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 79 | Tổ chức/Thương hội xuyên quốc gia | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 82 | Korivitan Kurd/Ứng viên Thần Long | `Corivetan` | `Korivitan` | khóa/tên lệch với 348 và phần còn lại của Worldbook |
| 94 | Nhân vật/Ztok Aztlan | `/Lịch Thánh Quang (\d+) [nN]ăm/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 97 | Nhân vật/Gar Lowen | `getvar('终焉纪元IF线',{scope:'local'})` | `getvar('终焉纪元IF线',{scope:'local'})\|\|getvar('Kỷ Nguyên Chung Yên IF Tuyến',{scope:'local'})\|\|getvar('stat_data.Kỷ Nguy` | chỉ đọc tên biến tiếng Trung, cờ IF bản Việt không bao giờ tới |
| 101 | Nhân vật/Karak Tranzok | `/Lịch Thánh Quang\s*(?:năm\s*)?(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 104 | Nhân vật/Serandir · Elshir | `/Lịch Thánh Quang năm (\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 104 | Nhân vật/Serandir · Elshir | `/Lịch Thánh Quang năm (\d+)(?:\s*tháng\s*(\d+))?/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)(?:\s*(?` | mẫu ngày không khớp định dạng của initvar |
| 115 | Nhân vật/Balkan Balg | `/Lịch Thánh Quang (?:năm )?(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 138 | Nhân vật/Alice Albion | `/Lịch Thánh Quang năm (\d+)(?:\s*tháng (\d+))?/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)(?:\s*(?` | mẫu ngày không khớp định dạng của initvar |
| 141 | Nhân vật/Sephi | `/Lịch Thánh Quang.*?(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 160 | Sara Frakra | `return !((getvar('stat_data.Đồng Đội'` | `return !!((getvar('stat_data.Đồng Đội'` | điều kiện bị đảo: Sara chưa nhập đội thì mục xuất rỗng |
| 169 | Nhân vật/Aquia Murna | `/(?:Lịch Thánh Quang\s*(?:năm\s*)?\|Năm Thánh Quang\s*)(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 173 | Nhân vật/Marco Oriani | `/Thánh Quang Lịch năm (\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 173 | Nhân vật/Marco Oriani | `/Thánh Quang Lịch năm (\d+)(?:\s*tháng (\d+))?/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)(?:\s*(?` | mẫu ngày không khớp định dạng của initvar |
| 175 | Nhân vật/Tiền truyện · Leonhardt von West (Dũng Giả Đời Thứ Ba) | `getvar('终焉纪元IF线',{scope:'local'})` | `getvar('终焉纪元IF线',{scope:'local'})\|\|getvar('Kỷ Nguyên Chung Yên IF Tuyến',{scope:'local'})\|\|getvar('stat_data.Kỷ Nguy` | chỉ đọc tên biến tiếng Trung, cờ IF bản Việt không bao giờ tới |
| 176 | Nhân vật/Tiền truyện · Eve Castel (Ma Nữ Đời Thứ Ba) | `getvar('终焉纪元IF线',{scope:'local'})` | `getvar('终焉纪元IF线',{scope:'local'})\|\|getvar('Kỷ Nguyên Chung Yên IF Tuyến',{scope:'local'})\|\|getvar('stat_data.Kỷ Nguy` | chỉ đọc tên biến tiếng Trung, cờ IF bản Việt không bao giờ tới |
| 177 | Nhân vật/Tiền truyện · Adrian Morris (Hiền Giả Đời Thứ Ba) | `getvar('终焉纪元IF线',{scope:'local'})` | `getvar('终焉纪元IF线',{scope:'local'})\|\|getvar('Kỷ Nguyên Chung Yên IF Tuyến',{scope:'local'})\|\|getvar('stat_data.Kỷ Nguy` | chỉ đọc tên biến tiếng Trung, cờ IF bản Việt không bao giờ tới |
| 178 | Nhân vật/Tiền truyện · Valdra (Thần Long Đời Thứ Ba) | `getvar('终焉纪元IF线',{scope:'local'})` | `getvar('终焉纪元IF线',{scope:'local'})\|\|getvar('Kỷ Nguyên Chung Yên IF Tuyến',{scope:'local'})\|\|getvar('stat_data.Kỷ Nguy` | chỉ đọc tên biến tiếng Trung, cờ IF bản Việt không bao giờ tới |
| 179 | Nhân vật/Tiền truyện · Ma Vương Đời Thứ Ba «Tàn Xác · Elise» | `getvar('终焉纪元IF线',{scope:'local'})` | `getvar('终焉纪元IF线',{scope:'local'})\|\|getvar('Kỷ Nguyên Chung Yên IF Tuyến',{scope:'local'})\|\|getvar('stat_data.Kỷ Nguy` | chỉ đọc tên biến tiếng Trung, cờ IF bản Việt không bao giờ tới |
| 180 | Nhân vật/Tiền truyện · Clara Sophia (Thánh Nữ Đời Thứ Ba) | `getvar('终焉纪元IF线',{scope:'local'})` | `getvar('终焉纪元IF线',{scope:'local'})\|\|getvar('Kỷ Nguyên Chung Yên IF Tuyến',{scope:'local'})\|\|getvar('stat_data.Kỷ Nguy` | chỉ đọc tên biến tiếng Trung, cờ IF bản Việt không bao giờ tới |
| 283 | [DLC] Tiền Truyện/Thánh Quang Tây Chinh · Các Nước Tây Cảnh và Cựu Thần | `disable: false` | `disable: true` | mục bật sẵn khiến thanh trạng thái tự bật cờ Tiền Truyện, NPC chính tuyến bị ẩn |
| 284 | [DLC] Tiền Truyện/Chiến Tranh Thành Bang Độc Lập · Cảng Nam Cảnh và Đại Quý Tộc | `disable: false` | `disable: true` | mục bật sẵn khiến thanh trạng thái tự bật cờ Tiền Truyện, NPC chính tuyến bị ẩn |
| 285 | [DLC] Tiền Truyện/Nhân Vật · Paul III và Richard IV | `disable: false` | `disable: true` | mục bật sẵn khiến thanh trạng thái tự bật cờ Tiền Truyện, NPC chính tuyến bị ẩn |
| 286 | [DLC] Tiền Truyện/Nhân Vật · Edmund Walton | `disable: false` | `disable: true` | mục bật sẵn khiến thanh trạng thái tự bật cờ Tiền Truyện, NPC chính tuyến bị ẩn |
| 298 | [DLC] Đại Viêm Vương Triều/NPC Chính | `(thiếu cổng)` | `ẩn khi Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 299 | [DLC] Đại Viêm Vương Triều/Cốt Truyện Biến Động | `Corivetan` | `Korivitan` | khóa/tên lệch với 348 và phần còn lại của Worldbook |
| 305 | [DLC] Đại Lục Be Be/NPC Chính | `(thiếu cổng)` | `ẩn khi Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 317 | [Tổng cương thế giới] | `/Thánh Quang Lịch năm \d+/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)\s*(?:năm\s*)?\d+(?:\s*Năm)?/i` | mẫu ngày không khớp định dạng của initvar |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `/(?:Thánh Quang Lịch\|Lịch Thánh Quang)\s*(?:năm\s*)?(\d+)(?:\s*tháng\s*(\d+))?/i` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)(?:\s*(?` | mẫu ngày không khớp định dạng của initvar |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `_ifLine = !!getvar('Kỷ Nguyên Chung Yên IF Tuyến', { scope: 'local' });` | `_ifLine = !!(getvar('Kỷ Nguyên Chung Yên IF Tuyến', { scope: 'local' }) \|\| _sd0['Kỷ Nguyên Chung Yên IF Tuyến']);` | 3.9 còn lưu cờ IF trong stat_data |
| 341 | [Anh Linh Giai Đoạn 2 · Thức Tỉnh Tàn Hưởng Tràn Đầy] | `_spStatus !== 'Ngủ say'` | `_spStatus.toLowerCase() !== 'ngủ say'` | schema ghi "Ngủ Say", so sánh phân biệt hoa thường nên Anh Linh đang ngủ vẫn thức tỉnh |
| 343 | [Bộ điều khiển Thần thuật tín ngưỡng] | `\|\| 'Không tín ngưỡng').trim();` | `\|\| 'Không tín ngưỡng').trim().replace(/\s*·\s*/g, ' · ').replace(/^(?:vô\|không(?: có)?) tín ngưỡng.*$/i, 'Không tín n` | biến ghi "Vô Tín Ngưỡng" và "A·B" không khớp "Không tín ngưỡng" và "A · B" |
| 348 | Danh sách biến | `['Bản Ghi Theo Dõi Toàn Bộ']` | `['Bản Ghi Theo Dõi toàn bộ']` | khóa cờ lệch schema, công tắc xem toàn bộ vô tác dụng |
| 349 | [mvu_update] Quy tắc cập nhật biến | `Corivetan` | `Korivitan` | khóa/tên lệch với 348 và phần còn lại của Worldbook |
| 353 | [initvar] Khởi tạo biến đừng mở | `Corivetan` | `Korivitan` | khóa/tên lệch với 348 và phần còn lại của Worldbook |

Ghi chú: 21 mục chỉ có từ khóa tiếng Trung (UID 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 356, 357, 360, 361, 366, 5, 6, 7, 8, 9). QA Prompt loại trừ keys[], nên không sửa.

## 4. Phép kiểm đã chạy

- JSON và PNG (`chara`, `ccv3`) đọc lại trùng nhau; 369 mục, UID khớp bản Trung.
- 36 đoạn JavaScript qua kiểm cú pháp; 27 biểu thức findRegex biên dịch được.
- Dựng 31 mẫu thẻ viết theo khuôn của Worldbook trong Chromium. 29 mẫu hiện đủ; 2 mẫu còn lại do bộ thử (chiến thuật chỉ hiện với bầy có trí khôn; văn bản nằm ngoài khối giao diện).
- 9 lời mở đầu qua schema: không mất trường nào.
- Tạo nhân vật trọn quy trình ở trang mở đầu, năm 1497 và năm 880. Ba trường mô tả phụ (Địa điểm giáng lâm, Thời kỳ, Bối cảnh thân phận) không được schema lưu, chỉ có trong đoạn văn gửi AI.
- Worldbook: 208 mục có mã được so nhánh với bản Trung ở nhiều năm và tuyến. Số mục lệch giảm từ 130 xuống 35, đều do nội dung chưa dịch hoặc diễn đạt khác.
- 12 script chạy thử trong trình duyệt giả lập, 11 không lỗi. Cửa sổ nổi 3 trong 1 chưa thử được vì cần tải pinia, klona, zod từ mạng.
- **Chưa thử trong SillyTavern thật.**
