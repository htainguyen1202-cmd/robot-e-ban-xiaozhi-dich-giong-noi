# Robot để bàn mini (trò chuyện + dịch giọng nói)

Cập nhật: 2026-12-29
Tham khảo (clip mẫu, nguyên lý, link bo mạch): `THAM_KHAO.md`
Trạng thái: **Giai đoạn 1 và 2, bản nháp trên giấy, chờ duyệt ("Làm đi").** Chưa mua, chưa cài, chưa nạp gì.

| GĐ | Nội dung | Trạng thái |
|---|---|---|
| 1 | Danh sách linh kiện | Nháp, chờ duyệt |
| 2 | Đấu dây, nguồn (giấy) | Nháp, chờ duyệt; chưa cắm breadboard |
| 3-8 | Thử từng phần, firmware, dịch, server, pin, thu nhỏ | Chưa bắt đầu |

## Giai đoạn 1: linh kiện

Giá: [T] = giá niêm yết tìm thấy trên web shop Việt Nam 12/2026, chưa kiểm tồn kho. [Ư] = ước lượng, chưa tra được giá.

### Nhóm A: mua trước (đủ cho GĐ 2-6, chạy USB)

| # | Linh kiện | Thông số | SL | Đơn giá (đ) | Thay thế |
|---|---|---|---|---|---|
| 1 | Bo ESP32-S3 DevKitC-1 | N16R8, 44 chân, anten PCB | 1 | 170.000-260.000 [T] | N8R8 (phải đổi cấu hình flash) |
| 2 | Micro INMP441 | I2S, 3,3 V | 1 | 45.000-90.000 [T] | ICS-43434 (phải kiểm lại datasheet) |
| 3 | Mạch loa MAX98357A | I2S, 2,5-5,5 V | 1 | 40.000-85.000 [T] | Chưa có loại nào đã kiểm chứng |
| 4 | Loa 8 ohm, từ 2 W | Khoảng 40 mm hoặc nhỏ hơn | 1 | 20.000-30.000 [Ư] | 4 ohm 3 W 40 mm: 20.500-25.000 [T], phải giới hạn âm lượng |
| 5 | OLED 0,96" I2C | 128x64, SSD1306, 4 chân | 1 | 55.000-85.000 [T] | SH1106 128x64 (firmware có tùy chọn riêng) |
| 6 | Nút nhấn 6x6 mm | Thường mở | 3 (+2 dự phòng) | khoảng 1.000 [Ư] | Bất kỳ nút thường mở |
| 7 | Tụ hóa 220 uF, từ 10 V | Đệm nguồn mạch loa | 2 | khoảng 2.000 [Ư] | 100-470 uF |
| 8 | Tụ gốm 100 nF; trở 100k | Lọc nguồn; kéo xuống SD micro | 5; 5 | khoảng 500 [Ư] | - |
| 9 | Breadboard 830 lỗ, dây cắm | Bo rộng, nên dùng 2 breadboard | 2 + 1 bộ | khoảng 80.000-120.000 cả cụm [Ư] | - |
| 10 | Cáp USB-C có dây dữ liệu | - | 1 | khoảng 30.000 [Ư] | Cáp sẵn có |

Tổng nhóm A: khoảng 450.000-750.000 đ, chưa gồm phí giao.

### Nhóm B: chưa mua, chốt ở GĐ 7 sau khi đo dòng thật

| # | Linh kiện | Thông số | SL | Đơn giá (đ) | Ghi chú |
|---|---|---|---|---|---|
| 11 | Pin LiPo 1S có mạch bảo vệ | 2000 mAh, khoảng 34x50x10 mm | 1 | khoảng 115.000 [T, giá đăng năm 2022] | 1000 mAh 35x63 mm: khoảng 80.000 |
| 12 | Mạch sạc TP4056 USB-C có bảo vệ | Mặc định thường 1 A | 1 | 6.000-12.000 [T] | IP5306, xem cảnh báo |
| 13 | Mạch tăng áp 5 V | Ra liên tục từ 1 A khi pin 3,3 V | 1 | 10.000-40.000 [Ư] | Chưa chốt mã |
| 14 | Công tắc gạt | Từ 2 A | 1 | khoảng 5.000 [Ư] | - |

