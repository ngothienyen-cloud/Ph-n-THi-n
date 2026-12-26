# Báo cáo QA: Đại lục Iselia 3.9

Phạm vi: lời mở đầu, regex, script và metadata được cập nhật lên 3.9. Worldbook là bản dịch của bạn: chỉ sửa các chỗ làm hỏng tính năng và chèn thêm phần 3.9 còn thiếu (liệt kê ở mục 3).

**Đính chính sau lần tổng kiểm:** bản báo cáo trước ghi các hạng mục 0, 1, 2, 4, 5, 7 không có lỗi và phần 3.9 đã bù đủ ở 44 mục. Cả hai điều đó sai. Lần tổng kiểm tìm thêm lỗi ở 49 mục Worldbook, 3 regex và 2 script; xem "Tổng kiểm lần cuối" ở cuối mục 3.

## 1. Kết quả theo QA Prompt (trạng thái sau khi sửa)

- `[Hạng mục 0]` Không phát hiện lỗi.
- `[Hạng mục 1]` Không phát hiện lỗi.
- `[Hạng mục 2]` Không phát hiện lỗi.
- `[Hạng mục 4]` Không phát hiện lỗi.
- `[Hạng mục 5]` Không phát hiện lỗi.
- `[Hạng mục 7]` Không phát hiện lỗi ở phần giao diện đang bật.

**[MINOR] [Hạng mục 7]**
**[Vị trí]** Đấu trường trong cửa sổ nổi (script 7), nhập từ bản lưu
**[Mô tả lỗi]** Bộ đoán vai trò chiêu thức dựa vào từ khóa nên đôi khi đoán sai, ví dụ Long Tức thành trị liệu (vì có chữ "hồi phục 1 lần"), Đại Trị Liệu thành độc. Quy tắc này lấy nguyên từ bản gốc. Chỉ ảnh hưởng trận mô phỏng, không đụng biến của ván chơi.
**[Đề xuất sửa]** Chỉnh vai trò trong Xưởng Cấu Trúc, thẻ Kỹ năng & áo nghĩa.

**[MINOR] [Hạng mục 3]**
**[Vị trí]** Worldbook 349, ba nhóm `Hiện Trạng Các Nước`, `Cục Diện Bên Ngoài`, `Thời Không Song Song`
**[Mô tả lỗi]** Schema, thanh trạng thái và script gia tộc đều đọc ba nhóm này, nhưng không mục nào dạy AI ghi chúng. Bản Trung cũng vậy. Ba nhóm sẽ trống trừ khi AI tự ghi hoặc bạn nhập tay.
**[Đề xuất sửa]** Thêm quy tắc ghi vào 349 nếu muốn dùng. Đây là nội dung mới, không có trong bản gốc.

**[MINOR] [Hạng mục 5]**
**[Vị trí]** Regex 22, danh sách mục cần tắt khi vào tuyến IF
**[Mô tả lỗi]** Sáu tên trong danh sách không có mục Worldbook tương ứng. Lấy nguyên từ bản Trung, trang bỏ qua các tên này.
**[Đề xuất sửa]** Không cần sửa.

**[MINOR] [Hạng mục 3]**
**[Vị trí]** Worldbook 345
**[Mô tả lỗi]** Mục 345 liệt kê 65 địa danh, bản Trung có 78.
**[Đề xuất sửa]** Bổ sung 13 địa danh còn thiếu nếu cần thẻ ảnh cho chúng.

**[MINOR] [Hạng mục 3]**
**[Vị trí]** Lời mở đầu 2 (Tiên Dân Thức Tỉnh), `Tuổi`
**[Mô tả lỗi]** Giá trị `0 (Tuổi sinh lý…)` bị schema đổi thành `0`. Bản gốc cũng vậy.
**[Đề xuất sửa]** Ghi `20` nếu muốn thanh trạng thái hiện tuổi sinh lý.

**[MINOR] [Hạng mục 3]**
**[Vị trí]** Worldbook 47, 54, 70, nhánh Tiền Truyện (lỗi có sẵn ở bản Trung)
**[Mô tả lỗi]** Mục 70 ghi khởi nghĩa kháng thuế ở Messalia nổ ra năm 880; mục 47 và 54 ghi chiến tranh độc lập bắt đầu năm 889. Bản Việt dịch đúng nguyên văn.
**[Đề xuất sửa]** Chọn một mốc, rồi sửa mục còn lại.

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
| BLOCKER | 6 | Script 10 Trạng thái thế giới | Nạp mã tiếng Trung từ mạng, phải tắt | Việt hóa, nhúng thẳng vào thẻ, đã bật. Hậu quả tin tức được giữ lâu dài và Worldbook đọc lại |
| BLOCKER | 6 | Script 13 Giảm tải tự sự | Nạp mã tiếng Trung từ mạng, phải tắt | Việt hóa (macro xúc xắc, nghỉ ngơi, trừ tài nguyên, ba ô lưu), nhúng thẳng, đã bật |
| MAJOR | 3 | Schema | Đặc Tính Nghề Nghiệp bị cắt sau mỗi lượt cập nhật. **Bản giao trước có lỗi này và báo cáo đã bỏ sót** | Khai báo các trường của nghề nghiệp, gia tộc và Hậu Quả |
| MAJOR | 6 | Script 12 Kết toán sản nghiệp | Thiếu phần 3.9 của gia tộc | Thêm kinh nghiệm trưởng thành, liên động thời không song song, xóa nợ; bỏ sinh hoạt phí như bản gốc |
| MINOR | 6 | Script 8 Bản đồ | Thiếu nút định vị và dấu vị trí hiện tại | Trộn phần 3.9 |
| MINOR | 0 | Script 14 | Tên script còn tiếng Trung | `Tăng cường gọi công cụ` |
| MINOR | 6 | Khung nội dung | Địa danh dính chữ `VươngquốcAlbion` | Giữ khoảng trắng |
| MINOR | 3 | Thẻ địa điểm (regex 23) | `Walheim`, `Cảng Krohn` không có ảnh, chỉ `Valheim`, `Cảng Kroon` có | Thêm hai tên vào cùng ảnh |
| MINOR | 7 | Script 4, 14 | Câu dịch sai nghĩa | Dịch lại |

### Trang mở đầu (regex 22) đã lên 3.9

Trang này dựng lại từ mã gốc 3.9. Phần chữ trùng 3.7 giữ bản dịch cũ, phần mới dịch thêm: kho đặc tính của 36 nghề, thẻ kịch bản, bộ Tiền Truyện, đồng đội, Anh Linh, trang bị, cây kỹ năng.

