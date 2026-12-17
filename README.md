# Led-Dance — ESP32 & MAX7219 Web-Controlled 8x8 LED Matrix

An ESP32 firmware and browser-based controller for driving a MAX7219 8x8 LED matrix over Wi-Fi using SPI and HTTP endpoints.

![ESP32 LED Matrix Hardware Setup](https://github.com/BlackCloudpi/Led-Dance/blob/715890b40e2a75dcc0d5367a3535c583f55af146/6080145920185453269%20(1).jpg)

## Features
- **On-device HTTP server (`led_dance.ino`)** running on ESP32 port `80` with CORS enabled
- **Interactive 8x8 Matrix Web UI (`Web_Controler.html`)** with live pixel toggling, presets (cross, border, diagonal, checkerboard, heart, smile), and A–Z character patterns
- **REST-style control endpoints**:
  - `GET /` — health check (`ESP32 LED Matrix Ready`)
  - `GET /set?row=<0-7>&col=<0-7>&state=<0|1>` — toggle an individual LED
  - `GET /pattern?data=<64-bit-string>` — push a full 8x8 frame
  - `GET /clear` — turn off all LEDs

## Hardware Requirements & Wiring
- ESP32 DevKit V1
- MAX7219 8x8 LED Matrix module
- Jumper wires

| ESP32 Pin | MAX7219 Pin | Signal |
| --- | --- | --- |
| `GPIO 23` (SPI MOSI) | `DIN` | Data In |
| `GPIO 18` (SPI SCK) | `CLK` | Clock |
| `GPIO 5` | `CS` | Chip Select |
| `3.3V` | `VCC` | Power |
| `GND` | `GND` | Ground |

## Usage
1. Open `led_dance.ino` in the Arduino IDE and set `ssid` and `password` to your Wi-Fi credentials.
2. Flash the sketch to your ESP32 and note its assigned IP address from the Serial Monitor (`115200` baud).
3. Open `Web_Controler.html` in a browser, enter the ESP32 IP address when prompted, and send patterns to the matrix.

## License
[CC0 1.0 Universal](LICENSE)
