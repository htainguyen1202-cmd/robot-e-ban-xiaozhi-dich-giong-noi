# Robot để bàn mini (trò chuyện + dịch giọng nói)

Cập nhật: 2026-12-29
Tham khảo (clip mẫu, nguyên lý, link bo mạch): `THAM_KHAO.md`
Tài liệu: `THIET_KE_MO_RONG.md` (board base), `DU_LIEU_FIRMWARE.md` (lệnh AI, API, chân, nguồn tải lại), `HOC_MA_NGUON.md` (lộ trình đọc mã), `DANH_SACH_MUA.html` (mua hàng).
Trạng thái: **Định hướng 2 phần đã duyệt (2026-12-29).** **Bỏ breadboard, dùng bo tím như clip mẫu (người dùng chốt 2026-12-29).** Chưa mua, chưa cài, chưa nạp gì.

## Định hướng (đã duyệt 2026-12-29)

Làm khối đầu chạy độc lập trước, ổn định rồi mới làm đế 4 bánh để thành robot di động.

    KHỐI ĐẦU (phần 1)                     BOARD BASE (phần 2)
    ESP32-S3, micro, loa, OLED,           Vi điều khiển riêng, cổng module:
    Wi-Fi, pin nhỏ + sạc                  4 bánh, servo, đèn, cảm biến; pin riêng
          +--- cổng nối: VIN, GND, TXD, RXD ---+

| Phần | Bước | Đạt khi | GĐ cũ |
|---|---|---|---|
| 1. Khối đầu | 1.1 Bo tím XH-S3E-AI + OLED + loa, cắm USB | Trò chuyện ổn định | 1-4 |
| | 1.2 Server riêng, dịch Việt, Anh, Nhật | Dịch đúng cả hai chiều, khoảng 2-3 giây | 5-6 |
| | 1.3 Pin và sạc | Chạy pin ổn định, sạc không nóng bất thường | 7 |
| | 1.4 Bản xếp tầng, vỏ, có cổng nối đế | Dùng độc lập hằng ngày được | 8 |
| 2. Board base | 2.0 Base bản thử (ESP32), nối bo tím qua UART | Nói "bật đèn", đèn trên base sáng | - |
| | 2.1 Module 4 bánh cắm vào base, chạy riêng | Tiến, lùi, xoay, dừng đúng | - |
| | 2.2 Cảm biến vật cản và chống rơi | Tự dừng an toàn | - |
| | 2.3 Lái xe qua AI và điện thoại | Ra lệnh bằng giọng nói được | - |
| | 2.4 Mạch in riêng cho base, thêm module | Chốt sau | - |

Đang ở: bước 1.1, chưa mua bo. Phần thử dịch của 1.2 làm trên máy tính được trong lúc chờ linh kiện.

- Hình dáng khối đầu theo clip mẫu: xếp tầng, OLED làm mặt, loa phía sau. Cỡ mục tiêu khoảng 30 x 30 x 50 mm, pin và loa quyết định số cuối.
- Khác mẫu: pin LiPo dẹt có mạch bảo vệ (không hàn thẳng lên pin), mạch sạc hợp dòng pin, bọc cách điện khung.
- **Một board base duy nhất, mọi module mở rộng cắm vào base, không cắm vào bo tím (người dùng chốt 2026-12-29).** Đế xe là module của base. Cổng và bộ lệnh: `THIET_KE_MO_RONG.md`.
- Khối đầu tháo rời được khỏi đế. Đầu chỉ gửi lệnh; đế tự lo motor và tự dừng khi gặp vật cản, sắp rơi hoặc mất tín hiệu, không chờ AI.
- Pin motor tách khỏi pin đầu. Mạch nguồn phải chống hai nguồn đẩy ngược vào nhau khi gắn đế (chốt ở 1.3).
- Tạm lấy: xe chạy trên sàn trong nhà; điều khiển bằng giọng nói trước, điện thoại sau.
- Nói rảnh tay: tự nghe tiếp sau khi trả lời, nút giữ để nói chỉ dự phòng.
- Chưa mua gì cho phần 2 cho tới khi biết kích thước và cân nặng khối đầu.

## Bảng kiểm theo bước (đọc trước khi bắt đầu mỗi bước)