Lý do chưa chọn IP5306: mạch sạc tới 2,1 A, quá 1C với pin 2000 mAh và khoảng 2C với pin 1000 mAh; tự ngắt khi tải dưới 45 mA trong 32 s.

## Giai đoạn 2: đấu dây

Nguồn chân: `main/boards/bread-compact-wifi/config.h`, xiaozhi-esp32 v2.6.1, commit b6e4410. Chân dự kiến khớp 100%.

| Linh kiện | Chân | Nối tới ESP32-S3 |
|---|---|---|
| INMP441 | VDD | **3V3 (cấm 5V)** |
| | GND | GND |
| | L/R | GND (kênh trái, firmware đọc kênh trái) |
| | WS / SCK / SD | GPIO4 / GPIO5 / GPIO6 |
| | thêm | 100k từ SD xuống GND, 100 nF giữa VDD và GND |
| MAX98357A | VIN | 5V |
| | GND | GND |
| | DIN / BCLK / LRC | GPIO7 / GPIO15 / GPIO16 |
| | SD, GAIN | Để hở (đo SD trước, xem dưới) |
| | thêm | 220 uF + 100 nF giữa VIN và GND, sát mạch |
| Loa | + / - | Hai cọc ra của MAX98357A, **không cọc nào nối GND** |
| OLED | VCC / GND | 3V3 / GND (đọc chữ in trên mạch, thứ tự chân khác nhau tùy lô) |
| | SDA / SCL | GPIO41 / GPIO42, địa chỉ 0x3C |
| Nút nói (giữ để nói) | | GPIO47 xuống GND |
| Nút âm lượng + / - | | GPIO40 / GPIO39 xuống GND |
| Nút trò chuyện, cấu hình Wi-Fi | | GPIO0, là nút BOOT có sẵn trên bo |

- Không dùng: GPIO35, 36, 37 (PSRAM octal). Tránh: GPIO0, 3, 45, 46 (chân khởi động); 19, 20 (USB); 43, 44 (UART).
- Firmware dành sẵn GPIO48 cho LED RGB (bo v1.1 của Espressif dùng GPIO38), GPIO18 cho đèn.
- Dành cho đo pin ở GĐ 7: GPIO1 (ADC1_CH0). Firmware bo này chưa có đo pin.
- Biến thể firmware: `bread-compact-wifi-128x64`. Bản `bread-compact-wifi` là cho OLED 128x32.

### Sơ đồ nguồn, breadboard (USB)

    PC/adapter USB 5V --> cổng USB của bo --+--> LDO trên bo --> 3V3 --> INMP441, OLED
                                            +--> chân 5V (*) ---------> MAX98357A --> loa
    Mọi GND nối chung.

(*) Nhiều bo sao chép để hở mối hàn IN-OUT nên chân 5V không có điện. Đo trước; nếu dưới khoảng 4,5 V thì phải hàn nối IN-OUT.

### Sơ đồ nguồn, pin (dự kiến GĐ 7)

    USB-C sạc --> TP4056 (có bảo vệ) <--> pin LiPo
                        OUT+ --> công tắc --> tăng áp 5V --> chân 5V của bo + MAX98357A

- Sạc khi công tắc TẮT. Chưa tìm được tài liệu nào xác nhận TP4056 có mạch chia nguồn để vừa sạc vừa dùng.

### Dòng ước tính trên đường 5 V

