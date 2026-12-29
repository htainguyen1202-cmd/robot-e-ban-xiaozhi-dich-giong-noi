# Tham khảo: robot mẫu và nguyên lý hoạt động

Ghi ngày 2026-12-29. Tiến độ và đấu dây xem `PROJECT_STATE.md`.

## 1. Clip mẫu

Clip của Nhân Alpha, dài 2:06: https://www.facebook.com/share/v/1dWgKbA7wJ/

Xem hình trực tiếp; lời nói chép bằng phần mềm nhận giọng nên có thể sai vài chữ.

### Nội dung

- 0:00-0:50: giới thiệu 4 con chuẩn bị giao cho khách, có bản thường và bản độ (2 loa 1 pin, 2 loa 2 pin). Công dụng: hỏi kiến thức, học tiếng Anh, làm người phiên dịch đứng giữa.
- 0:50 đến hết: demo dịch với một con.

### Đoạn demo dịch

| Ai | Nội dung |
|---|---|
| Người | "Bây giờ em đóng vai là người trung gian dịch giữa tiếng Việt và tiếng Anh" |
| Robot | Đồng ý, sẵn sàng làm phiên dịch |
| Người | "Tăng âm lượng lên một trăm phần trăm" |
| Robot | "Âm lượng đã lên một trăm phần trăm rồi nhé chủ nhân" |
| Người | Dặn dịch luôn, không hỏi lại |
| Robot | Đồng ý, chủ nhân cứ nói là dịch liền |
| Người | "Xin kính chào quý khách, quý khách muốn mua gì ạ" |
| Robot | "Welcome, sir or madam. What would you like to buy?" |
| Người | Nói khách muốn mua quyển sách |
| Robot | "I'd like to buy a book, please." |
| Người | Quán không bán sách, chỉ bán quần áo, giày dép |
| Robot | "We don't sell books here. We only sell clothes and shoes." |
| Người | Hỏi lại nghĩa "clothes" và "shoes" |
| Robot | Giải thích bằng tiếng Việt |

### Quan sát

- Trả lời sau khoảng 2 giây kể từ lúc người nói xong (ước từ biểu đồ âm thanh).
- Không thấy bấm nút trước mỗi câu, có vẻ tự nghe liên tục trong cuộc trò chuyện.
- Nét mặt: mắt mở, nhắm, cười, có lúc mắt lượn sóng.
- Clip chỉ cho thấy chiều Việt sang Anh. Chưa thấy Anh sang Việt hay tiếng Nhật.
- Hoạt động giống kiểu XiaoZhi, nhưng chưa có bằng chứng chắc chắn.

### Phần cứng nhìn thấy (chưa đọc được mã)

| Phần | Nhận xét |
|---|---|
| Mặt trước | OLED, có vẻ loại 0,96 inch, 4 chân |
| Mạch trên cùng | USB-C, cuộn cảm 2R2, 4 LED: giống mạch sạc kiêm tăng áp kiểu IP5306 |
| Mạch đen ở giữa | Có nắp kim loại và nút nhỏ, dây màn hình hàn vào: có lẽ là bo chính có Wi-Fi |
| Mạch tím bên dưới | Hàng chân dọc cạnh, đèn đổi đỏ và xanh lá: có thể là mạch âm thanh hoặc mạch nền |
| Phía sau | Loa hộp đen, công tắc gạt, hai cổng USB-C |
| Pin | Hai pin trụ nhỏ, có vẻ mắc song song, hàn thẳng lên pin (không nên chép) |
| Khung | Thanh đồng hàn thành hộp, để hở mạch |

Cỡ ước lượng từ ảnh, có thể sai vài mm: cả con khoảng 28 x 45-50 mm; mạch sạc khoảng 18-20 x 25 mm.

## 2. Nguyên lý hoạt động

Robot là micro, loa và màn hình có Wi-Fi. Phần AI nằm trên server. Mô tả dưới đây theo cách XiaoZhi hoạt động.

```
Người nói
  -> Micro -> ESP32-S3 (nén Opus) -> Wi-Fi -> Server
                                                1. Giọng nói -> chữ
                                                2. AI (Gemini) nghĩ câu trả lời
                                                3. Chữ -> giọng nói
  <- Loa <- Mạch khuếch đại <- ESP32-S3 <- Wi-Fi <-
                                  -> OLED đổi nét mặt
```

1. Bắt đầu nghe bằng nút bấm hoặc từ đánh thức. Từ đánh thức nhận ra ngay trên chip.
2. Micro đưa âm thanh số (I2S) vào ESP32-S3.
3. ESP32-S3 nén và gửi liên tục lên server.
4. Server nhận giọng, gọi AI, đọc thành tiếng. Độ trễ chủ yếu ở bước này.
5. ESP32-S3 giải nén, mạch khuếch đại đẩy ra loa.
6. Server gửi kèm cảm xúc, robot đổi nét mặt.

