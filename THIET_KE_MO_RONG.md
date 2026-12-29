# Thiết kế mở rộng ngoại vi cho bo tím

Ghi ngày 2026-12-29. Trạng thái: **đã chốt dùng một board base; chi tiết cổng và lệnh còn là đề xuất, chưa thử trên bo thật**.

## Mục tiêu (người dùng đưa ra)

- Bo tím XH-S3E-AI là trung tâm, cắm thêm được ngoại vi.
- Điều khiển ngoại vi bằng cách nói chuyện với AI.
- Có ứng dụng trên điện thoại để cấu hình module và Wi-Fi.

## Firmware bo tím 2.5.2 đã có sẵn gì

Đọc từ trang web và danh sách công cụ nằm trong `xiaozhi.bin`. Chưa bấm thử trên bo.

| Nhu cầu | Có sẵn |
|---|---|
| Đặt Wi-Fi bằng điện thoại | Robot phát Wi-Fi riêng, mở `192.168.4.1` để chọn mạng |
| Trang cấu hình trên điện thoại | Trang web tiếng Việt trong robot, dùng khi điện thoại cùng Wi-Fi. Hỏi robot địa chỉ trang |
| Bật tắt đèn, relay, quạt, đọc nút | Tối đa 8 chân GPIO |
| Cảm biến I2C | TF-Luna, BH1750, LM75, VL53L0X/VL53L1X, hoặc tự khai báo |
| UART | Mẫu lệnh `{action} {target}`, lệnh lưu sẵn, đọc phản hồi, GPS |
| Servo, xe, con quay MPU-6050 | Đặt tên servo; tiến, lùi, quay theo góc; dừng khi có vật cản |
| Đổi server AI | Nhập địa chỉ OTA, WebSocket hoặc MQTT |

Phần nào bật trên trang cấu hình thì AI điều khiển được bằng giọng nói. **Vì vậy bản đầu không cần viết app hay sửa firmware bo tím.**

## Giới hạn thật: bo tím có rất ít chân

| Chân trên bo | GPIO | Dùng cho |
|---|---|---|
| SDA / SCL | 41 / 42 | OLED và cảm biến I2C dùng chung |
| TXD / RXD | 43 / 44 | Nối board base |
| VIN, 3V3, GND | - | Nguồn |

- Số 43/44 suy ra từ chân UART0 mặc định của ESP32-S3; firmware bản màn LCD cũng dùng 43/44, khớp với việc hai chân này được đưa ra ngoài. Đo lại khi có bo.
- Trang web cho chọn nhiều GPIO, nhưng chân không đưa ra ngoài thì không nối dây được.
- Không cắm OLED và màn LCD cùng lúc: hai loại dùng chung chân 41/42, màn LCD còn chiếm luôn 43/44.

## Kiến trúc: một board base (người dùng chốt 2026-12-29)

Khối đầu (bo tím) cắm xuống **một board base**. Mọi module mở rộng cắm vào base, không cắm thẳng vào bo tím.

    Điện thoại --Wi-Fi--> Bo tím (AI, micro, loa, OLED, trang cấu hình)
                            |
                            | 1 cổng nối: VIN, GND, TXD, RXD
                            v
                          BOARD BASE (vi điều khiển riêng, nguồn, cổng module)
                            |-- motor 4 bánh
                            |-- servo
                            |-- đèn, relay
                            |-- cảm biến I2C, vật cản
                            |-- cổng dự phòng

- Bo tím chỉ hiểu lời nói và gửi lệnh. Base điều khiển chân cắm, cấp nguồn và lo an toàn.
- Base dùng được trước khi có bánh xe: 4 bánh là một module cắm vào base.
- Khối đầu tháo ra vẫn trò chuyện bình thường.

### Cổng trên base (đề xuất, chưa chốt)

| Cổng | Số lượng | Chân |
|---|---|---|
| Khối đầu | 1 | VIN, GND, TXD, RXD (TXD bên này nối RXD bên kia) |
| Motor | 4 | 2 chân mỗi motor, qua mạch cầu H |
| Servo | 2-4 | 5V, GND, tín hiệu |
| I2C | 2 | 3V3, GND, SDA, SCL |
| Vào/ra số | 2-4 | 3V3, GND, tín hiệu |
| Pin | 1 | Có cầu chì và công tắc |