- ESP32-S3: đỉnh phát Wi-Fi 355 mA, thu 95-97 mA (LDO nên dòng vào xấp xỉ dòng ra). Nguồn 3V3 cần cấp từ 0,5 A.
- Loa 8 ohm hết cỡ: 1,8 W / 92% / 5 V = khoảng 0,4 A. Loa 4 ohm: 3,2 W, từ 0,7 A.
- Đỉnh cộng lại: khoảng 0,75 A (8 ohm), trên 1 A (4 ohm). Cổng USB 2.0 chuẩn 500 mA: giữ âm lượng vừa, hoặc dùng adapter 5 V 2 A.

### Thứ tự kiểm trước khi cấp điện

1. Rút USB, đo thông mạch: 5V-GND và 3V3-GND không chập, 5V-3V3 không chập.
2. Cắm riêng bo: 3V3 phải trong 3,0-3,6 V; đo chân 5V.
3. Rút USB, gắn OLED và micro, cấp điện, đo lại 3V3.
4. Rút USB, gắn MAX98357A và loa, cấp điện, sờ kiểm tra nóng. Đo chân SD: trên 0,16 V là mạch đã bật.

Đạt khi: không linh kiện nào nóng, 3V3 ổn định, bo không tự khởi động lại.

## Cảnh báo

- INMP441 tối đa 3,63 V. Cấp 5 V là hỏng.
- Chỉ dùng một nguồn cho bo tại một thời điểm: USB, hoặc chân 5V, hoặc chân 3V3.
- Không cắm/rút dây khi có điện. Không để hai cọc loa chạm nhau hoặc chạm GND.
- LiPo: đo cực bằng đồng hồ trước khi nối (màu dây và giắc không theo chuẩn chung), không hàn lên bản cực, không dùng pin phồng, không để sạc không người trông.

## Chưa chắc chắn

- Các trang hãng bị mạng phiên này chặn. ESP32-S3-WROOM-1 đã đọc PDF v1.4 (bản sao); hướng dẫn DevKitC-1 đọc từ GitHub Espressif. INMP441, MAX98357A, TP4056, IP5306 chỉ xem trích đoạn datasheet qua tìm kiếm.
- Điện trở chân SD trên mạch MAX98357A sao chép: chưa biết, phải đo.
- Bo ESP32-S3 sẽ mua thuộc bản nào (IN-OUT, LED RGB): phải xem bo thật.
- Chất lượng tiếng Việt trên server chính thức XiaoZhi: chưa kiểm chứng. Firmware có giao diện vi-VN.
- Bo này không nằm trong danh sách hỗ trợ khử vọng trên thiết bị (AEC), nên khó ngắt lời robot khi nó đang nói.

## Mẫu tham khảo: clip của Nhân Alpha

https://www.facebook.com/share/v/1dWgKbA7wJ/ (2:06, đã xem và chép lời bằng máy, có thể sai vài chữ)
- 4 con chuẩn bị giao khách, có bản 2 loa 1 pin và 2 loa 2 pin. Cỡ ước lượng từ ảnh: khoảng 28 x 45-50 mm.
- Ghép từ các mạch xếp tầng, khung thanh đồng hàn. Mạch sạc kiểu IP5306 ở trên, bo chính đen, mạch tím bên dưới (chưa đọc được mã), loa hộp đen phía sau, hai cổng USB-C, hai pin trụ có vẻ song song.
- Chế độ dịch bật bằng câu dặn: "đóng vai người trung gian dịch giữa tiếng Việt và tiếng Anh". Clip chỉ cho thấy chiều Việt sang Anh.
- Trả lời sau khoảng 2 giây (đo từ biểu đồ âm thanh): lấy làm mục tiêu. Chỉnh âm lượng bằng giọng nói được.
- Chưa có bằng chứng chắc chắn là firmware XiaoZhi.
- Không chép phần pin: IP5306 sạc tới 2,1 A có thể quá cao cho pin nhỏ; hàn thẳng lên pin; khung kim loại hở dễ chập.

## Hướng thu nhỏ (GĐ 8, đề xuất)

