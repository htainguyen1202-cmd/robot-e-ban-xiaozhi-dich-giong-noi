# Dữ liệu đọc được từ firmware bo tím 2.5.2

Ghi ngày 2026-12-29. Đọc từ file `.bin`, **chưa thử trên bo thật**. Dùng để tra khi viết firmware base và app.

## Tải lại nguồn

Thư mục `nguon/` không có trên GitHub của dự án. Tải lại từ đây:

| Thứ | Nơi lấy | Phiên bản |
|---|---|---|
| Mã nguồn XiaoZhi | https://github.com/78/xiaozhi-esp32 | tag v2.5.2, commit 49b4380 |
| Firmware bo tím + OLED | https://github.com/hoangminh5210119/xiaozhi_firmware, thư mục `firmware/2.5.2/esp32s3_purple_ssd1306_128x64` | `xiaozhi.bin` SHA-256 `d93e46b9ed5abbfdc49ff3e29b64e4365a623be598ee8b94a2a8751bd52e9040` |
| Firmware bo tím + LCD 1.54 | cùng repo, thư mục `firmware/2.5.2/esp32s3_purple_tft1.54_240x240` | `xiaozhi.bin` SHA-256 `da95445f3d4da64748dd88f2ec55c72abcb754c321d57a346df03a5b72f5e6c2` |
| Dự án robot của shop | https://github.com/hoangminh5210119/xiaozhi_robot | commit 906497f |
| Trang nạp của shop | https://mshop.io.vn/nap-code-xiaozhi | mục "Esp32 S3 tím SSD1306 128x64" |

## Chân màn LCD trên bo tím (bản ST7789 240x240)

| SDA (MOSI) | SCL (CLK) | DC | RST | CS |
|---|---|---|---|---|
| 41 | 42 | 43 | 44 | không dùng |

Màn LCD chiếm hết TXD/RXD, nên **đã dùng board base qua UART thì phải dùng OLED**.

## Công cụ AI gọi được (MCP)

| Công cụ | Việc làm |
|---|---|
| `self.io.gpio_set`, `gpio_get` | Bật tắt chân ra, đọc trạng thái chân |
| `self.io.sensor_read` | Đọc cảm biến I2C đã khai báo |
| `self.io.i2c_scan`, `i2c_transfer` | Quét bus, đọc ghi I2C thô |
| `self.io.uart_control` | Bật tắt thiết bị trên bo nối UART theo mẫu lệnh |
| `self.io.uart_command` | Gửi một lệnh UART đã lưu sẵn |
| `self.io.uart_send`, `uart_read` | Gửi chữ tự do, đọc dòng nhận về (1-20 dòng) |
| `self.io.servo_set` | Quay servo, 90 là giữa |
| `self.io.distance_read`, `heading`, `gps_location` | Khoảng cách, hướng, vị trí |
| `self.car.move`, `stop`, `turn` | Chạy theo hướng và thời gian, dừng, quay theo góc |
| `self.device_web.get_url` | Đọc địa chỉ trang cấu hình |
| `self.lamp.*` | Đèn mẫu ở GPIO18 |
| `self.music_vn.*`, `self.telegram.*`, `self.webhook.send` | Nhạc, tin nhắn, gọi webhook |
| `self.audio_speaker.set_volume`, `self.screen.*` | Âm lượng, màn hình |

- `self.car.*` và `servo_set` điều khiển **chân của chính bo tím**. Motor và servo nằm trên base thì dùng nhóm `uart_*`.
- Với base, bật mục UART: UART1, TX 43, RX 44, 115200, kết thúc dòng LF, mẫu `{action} {target}`, từ bật `ON`, từ tắt `OFF`. Lệnh lưu sẵn: `MOVE F 500`, `STOP`...

## Đường dẫn API của trang cấu hình

`/api/status`, `/api/io`, `/api/car`, `/api/drive`, `/api/server`, `/api/restart`, `/api/ui`, `/api/msg`, `/api/qr`, `/api/wallpaper`, `/api/wallpapers`

Ví dụ thấy trong mã trang web, gửi POST dạng JSON:

| Đường dẫn | Nội dung |
|---|---|
| `/api/drive` | `{"dir":"forward","speed":60,"ms":600}` hoặc `{"left":50,"right":50,"ms":400}` |
| `/api/io` | `{"action":"sensor_read","name":"..."}`, `{"action":"servo_set","name":"...","angle":90}` |

App điện thoại riêng sau này có thể gọi các đường dẫn này thay vì sửa firmware. Chưa thấy cơ chế đăng nhập.

## Đế xe của shop (tham khảo)

ESP32 riêng, 4 động cơ bước, 4 servo, nhận JSON qua I2C. Khóa rút gọn: `t` loại (`v` xe, `s` tủ, `t` trạng thái), `d` hướng (0 dừng, 1 tiến, 2 lùi, 3 trái, 4 phải, 5 xoay trái, 6 xoay phải), `p` tốc độ, `ms` thời gian, `mm` quãng đường. Tài liệu ghi địa chỉ 0x42 nhưng mã nguồn dùng 0x55.
