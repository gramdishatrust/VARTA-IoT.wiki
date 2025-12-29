This document logs all known technical issues, causes, and verified fixes for the VARTA IoT.  
Each entry details the problem, root cause, applied solution, and current status.  

---

## 1. PlatformIO Version Conflict in Frugal IoT

#### Problem
Builds failed because the ESP32 version in `platformio.ini` didn't match between the local setup and Frugal IoT's shared config.

#### Cause
Each board's `[env]` section set its own `platform = espressif32`, which ignored the shared version from the `common` section.

#### Fix
In every `[env]` section of `platformio.ini`, change this:
```ini
platform = espressif32
```
to:
```ini
platform = ${common.platform_esp32}
```

#### Result
PlatformIO now uses the same ESP32 version from the common config, and builds complete without errors.

#### Status
✅ Resolved

---

## 2. Missing Environment for ESP32 NodeMCU Board

#### Problem
Frugal IoT had no setup for the ESP32 NodeMCU (`nodemcu-32s`) board, so firmware couldn't build or upload to it.

#### Cause
The `platformio.ini` file was missing a dedicated environment section for this board type.

#### Fix
Add this new environment to `platformio.ini`:
```ini
[env:nodemcu-32s]
platform = ${common.platform_esp32}
board = nodemcu-32s
build_flags =
    ${common.build_flags}
    '-D SYSTEM_OTA_SUFFIX="nodemcu-32s"'
board_build.partitions = huge_app.csv
```
- This pulls in shared settings for consistency.
- `SYSTEM_OTA_SUFFIX` helps identify OTA updates for this board.
- `huge_app.csv` supports bigger firmware files.

#### Result
Firmware now builds and uploads correctly to the NodeMCU-32S board.

#### Status
✅ Resolved

---

## 3. DS18B20 Soil Temperature Sensor Unsupported

#### Problem
Frugal IoT had no driver for the DS18B20 soil temperature sensor, so soil temperature data couldn't be collected or sent via MQTT.

#### Cause
The library didn't include built-in support for this sensor, leaving it out of the default sensor options.

