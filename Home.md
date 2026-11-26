# Smart Electricity Monitoring System – Wiki

## Overview
A DIY smart electricity monitor based on an **ESP32**, **PZEM‑004T** sensor, an **OLED display**, and a few indicator LEDs. The firmware measures voltage, current, power, and accumulated energy, reports the data over serial (JSON format) and triggers alerts when power exceeds a configurable threshold.

## Features
- Real‑time voltage, current, power, and energy readings.
- OLED UI with four pages: overview, detailed stats, alerts, and settings.
- Alert LEDs and a buzzer for over‑power conditions.
- Potentiometer to simulate load changes in the Wokwi simulation.
- Simple serial‑JSON output that can be piped to an MQTT broker or a custom dashboard.

## Hardware Components
| Component | Purpose |
|-----------|---------|
| ESP32 DevKit V1 | Main MCU, Wi‑Fi (unused in simulation) |
| PZEM‑004T | Measures voltage, current, power, energy |
| SSD1306 0.96" OLED | Displays UI pages |
| LEDs (red/green) | Show status and alerts |
| Buzzer | Audible alarm on over‑power |
| Potentiometer | Simulated load for the Wokwi demo |
| Push‑buttons (Reset, Page) | UI navigation |

## Simulation (Wokwi)
The project can be simulated directly on **Wokwi** without any physical hardware.

1. Create a new ESP32 project at https://wokwi.com/projects/new/esp32.
2. Replace the default `sketch.ino` and `diagram.json` with the files in the repo’s `wokwi/` folder.
3. Add the libraries listed in `libraries.txt` via the Wokwi Library Manager.
4. Click **Run** – the OLED will display the UI (ensure the pin names are `VIN`, `DATA`, `CLK`), LEDs will react, and the serial monitor will output JSON readings.
5. Move the potentiometer to see live changes in power/energy values.

> **Note:** The original pin mapping used generic `SDA/SCL/VCC`. The corrected wiring uses `VIN`, `DATA`, and `CLK` to power the OLED correctly.

## Repository Structure
```
smart-electricity-monitor/
├─ src/                      # Arduino sketch source
│   └─ smart_electricity_monitor.ino
├─ wokwi/                    # Wokwi project files
│   ├─ sketch.ino
│   ├─ diagram.json
│   ├─ libraries.txt
│   └─ wokwi.toml
├─ docs/                     # Documentation and HTML prototype
│   └─ hardware-prototype.html
├─ .github/                  # Issue templates (optional)
├─ README.md                 # Project README
└─ WIKI.md                   # This wiki page (for reference)
```

## Getting Started (Hardware)
1. Assemble the circuit as shown in `wokwi/diagram.json` (or replicate it on a breadboard).
2. Install the required Arduino libraries:
   - `Adafruit GFX`
   - `Adafruit SSD1306`
   - `ArduinoJson`
3. Flash `src/smart_electricity_monitor.ino` to the ESP32.
4. Open the Serial Monitor at **115200 baud** to view JSON output.
5. Adjust the power‑limit constant in the sketch if needed.

## Contributing
Feel free to open issues or pull requests for:
- Adding Wi‑Fi / MQTT support.
- Extending the UI with more pages.
- Supporting additional sensor modules.

---
*Generated automatically by Antigravity.*