Xong bước nào thì ghi kết quả thật vào đây, sửa lại chỗ nào trong tài liệu khác với thực tế, rồi mới qua bước sau.

| Bước | Đọc trước | Không được quên |
|---|---|---|
| Mua bo | `DANH_SACH_MUA.html` | Chọn bản OLED, không chọn LCD (LCD chiếm chân TXD/RXD). Hỏi shop bo có firmware 2.5.2 không |
| 1.1 Chạy bo | `DU_LIEU_FIRMWARE.md`, `THIET_KE_MO_RONG.md` | Ghi phiên bản firmware; sao lưu firmware gốc trước khi nạp; thử micro, loa, nút, OLED; mở trang cấu hình; xem có chọn được chân 43/44 không |
| 1.2 Server, dịch | `HOC_MA_NGUON.md` | Đổi server ngay trên trang cấu hình, không sửa firmware. Khóa API chỉ để trên server. Hỏi trước khi cài hoặc dùng dịch vụ tốn phí |
| 1.3 Pin, sạc | Nhóm B trong file này | Không dùng mạch sạc 2,4 A cho pin nhỏ. Chốt mạch chống hai nguồn đẩy ngược qua VIN |
| 1.4 Vỏ | Phần Định hướng | Chừa cổng 4 chân xuống base: VIN, GND, TXD, RXD |
| 2.0 Base bản thử | `THIET_KE_MO_RONG.md`, `DU_LIEU_FIRMWARE.md` | TXD nối RXD chéo nhau, chung GND, mức 3,3 V. Bỏ qua chữ rác lúc khởi động. Không cắm USB bo tím cùng lúc với nguồn base |
| 2.1 Bánh xe | `THIET_KE_MO_RONG.md` | Kê bánh khỏi mặt bàn khi thử lần đầu. Pin motor riêng. Mọi lệnh chạy có thời gian, hết giờ tự dừng |
| 2.2 Cảm biến | `THIET_KE_MO_RONG.md` | Base tự dừng, không chờ AI. Thử cả vật cản và mép bàn |
| 2.3 Lái qua AI | `DU_LIEU_FIRMWARE.md` | Dùng nhóm lệnh `uart_*`; `self.car.*` chỉ điều khiển chân của bo tím. Trang cấu hình chưa thấy đăng nhập: chỉ dùng mạng nhà |
| 2.4 Mạch in base | `THIET_KE_MO_RONG.md` | Chỉ vẽ khi bản thử chạy ổn. Mỗi loại cổng một kiểu đầu cắm. Có cầu chì pin |

### Điều chưa kiểm chứng, phải thử trên bo thật

- [ ] Bo nhận về đúng firmware 2.5.2 của shop, có trang cấu hình
- [ ] Sơ đồ chân đọc từ file firmware đúng với bo
- [ ] TXD/RXD là GPIO43/44 và chọn được trong mục UART
- [ ] OLED chạy ổn khi có thêm cảm biến I2C chung dây
- [ ] AI chọn đúng lệnh UART khi nói tiếng Việt
- [ ] Trang cấu hình có mật khẩu hay không

## Bo chính: XH-S3E-AI_V1.0 (nhận dạng từ ảnh clip mẫu, 2026-12-29)