#### Fix
Added two new driver files:  
- [sensor_ds18b20.h](https://github.com/Tarun455/IoT-GDT/blob/bd95f3a6567c89e10314def9f050fd1ba5512d72/src/sensor_ds18b20.h)  
- [sensor_ds18b20.cpp](https://github.com/Tarun455/IoT-GDT/blob/bd95f3a6567c89e10314def9f050fd1ba5512d72/src/sensor_ds18b20.cpp)

These files have been removed from this repo because they are now included in the Frugal-IoT library.

In `main.cpp`, add:  
```cpp
// DS18B20 sensor for soil temperature
frugal_iot.sensors->add(new Sensor_DS18B20("soil_temp", "Soil Temperature", 5, true));
```

In `platformio.ini`, add these libraries:  
```ini
lib_deps =
    Frugal-IoT
    milesburton/DallasTemperature
    paulstoffregen/OneWire
```

#### Result
Soil temperature data now reads correctly and publishes to MQTT at `dev/developers/esp32-6c5e0e/soil_temp`.

#### Status
✅ Resolved  
[GitHub Issue #2](https://github.com/Tarun455/VARTA_IoT-GDT/issues/2)

---

## 4. Fixing Incorrect Temperature Readings from SHT40 Sensor

#### Problem
The SHT40 sensor was showing too-high temperature values (around 32 °C) when the real room temperature was only about 16–20 °C. At the same time, the DS18B20 sensor gave correct readings, so the problem was clearly with the SHT40.

#### Cause
The older version of the Frugal-IoT library did not handle the SHT40 sensor properly. The code used the wrong way to convert the raw data from the sensor, which made the temperature appear much higher than it really was.

#### Fix
Updated the library's sensor driver for SHT40 with the correct conversion formulas and settings. This ensures raw data turns into accurate temperature and humidity numbers.

#### Result
SHT40 now reports temperatures that match the real environment and agree with other sensors like DS18B20. Humidity readings are also correct and reliable.

#### Status
✅ Resolved  
[GitHub Issue #4](https://github.com/Tarun455/VARTA_IoT-GDT/issues/4)

---

## 5. Managing Recovery from BMS Undervoltage Protection in 1S Li-ion Charging Systems

#### Problem
Many 1S Li-ion battery packs are equipped with a Battery Management System (BMS) that fully isolates the battery during deep undervoltage to prevent damage. This safety feature can create a challenge: certain charger modules detect the isolated pack as an open circuit and fail to initiate charging, resulting in a "bricked" system that requires manual intervention to recover.

#### Cause
Different charger ICs handle near-zero battery voltage in distinct ways:  
- The BQ24074 requires a minimum valid battery voltage to start precharge and will not recover isolated packs.  
- Simpler designs like the CN3065 and CN3791 can still deliver a small current even at very low voltages, allowing the battery to rise above the BMS reconnection threshold.

#### Comparison of Charger Modules

| Parameter                  | BQ24074                                   | CN3065                               | CN3791 (12V MPPT)                               |
|----------------------------|-------------------------------------------|--------------------------------------|-------------------------------------------------|
| Battery type               | 1S Li-ion                                 | 1S Li-ion                            | 1S Li-ion via MPPT                              |
| Recovery after BMS cutoff  | Fails – cannot recharge isolated pack     | Passes – precharge recovers pack     | Passes – MPPT output re-energizes BMS input     |
| Input source               | USB / 5 V adapter                         | USB / 5 V adapter                    | Solar panel 12–18 V (no USB)                    |
| Charging efficiency        | Medium                                    | Medium                               | High (MPPT tracking)                            |
| Control features           | Thermal regulation, safety timers         | Simple linear charger                | MPPT, wide input range, higher power            |
| Complexity                 | High                                      | Low                                  | Medium                                          |
| Reliability in field       | Low with BMS-protected packs              | High                                 | High (after stable solar integration)           |
| Direct USB/adapter charging| Yes                                       | Yes                                  | No                                              |

#### Fix
Implement a **dual-charger workflow**:  
- **Primary**: CN3791 (12V MPPT) for field and solar deployments – maximizes efficiency and works reliably with protected packs under variable solar conditions.  
- **Fallback**: CN3065 for bench testing, development, and direct USB/adapter charging – provides simple, reliable recovery when a stable 5 V source is available.

#### Result
The system now reliably recovers from BMS undervoltage cutoff in both solar-powered field use and controlled USB charging scenarios. Solar deployments benefit from higher efficiency, while development and maintenance remain straightforward with USB charging.

#### Status
✅ Resolved  
[GitHub Issue #9](https://github.com/Tarun455/VARTA_IoT-GDT/issues/9)

---

## 6. Deep Sleep on ESP32 Devices

#### Problem
The deep sleep mode (called Power_Deep) did not work well on some ESP32 boards. When set up with just this line:  
```cpp
frugal_iot.configure_power(Power_Deep, SYSTEM_POWER_CYCLE, SYSTEM_POWER_WAKE);
```  
some devices restarted right away instead of sleeping. Many others could not reconnect to Wi-Fi or MQTT after waking up.

#### Cause
The Frugal-IoT library needs clear values for how long to sleep (cycle time) and how long to stay awake (wake time). If these values are missing or too short, the device gets stuck in quick restart loops. In deep sleep, the ESP32 starts fresh each time it wakes, so it needs enough awake time to connect to Wi-Fi and MQTT again.

#### Fix
Add simple timing values at the top of `main.cpp`:  
```cpp
#ifndef SYSTEM_POWER_CYCLE
  #define SYSTEM_POWER_CYCLE 900000 // Total cycle: 15 minutes
#endif
#ifndef SYSTEM_POWER_WAKE
  #define SYSTEM_POWER_WAKE 30000 // Stay awake: 30 seconds
#endif
```  
Then set up deep sleep as before:  
```cpp
frugal_iot.configure_power(Power_Deep, SYSTEM_POWER_CYCLE, SYSTEM_POWER_WAKE);
```  
This gives the library good numbers, stops the quick restarts, and leaves time for the device to reconnect and send data.

#### Result
Deep sleep now works as expected. The device sleeps for the full time, wakes up, connects to Wi-Fi and MQTT reliably, and then sleeps again. Power use is low, and the system stays stable.

#### Future
The library may get better built-in fixes for this in future updates.

#### Status
✅ Resolved  
[GitHub Issue #11](https://github.com/Tarun455/VARTA_IoT-GDT/issues/11)

---

## 7. Handling Invalid Sensor Readings from DS18B20 and SHT Sensors

#### Problem
The DS18B20 temperature sensor sometimes reported 85°C (or 85.0), and the SHT sensor (air temperature and humidity) sometimes reported 0 for both values. These were not real readings and caused incorrect data in the system.

#### Cause
These specific values are common error codes from the sensors:  
- DS18B20 returns 85°C when the reading fails (for example, due to a loose wire, bad connection, or timing issue).  
- SHT sensor returns 0 for temperature and humidity when the read fails or communication is lost.  
The original code did not check for these error patterns and treated them as normal values.

#### Fix
Created new validated sensor files that add simple checks for these known bad values:  
- `sensor_ds18b20_validated.cpp` and `.h` → rejects readings of exactly 85°C  
- `sensor_sht_validated.cpp` and `.h` → rejects readings where both temperature and humidity are 0  
The code now skips publishing if it sees these error values and waits for a good reading instead.

#### Result
Invalid readings like 85°C from DS18B20 or 0/0 from SHT no longer appear in the data. All reported temperature and humidity values are real and reliable.

#### Future
This validation will be moved into the main Frugal-IoT library later. Once that update is ready, we can remove these separate validated files from the project.

#### Status
✅ Resolved  
[GitHub Issue #20](https://github.com/Tarun455/VARTA_IoT-GDT/issues/20)

---

## 8. CN3065 Charger Overvoltage Failure from Solar Panel Peaks
#### Problem
Direct connection of the CN3065 charger to the solar panel caused it to blow up during peak sunlight, destroying the module and stopping battery charging.
#### Cause
The solar panel, labeled as 6V, outputs up to 11V under strong sunlight (open-circuit voltage exceeding nominal rating). This surpasses the CN3065's input limit of 4.4–6V, causing immediate failure.
#### Fix
Added a buck converter to step down the solar panel voltage to ~6V before reaching the CN3065. Use a model rated for at least 1A with 90% efficiency.
#### Result
The setup now handles full sun without damage and provides reliable charging up to 500mA. However, in low light or cloudy conditions, the fixed 6V output reduces trickle charge below effective levels, preventing battery recovery.
#### Status
🔄 Mitigated

---

## 9. CN3791 12V MPPT Charger Mismatch with Low-Voltage Solar Panel
#### Problem
The CN3791 (12V MPPT) charger failed to start when connected to the solar panel, resulting in no charging even under peak sunlight.
#### Cause
The charger requires a minimum 12V input to activate MPPT. The panel's maximum output is 11V, falling short of this threshold despite the 6V label.
#### Fix
Plan to use the CN3791 6V MPPT variant, designed for voltages greater than 6V to match the panel's range. 
#### Comparison of MPPT Charger Options
| Parameter          | CN3791 (12V MPPT) | CN3791 (6V MPPT) |
|--------------------|-------------------|------------------|
| Input Range        | 12–18V            | 6–12V            |
| Low-Light Start    | No                | Yes              |
| Efficiency         | High (when active)| High             |
| Fit for Panel      | No                | Expected Yes     |
| Complexity         | Low               | Low              |
#### Result
The 12V version provided no charging, requiring panel upgrades for compatibility. A matched variant could improve yield by 20–50% over linear chargers.
#### Future
Field-test the 6V MPPT variant, measuring startup voltage and daily output across varying light conditions.
#### Status
🔄 Open

---

## Future Tracking
All future entries will follow this format:  
- **Problem**  
- **Cause**  
- **Fix**  
- **Result**  
- **Status** (with **Future** section if applicable)
  
New verified solutions will be appended as they are implemented and validated in field testing.