Chế độ dịch đi cùng đường này, chỉ khác lời dặn cho AI.

Đường điện:

```
USB-C -> mạch sạc <-> pin 3,7 V -> tăng áp 5 V -> bo ESP32 -> 3,3 V -> chip, micro, OLED
                                              -> mạch khuếch đại -> loa
```

Hệ quả: mất Wi-Fi thì không trò chuyện hay dịch được; đổi AI chỉ sửa trên server, không đổi phần cứng.

## 3. Bài học cho robot của mình

- Lời dặn dịch Việt, Anh, Nhật ghi sẵn trên server: dịch luôn, không hỏi lại.
- Mục tiêu trả lời trong khoảng 2 giây.
- Phải tự thử hai chiều và tiếng Nhật.
- Không chép phần pin và khung kim loại hở.
- Khó nhất khi thu nhỏ: hàn chỗ chật, khó sửa, dễ chập, loa sát micro gây vọng, pin và kim loại che anten.

## 4. Bo mạch: kích thước và link

Giá niêm yết 12/2026 lấy từ kết quả tìm kiếm, chưa kiểm tồn kho. Kích thước có thể lệch theo lô, đo đồ thật trước khi làm hộp.

| Món | Kích thước | Giá (đ) | Link |
|---|---|---|---|
| ESP32-S3 DevKitC-1 N16R8 (để thử) | khoảng 57 x 28 mm, chưa tính anten | 170.000-260.000 | [MTU](https://dientumtu.com/san-pham/esp32-s3-n16r8-devkitc-1-mach-phat-trien-wifi-bluetooth), [Đức Huy](https://dientuduchuy.com/products/esp32-s3-n16r8-esp32-s3-devkitc-1), [Điện Tử 360](https://dientu360.com/esp32-s3-wroom-1-n16r8) |
| ESP32-S3 Super Mini (để làm nhỏ) | khoảng 22,5-23,5 x 18 mm | 92.000-155.000 | [Tuyết Nga](https://dientutuyetnga.com/products/kit-phat-trien-wifi-bluetooth-esp32-s3-super-mini), [LKCG](https://lkcg.vn/module-esp32-s3-supermini-usb-type-c), [Mshop](https://mshop.io.vn/esp32-s3-mini) |
| Waveshare ESP32-S3-Zero (để làm nhỏ) | 23,5 x 18 mm | chưa tra | [Waveshare](https://www.waveshare.com/esp32-s3-zero.htm) |
| INMP441 | tròn, khoảng 14 mm (nguồn không thống nhất) | 45.000-90.000 | [Mshop](https://mshop.io.vn/cam-bien-am-thanh-da-huong-inmp441-i2s), [Hshop](https://hshop.vn/cam-bien-am-thanh-inmp441-i2s-omnidirectional-microphone) |
| MAX98357A | 19,4 x 17,8 mm (bản Adafruit) | 40.000-85.000 | [Hshop](https://hshop.vn/mach-khuech-dai-am-thanh-max98357a-i2s-digital-audio-to-class-d-amplifier-3w), [Đức Huy](https://dientuduchuy.com/products/max98357-i2s-mach-giai-ma-dac-va-khuech-dai-am-thanh) |
| OLED 0,96 inch I2C | khoảng 28 x 28 mm | 55.000-85.000 | [Hshop](https://hshop.vn/lcd-oled-trang-0-96-inch-i2c), [Bách Việt](https://dientubachviet.com/man-hinh-oled-0-96-inch-i2c-7c8-2) |
| Mạch kiểu IP5306 (chỉ để so sánh) | chưa tìm được | 15.000-28.000 | [Đức Huy](https://dientuduchuy.com/products/mhcd42-ip5306-mach-sac-pin-1s-kem-tang-ap-5v-2a-co-den-bao-dung-luong), [Điện Tử 360](https://dientu360.com/mach-sac-pin-ip5306) |

## 5. Dự án tương tự

- Firmware: https://github.com/78/xiaozhi-esp32 (ảnh breadboard mẫu: `docs/v1/wiring2.jpg`)
- Server riêng: https://github.com/xinnan-tech/xiaozhi-esp32-server
- Robot nhỏ dùng Super Mini, INMP441, OLED: https://makiuto.github.io/p/build-an-ai-robot-from-scratch-esp32-voice-assistant-robot-project.html
- Bộ kit breadboard XiaoZhi OLED 128x64: https://docs.keyestudio.com/projects/ESP32S3_128X64/en/latest/OLED128x64/OLED128x64.html
- Bài tiếng Việt về ESP32-S3 với Gemini Live và server riêng (chưa đọc kỹ): https://bibaplay.com/xiaozhi/