- Bo tím, module XH-S3E N16R8 (16 MB flash, 8 MB PSRAM), khoảng 39 x 26 mm. Có sẵn micro, mạch loa NS4168, giắc loa, USB-C, LED RGB, nút IO0, RST, âm lượng + và -, chỗ cắm cáp màn hình LCD.
- Hàng chân 8 lỗ (đọc từ ảnh sản phẩm): GND, 3V3, IO42/SCL, IO41/SDA, VIN, GND, RXD, TXD. OLED cắm 4 chân GND, 3V3, SCL, SDA.
- Nối đế xe: dùng VIN, GND, RXD, TXD. Lưu ý: đây có vẻ là UART0, in log lúc khởi động, đế phải bỏ qua dữ liệu rác hoặc đổi chân log trong firmware. Không còn chân dư cho "báo đã gắn đế": nhận biết bằng tin nhắn UART.
- Firmware: shop MShop có bản dựng sẵn "Esp32 S3 tím SSD1306 128x64" (v2.5.2, từ đánh thức "alexa") tại https://mshop.io.vn/nap-code-xiaozhi. Trong file nạp có tên bo `bread-compact-wifi`.
- Chân micro, loa, nút, OLED, đèn trong firmware bo tím 2.5.2 trùng hoàn toàn `config.h` của `bread-compact-wifi` (đọc từ file .bin, chưa thử trên bo thật). Chi tiết và lộ trình đọc mã: `HOC_MA_NGUON.md`. Mã tải về ở `nguon/` (không đẩy Git). Sao lưu firmware gốc trước khi nạp bản tự dựng.
- Hướng mở rộng (người dùng nêu 2026-12-29): bo tím làm trung tâm, thêm ngoại vi, điều khiển qua AI, cấu hình module và Wi-Fi bằng điện thoại. Firmware 2.5.2 có sẵn trang cấu hình ngoại vi và UART, nên bản đầu dùng luôn; board base (ESP32) nối UART. Thiết kế: `THIET_KE_MO_RONG.md`.
- Mẫu điều khiển đế qua UART có sẵn trong XiaoZhi: bo `esp-sparkbot`. Đổi API: nhập server riêng vào robot, không cần sửa firmware.
- Mạch sạc trong clip: khớp loại "Mạch sạc dự phòng Type-C 5V 2A có đèn báo" (MShop 20.000 đ). Dòng sạc 2,4 A, không dùng cho pin nhỏ.
- Danh sách mua: `DANH_SACH_MUA.html`. Bo + OLED + loa 305.000 đ, cáp 20.000 đ; dụng cụ khi làm pin 379.000 đ.

## Phương án cũ, không dùng: linh kiện rời trên breadboard (nhóm B về pin vẫn để tham khảo)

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

## Phương án cũ, không dùng: đấu dây breadboard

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

- Dùng bo tím XH-S3E-AI, chạy ổn thì xếp tầng với pin và mạch sạc; mạch in riêng chỉ làm nếu muốn nhỏ hơn nữa hoặc làm nhiều con.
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
- Lời dặn dịch Việt, Anh, Nhật ghi cố định trên server: dịch luôn, không hỏi lại.

## Yêu cầu thêm: cấu hình bằng điện thoại

- Người dùng hỏi về app nhỏ để cấu hình robot, nói là chưa cần làm. Đề xuất (chưa chốt): trang web trên server riêng, thêm vào màn hình chính điện thoại, làm ở GĐ 6. Wi-Fi vẫn cấu hình qua trang do robot tự phát.
- Có đăng nhập; không hiện khóa API trên trang.

## Đang chờ người dùng

- Ngân sách, kích thước vỏ. (Linh kiện và dụng cụ: chưa có món nào, chưa mua.)
- Thời gian dùng pin mong muốn; xác nhận code Tiểu Cường ở `D:\Du an\Build trợ lý ảo` (cần ở bước 1.2).
- Duyệt các đề xuất ở trên, rồi nói "Làm đi" để mua bo và chạy bước 1.1.

## Quy tắc làm việc

- Đồng bộ Git (chốt 2026-12-29): khi làm chỉ sửa trên thư mục máy, không tự commit/push. Khi người dùng nói "lưu dự án" hoặc yêu cầu đẩy lên Git: cập nhật file này, commit và push lên `main` để làm tiếp trên điện thoại. Đầu phiên: fetch, có bản mới trên GitHub thì pull trước khi sửa. Không force push.
- Tra datasheet hoặc mã nguồn cho chân, điện áp, dòng; không chắc thì nói rõ.
- Cảnh báo trước bước có thể cháy linh kiện hoặc nguy hiểm với pin LiPo.
- Hỏi trước khi cài phần mềm, nạp firmware, deploy hoặc dùng dịch vụ tốn phí.
- Không ghi khóa API hay mật khẩu Wi-Fi vào code.
- Chỉ sửa đúng chỗ cần, không để lại file rác. Trả lời tiếng Việt, ngắn gọn.
- Mỗi bước đạt mới qua bước sau. Máy người dùng chạy Windows, thư mục dự án: D:\Du an\AI Robot
