# 🛠️ Hardware Setup & Pinout

CatZero uses a highly optimized, conflict-free pin configuration designed for the classic ESP32-U dual-core 240MHz chip. 

### 📐 Component Specifications
* **MCU**: ESP32-WROOM-32U (Requires external antenna for maximum 2.4GHz range).
* **Display**: 1.18-inch (3cm) Monochrome I2C OLED (SSD1306 resolution 128x64).
* **RF Module**: TI CC1101 SPI Transceiver.
* **Navigation**: Single tactile push-button (Active Low).

### 🔌 Master Pin Map

| Module | Component Pin | ESP32 GPIO Pin |
| :--- | :--- | :--- |
| **OLED Screen** | SDA | **GPIO 21** |
| | SCL | **GPIO 22** |
| **CC1101 Radio** | CSN / CS | **GPIO 5** |
| | SCK | **GPIO 18** |
| | MISO | **GPIO 19** |
| | MOSI | **GPIO 23** |
| | GDO0 | **GPIO 2** |
| **IR Transceiver**| TX (Transmit) | **GPIO 4** |
| | RX (Receive) | **GPIO 15** |
| **Button Module** | OUT / KEY | **GPIO 13** |

*⚠️ **Important Warning**: The TI CC1101 module operates strictly on **3.3V**. Connecting it to a 5V rail will permanently damage the chip!*
