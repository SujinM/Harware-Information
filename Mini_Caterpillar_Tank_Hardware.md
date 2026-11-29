# Mini Caterpillar Tank (`Program`) — Hardware Information

Technical hardware reference for the **Keyestudio Mini Caterpillar Tank Robot V3.0 (KS0555)** firmware in [Program.ino](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/Program.ino).

---

## 1. Platform & Controller Overview

| Parameter | Specification |
| :--- | :--- |
| **Robot Kit** | Keyestudio Mini Caterpillar Tank Robot V3.0 (**KS0555**) |
| **Main Controller** | Keyestudio V4.0 (Arduino Uno R3 compatible, **ATmega328P**) |
| **Logic Voltage** | 5V |
| **Power Supply** | Dual 18650 Li-ion / 2S LiPo battery pack (`7.4V` nominal, `6.0V`–`8.4V` range) or 6×AA |
| **Motor Driver** | Dual H-bridge driver (HR8833 / TB6612 compatible) |
| **Drive Actuators** | 2× DC Geared Motors driving rubber caterpillar tracks |
| **Turret Actuator** | 1× 9G Micro Servo Motor (ultrasonic pan) |
| **Primary Sensor** | HC-SR04 Ultrasonic Distance Sensor |
| **Onboard Display** | 8×16 AiP1640 LED Dot Matrix Facial Expression Board |
| **Wireless Interface** | Bluetooth BLE module (HM-10 / BT24) on hardware UART |

---

## 2. Pinout Mapping (Actively Used in `Program`)

### Motor & Status (`MotorControl.h`)
Defined in [MotorControl.h](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/src/motor/MotorControl.h) and [MotorControl.cpp](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/src/motor/MotorControl.cpp):

| Signal | Arduino Pin | Direction / Type | Notes |
| :--- | :---: | :--- | :--- |
| `MR_Ctrl` | `D2` | Digital Output | Right track direction (`HIGH` = forward, `LOW` = reverse/stop) |
| `MR_PWM` | `D5` | PWM Output (`0`–`255`) | Right track speed (inverted `255 - speed` when `MR_Ctrl == HIGH`) |
| `ML_Ctrl` | `D4` | Digital Output | Left track direction (`HIGH` = forward, `LOW` = reverse/stop) |
| `ML_PWM` | `D6` | PWM Output (`0`–`255`) | Left track speed (inverted `255 - speed` when `ML_Ctrl == HIGH`) |
| `LED_PIN` | `D13` | Digital Output | Onboard Arduino status LED (shared with `ULTRASONIC_ECHO_PIN`) |

### Ultrasonic Sensor & Pan Servo (`UltrasonicServo.h`)
Defined in [UltrasonicServo.h](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/src/sensors/UltrasonicServo.h) and [UltrasonicServo.cpp](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/src/sensors/UltrasonicServo.cpp):

| Signal | Arduino Pin | Direction / Type | Notes |
| :--- | :---: | :--- | :--- |
| `SERVO_PIN` | `D10` | PWM Output (`Servo.h`) | Pan servo angles: Left `85°`, Middle `120°`, Right `175°` (~45° mounting offset) |
| `ULTRASONIC_TRIG_PIN` | `D12` | Digital Output | 10 µs trigger pulse to HC-SR04 |
| `ULTRASONIC_ECHO_PIN` | `D13` | Digital Input | Echo pulse width (`30,000 µs` timeout ≈ 5 m max; `distance_cm = duration / 58`) |

### 8×16 LED Dot Matrix Display (`MatrixDisplay.h`)
Defined in [MatrixDisplay.h](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/src/display/MatrixDisplay.h):

| Signal | Arduino Pin | Protocol / Role | Notes |
| :--- | :---: | :--- | :--- |
| `MATRIX_SDA_PIN` | `A4` | Software Two-Wire Data | AiP1640 serial data (`16` columns × `8` rows) |
| `MATRIX_SCL_PIN` | `A5` | Software Two-Wire Clock | AiP1640 serial clock; default brightness `0x8A` |
| `VCC` / `GND` | `5V` / `GND` | Power | +5V supply and ground |

### Bluetooth Communication (`RobotBluetooth.h`)
Defined in [RobotBluetooth.h](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/src/comms/RobotBluetooth.h) and [RobotBluetooth.cpp](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/src/comms/RobotBluetooth.cpp):

| Signal | Arduino Pin | Interface | Notes |
| :--- | :---: | :--- | :--- |
| Bluetooth `TX` → Arduino `RX` | `D0` (`RX`) | Hardware UART (`Serial`) | `9600` baud (`BT_BAUD_RATE`) |
| Bluetooth `RX` ← Arduino `TX` | `D1` (`TX`) | Hardware UART (`Serial`) | `9600` baud (`BT_BAUD_RATE`) |

