The VARTA firmware is built upon the **Frugal-IoT framework**, designed to run on ESP32 and ESP8266 microcontrollers. It handles sensor data acquisition, wireless connectivity, local control logic, and power management.

## 🏗️ Architecture

The firmware uses `System_Frugal` class, which manages all subsystems (WiFi, MQTT, Sensors, Controls).

* **Entry Point**: `src/main.cpp`
* **Framework**: [Frugal-IoT](https://github.com/mitra42/frugal-iot)
* **Build System**: [PlatformIO](https://platformio.org/install/ide?install=vscode)

## 🧩 Core Components

### 1. Sensor Integration

The system is configured to read from four primary environmental sensors:

| Sensor Type          | Implementation Class | Connection       | Notes                                                                 |
|----------------------|----------------------|------------------|-----------------------------------------------------------------------|
| **Air Temp/Humidity**| `Sensor_SHT`        | I2C             | Supports SHT3x (default) and SHT4x. Defaults to address `0x44` (or `0x45` for D1 shields). |
| **Soil Moisture**    | `Sensor_Soil`       | Analog (GPIO 34)| Calibrated for capacitive sensors. Default 0% (dry) is 4095, 100% (wet) is 0. |
| **Soil Temperature** | `Sensor_DS18B20`    | OneWire (GPIO 5)| Waterproof probe integration.                                         |
| **Battery Voltage**  | `Sensor_Analog`     | Analog (GPIO 32)| Voltage divider (1:1 ratio); scale by ×2 for 0-4.2V range.            |

### 2. Control Logic

The firmware includes a local control loop for visual feedback, independent of the cloud connection.

* **Logic**: Hysteresis Control (`ControlHysterisis`)
* **Behavior**: Toggles the built-in LED based on soil moisture levels.
* **Thresholds**: Target 50% moisture with a 1% hysteresis band.

### 3. Power Management

The system utilizes Deep Sleep to conserve battery life.

* **Mode**: `Power_Deep`
* **Cycle**: 1 hour (`3600000` ms)
* **Wake Time**: 20 seconds (`20000` ms)
* **Behavior**: The device wakes up, reads sensors, connects to WiFi/MQTT, publishes data, and returns to deep sleep.

### 4. Connectivity

* **WiFi**: Credentials can be hardcoded in `main.cpp` using `frugal_iot.wifi->addWiFi()` or configured dynamically via the Captive Portal on first boot.
* **MQTT**: Publishes data to the Frugal-IoT broker (`frugaliot.naturalinnovation.org`) under the "varta" organization topic structure.

## 🛠️ Configuration & Tuning

Most runtime configurations are found in `src/main.cpp`.

### Soil Sensor Calibration

The capacitive soil sensor requires calibration values for "Dry" and "Wet" states.

```cpp
// Parameters: "id", "Name", Pin, Dry_Value (ADC), Scale_Factor, Color, Retain
frugal_iot.sensors->add(new Sensor_Soil("soil", "Soil", 34, 4095, -100.0/4095, "brown", true));
```

* **Dry Value**: Raw ADC reading in air (default `4095` for ESP32).
* **Scale Factor**: Calculated as `100 / (Wet_Value - Dry_Value)`.

### Battery Voltage Configuration

For battery monitoring via voltage divider:

```cpp
// Parameters: "id", "Name", Pin, Scale_Factor, Offset, Unit
frugal_iot.sensors->add(new Sensor_Analog("battery", "Battery", 32, 2.0, 0.0, "V"));
```

* **Scale Factor**: ×2 for 1:1 divider (maps 0-2.1V ADC to 0-4.2V battery).

### Debugging & Logging

Debug flags are managed in `platformio.ini`. To enable verbose serial output for specific modules, uncomment the relevant flags:

* `-D SYSTEM_FRUGAL_DEBUG`: Core framework messages.
* `-D SYSTEM_MQTT_DEBUG`: Connection and publication logs.
* `-D SENSOR_SOIL_DEBUG`: Raw analog readings for calibration.

## 📦 Build Environments

The `platformio.ini` file defines environments for various hardware boards. Select the environment that matches your hardware when building.

* `nodemcu-32s`: Standard ESP32 dev board (Default)
* `c3_pico`: Lolin C3 Pico
* `s2_mini`: Lolin S2 Mini
* `ttgo` / `t3s3`: LoRa-enabled boards (includes LoRaMesher support).

## 🚀 Flashing the Firmware

### Via VS Code/PlatformIO IDE

1. **Clone the Repo**: `git clone https://github.com/tarun455/iot-gdt.git`
2. **Open in VS Code**: Ensure the **PlatformIO** extension is installed.
3. **Select Environment**: Choose `nodemcu-32s` (or your specific board).
4. **Build**: Click "Build" in the PlatformIO toolbar to compile the firmware.
5. **Upload**: Connect via USB and click "Upload".
6. **Monitor**: Open the Serial Monitor (Baud Rate: `460800`) to view logs.

### Via Terminal

1. **Clone the Repo**: `git clone https://github.com/tarun455/iot-gdt.git`
2. **Navigate**: `cd iot-gdt`
3. **Build**: `pio run -e nodemcu-32s` (replace `nodemcu-32s` with your environment).
4. **Upload**: Connect via USB and run `pio run -t upload -e nodemcu-32s`.
5. **Monitor**: `pio device monitor -b 460800` (press Ctrl+C to exit).