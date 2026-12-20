# SMART IRRIGATION 🌱
## IoT-Based Smart Plant Watering System

An IoT-based plant watering prototype using a **NodeMCU ESP8266**, soil-moisture sensor, relay module, mini water pump, and the **Blynk IoT platform**. The system sends soil-moisture readings to the Blynk dashboard and lets the user manually switch the pump ON or OFF from the app.

> **Implementation note:** This repository documents a team implementation based on the SriTu Hobby tutorial listed under [Reference and attribution](#reference-and-attribution). The supplied Arduino sketch implements soil-moisture monitoring and manual pump control. It does not implement automatic pump activation from a moisture threshold.

---

## Project information

| Item | Details |
|---|---|
| Project title | IoT-Based Smart Plant Watering System |
| Project name | Smart Irrigation |
| Department | Electronics and Communication Engineering (ECE) |
| Institution | MVGR College of Engineering |
| Academic year | 2024–28 |
| Team | Four members (IDs listed in the project document) |

### Team members

The project document identifies the team by the following student IDs:

1. `24331A0457`
2. `24331A0436`
3. `24331A0429`
4. `25335A0404`

---

## Project overview

Plants need an appropriate water supply for healthy growth. Manual watering can lead to irregular watering and requires the user to be physically present. This prototype provides remote visibility of soil-moisture readings and manual pump control through Blynk.

The soil-moisture sensor is connected to the NodeMCU's analog input. The ESP8266 reads the sensor value, converts it to a percentage-like scale, displays it on the LCD (where fitted in the reference implementation), and sends it to Blynk over Wi-Fi. A Blynk button sends a command to the ESP8266, which controls the relay and water pump.

## Objectives

- Monitor soil moisture using a soil-moisture sensor.
- Send the moisture reading to the Blynk IoT dashboard.
- Allow the user to switch the water pump ON and OFF remotely.
- Demonstrate a low-cost IoT irrigation prototype using an ESP8266.

## System operation

1. The soil-moisture sensor measures the condition of the soil.
2. Its analog output is read by the NodeMCU ESP8266 through `A0`.
3. The sketch scales the analog reading to a 0–100 percentage-like value.
4. The moisture value is sent to Blynk using virtual pin `V0`.
5. The user checks the moisture reading in the Blynk dashboard.
6. The user presses the pump button linked to `V1`.
7. The ESP8266 drives the relay input on `D3`, switching the pump ON or OFF.

**Control mode:** Manual pump control through Blynk. The current sketch does not automatically start the pump when the soil is dry.

---

## Hardware components

- NodeMCU ESP8266 development board
- Soil-moisture sensor module and probe
- Relay module
- Mini water pump
- 9 V battery / external pump supply (as used in the prototype)
- Jumper wires
- Breadboard and connecting wires
- Blynk mobile application / IoT dashboard

## Wiring and pin connections

The following table records the project connections supplied by the team. Verify the terminal labels on the physical modules before powering the circuit.

### Soil-moisture sensor → NodeMCU

| Sensor pin | NodeMCU connection |
|---|---|
| VCC | 3V3 |
| AO (analog output) | A0 |
| GND | G |
| DO (digital output) | Not connected |

### Relay module → NodeMCU

| Relay pin | NodeMCU connection |
|---|---|
| VCC | 3V3 |
| GND | G |
| IN | D3 |

### Pump power circuit

| Connection | Wiring |
|---|---|
| Battery positive (+) | Relay COM |
| Relay NO | Pump lead 1 |
| Pump lead 2 | Battery negative (−) |
| Relay NC | Not connected |

The pump supply is switched through the relay contacts. The pump must not be powered from a NodeMCU GPIO pin. Check the pump's rated voltage/current and the relay contact ratings before use. Confirm COM/NO/NC from the markings on the actual relay module; terminal positions can differ between modules.

### Firmware pin definitions

```cpp
#define sensor A0
#define waterPump D3
```

---

## Blynk configuration

| Virtual pin | Purpose | Widget |
|---|---|---|
| `V0` | Soil-moisture value (0–100) | Gauge / value display |
| `V1` | Water-pump command (0 or 1) | Button configured as a switch |

The ESP8266 connects to the Blynk cloud using the Wi-Fi credentials and device authentication token configured in the sketch.

> **Credential safety:** Do not commit a real Blynk authentication token, Wi-Fi SSID/password, or other private credentials to a public repository. Keep the credential fields blank or use a local, untracked secrets file.

## Software and libraries

- Arduino IDE
- ESP8266 board support for Arduino
- `ESP8266WiFi`
- `Blynk` library
- `LiquidCrystal_I2C` library

## Source code

The Arduino sketch is located at:

[`Source_Code/Plant_Watering_System.ino`](Source_Code/Plant_Watering_System.ino)

The code:
- Initializes the LCD and relay output.
- Connects the ESP8266 to Wi-Fi and Blynk.
- Reads the soil-moisture sensor at a 100 ms timer interval.
- Sends the scaled moisture value to Blynk `V0`.
- Receives the pump button state from Blynk `V1`.
- Uses active-LOW relay control in the supplied sketch: `LOW` switches the relay/pump ON and `HIGH` switches it OFF.

---

## Circuit diagram

The circuit diagram below represents the NodeMCU, soil-moisture sensor, relay, pump, and external pump supply arrangement.

![Smart irrigation circuit diagram](Circuit_Diagram/circuit_diagram.png)

---

## Project photos and Blynk screenshots

### Blynk dashboard

The supplied dashboard screenshot shows the Smart Irrigation interface and its displayed gauges and controls.

![Blynk dashboard screenshot](Images/01_Blynk_Dashboard/dashboard_overview.jpg)

### Blynk event notifications

The following screenshots were supplied as project notification evidence.

**Motion detected notification**

![Motion detected notification](Images/02_Notifications/motion_detected.jpg)

**Rain detected notification**

![Rain detected notification](Images/02_Notifications/rain_detected.jpg)

**Pump started notification**

![Pump started notification](Images/02_Notifications/pump_started.jpg)

> **Feature-scope clarification:** The dashboard and notification screenshots include labels for temperature, humidity, rain, PIR motion, and event notifications. Those features are not implemented by the Arduino sketch included in this repository, which only reads the soil-moisture sensor and controls the pump through Blynk `V0` and `V1`. Do not treat the extra dashboard indicators or notifications as features of this source-code version unless the corresponding sensors, event configuration, and firmware are added and documented separately.

---

## Demonstration video

The project demonstration video is stored at:

[`Demo_Video/project_demo.mp4`](Demo_Video/project_demo.mp4)

Open or download the video from the repository to view the prototype demonstration.

## Advantages

- Enables remote viewing of soil-moisture readings.
- Allows manual pump operation through the Blynk app.
- Combines sensor monitoring, Wi-Fi communication, and relay-based actuation.
- Provides a simple, low-cost prototype for learning IoT and embedded systems.

## Limitations

- Remote monitoring and pump control require Wi-Fi and Blynk connectivity.
- Pump operation is manual; threshold-based automatic irrigation is not implemented.
- The displayed moisture percentage is a scaled sensor reading and may require calibration for a particular sensor and soil.
- The documented circuit does not include water-tank level monitoring or pump dry-run protection.

## Future enhancements

- Add automatic pump control using a configurable soil-moisture threshold.
- Calibrate and filter sensor readings.
- Add water-tank level monitoring and pump dry-run protection.
- Add historical data logging and alerts.
- Explore solar or battery-backed operation.

## Reference and attribution

This implementation follows the tutorial and source-code approach published by **SriTu Hobby**:

[How to make a plant watering system with the NodeMCU ESP8266 board and the new Blynk update](https://srituhobby.com/how-to-make-a-plant-watering-system-with-the-nodemcu-esp8266-board-and-the-new-blynk-update/)

The original tutorial and its author are acknowledged. Check the original source's terms before redistributing an unchanged copy of its code.

## Repository structure

```text
IoT-Based-Smart-Plant-Watering-System/
├── README.md
├── Documentation/
│   └── Project_Report.pdf
├── Circuit_Diagram/
│   └── circuit_diagram.png
├── Source_Code/
│   └── Plant_Watering_System.ino
├── Images/
│   ├── 01_Blynk_Dashboard/
│   │   └── dashboard_overview.jpg
│   └── 02_Notifications/
│       ├── motion_detected.jpg
│       ├── rain_detected.jpg
│       └── pump_started.jpg
└── Demo_Video/
    └── project_demo.mp4
```