- Mỗi loại cổng dùng đầu cắm khác nhau hoặc có khóa chiều, tránh cắm nhầm 5 V vào chân 3,3 V.
- Motor và servo lấy nguồn từ pin của base, không lấy qua bo tím.
- Cắm USB vào bo tím khi đang gắn base: phải có mạch chống hai nguồn đẩy ngược nhau qua VIN. Chưa có mạch này thì không cắm cả hai cùng lúc.
- Bản đầu dùng ESP32 DevKit và module rời; mạch in riêng chỉ vẽ khi bản này chạy ổn.

### Lệnh giữa hai bo

Dạng chữ, mỗi lệnh một dòng, 115200 baud, để dùng ngay mục UART có sẵn.

| Lệnh | Ý nghĩa |
|---|---|
| `ON den` / `OFF den` | Bật tắt theo tên |
| `MOVE F 500` | Tiến 500 ms. `B` lùi, `L` xoay trái, `R` xoay phải |
| `STOP` | Dừng ngay |
| `SERVO dau 90` | Quay servo tới góc |
| `GET pin` | Hỏi giá trị, trả về ví dụ `pin 7.9` |

Quy tắc an toàn trên base:

- Lệnh chạy bắt buộc có thời gian và bị giới hạn mức tối đa; hết giờ tự dừng.
- Gặp vật cản thì tự dừng, không chờ AI.
- Lúc bật nguồn mọi motor và relay ở trạng thái tắt. Bỏ qua dòng lạ, vì ESP32-S3 in chữ ra TXD khi khởi động.
- Motor dùng nguồn riêng, chung GND. Tín hiệu 3,3 V, không đưa 5 V vào chân ESP32.
- Relay điện 220 V nguy hiểm: chỉ dùng module có cách ly và hộp kín, chưa làm ở giai đoạn này.

## Ứng dụng điện thoại: ba mức

| Mức | Cách làm | Được gì |
|---|---|---|
| 1. Dùng ngay | Trang web có sẵn, ghim ra màn hình chính | Cấu hình Wi-Fi, module, lái xe |
| 2. Trang của base | Base có trang riêng | Đặt tên, chọn loại, chọn chân cho từng cổng |
| 3. App riêng | Một app gom cả hai bo, đặt Wi-Fi qua Bluetooth (BluFi) | Trải nghiệm gọn nhất, nhưng phải tự dựng firmware bo tím |

Đề xuất đi từ mức 1, chỉ lên mức 3 khi phần cứng đã ổn. Tự dựng firmware từ XiaoZhi gốc sẽ **mất trang cấu hình của shop** vì phần đó không có mã nguồn công khai trong repo đã tải, phải tự viết lại.

Bảo mật: chưa thấy trang cấu hình có đăng nhập. Coi như ai cùng Wi-Fi cũng điều khiển được, nên chỉ dùng mạng nhà, không mở ra internet.

## Các bước

1. Có bo: đặt Wi-Fi, trò chuyện, đổi tiếng Việt, mở trang cấu hình.
2. Đo xác nhận TXD/RXD là 43/44 và trang web cho chọn hai chân này.
3. Thử một cảm biến I2C, ví dụ BH1750, rồi hỏi robot "phòng sáng không".
4. Nối ESP32 thường làm base, thử `ON den` / `OFF den` với một đèn LED.
5. Viết firmware base: bộ lệnh trên, tự dừng, trang đặt tên module.
6. Cắm module motor và khung xe vào base.
7. Vẽ mạch in riêng cho base khi đã chạy ổn.
8. Cân nhắc app riêng.

## Cần xác nhận khi có bo

- Firmware cài sẵn trên bo có đúng bản 2.5.2 của shop không; bản khác có thể không có trang cấu hình.
- OLED và cảm biến I2C chạy chung bus ổn định không.
- AI có chọn đúng lệnh UART khi nói tiếng Việt không.
