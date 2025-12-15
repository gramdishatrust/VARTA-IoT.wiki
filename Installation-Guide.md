This guide provides a step-by-step process for assembling and deploying a VARTA IoT node, from hardware connections to firmware installation.

* **Prerequisites**: Multimeter for continuity checks, and safety precautions (e.g., unplug power during wiring).
* **Goal**: A fully operational sensor node streaming soil, climate, and battery data to Firebase.

## Part 1: Hardware Assembly

Assemble the node's components systematically to ensure durability in agricultural environments.

### Required Components

| # | Component                  | Specification                          | Purpose                                      |
|---|----------------------------|----------------------------------------|----------------------------------------------|
| 1 | Microcontroller            | ESP32 NodeMCU-32S                      | Core processing, WiFi, and data transmission. *Alternative: ESP8266 (requires pin remapping).* |
| 2 | Soil Moisture Sensor       | Capacitive (corrosion-resistant)       | Measures soil moisture (0-100%).             |
| 3 | Air Sensor                 | SHT40 (I²C interface)                  | Monitors ambient temperature and humidity.   |
| 4 | Soil Temperature Sensor    | DS18B20 (waterproof probe)             | Tracks root-zone temperature.                |
| 5 | Solar Panel.               | 5V / 6W Polycrystalline                | Primary renewable energy source for off-grid operation.|
| 6 | Battery Voltage Divider    | 100 kΩ resistors (x2, 1% tolerance)    | Scales 3.7V battery voltage for ADC monitoring. |
| 7 | Wires                      | Jumper wires (male-to-female, female-to-female) | Secure interconnections.                     |
| 8 | Power Supply               | Li-ion 3.7V 10000 mAh battery + Micro-USB cable | Field-portable power |

> **Sourcing Note**: Obtain components from suppliers like Robu.in or Robocraze. 

### Wiring Instructions

Use the following pinout for the NodeMCU-32S. Verify connections with a multimeter before powering on. Note the addition of the voltage divider for battery monitoring, which taps into the battery positive line.

| Component              | Sensor Pin | ESP32 Pin     | Notes                                                                 |
|------------------------|------------|---------------|-----------------------------------------------------------------------|
| **Soil Moisture**     | VCC       | 3.3V         | Analog input for moisture signal.                                     |
|                        | GND       | GND          | Common ground.                                                        |
|                        | AOUT      | GPIO 34      | Input-only ADC1 pin; calibrate via Captive portal.                    |
| **SHT40**             | VCC       | 3.3V         | I²C power.                                                            |
|                        | GND       | GND          | Ground.                                                               |
|                        | SDA       | GPIO 21      | Data line.                                                            |
|                        | SCL       | GPIO 22      | Clock line.                                                           |
| **DS18B20**           | VCC       | 3.3V         | Power with 4.7kΩ pull-up between Data and VCC.                        |
|                        | GND       | GND          | Ground.                                                               |
|                        | Data      | GPIO 5       | One-wire communication.                                               |
| **Battery Voltage Divider** | R1 (100 kΩ) | From Bat+   | Connect R1 from battery positive to midpoint.                          |
|                        | R2 (100 kΩ) | To GND      | Connect R2 from midpoint to ground.                                   |
|                        | Midpoint  | GPIO 32      | Scaled output to ADC1; read voltage × 2 for battery level.            |


## Part 2: Software and Firmware

Leverage PlatformIO for an efficient build process, automating dependencies for ESP32 compatibility. 

### Prerequisites

1. **Install VS Code**: Download from [code.visualstudio.com](https://code.visualstudio.com).
2. **Add PlatformIO Extension**:
   - Open VS Code > Extensions (sidebar icon) > Search "[PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)" > Install > Restart.

PlatformIO handles library management (e.g., Frugal-IoT, sensor drivers, DallasTemperature for DS18B20), simplifying multi-board support.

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
3. Insert credentials > Save. (Comment above line for Captive Portal setup.)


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
   [INFO] Soil Moisture: 45% | SHT40: 24.5°C / 60% RH | Soil Temp: 18.2°C | Battery: 3.8V
   [INFO] WiFi Connected | MQTT Active
   ```
3. No output? Press EN (reset) and re-monitor.

## Post-Installation: 
### Network Setup (Captive Portal)

If WiFi credentials were not hardcoded:
1. Power the device.
2. Connect to `esp32-xxxxxx` SSID from a phone/laptop.
3. Browser redirects to captive page (or visit `http://192.168.4.1`).
4. Enter WiFi details > Save > Device reboots and joins network.

### Soil Moisture Sensor Calibration (Captive Portal)

To ensure accurate readings tailored to your local soil type, calibrate the capacitive soil moisture sensor during this setup phase. 

1. **Dry Calibration**: Insert the probe fully into completely dry soil. On the captive portal set it as "0%" and save.
2. **Wet Calibration**: Submerge the probe in water or fully saturated soil. On the captive portal set it as "100%" and save.


> **Next Steps**: Access Firebase console to confirm data ingestion, including battery voltage streams.