| Mức | Hạng mục | Vị trí | Lỗi | Đã sửa |
|---|---|---|---|---|
| MAJOR | 6 | 5 Anh Linh: Gemini, Claude, ChatGPT, Mabel, Alice Liddell | Trang gọi `Anh Linh/…`, worldbook đặt `Anh linh/…`, nên không bật đúng mục | Dùng đúng tên trong worldbook, thêm tên này vào regex 18 |
| MAJOR | 6 | Chuyển từ tuyến IF sang Tiền Truyện (lỗi có sẵn ở bản gốc) | Các mục thế lực, địa điểm bị bộ lọc IF tắt mà không bật lại | Khôi phục trước khi bật Tiền Truyện |
| MAJOR | 6 | Cờ Tiền Truyện | Bản gốc chỉ ghi `前传DLC` và để lại giá trị false | Ghi và xóa cả `前传DLC` lẫn `Tiền Truyện DLC` |
| BLOCKER | 2 | Trang mở đầu trong SillyTavern | Mã trang không chạy: mọi nút chết, HP đứng ở 0. Trong mã có cụm ba dấu backtick và thực thể `&#39;`, SillyTavern xử lý chúng trước khi trang chạy nên vỡ cú pháp. **Các bản nhúng trang 3.9 trước đây đều dính, phép thử cũ mở trang trực tiếp nên không thấy** | Viết các ký tự đó dạng `\x60`, `\x26`; thử trên trang đã đi qua bộ xử lý của SillyTavern 1.20.1 |
| MAJOR | 6 | Nghề Tế Tư (nghề chính và kiêm nghề) | Mã tìm chữ `Vulkan` còn ô địa điểm gửi `Vulcan·…`, nên Tế Tư bị xóa ở mọi địa điểm, kể cả Vulcan. **Các bản giao trước có lỗi này và phép thử cũ đã bỏ sót** | Đổi thành `Vulcan`; thử lại 80 địa điểm, khóa đúng ở tất cả |
| MINOR | 7 | Kỹ năng Khe Nứt Vực Sâu, Độ Không Tuyệt Đối, Thần Thủ Hộ và vài kỹ năng khác | Khoảng cách bị vỡ (“R305 thước”, “R20 Vùng ... thước”) | Sửa theo số của bản gốc |
| MINOR | 7 | Thần Phao Mạt Vương·Blurup | 庇护 dịch thành “Tỳ Hưu” | “Che Chở” |
| MINOR | 3 | Tên riêng trong trang | Ulcan/Urkan, Dorlheim, Kalandia, Behe/Beebaa, Mesalia, Long Dực, feet | Vulcan, Dorrheim, Calantia, Be Be, Messalia, Long Duệ, thước |

Các mục còn lại có khác bản gốc: Trình kích hoạt kỷ nguyên không bị tắt ở tuyến IF; ô Tên tự lấy tên persona.

### Cửa sổ nổi 3 trong 1 (script 7) và bảng chiến đấu (regex 12) đã lên 3.9

Cửa sổ nổi có thêm đấu trường (191 đơn vị, xưởng cấu trúc, mô phỏng một trận và Monte Carlo), thẻ Sổ cái · Kiểm tra, Anh Linh Điện mới. Mã và kho đơn vị nằm sẵn trong thẻ, bỏ nút tự tải bản cập nhật tiếng Trung. Bảng chiến đấu có thêm thanh HP từng mục tiêu, nhãn trạng thái, khối Áo Nghĩa / Quyền Năng / Pháp Tắc.

| Mức | Hạng mục | Vị trí | Lỗi | Đã sửa |
|---|---|---|---|---|
| MAJOR | 6 | Script 7, tổng kết | So chữ "Tuyến phụ" với tiêu đề "tuyến phụ" nên tóm tắt theo nhân vật bị nhập vào tuyến chính | So không phân biệt hoa thường |
| MAJOR | 6 | Regex 12, nhãn | Bảng cũ không nhận nhãn mà Worldbook dạy AI viết: Công phương, Thủ phương, Chuỗi tiên công, Gieo xúc xắc, Phân Loại, Biến động trạng thái, Trạng thái kèm theo | Nhận nhãn của Worldbook lẫn nhãn cũ, không phân biệt hoa thường |
| MAJOR | 6 | Regex 12, thanh HP | Bản 3.9 đòi `(Tên HP cũ→mới/tối đa)`, Worldbook mục 253 ghi `Tên HP cũ -> mới` | Nhận cả hai; tối đa lấy từ bảng tổng quan hoặc thẻ kẻ địch. Không tìm được tối đa thì không vẽ thanh |
| MINOR | 6 | Regex 12, cài đặt | Bản gốc gọi sai cách lưu cài đặt vào biến trò chuyện | Sửa lời gọi |
| MINOR | 7 | Regex 12, phong cách hắc ám | Tiêu đề khối theo hệ chìm vào nền | Đổi màu chữ |

Mốc 109k / 119k / 134k token trong thẻ Kiểm tra là ước tính, chưa đo trên Worldbook tiếng Việt.

## 3. Thay đổi trên Worldbook (tệp gốc giữ nguyên)

