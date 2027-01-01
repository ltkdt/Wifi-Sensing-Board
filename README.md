# WifiSensingBoard

Custom KiCad PCB hardware designs for the Wi-Fi CSI sensing nodes (unified hardware intended to run both `wifi_csi_rx` and `CSI_TX_AP` firmware). Designed with KiCad (via KiCad MCP).

> Edge AI on-device inference is temporarily deferred; the focus is reliable dual-band (2.4 / 5 GHz) Wi-Fi CSI acquisition with status display and motion/position-stability monitoring.

---

## Versioning Convention

- Each board revision lives in its own KiCad project folder named **`BVx`** (`BV` = **Board Version**, e.g. `BV0`, `BV1`).
- Minor variants that share most of their design use letter suffixes under the same major version (e.g. `BV1a`, `BV1b`).

---

## Board Versions

| Folder | Status | Core MCU / Module | Peripherals & Notes |
|---|---|---|---|
| **`BV0/`** | Planned | **ESP32-C5 Mini NiceMCU** (dev board via pin headers) | Carrier board combining off-the-shelf modules:<br>• **MPU6050 GY-521** breakout board (with **`INT`** wired to a dedicated GPIO for board-movement detection)<br>• **1.3" 128×64 I2C OLED (SH1106, white)** status display<br>• Shared I2C bus (`0x3C` OLED + `0x68`/`0x69` IMU); avoid strapping pins (`GPIO7`, `GPIO25–28`) and native USB (`GPIO13`/`GPIO14`). |
| **`BV1/`** | Planned | **ESP32-C5-WROOM-1U-N8R8** (8 MB Flash, 8 MB PSRAM, IPEX external antenna) | Integrated custom PCB replacing the NiceMCU dev board:<br>• Pre-tuned module RF stage + IPEX (U.FL) external antenna connector (no custom RF matching)<br>• Dedicated **≥ 1 A** 3.3 V power rail (`5 GHz` TX peaks up to `403 mA`; datasheet requires `≥ 600 mA`)<br>• Native USB-C (`GPIO13`/`GPIO14`, `5.1 kΩ` CC pull-downs), `EN`/`BOOT` buttons<br>• 128×64 SH1106 OLED + interrupt-capable IMU. |

---

## Reference Datasheets

- `/home/ltkdt/Development/ref_datasheet/esp32-c5-wroom-1_wroom-1u_datasheet_en.pdf`
- `/home/ltkdt/Development/ref_datasheet/esp32-c5-mini-1_mini-1u_datasheet_en.pdf`
