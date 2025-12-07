This guide provides a step-by-step process for assembling and deploying a VARTA IoT node, from hardware connections to firmware installation. Designed for reliability in field conditions, it assumes basic familiarity with electronics and USB tools. 

* **Prerequisites**: Multimeter for continuity checks, and safety precautions (e.g., unplug power during wiring).
* **Goal**: A fully operational sensor node streaming soil and climate data to Firebase.

## Part 1: Hardware Assembly

Assemble the node's components systematically to ensure durability in agricultural environments.

### Required Components

|   | Component              | Specification                          | Purpose                              |
|---|------------------------|----------------------------------------|--------------------------------------|
| 1 | Microcontroller       | ESP32 Development Board (e.g., NodeMCU-32S) | Core processing, WiFi, and data transmission. *Alternative: ESP8266 (requires pin remapping).* |
| 2 | Soil Moisture Sensor  | Capacitive (corrosion-resistant) | Measures soil moisture (0-100%).    |
| 3 | Air Sensor            | SHT30 or SHT40 (I²C interface)        | Monitors ambient temperature and humidity. |
| 4 | Soil Temperature Sensor | DS18B20 (waterproof probe)            | Tracks root-zone temperature.        |
| 5 | Wires                 | Jumper wires (male-to-female, female-to-female) | Secure interconnections.             |
| 6 | Power Supply          | Micro-USB cable + 5V adapter/battery  | Field-portable power.                |

> **Sourcing Note**: Obtain components from suppliers like Robu.in or Robocraze.

### Wiring Instructions

Use the following pinout for the NodeMCU-32S. Verify connections with a multimeter before powering on.

| Component          | Sensor Pin     | ESP32 Pin   | Notes                                                                 |
|--------------------|----------------|-------------|-----------------------------------------------------------------------|
| **Soil Moisture** | VCC            | 3.3V       | Analog input for moisture signal.                                     |
|                   | GND            | GND        | Common ground.                                                        |
|                   | AOUT           | GPIO 32    | Output pin; calibrate via Captive portal.                             |
| **SHT30/SHT40**   | VCC            | 3.3V       | I²C power.                                                            |
|                   | GND            | GND        | Ground.                                                               |
|                   | SDA            | GPIO 21    | Data line.                                                            |
|                   | SCL            | GPIO 22    | Clock line.                                                           |
| **DS18B20**       | VCC            | 3.3V       | Power with 4.7kΩ pull-up between Data and VCC.                        |
|                   | GND            | GND        | Ground.                                                               |
|                   | Data           | GPIO 5     | One-wire communication.                                               |

⚠️ **Safety Alert**: Connect sensors exclusively to 3.3V pins—using 5V (VIN) risks permanent damage. Test for shorts post-assembly.


## Part 2: Software and Firmware

Leverage PlatformIO for an efficient build process, automating dependencies for ESP32 compatibility.

### Prerequisites

1. **Install VS Code**: Download from [code.visualstudio.com](https://code.visualstudio.com).
2. **Add PlatformIO Extension**:
   - Open VS Code > Extensions (sidebar icon) > Search "[PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)" > Install > Restart.

PlatformIO handles library management (e.g., Frugal-IoT, sensor drivers), simplifying multi-board support.

### Step 1: Download Firmware

1. Launch VS Code.
2. Open Terminal: `Ctrl + `` or *Terminal > New Terminal*.
3. Clone repository:
   ```
   git clone https://github.com/tarun455/iot-gdt.git
   ```
4. *File > Open Folder* > Select `iot-gdt`.
5. Allow 5-10 minutes for initial library download (one-time setup).

### Step 2: Configuration

#### Select Board Environment
Edit via `platformio.ini` for your hardware:
- `nodemcu-32s` (recommended)
- `d1_mini`
- `ttgo` (LoRa variant)
- `c3_pico`

1. Sidebar > PlatformIO icon > Project Tasks > Choose environment.

#### WiFi Configuration (Optional)
For immediate testing:
1. Open `src/main.cpp`.
2. Locate and uncomment:
   ```
   frugal_iot.wifi->addWiFi(F("Your_SSID"), F("Your_Password"));
   ```
3. Insert credentials > Save. (comment above line for Captive Portal setup.)

### Step 3: Build and Upload

1. Connect ESP32 via USB.
2. Project Tasks > Environment > *General > Build* (confirm "SUCCESS" in terminal).
3. *General > Upload* (auto-detects port).
   - **If stalled**: Hold BOOT button during "Connecting...".

> **Debug Tip**: USB driver issues? Install CP210x/CH340 from board manufacturer. Cable quality often resolves intermittent failures.

### Step 4: Verification

1. Project Tasks > *General > Monitor* (baud rate: 460800).
2. Observe boot sequence:
   ```
   [INFO] Booting... Sensors initialized.
   [INFO] Soil Moisture: 45% | SHT: 24.5°C / 60% RH
   [INFO] WiFi Connected | MQTT Active
   ```
3. No output? Press EN (reset) and re-monitor.


## Post-Installation: Network Setup (Captive Portal)

If WiFi credentials were not hardcoded:

1. Power the device.
2. Connect to `esp32-xxxxxx` SSID from a phone/laptop.
3. Browser redirects to captive page (or visit `http://192.168.4.1`).
4. Enter WiFi details > Save > Device reboots and joins network.

> **Next Steps**: Access Firebase console to confirm data ingestion. 
