<div align="center">

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/embeddedc/embeddedc-original.svg" width="80" height="80" alt="Smart Clock ESP32"/>

</div>

# 🕐 Smart Clock ESP32

<div align="center">

**Multi-functional Smart Clock System with ESP32**

*Real-time scheduling · Dual displays · NTP sync · Environmental monitoring · Web Dashboard*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Platform: ESP32](https://img.shields.io/badge/Platform-ESP32-blue.svg?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/en/products/socs/esp32)
[![Framework: Arduino](https://img.shields.io/badge/Framework-Arduino-00979D.svg?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Build: PlatformIO](https://img.shields.io/badge/Build-PlatformIO-E36B26.svg?style=for-the-badge&logo=platformio&logoColor=white)](https://platformio.org/)
<br/>

![Smart Clock System](https://github.com/vophamk23/ESP32_Smart-Time-Clock-LCD-Embedded-Web-Server/blob/report/Smart%20Time%20Clock.jpg?raw=true)
<br/>

</div>

## Thông tin & Liên kết nhanh

- **Tác giả:** Phạm Công Võ (`vophamk23`)
- **Kho mã nguồn:** https://github.com/vophamk23/ESP32_Smart-Time-Clock-LCD-Embedded-Web-Server
- **Video Demo (YouTube):** https://www.youtube.com/watch?v=7mp4zkizuHw
- **Báo cáo & Tài liệu (Nhánh `report`):**
  - [Báo cáo Đồ án 1: Thiết Kế Luận Lí (PDF)](https://github.com/vophamk23/ESP32_Smart-Time-Clock-LCD-Embedded-Web-Server/blob/report/Report_%C4%90%E1%BB%93%20%C3%81n%201_Thi%E1%BA%BFt%20K%E1%BA%BF%20Lu%E1%BA%ADn%20L%C3%AD.pdf)
  - [Tài liệu đề tài HK251 (PDF)](https://github.com/vophamk23/ESP32_Smart-Time-Clock-LCD-Embedded-Web-Server/blob/report/%5BHK251%5DDATKLL.pdf)
  - [Ảnh phần cứng thực tế (`Smart Time Clock.jpg`)](https://github.com/vophamk23/ESP32_Smart-Time-Clock-LCD-Embedded-Web-Server/blob/report/Smart%20Time%20Clock.jpg)
- **Tài liệu kỹ thuật & Hướng dẫn cài đặt đầy đủ:** [`USERGUIDE.md`](USERGUIDE.md)

## Tổng quan hệ thống

**Smart Clock ESP32** là hệ thống đồng hồ thông minh đa chức năng xây dựng trên nền tảng **ESP32 DevKit (`240 MHz`)** sử dụng bộ lập lịch hợp tác (**Cooperative Scheduler**, ngắt Hardware Timer mỗi `10 ms`). Thiết bị đồng bộ thời gian thực qua **NTP** khi kết nối WiFi (`UTC+7`), lưu giữ giờ ngoại tuyến chính xác bằng mô-đun **DS3231 RTC** và hỗ trợ **Web Dashboard nhúng trên SPIFFS** (`14` HTTP endpoints) giúp theo dõi và điều khiển từ xa qua trình duyệt.

### Điểm nổi bật kỹ thuật

1. **Bộ lập lịch thời gian thực `10 ms` tick (`scheduler.cpp` / `App_Tasks.cpp`):**
   - Điều phối `8` tác vụ định kỳ không chặn (`Task_CheckButtons` `50 ms`, `Task_WebServer_Handler` `50 ms`, `Task_UpdateDisplay` `100 ms`, `Task_UpdateLCD` `100 ms`, `Task_HandleLEDBlink` `200 ms`, `Task_CheckAlarm` `1.000 ms`, `Task_ReadSensors` `2.000 ms`, `Task_SerialMonitor` `5.000 ms`).
2. **Hiển thị kép đồng bộ:**
   - **LED 7 đoạn MAX7219 (`8` chữ số qua SPI):** `GPIO 13` (`DIN`), `GPIO 14` (`CLK`), `GPIO 12` (`CS`).
   - **Màn hình LCD `16x2` I2C (`0x27`):** `GPIO 21` (`SDA`), `GPIO 22` (`SCL`), dùng chung bus I2C với `DS3231 RTC`.
3. **5 chế độ vận hành linh hoạt:**
   - **Mode 0 (Nhiệt độ & Độ ẩm):** Đọc cảm biến `DHT` (`GPIO 27`) mỗi `2 s`.
   - **Mode 1 (Ngày & Giờ):** Hiển thị giờ `HH:MM:SS` và ngày `DD/MM/YYYY` đồng bộ từ NTP và DS3231.
   - **Mode 2 (Báo thức):** Cài giờ/phút, lưu bền vững vào Flash (`Preferences API`), kích hoạt còi `BUZZER` (`GPIO 32`) và đèn `LED` (`GPIO 33`) ngay cả khi đang ở chế độ khác.
   - **Mode 3 (Bấm giờ Stopwatch):** Độ chính xác `0.01 s`, lưu tối đa `5` vòng (`laps`).
   - **Mode 4 (Đếm ngược Countdown):** Cài đặt tối đa `99h 59m 59s`, báo âm thanh và đèn khi kết thúc.
4. **Web Dashboard & Trực quan hóa ngoại tuyến:**
   - Giao diện LCD retro trong thư mục `data/` (`index.html`, `style.css`, `app.js`), tự cập nhật `/api/status` mỗi `1 s` kết hợp nội suy `60 fps` cho Stopwatch và Countdown; chạy song song WiFi `AP+STA` (`SmartClock` tại `192.168.4.1` hoặc IP LAN).
   - Kèm bộ mô phỏng trình duyệt [`LCD_SmartClock_Simulator.html`](LCD_SmartClock_Simulator.html) và tài liệu sơ đồ hệ thống trong thư mục [`vHTML/`](vHTML).

## Kịch bản khởi chạy nhanh

```bash
git clone https://github.com/vophamk23/ESP32_Smart-Time-Clock-LCD-Embedded-Web-Server.git
cd ESP32_Smart-Time-Clock-LCD-Embedded-Web-Server

# 1. Cấu hình thông tin WiFi / chế độ AP trong include/config.h
# 2. Biên dịch & nạp Firmware lên ESP32
pio run -t upload

# 3. Đóng gói & nạp giao diện Web Dashboard (SPIFFS)
pio run -t uploadfs

# 4. Mở Serial Monitor kiểm tra IP và log (115200 bps)
pio device monitor -b 115200
```

> Xem đầy đủ sơ đồ đấu nối GPIO, luồng hoạt động của 8 tác vụ, danh sách 14 REST API, hướng dẫn sử dụng nút nhấn vật lý, bộ lệnh Serial Monitor và bảng xử lý sự cố tại **[USERGUIDE.md](USERGUIDE.md)**.

## Giấy phép

Mã nguồn được phát hành theo giấy phép **MIT License**.