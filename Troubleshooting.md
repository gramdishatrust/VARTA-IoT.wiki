# Troubleshooting — VARTA Project

This document logs all known technical issues, causes, and verified fixes for the VARTA IoT–AI Agritech System.  
Each entry details the problem, root cause, applied solution, and current status.

---

## 1. PlatformIO Version Conflict in Frugal IoT

**Problem**  
Builds failed due to a version mismatch in `platformio.ini` between the local PlatformIO ESP32 version and Frugal IoT’s common configuration.

**Cause**  
Each board environment declared its own platform as `espressif32`, overriding the shared version defined in the `common` configuration.

**Fix**  
In every `[env]` section, replace:
```ini
platform = espressif32
```
with:
```ini
platform = ${common.platform_esp32}
```

**Result**  
PlatformIO now references the unified ESP32 version from the common config, and compilation completes successfully.

**Status:** ✅ Resolved

---

## 2. Missing Environment for ESP32 NodeMCU Board

**Problem**  
Frugal IoT lacked configuration for the ESP32 NodeMCU (`nodemcu-32s`) board, preventing firmware builds and uploads.

**Fix**  
Added new environment to `platformio.ini`:
```ini
[env:nodemcu-32s]
platform = ${common.platform_esp32}
board = nodemcu-32s
build_flags =
    ${common.build_flags}
    '-D SYSTEM_OTA_SUFFIX="nodemcu-32s"'
board_build.partitions = huge_app.csv
```

**Explanation**  
- Uses shared platform and build flags for consistency.  
- `SYSTEM_OTA_SUFFIX` distinguishes board builds for OTA.  
- `huge_app.csv` allows larger firmware size.

**Result**  
Firmware compiles and uploads correctly to the NodeMCU-32S board.

**Status:** ✅ Resolved

---

## 3. DS18B20 Soil Temperature Sensor Unsupported

**Problem**  
Frugal IoT originally lacked a driver for the DS18B20 Soil Temperature Sensor, blocking soil temperature data collection and MQTT transmission.

**Fix**  
Created two new driver files:
- [sensor_ds18b20.h](https://github.com/Tarun455/IoT-GDT/blob/bd95f3a6567c89e10314def9f050fd1ba5512d72/src/sensor_ds18b20.h)
- [sensor_ds18b20.cpp](https://github.com/Tarun455/IoT-GDT/blob/bd95f3a6567c89e10314def9f050fd1ba5512d72/src/sensor_ds18b20.cpp)

**Implementation**
In the main.cpp file use this:
```cpp
// DS18B20 sensor for soil temperature
frugal_iot.sensors->add(new Sensor_DS18B20("soil_temp", "Soil Temperature", 5, true));
```

In the platform.ini file 
```
lib_deps = 
    Frugal-IoT
    milesburton/DallasTemperature
    paulstoffregen/OneWire
```

**Integration**  
Registered in the Frugal IoT sensor module and published to MQTT under:
```
dev/developers/esp32-6c5e0e/soil_temp
```

**Result**  
Soil temperature data now reads and transmits accurately to MQTT.

**Status:** ✅ Resolved

---

## 4. Ongoing Issues

### 4.1 Solar Power Integration  
**Problem:** When both solar panel and Li-ion battery are connected to the power module, ESP32 experiences unstable voltage and intermittent reboots.  
**Action:** Reviewing charge–discharge behavior of the power management IC and stabilizing supply with decoupling capacitors and reverse current protection.

**Status:** 🟡 In Progress

---

### 4.2 Deep Sleep Implementation  
**Problem:** Need to implement timed deep sleep for ESP32 to conserve power while maintaining Wi-Fi credentials and sensor state between wake cycles.  
**Action:** Testing RTC memory retention and scheduled wake intervals (e.g. every 15 min) for balanced uptime vs. data freshness.

**Status:** 🟡 In Progress

---

## 5. Future Tracking

All future entries will follow this format:
- **Problem**
- **Cause**
- **Fix**
- **Result**
- **Status**

New verified solutions will be appended as they are implemented and validated in field testing.
