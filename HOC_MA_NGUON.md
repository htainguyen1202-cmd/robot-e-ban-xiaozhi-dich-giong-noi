# Học mã nguồn firmware robot

Ghi ngày 2026-12-29, theo XiaoZhi v2.5.2 (commit 49b4380, giấy phép MIT). Mã tải về nằm trong `nguon/`, không đẩy lên GitHub.

| Thư mục | Là gì | Nguồn |
|---|---|---|
| `nguon/xiaozhi-esp32` | Mã nguồn mở XiaoZhi, cùng phiên bản với firmware bo tím | https://github.com/78/xiaozhi-esp32 (tag v2.5.2) |
| `nguon/firmware-bo-tim-2.5.2` | Firmware dựng sẵn cho bo tím + OLED 128x64 | https://github.com/hoangminh5210119/xiaozhi_firmware |
| `nguon/shop-xiaozhi_robot` | Dự án robot có đế xe của tác giả firmware shop | https://github.com/hoangminh5210119/xiaozhi_robot |

## 1. Sơ đồ chân bo tím

Đọc từ lệnh máy trong `xiaozhi.bin`, không phải từ tài liệu hãng. Kết quả trùng hoàn toàn `main/boards/bread-compact-wifi/config.h`.

| Chức năng | GPIO |
|---|---|
| Micro: SCK / WS / SD | 5 / 4 / 6 |
| Loa: BCLK / LRCK / DIN | 15 / 16 / 7 |
| OLED: SDA / SCL, địa chỉ 0x3C | 41 / 42 |
| Nút IO0 (trò chuyện, cấu hình Wi-Fi) | 0 |
| Âm lượng + / - | 40 / 39 |
| Nút giữ để nói (có trong firmware, chưa thấy nút trên bo) | 47 |
| Đèn RGB | 48 |
| Đèn mẫu điều khiển bằng giọng nói | 18 |

Đây là chân mà firmware dùng. Khi có bo thật vẫn phải thử micro, loa, nút, đèn để xác nhận mạch nối đúng như vậy.

Kết luận: dựng firmware từ mã nguồn mở với biến thể `bread-compact-wifi-128x64`, nhiều khả năng không phải sửa chân.

## 2. Đọc mã theo thứ tự này

Đường dẫn tính từ `nguon/xiaozhi-esp32/`.

1. `main/boards/bread-compact-wifi/config.h`: khai báo chân.
2. `main/boards/bread-compact-wifi/compact_wifi_board.cc`: khởi tạo màn hình, nút, loa, micro. File ngắn, nên đọc kỹ.
3. `main/boards/common/lamp_controller.h`: ví dụ gọn nhất về điều khiển thiết bị bằng giọng nói.
4. `main/boards/espressif/esp-sparkbot/esp_sparkbot_board.cc` (dòng 176-265): **điều khiển đế xe qua UART**, mẫu cho phần 2.
5. `main/application.cc`: bộ điều phối. Bắt đầu từ `Initialize()`, `Run()`, `InitializeProtocol()`, `HandleStateChangedEvent()`.
6. `main/audio/audio_service.cc`: thu, nén, giải nén, phát âm thanh.
7. `main/protocols/websocket_protocol.cc` và `docs/websocket.md`: nói chuyện với server.
8. `main/mcp_server.cc` và `docs/mcp-usage.md`: cách AI gọi chức năng của robot.
9. `main/ota.cc`: lấy địa chỉ server. Đọc `ota_url` đã lưu, nếu trống thì dùng server XiaoZhi.
10. `docs/custom-board.md`: cách tạo bo riêng.

## 3. Luồng chạy

    Bật nguồn -> main.cc -> Application::Initialize()
      -> nối Wi-Fi -> ota.cc hỏi địa chỉ server -> InitializeProtocol()
    Bấm nút hoặc gọi từ đánh thức
      -> micro -> AudioService nén Opus -> gửi lên server
      <- "stt": chữ nghe được      -> hiện lên màn hình
      <- "llm": cảm xúc            -> đổi nét mặt
      <- "tts": trạng thái đọc, kèm âm thanh -> loa
      <- "mcp": AI gọi chức năng   -> đèn, đế xe...

## 4. Thêm điều khiển đế xe

Firmware bo tím 2.5.2 đã có sẵn điều khiển qua UART, cấu hình trên trang web, không cần sửa mã (xem `THIET_KE_MO_RONG.md`). Phần dưới dùng khi tự dựng firmware.

Bo SparkBot đăng ký công cụ cho AI rồi gửi chuỗi ngắn qua UART 115200:

| Công cụ | Chuỗi gửi |
|---|---|
| `self.chassis.go_forward` | `x0.0 y1.0` |
| `self.chassis.go_back` | `x0.0 y-1.0` |
| `self.chassis.turn_left` | `x-1.0 y0.0` |
| `self.chassis.turn_right` | `x1.0 y0.0` |

Với robot của mình, đề xuất sửa so với mẫu:

- Tạo bo riêng, không sửa đè `bread-compact-wifi`.
- Dùng chân RXD/TXD có sẵn trên bo tím. Phải kiểm log khởi động có đang dùng hai chân này không, nếu có thì chuyển log sang USB.
- Mỗi lệnh kèm thời gian chạy, ví dụ `F,500` là tiến 500 ms. Mẫu SparkBot không có lệnh dừng riêng.
- Đế tự dừng khi hết thời gian, mất tín hiệu hoặc gặp vật cản.

Repo robot của shop dùng cách khác: I2C, đế là ESP32 riêng, lệnh JSON (hướng, tốc độ, thời gian hoặc quãng đường), 4 động cơ bước. Tham khảo được ý thời gian và quãng đường. Không thấy file giấy phép ở thư mục gốc, nên chỉ đọc, không chép mã.

## 5. Khi muốn tự dựng firmware

- Cần ESP-IDF v6.0.1 trở lên, khuyến nghị v6.1. Bản 5.x không dùng được. Chưa cài; hỏi người dùng trước khi cài.
- Sao lưu firmware gốc trên bo trước khi nạp.
- Bài tập đầu tiên: đổi câu chữ hoặc nét mặt, rồi mới tới công cụ mới, cuối cùng là đế xe.