### Battery Voltage Sensing (`Program.ino`)
Defined in [Program.ino](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/Program/Program.ino#L52-L66):

| Signal | Arduino Pin | Type | Notes |
| :--- | :---: | :--- | :--- |
| `BATTERY_PIN` | `A0` | Analog Input (`0`–`5V`) | Expects a `2.0x` voltage divider (`10kΩ + 10kΩ`); scaled `6.0V` (0%) to `8.4V` (100%) |

---

## 3. Additional KS0555 Kit Hardware (Not Used in `Program`)

The following hardware is part of the KS0555 chassis/shield as documented in [README.md](file:///Users/sujin/Projects/AI_WorkSpace/Mini-Caterpiller-Tank/README.md), but is not currently driven by `Program/`:

| Peripheral | Arduino Pin | Description |
| :--- | :---: | :--- |
| **IR Receiver (`RECV_PIN`)** | `D3` | 38 kHz NEC infrared remote receiver |
| **Left Line Tracker (`L_pin`)** | `D11` | Infrared reflectance sensor (Left) |
| **Middle Line Tracker (`M_pin`)** | `D7` | Infrared reflectance sensor (Center) |
| **Right Line Tracker (`R_pin`)** | `D8` | Infrared reflectance sensor (Right) |
| **Left Photocell** | `A1` | Photoresistor (LDR) for light-following |
| **Right Photocell** | `A2` | Photoresistor (LDR) for light-following |
| **Buzzer Module** | — | Alert tones / startup beeps |

---

## 4. Hardware Control & Telemetry Behavior

- **Motor Drive & Watchdog:**
  - Supports both discrete drive commands (`w`/`s`/`a`/`d`/` `) and proportional dual-track PWM packets (`L:<pwm>,R:<pwm>\n`, clamped to `-255`..`255`).
  - Default discrete speed is `200` (presets: `6`=`110`, `7`=`160`, `8`=`200`, `9`=`255`; `+`/`-` step by `25` within `80`..`255`).
  - **Fail-safe watchdog (`BT_SAFETY_TIMEOUT_MS = 1200` ms):** Automatically calls `carStop()` if no Bluetooth packet is received within 1.2 s while moving.
- **Periodic Sensor Polling:**
  - **Ultrasonic:** Polled every `250 ms`; sends `[DIST] <cm>` over Bluetooth when distance is `> 0` and changed.
  - **Battery:** Polled every `5000 ms`; sends `[BAT] <percent>` over Bluetooth when percentage changes.
  - **Radar Scan (`u`):** Sweeps servo Left (`85°`) → Middle (`120°`) → Right (`175°`) → Middle (`120°`) and reports `[SCAN] R:<r>,C:<c>,L:<l>`.

---

## 5. Hardware Notes & Caveats

1. **Shared `D13` Pin:** `ULTRASONIC_ECHO_PIN` and the Uno onboard `LED_PIN` both use `D13`. `readUltrasonicCm()` explicitly sets `pinMode(ULTRASONIC_ECHO_PIN, INPUT)` before each measurement to avoid contention.
2. **Shared `D0`/`D1` UART:** The HM-10 / BT24 Bluetooth module shares hardware `Serial` (`D0`/`D1`) with the USB-to-Serial programmer. Disconnect the Bluetooth module if sketch uploads over USB fail.
3. **Battery Divider on `A0`:** `Program.ino` assumes a `2:1` resistor divider (`BAT_DIVIDER_RATIO = 2.0f`) connected to `A0` so the `6.0V`–`8.4V` pack stays within the ATmega328P's `5V` ADC limit.

---

## 6. Wiring & Pin-Routing Diagram

```mermaid
flowchart LR
    subgraph Left["Analog & I2C Header (A0–A5)"]
        BAT["2S 7.4V Battery Pack<br/>10kΩ + 10kΩ Divider"] -->|"A0 (Analog ADC)"| MCU
        LDR["Left & Right Photocells<br/>(Kit Light Sensors)"] -.->|"A1 (L) / A2 (R)"| MCU
        RGB["Expansion: WS2812B RGB<br/>or Relocated Echo"] -.->|"A3 (Free)"| MCU
        MAT["8×16 AiP1640 LED Matrix<br/>(+ Optional I2C IMU)"] -->|"A4 (SDA) / A5 (SCL)"| MCU
    end

    MCU["Keyestudio V4.0<br/>ATmega328P + KS0555 Shield"]

    subgraph Right["Digital & PWM Header (D0–D13)"]
        MCU <-->|"D0 (RX) / D1 (TX) @ 9600"| BLE["HM-10 / BT24 BLE<br/>(Service FFE0 / Char FFE1)"]
        MCU -->|"D2 (MR_Ctrl) / D5 (MR_PWM~)"| MOT_R["Right Track DC Motor<br/>(H-Bridge Driver)"]
        MCU -->|"D4 (ML_Ctrl) / D6 (ML_PWM~)"| MOT_L["Left Track DC Motor<br/>(H-Bridge Driver)"]
        MCU -.->|"D3 (RECV_PIN)"| IR["38 kHz NEC IR Receiver"]
        MCU -.->|"D11 (L) / D7 (M) / D8 (R)"| LINE["3-Ch IR Line Tracker<br/>(Line & Cliff Sensor)"]
        MCU -.->|"D9 (Free)"| BUZ["Buzzer / 2nd Tilt Servo"]
        MCU -->|"D10 (PWM Servo)"| SRV["9G Turret Pan Servo<br/>(85° / 120° / 175°)"]
        MCU <-->|"D12 (Trig) / D13 (Echo)"| SONAR["HC-SR04 Ultrasonic Sensor"]
    end
```