| UID | Mục | Trước | Sau | Lý do |
|---|---|---|---|---|
| 0 | Thế Giới/Biên Niên Lục | `/Lịch Thánh Quang năm \d+/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)\s*(?:năm\s*)?\d+(?:\s*Năm)?/i` | mẫu ngày không khớp định dạng của initvar |
| 28 | Địa điểm/Hãn Quốc Urgot | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Urgot [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 29 | Địa Điểm/Vulcan | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 29 | Địa Điểm/Vulcan | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Vulcan [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 30 | Địa điểm/Vân Trung Bí Cảnh | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 31 | Địa điểm/Di Tích Tiên Dân | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 32 | Địa Điểm/Kaitan | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 33 | Địa điểm/Hợp Chúng Thành Bang Calantia | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Thành bang [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 34 | Địa điểm/Eresson | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 35 | Địa điểm/Dorrheim | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Dorrheim [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 36 | Địa điểm/Đế quốc Oldenan | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Đế quốc [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 37 | Địa điểm/Niflheim | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Niflheim [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 38 | Địa Điểm/Silvantir | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Silvantir [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 39 | Địa điểm/Neretin | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Neretin [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 40 | Địa điểm/Tẫn Uyên | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 41 | Địa điểm/Lục Hoa Chi Đình | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 42 | Địa Điểm/Bang Liên Ethel | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Ethel [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 43 | Địa điểm/Morgana | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 43 | Địa điểm/Morgana | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Morgana [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 44 | Địa điểm/Arcana | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 44 | Địa điểm/Arcana | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Arcana [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 45 | Địa điểm/Vương quốc Albion/Đông Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 45 | Địa điểm/Vương quốc Albion/Đông Cảnh | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Đông Cảnh [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 46 | Địa điểm/Vương quốc Albion/Bắc Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 46 | Địa điểm/Vương quốc Albion/Bắc Cảnh | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Bắc Cảnh [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 47 | Địa điểm/Vương quốc Albion/Nam Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 47 | Địa điểm/Vương quốc Albion/Nam Cảnh | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Nam Cảnh [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 48 | Địa điểm/Vương quốc Albion/Tây Cảnh | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 48 | Địa điểm/Vương quốc Albion/Tây Cảnh | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Tây Cảnh [cuối mục]` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 49 | Địa điểm/Sương Khung | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 50 | Địa điểm/Lân Hoang | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 52 | Thế lực/Hãn Quốc Urgot | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 52 | Thế lực/Hãn Quốc Urgot | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Hãn quốc Urgot` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 53 | Thế Lực/Vulcan/Đế Quốc Chủng Thằn Lằn | `(thiếu cổng)` | `ẩn khi IF / Tiền Truyện` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 54 | Thế lực/Hợp Chúng Thành Bang Calantia | `/Thánh Quang Lịch(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 54 | Thế lực/Hợp Chúng Thành Bang Calantia | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 54 | Thế lực/Hợp Chúng Thành Bang Calantia | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Thành bang Calantia` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 56 | Thế lực/Dorrheim | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 56 | Thế lực/Dorrheim | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Dorrheim (Người lùn)` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 58 | Thế lực/Đế quốc Oldenan | `/Thánh Quang Lịch(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 58 | Thế lực/Đế quốc Oldenan | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 58 | Thế lực/Đế quốc Oldenan | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Đế quốc Oldenan` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 60 | Thế lực/Niflheim | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 60 | Thế lực/Niflheim | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Niflheim (Long duệ)` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 62 | Thế Lực/Silvantir | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 62 | Thế Lực/Silvantir | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Silvantir (Tinh linh)` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 64 | Thế lực/Neretin | `/Thánh Quang Lịch(\d+)/` | `/(?:圣光历\|Thánh Quang Lịch\|Lịch Thánh Quang\|Năm Thánh Quang)(?:\s*ngày\s*\d+\s*tháng\s*\d+)?(?:\s*năm)?\s*(\d+)/i` | mẫu ngày không khớp định dạng của initvar |
| 64 | Thế lực/Neretin | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 64 | Thế lực/Neretin | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Neretin (Hải Yêu)` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 66 | Thế Lực/Bang Liên Ethel | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 66 | Thế Lực/Bang Liên Ethel | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Bang liên Ethel (Dực Dân)` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 69 | Thế lực/Vương quốc Albion | `(thiếu cổng)` | `ẩn khi IF` | 3.9 ẩn mục này ở tuyến IF/tiền truyện, bản Việt vẫn xuất ra |
| 69 | Thế lực/Vương quốc Albion | `(thiếu)` | `thêm dòng ◆Biến động tuyến thế giới · Vương quốc Albion` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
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
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `  { 'Mã': 149901,` | `  { 'Mã': 149808, 'Tên': 'Hội nghị Liên quân Đại lục · Triệu tập tại Eisengrad, Đế quốc', 'DuyTrì': 4, 'TiếnHành': 'Sứ đ` | thiếu sự kiện 1498-08 của 3.9 |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `var _civilOver = /(nội chiến\|vương tuyển\|vương vị\|nhiếp chính\|hội nghị quý tộc).{0,40}(kết` | `var _civilOver = /(nội chiến\|vương tuyển\|vương vị\|nhiếp chính\|hội nghị quý tộc).{0,40}(kết thúc\|bình tức\|đình chiế` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `  if (_nowP >= startP && hit) {⏎    if (_nowP < startP + e['DuyTrì']` | `  var _ov = _wsFlags[e['Tên']];⏎  if (_ov && _ov['Trạng Thái'] === 'Đã ngăn chặn') { _evDone.push(Object.assign({}, e, {` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `  var hit = e['ĐiềuKiện'] === 'noCivilOver' ? !_civilOver : true;⏎  if (_nowP < _codeP(e['` | `  var _ov2 = _wsFlags[e['Tên']];⏎  if (_ov2 && (_ov2['Trạng Thái'] === 'Đã ngăn chặn' \|\| _ov2['Trạng Thái'] === 'Đã kế` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `if (_civilOver) _evDone.push(` | `if (_civilOver && !_wsFlags['Đế quốc Oldenan ồ ạt xâm lược']) _evDone.push(` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | `── Chi Tiết sự kiện Hiện Tại ──` | `<%⏎var _wsDiv = [];⏎var _wsObj = (k) => (typeof _ws[k] === 'object' && _ws[k]) \|\| {};⏎for (var _k1 in _wsObj('Quyền Ki` | bản Việt chưa đọc $flags Trạng Thái Thế Giới nên việc người chơi đã làm bị mất khi tin hết hạn |
| 329 | [Giao thức hiệp quốc chiến] | `# Cấu trúc đầu ra (một lần = chiến báo một chiến dịch)` | `    - Liên động thế giới bền vững: nếu chiến dịch khiến cứ điểm đổi chủ/bị hủy, nhân vật trọng yếu tử trận hoặc chiến tr` | thiếu dòng 3.9 hướng dẫn AI khai báo hậu quả |
| 341 | [Anh Linh Giai Đoạn 2 · Thức Tỉnh Tàn Hưởng Tràn Đầy] | `_spStatus !== 'Ngủ say'` | `_spStatus.toLowerCase() !== 'ngủ say'` | schema ghi "Ngủ Say", so sánh phân biệt hoa thường nên Anh Linh đang ngủ vẫn thức tỉnh |
| 343 | [Bộ điều khiển Thần thuật tín ngưỡng] | `\|\| 'Không tín ngưỡng').trim();` | `\|\| 'Không tín ngưỡng').trim().replace(/\s*·\s*/g, ' · ').replace(/^(?:vô\|không(?: có)?) tín ngưỡng.*$/i, 'Không tín n` | biến ghi "Vô Tín Ngưỡng" và "A·B" không khớp "Không tín ngưỡng" và "A · B" |
| 348 | Danh sách biến | `['Bản Ghi Theo Dõi Toàn Bộ']` | `['Bản Ghi Theo Dõi toàn bộ']` | khóa cờ lệch schema, công tắc xem toàn bộ vô tác dụng |
| 349 | [mvu_update] Quy tắc cập nhật biến | `Corivetan` | `Korivitan` | khóa/tên lệch với 348 và phần còn lại của Worldbook |
| 353 | [initvar] Khởi tạo biến đừng mở | `Corivetan` | `Korivitan` | khóa/tên lệch với 348 và phần còn lại của Worldbook |

Ghi chú: 21 mục chỉ có từ khóa tiếng Trung (UID 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 356, 357, 360, 361, 366, 5, 6, 7, 8, 9). QA Prompt loại trừ keys[], nên không sửa.

Script 13 gửi kèm bảng xúc xắc bảo AI viết macro (`@roll`, `@dmg`…). Các giao thức 324–326, 329, 331, 332 trước đây vẫn dạy cách tung tay nên chỏi với script. Lần tổng kiểm đã viết lại theo macro như bản 3.9, không cần tắt script 13 nữa.

### Phần 3.9 dịch bổ sung (44 mục)

Chỉ chèn thêm, lời dịch cũ giữ nguyên. Ngoại lệ: ở 298 và 305, các dòng tuổi, đẳng cấp, cấp độ được đổi từ số cố định sang tính theo năm.

| UID | Mục | Phần thêm |
|---|---|---|
| 28 | Địa điểm/Hãn Quốc Urgot | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 29 | Địa Điểm/Vulcan | ◆Cục diện lịch sử theo 3 mốc niên đại; bản rút gọn khi ở xa |
| 30 | Địa điểm/Vân Trung Bí Cảnh | bản rút gọn khi ở xa |
| 31 | Địa điểm/Di Tích Tiên Dân | bản rút gọn khi ở xa |
| 32 | Địa Điểm/Kaitan | bản rút gọn khi ở xa |
| 33 | Địa điểm/Hợp Chúng Thành Bang Calantia | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 34 | Địa điểm/Eresson | bản rút gọn khi ở xa |
| 35 | Địa điểm/Dorrheim | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 36 | Địa điểm/Đế quốc Oldenan | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 37 | Địa điểm/Niflheim | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 38 | Địa Điểm/Silvantir | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 39 | Địa điểm/Neretin | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 40 | Địa điểm/Tẫn Uyên | bản rút gọn khi ở xa |
| 41 | Địa điểm/Lục Hoa Chi Đình | bản rút gọn khi ở xa |
| 42 | Địa Điểm/Bang Liên Ethel | ◆Cục diện lịch sử theo 7 mốc niên đại |
| 43 | Địa điểm/Morgana | ◆Cục diện lịch sử theo 7 mốc niên đại; bản rút gọn khi ở xa |
| 44 | Địa điểm/Arcana | ◆Cục diện lịch sử theo 7 mốc niên đại; nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 45 | Địa điểm/Vương quốc Albion/Đông Cảnh | ◆Cục diện lịch sử theo 7 mốc niên đại; nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 46 | Địa điểm/Vương quốc Albion/Bắc Cảnh | ◆Cục diện lịch sử theo 7 mốc niên đại; nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 47 | Địa điểm/Vương quốc Albion/Nam Cảnh | ◆Cục diện lịch sử theo 7 mốc niên đại; nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 48 | Địa điểm/Vương quốc Albion/Tây Cảnh | ◆Cục diện lịch sử theo 7 mốc niên đại; nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 49 | Địa điểm/Sương Khung | bản rút gọn khi ở xa |
| 50 | Địa điểm/Lân Hoang | bản rút gọn khi ở xa |
| 52 | Thế lực/Hãn Quốc Urgot | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 53 | Thế Lực/Vulcan/Đế Quốc Chủng Thằn Lằn | bản rút gọn khi ở xa |
| 54 | Thế lực/Hợp Chúng Thành Bang Calantia | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 56 | Thế lực/Dorrheim | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 58 | Thế lực/Đế quốc Oldenan | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 60 | Thế lực/Niflheim | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 62 | Thế Lực/Silvantir | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 64 | Thế lực/Neretin | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 66 | Thế Lực/Bang Liên Ethel | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 69 | Thế lực/Vương quốc Albion | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 70 | Thế lực/Vương quốc Albion/Mạch lịch sử | nhánh Tiền Truyện 880 (đầy đủ + rút gọn); bản rút gọn khi ở xa |
| 71 | Thế lực/Vương quốc Albion/Bí khố | bản rút gọn khi ở xa |
| 73 | Tổ chức/Thánh Quang Thần Giáo Hội | nhánh IF Kỷ Nguyên Chung Yên và Tiền Truyện 880 |
| 74 | Tổ chức/Chư Thần Điện Thành Bang | nhánh Tiền Truyện 880 |
| 75 | Tổ chức/Quân Thần Điện Đế Quốc | nhánh Tiền Truyện 880 |
| 77 | Tổ chức/Tháp Đồng Hồ | nhánh Tiền Truyện 880 |
| 79 | Tổ chức/Thương hội xuyên quốc gia | nhánh Tiền Truyện 880 |
| 80 | Tổ chức/Hội Ma Nữ | nhánh IF Kỷ Nguyên Chung Yên và Tiền Truyện 880 |
| 223 | Đồ Đằng Chư Thần | phần mô tả sáu Đồ Đằng Thần, quy tắc chung, bản rút gọn, nhánh IF |
| 298 | [DLC] Đại Viêm Vương Triều/NPC Chính | tuổi, năm sinh, đẳng cấp, chỉ số và giai đoạn cuộc đời theo năm cho 5 NPC |
| 305 | [DLC] Đại Lục Be Be/NPC Chính | tuổi, năm sinh, đẳng cấp, chỉ số và giai đoạn cuộc đời theo năm cho 3 NPC |

Cách làm cần biết:

- Bản rút gọn khi ở xa ghép từ chính các dòng bạn đã dịch. Bản Trung có vài dòng "Vị trí" không kèm tên nơi; bản Việt thêm dòng tên ngay phía trên. Dòng bị cắt cụt ở bản Trung được giữ trọn hoặc ngắt ở cuối câu.
- Từ khóa địa điểm nhận cả các cách viết khác nhau (Messalia/Mesalia, Walheim/Valheim). Khi chưa có địa điểm, mục xuất bản đầy đủ như bản gốc.
- "执棋阶" (mục 44) dịch là "bậc Chấp Kỳ". Worldbook chưa có cách gọi thống nhất, cần bạn xác nhận.

### Thống nhất tên Messalia, Walheim

| UID | Mục | Số chỗ đổi |
|---|---|---|
| 10 | Tuyến chính hiện tại · Chương 5 | 1 Messalia |
| 29 | Địa Điểm/Vulcan | 8 Messalia; thêm từ khóa Tân Messalia |
| 54 | Thế lực/Hợp Chúng Thành Bang Calantia | 1 Messalia |
| 173 | Nhân vật/Marco Oriani | 1 Messalia |
| 262 | Mê cung/Đế quốc Oldenan/Địa Mạch Cương Hạch | 1 Walheim; thêm từ khóa Địa hạ Walheim |
| 318 | [Xem nhanh khu vực] | 4 Messalia |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | 3 Messalia |
| 345 | Hình ảnh CG | 1 Walheim |
| 349 | [mvu_update] Quy tắc cập nhật biến | 5 Messalia |

- Đổi theo ngoài Worldbook: ô chọn nơi giáng lâm ở trang mở đầu, script 14 (tính quãng đường) và script 9 (dò tin tức).
- Cách viết cũ `Mesalia`, `Valheim` chỉ còn trong phần dò tên của mã, bảng ảnh và từ khóa (mục 29, 54, 58, 262, 321; regex 23; script 8, 10, 14), để ván lưu cũ vẫn được nhận ra.

### Thống nhất Selena, Đại Viêm Long Triều, Be Be

| UID | Tên mục cũ | Tên mục mới | Đổi nội dung |
|---|---|---|---|
| 105 | Nhân vật/Selana Walker (Tàn Tro Rạng Đông) | Nhân vật/Selena Walker (Tàn Tro Rạng Đông) | có |
| 219 | Chủng tộc/Phả hệ loài rồng | (giữ tên) | có |
| 297 | [DLC] Đại Viêm Vương Triều | [DLC] Đại Viêm Long Triều | không |
| 298 | [DLC] Đại Viêm Vương Triều/NPC Chính | [DLC] Đại Viêm Long Triều/NPC Chính | không |
| 299 | [DLC] Đại Viêm Vương Triều/Cốt Truyện Biến Động | [DLC] Đại Viêm Long Triều/Cốt Truyện Biến Động | có |
| 300 | [DLC] Đại Viêm Vương Triều/Mạch Lạc Lịch Sử | [DLC] Đại Viêm Long Triều/Mạch Lạc Lịch Sử | không |
| 301 | [DLC] Đại Viêm Vương Triều/Chi Tiết Khu Vực | [DLC] Đại Viêm Long Triều/Chi Tiết Khu Vực | không |
| 302 | [DLC] Đại Viêm Vương Triều/Viêm Tổ | [DLC] Đại Viêm Long Triều/Viêm Tổ | không |
| 303 | [DLC] Đại Viêm Vương Triều/Viêm Mạch Long Duệ | [DLC] Đại Viêm Long Triều/Viêm Mạch Long Duệ | không |
| 304 | [DLC] Đại Lục Mê Mê | [DLC] Đại Lục Be Be | có |
| 306 | [DLC] Đại lục Mie Mie/Ma vương Ô Vân | [DLC] Đại Lục Be Be/Ma vương Ô Vân | có |
| 307 | [DLC] Đại Lục Miên Miên/Mạch Lạc Lịch Sử | [DLC] Đại Lục Be Be/Mạch Lạc Lịch Sử | không |
| 308 | [DLC] Đại Lục Mie Mie/Cừu Mie Mie | [DLC] Đại Lục Be Be/Cừu Be Be | không |
| 309 | [DLC] Đại Lục Miên Miên/Quốc Gia | [DLC] Đại Lục Be Be/Quốc Gia | có |
| 317 | [Tổng cương thế giới] | (giữ tên) | có |
| 318 | [Xem nhanh khu vực] | (giữ tên) | có |
| 319 | [Xem nhanh NPC] | (giữ tên) | có |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | (giữ tên) | có |

- Selana Walker (塞拉娜, năm 1497) và Selena Corvo (赛琳娜, năm 880) là hai nhân vật. Sau khi đổi, cả hai cùng tên Selena, phân biệt bằng họ.
- Đổi theo: tên mục DLC trong trang mở đầu, biến `setvar`/`getvar` ở 299 và 321, bảng ảnh ở regex 25.
- Sửa thêm: bộ dò tiểu thế giới ở 317–319 chỉ nhận "Lục Địa Mê Mê", trong khi trang mở đầu gửi "Đại Lục Be Be", nên mô tả đại lục chính không được rút gọn. Nay nhận cả hai.
- Tiếng kêu "be be" của cừu giữ nguyên. Tên cũ vẫn được mã nhận ra để ván lưu cũ chạy tiếp.
- Thử trong Chromium: bật tắt hai DLC đổi đúng 7/7 mục mỗi bên, không sinh mục trùng; 4 địa điểm Be Be đều được nhận.

### Thống nhất Vulcan

| UID | Mục | Số chỗ đổi |
|---|---|---|
| 277 | Ma vật BOSS/Cổ Thụ Nguyên Huyết | 2 |
| 280 | Ma Vật BOSS/Az · Terra | 3 |
| 282 | Ma Vật BOSS/Vũ Xà Chấn Địa | 2 |
| 318 | [Xem nhanh khu vực] | 2 |
| 321 | [Trình kích hoạt kỷ nguyên] Ba tuyến: Chính tuyến 1497/Chung Yên IF/Tiền truyện 880 | 1 |

Ngoài Worldbook: `Vulkan`, `Ulkan` ở trang mở đầu và `Urkan` ở cửa sổ nổi (3 thẻ quái) cũng đổi thành Vulcan. Định danh nội bộ `ulkan` của bản đồ giữ nguyên vì chỉ mã dùng.

### Tổng kiểm lần cuối: 49 mục Worldbook, 3 regex, 2 script

Lỗi Worldbook dưới đây có sẵn trong tệp dịch; các lần kiểm trước đã bỏ sót. Lỗi regex và script thuộc phần dựng lại cho 3.9.

| Mức | Hạng mục | Vị trí | Lỗi | Đã sửa |
|---|---|---|---|---|
| BLOCKER | 5 | WB 322 Trình quản lý nhiệm vụ tuyến chính | Khối tra cứu không nhận ra tên nhiệm vụ, mục tuyến chính không nạp đúng chương | Viết lại khối tra cứu; nhận "Tự chương", số thường, số La Mã, số chữ |
| BLOCKER | 3 | WB 348 Danh sách biến | 12 đường dẫn thừa dấu cách (`Trạng Thái Cơ Bản. MP.`), AI luôn thấy MP/SP của đồng đội, vật triệu hồi, thú khế ước là 0 | Bỏ dấu cách |
| BLOCKER | 3 | WB 334 Nhận Điểm Kinh Nghiệm | Công thức bầy đàn nhân Hệ Số Chiến Đấu hai lần | Bỏ một lần nhân |
| MAJOR | 3 | Regex 22, nghề tự tạo | Ghi cây kỹ năng vào `Cây kỹ năng tùy chỉnh`, nơi khác đọc `Cây Kỹ Năng Tùy Chỉnh`. Phong cách `Thần thuật`, `Hỗn hợp` cũng lệch. Thanh trạng thái đòi tạo lại cây, lên cấp tăng sai xúc xắc | Thống nhất khóa và giá trị |
| MAJOR | 3 | Regex 22, kỹ năng AI tạo | Dặn AI trả "Ma pháp" nhưng mã so với "Ma Pháp", mọi phép thuật bị xếp thành Kỹ Năng | So không phân biệt hoa thường |
| MAJOR | 3 | WB 321 | Nhánh Tiền Truyện đọc `Nhịp Cốt Truyện`, script 7 ghi `Nhịp Độ Cốt Truyện`; nhánh IF không in nhịp | Sửa khóa, thêm nhịp cho IF |
| MAJOR | 3 | Script 14 | Đọc `$flags.Độ Căng Thẳng` không tồn tại, công cụ tra cứu luôn trả rỗng | `Mức Căng Thẳng` |
| MAJOR | 3 | Script 2, bảng chiến đấu | Không nhận nhãn `Thuộc Tính Cơ Bản`, sáu thuộc tính của kẻ địch bị bỏ | Thêm nhãn |
| MAJOR | 6 | WB 324, 325, 326, 329, 331, 332 | Dạy tung xúc xắc tay, chỏi với script 13 | Viết lại theo macro `@init @roll @cost @dmg @heal @war` và thẻ nghỉ ngơi |
| MAJOR | 7 | WB 183–199 Anh Linh | Đại chiêu không xuất thẻ có regex dựng hình | Dạy xuất `<Trình Diễn Áo Nghĩa>`; regex 25 nhận cả `奥义演出` |
| MAJOR | 3 | WB 196, 323 | Đường dẫn tiếng Trung không tồn tại; khóa thù lao sai với schema | `Điểm Gắn Kết`, `Thù Lao Dự Kiến` |
| MAJOR | 3 | WB 4 | Thiếu bảng màu, khúc mắc, bí mật, khảo nghiệm mở theo bậc gắn kết | Dịch bổ sung |
| MAJOR | 3 | WB 85, 296 | Thiếu Pháp Tắc ba giai đoạn của Omnis, HP giai đoạn 3, thẻ thoại, năm mệnh cách | Dịch bổ sung |
| MAJOR | 3 | WB 287, 288, 289, 292 | Thiếu khốn cảnh Ma tộc, lịch sử 300 năm, bảng chỉ số bảy thống lĩnh, thành thị chín khu, phối hợp chiến thuật; `Kala` lệch với `Kara` | Dịch bổ sung, sửa tên |
| MAJOR | 3 | WB 321 | Thiếu Hội nghị Liên quân và máy trạng thái Quốc Độ Dưới Lòng Đất | Dịch bổ sung |
| MAJOR | 3 | WB 69, 73, 202, 216, 317, 334, 335, 347, 348, 349 | Thiếu phái Gar Lowen, sáu thị tộc, hiệu chỉnh chủng tộc, cảnh báo cách ly tiểu thế giới, trưởng thành theo tuổi, quy tắc học đồ, thiết luật dữ liệu dựng sẵn, dòng `[Liên Kết Ảnh]`, hiệu chỉnh in sẵn, ba nhóm kiến văn, quy tắc Bể Thần Minh | Dịch bổ sung |
| MINOR | 3 | Regex 11 | Đọc `Thời Gian Duy Trì`, thẻ dữ liệu ghi `Thời gian duy trì`, thời hạn vật triệu hồi không hiện | Đọc cả hai |
| MINOR | 5 | Regex 22 | Nhiệm vụ đầu tiên đặt tên lệch với mục tuyến chính; 4 ký tự hỏng | `Tuyến chính hiện tại · Tự chương`, xóa ký tự hỏng |
| MINOR | 3 | WB 183, 184, 185, 193, 196 | Biến chat Anh Linh ghi khóa tiếng Trung | `Anh Linh` |
| MINOR | 6 | WB 105, 129, 159, 161, 172 | Điều kiện ẩn thẻ khi đã nhập đội khác bản Trung, có thể mất thẻ khi đồng đội chưa có chỉ số | Theo điều kiện bản Trung |
| MINOR | 3 | WB 287, 318, 348, 349 | Mốc phong thần, ngày mặc định và tên `Grenzburg`, `Brenner`, `Oldenan` lệch | Sửa |

Hai tên ta tự dịch, cần bạn duyệt: `Kẻ Dịch Xám` (灰疫者, WB 321) và `Vườn Bồn Cảnh` (盆景园, WB 289).

Không sửa: khoảng 30 mục viết vị giai kiểu `Sử thi` thay vì `Sử Thi`. Các script so không phân biệt hoa thường nên không hỏng gì. Bốn mục DLC Tiền Truyện (283–286) tắt sẵn là đúng, trang mở đầu tự bật.

Ván chơi cũ có nghề tự tạo cần tạo lại cây kỹ năng, vì cây cũ nằm ở khóa sai.

Phép thử của lần này:

- Nhánh mã của các mục vừa sửa: 53/53 đạt (322 với 10 trạng thái nhiệm vụ, 321 với 5 bậc căng thẳng và 3 cờ, 4 với 5 mức gắn kết, 85 với 3 giai đoạn, 317, 348, năm thẻ đồng đội).
- Lấy đúng khuôn trong 325, 326, 329, 332 chạy qua script 13 rồi vẽ bằng regex 12, 24; thêm áo nghĩa và thoại Ma Vương: 24/24 đạt.
- Nghề tự tạo từ trang mở đầu sang thanh trạng thái và script thăng cấp, so thẻ cũ với thẻ mới: thẻ cũ sai, thẻ mới đúng.
- Quét mọi khóa dạng `['…']` và giá trị so sánh trong Worldbook, regex, script để tìm chỗ lệch hoa thường.
- Chạy lại các bộ thử cũ: 208 mục có mã, 40 đoạn cú pháp, script 8, 10, 12, 13, chuỗi định dạng của SillyTavern, preset Vị Định. Mẫu vẽ 29/31; hai mẫu còn lại không đạt do bộ thử, giống bản trước. Một tình huống preset chèn hàng rào mã lẻ sau thẻ biến vẫn lộ mã, cũng giống bản trước.
- PNG, JSON và Worldbook rời khớp nhau; công cụ của skill mở được đủ 369 mục.
- **Vẫn chưa thử trong SillyTavern thật.**

## 4. Phép kiểm đã chạy

- JSON và PNG (`chara`, `ccv3`) đọc lại trùng nhau; 369 mục, UID khớp bản Trung.
- 36 đoạn JavaScript qua kiểm cú pháp; 27 biểu thức findRegex biên dịch được.
- Dựng 31 mẫu thẻ viết theo khuôn của Worldbook trong Chromium. 29 mẫu hiện đủ; 2 mẫu còn lại do bộ thử (chiến thuật chỉ hiện với bầy có trí khôn; văn bản nằm ngoài khối giao diện).
- 9 lời mở đầu qua schema: không mất trường nào.
- Tạo nhân vật trọn quy trình ở trang mở đầu, năm 1497 và năm 880. Ba trường mô tả phụ (Địa điểm giáng lâm, Thời kỳ, Bối cảnh thân phận) không được schema lưu, chỉ có trong đoạn văn gửi AI.
- Worldbook: 208 mục có mã được so nhánh với bản Trung ở nhiều năm và tuyến. Số mục lệch giảm từ 130 xuống 2 (291 và 315), do diễn đạt khác.
- 47 mục liên quan phần bổ sung: chạy 114 tình huống (14 năm từ 1405 đến 1500, 32 địa điểm ở chính tuyến, năm 880 và IF), không lỗi mã. 5 mục còn lệch: 29, 43, 53 nhận thêm tên địa điểm mà bản Trung bỏ sót; 298, 305 bị ẩn khi bật cả IF lẫn Tiền Truyện, do điều kiện có sẵn trong bản của bạn.
- Niên đại: 15 mục, số dòng và mọi số năm khớp bản Trung.
- So với bản trước: đúng 44 mục đổi, chỉ đổi trường nội dung.
- Dung lượng 47 mục đó nếu bật hết, nhân vật ở Canterbury: từ khoảng 320.000 xuống 180.000 ký tự; năm 880 từ 236.000 xuống 79.000.
- Script 10 và 12: 17 phép thử đạt. Script 13: 13 phép thử đạt (tiên công, trúng đích, sát thương, trị liệu, hạ gục, nghỉ dài, quốc chiến). Worldbook đọc trạng thái thế giới: 10/10.
- Bản đồ định vị đúng các địa danh thử; địa điểm lạ thì không đánh dấu.
- 14 script chạy thử trong trình duyệt giả lập, không lỗi. Riêng cửa sổ nổi thử với pinia, klona, zod nạp từ bản cục bộ; khi chơi, script vẫn cần mạng tới jsDelivr để tải ba thư viện này và ảnh nhân vật.
- **Chưa thử trong SillyTavern thật.**

### Trang mở đầu 3.9

Chạy cùng thao tác trên trang gốc tiếng Trung và trang Việt trong Chromium rồi so kết quả:

- 22 thẻ kịch bản và mẫu dựng sẵn: giống nhau.
- 27 nghề: số đặc tính trong kho và cây kỹ năng giống nhau.
- 153 phép thử ràng buộc chủng tộc, nghề, tín ngưỡng, địa điểm: giống nhau.
- Tạo 6 nhân vật (1497, năm tùy chọn, Tiền Truyện 880 và 889, IF 1800, dưới lòng đất): cấu trúc và số liệu giống nhau. Khác duy nhất ở cách viết 归零 thành “về 0”.
- Schema nhận cả 6 nhân vật. Bốn trường phụ (ngày sinh, địa điểm giáng lâm, thời kỳ, bối cảnh thân phận) không có trong schema, bản gốc cũng không khai báo.
- Bật tắt 5 DLC và tuyến chính: worldbook đổi đúng mục. 17 Anh Linh đều bật đúng mục.
- Đặc tính: đổ lại, rút, thay, nâng, hạ, gỡ, tự viết, lưu rồi tải lại đều chạy.
- 40 đoạn mã không lỗi cú pháp. Không còn chữ Hán trên màn hình.

### Cửa sổ nổi và bảng chiến đấu 3.9

- Đấu trường: 804 trận (764 trận đấu đơn, 40 trận đội) chạy trên bản Trung và bản Việt với cùng hạt giống. Người thắng, số hiệp, sát thương đều trùng khớp.
- Đấu trường: 4 đội hình có sẵn, nhập nhân vật chính và 3 đồng đội từ bản lưu, 5 thẻ của xưởng, một trận, 500 trận Monte Carlo đều chạy.
- Cửa sổ nổi: mở đủ 5 thẻ ở khổ máy tính và điện thoại, không còn chữ Hán. Tổng kết và quy hoạch chạy với câu trả lời AI giả lập.
- Anh Linh Điện nhận đủ 17 Anh Linh từ Worldbook.
- Bảng chiến đấu: cùng một trận dựng ở hai ngôn ngữ cho 251 phần tử như nhau, lệch 4 chỗ màu nhãn, không ảnh hưởng nội dung. Mẫu theo đúng khuôn mục 253 và mẫu kiểm định hiện đủ.
- So với thẻ đợt trước: chỉ script 7 và regex 12 thay đổi.

Chưa chạy trong SillyTavern thật.

### Kiểm tra qua bộ xử lý của SillyTavern

- Dựng lại bước định dạng tin nhắn bằng mã của SillyTavern 1.20.1, áp lên 15 regex có giao diện: không còn regex nào lỗi cú pháp. Trước khi sửa chỉ regex 22 (trang mở đầu) lỗi.
- Trang mở đầu sau bước đó: 21 nút "Xem chỉ số chi tiết" đang hiện đều mở được (bản cũ: 0), 8 thẻ, bật tắt DLC, khóa địa điểm và gửi khế ước đều chạy.
- Tùy chọn "Auto-fix Markdown" của SillyTavern phải **tắt** (mặc định đã tắt). Khi bật, nó chèn ký tự vào mã và làm hỏng gần hết giao diện.

### Phông chữ tiếng Việt

| Mức | Hạng mục | Vị trí | Lỗi | Đã sửa |
|---|---|---|---|---|
| MAJOR | 2 | Khung chính văn (regex 8) và 14 regex giao diện khác, script 7, 11 | Danh sách phông ưu tiên phông Trung Quốc hoặc phông không chắc có tiếng Việt; dấu sắc, huyền tách khỏi chữ (`đầu`, `sắt`) | Đưa Noto Serif (dự phòng Palatino Linotype, Times New Roman) hoặc Be Vietnam Pro (dự phòng Segoe UI) lên đầu; phông cũ giữ ở cuối |
| MINOR | 2 | Thẻ Quyền Năng (regex 5) | Chữ "Quyền" tràn dấu niêm tròn | Thu nhỏ chữ |

Đã thử với một phông giả lập mắc đúng lỗi này: bản cũ dùng phông lỗi, bản mới dùng Noto Serif. Chưa xác định được tên phông thật trên máy người dùng.

### Khối mã lộ ra trong tin nhắn (`CSS ERROR`, chữ `html`, khung đen)

| Mức | Hạng mục | Vị trí | Lỗi | Đã sửa |
|---|---|---|---|---|
| BLOCKER | 2 | Bảng kết toán chiến đấu (regex 12), trang mở đầu (regex 22) | Bản Việt thiếu dòng trống quanh hàng rào mã, bản Trung có. Khi AI viết thẻ kết toán ngay sau chữ trên cùng dòng, thụt lề, hoặc hai thẻ liền nhau, mọi khối mã phía sau bị ghép lệch: hiện chữ `html`, khung đen, `CSS ERROR`, thanh trạng thái không lên | Trả lại dòng trống trước và sau cho mọi regex giao diện |
| MINOR | 1 | Script 5 (thông báo biến trong Console) | Chữ dính: "Thêm mớiVật Phẩm" | Thêm dấu cách, dấu câu Việt |

Thử 9 dạng tin nhắn qua đủ chuỗi regex và bộ định dạng của SillyTavern: trước khi sửa 4 dạng lộ mã, sau khi sửa 0.

### Cuộn da không mở, chữ mờ trên giấy

| Mức | Hạng mục | Vị trí | Lỗi | Đã sửa |
|---|---|---|---|---|
| BLOCKER | 2 | Bảng kết toán chiến đấu, kiểm định (regex 12) | Kẹt ở "Đang mở cuộn da cừu". Bộ macro mới của SillyTavern (`experimental_macro_engine`, bật sẵn) đổi `\{` thành `{` trong regex của thẻ, làm biểu thức có cờ `u` sai cú pháp và cả trang ngừng chạy. Lần sửa khối mã trước chưa chạm tới nguyên nhân này | Viết `\{` `\}` thành `\x7b` `\x7d` ở mọi regex giao diện (10 regex có ký tự này) |
| MAJOR | 2 | Khung chính văn (regex 8) | Khung ép màu chữ của chủ đề lên cả giấy tờ do AI vẽ: chữ sáng trên giấy sáng ở 4 chủ đề tối, chữ tối trên nền tối ở 2 chủ đề sáng | Đoạn văn theo màu của tờ giấy; giấy nền sáng không khai màu thì dùng chữ nâu đậm; phông trong giấy cũng đổi sang phông đủ tiếng Việt |

Phép thử nay có cả bước macro và bộ lọc CSS của SillyTavern 1.20.1. Chỗ chữ có độ tương phản dưới 4,5: trước 40, sau 0 (6 chủ đề, 3 kiểu giấy).

### Mất thanh trạng thái (MVU)

| Mức | Hạng mục | Vị trí | Lỗi | Đã sửa |
|---|---|---|---|---|
| BLOCKER | 2 | Regex 1 "Dọn chú thích HTML" (lỗi có sẵn từ bản Trung) | Gỡ từng dấu rào mã riêng lẻ, nên có thể xóa dấu mở mà giữ dấu đóng khi AI hoặc preset đặt HTML trong rào. Mọi khối phía sau lệch cặp: khung đen, chữ `html`, `CSS ERROR`, thanh trạng thái không lên | Giữ nguyên cả cặp hoặc gỡ cả cặp |
| MAJOR | 2 | Mọi khối giao diện của thẻ | Dùng chung loại rào ba dấu backtick với AI và preset nên bị ghép nhầm | Đổi sang rào `~~~`; mã thanh trạng thái không còn dấu backtick |
| MINOR | 2 | Mã trong các bảng giao diện | Thực thể như `&quot;` bị SillyTavern giải mã trước khi chạy | Viết dạng `\x26` |

Thử 18 dạng tin nhắn có khối HTML của preset: trước khi sửa 12 dạng mất thanh trạng thái, sau khi sửa 0. Nếu preset tự chèn một dấu rào lẻ sau regex của thẻ, ba dấu backtick có thể còn hiện ra chữ, nhưng thanh trạng thái vẫn lên.

### Kiểm tra cùng preset Vị Định v0.2.4

- SillyTavern chạy regex của preset trước regex của thẻ. Regex "(20) Hiển thị Phù Du Hậu Trường" mở khối bằng ba dấu backtick không ghi `html`; regex 1 cũ xóa dấu mở này và giữ dấu đóng. Đây là nguyên nhân mất thanh trạng thái.
- Thử 7 dạng tin nhắn với preset thật: bản cũ mất thanh trạng thái hoặc lộ mã ở 5 dạng; bản hiện tại hiện đủ thanh trạng thái, bảng biến và cuộn kiểm định ở cả 7.
- Preset gốc: khung Hậu Trường hỏng khi `<phudu_notes>` thụt lề hoặc dính chữ, hoặc khi `<story_branches>` phía trước thụt lề. Đã sửa trong bản sao preset `Vi_Dinh_v0.2.4_da_sua.json` (regex "(8) Nhánh truyện" và "(20) Hiển thị Phù Du Hậu Trường"; giao riêng, không lưu trong kho). Thử 12 dạng tin nhắn: preset gốc hỏng 7, bản sửa 0.
- Mã màu `§c#...§c` do script "Phù Du Văn Sắc (§)" của preset xử lý. Script này chạy đúng trong khung chính văn của thẻ; thấy `§` hiện ra nghĩa là script chưa được bật.