- Thử trên breadboard với DevKitC-1 trước (khoảng 57 x 28 mm, không vừa cỡ mẫu). Chạy ổn thì ghép module có sẵn; mạch in riêng chỉ làm nếu muốn nhỏ hơn nữa hoặc làm nhiều con.
- Bo nhỏ: Waveshare ESP32-S3-Zero bản 8 MB + 8 MB (23,5 x 18 mm) hoặc ESP32-S3 Super Mini (khoảng 23 x 18 mm, thường 4 MB + 2 MB, 92.000-155.000 đ).
- Bản 4 MB + 2 MB dùng PSRAM quad: phải chỉnh cấu hình firmware. Chưa kiểm hai bo có đưa ra đủ chân không.
- Loa hộp nhỏ 8 ohm, pin LiPo dẹt có mạch bảo vệ.

## Đã chốt với người dùng (2026-12-29)

- Ngôn ngữ: tiếng Việt, Anh, Nhật.
- AI: Gemini API, dùng chung cách gọi với bot Telegram Tiểu Cường. Khóa để trong biến môi trường của server, không nằm trong ESP32.

Đã kiểm (xiaozhi-esp32-server, commit d5099bf):
- Có sẵn Gemini cho phần suy nghĩ (LLM). Không có sẵn Gemini cho nhận giọng (ASR) và đọc giọng (TTS); phải viết thêm hoặc dùng dịch vụ khác.
- Tài liệu Google Cloud (xem qua tìm kiếm) liệt kê vi-VN, ja-JP, en-US cho Gemini Live API.
- Chưa rõ: giá Gemini hiện hành (nguồn mâu thuẫn), OLED hiện đủ chữ Nhật hay không.
- Chưa kiểm được server chính thức XiaoZhi có cho dùng khóa Gemini riêng không.

## Đề xuất chưa được duyệt

- Server riêng đi ba bước trước: nhận giọng, Gemini, đọc giọng. Nếu chậm mới chuyển sang Gemini Live.
- Làm GĐ 6 (server riêng) trước phần dịch của GĐ 5; nét mặt OLED làm trước được.
- Lời dặn dịch Việt, Anh, Nhật ghi cố định trên server: dịch luôn, không hỏi lại.

## Yêu cầu thêm: cấu hình bằng điện thoại

- Người dùng hỏi về app nhỏ để cấu hình robot, nói là chưa cần làm. Đề xuất (chưa chốt): trang web trên server riêng, thêm vào màn hình chính điện thoại, làm ở GĐ 6. Wi-Fi vẫn cấu hình qua trang do robot tự phát.
- Có đăng nhập; không hiện khóa API trên trang.

## Đang chờ người dùng

- Ngân sách, kích thước vỏ, linh kiện và dụng cụ đã có.
- Thời gian dùng pin mong muốn; đường dẫn code Tiểu Cường (cần ở GĐ 6).
- Duyệt các đề xuất ở trên, rồi nói "Làm đi" để chốt danh sách mua và cắm breadboard.

## Quy tắc làm việc

- Đồng bộ Git (chốt 2026-12-29): khi làm chỉ sửa trên thư mục máy, không tự commit/push. Khi người dùng nói "lưu dự án" hoặc yêu cầu đẩy lên Git: cập nhật file này, commit và push lên `main` để làm tiếp trên điện thoại. Đầu phiên: fetch, có bản mới trên GitHub thì pull trước khi sửa. Không force push.
- Tra datasheet hoặc mã nguồn cho chân, điện áp, dòng; không chắc thì nói rõ.
- Cảnh báo trước bước có thể cháy linh kiện hoặc nguy hiểm với pin LiPo.
- Hỏi trước khi cài phần mềm, nạp firmware, deploy hoặc dùng dịch vụ tốn phí.
- Không ghi khóa API hay mật khẩu Wi-Fi vào code.
- Chỉ sửa đúng chỗ cần, không để lại file rác. Trả lời tiếng Việt, ngắn gọn.
- Mỗi giai đoạn đạt mới qua bước sau. Máy người dùng chạy Windows, thư mục dự án: D:\Du an\AI Robot
