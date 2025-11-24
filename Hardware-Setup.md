Hardware design, wiring layout, and power system configuration for the VARTA IoT Node. Integrates sensing, power regulation, and communication for remote agricultural conditions in mountain regions.

## 1. System Overview

Hardware stack:

1. **Power Subsystem** — Solar panel, charge controller, Li-ion battery, voltage regulators.
2. **Processing Core** — ESP32 NodeMCU-32S microcontroller.
3. **Sensor Module** — SHT40, Soil Moisture, DS18B20 temperature sensors.
4. **Communication Interfaces** — Wi-Fi (built-in).

Assembled on weather-protected board in IP65 enclosure.

## 2. Hardware Block Diagram

```mermaid
graph TD
       SP["☼ Solar Panel<br/>(5V 6W)"]
       CHG["CN3065<br/>Charger"]
       BAT["Li-ion Battery<br/>(3.7V 10000mAh)"]
       BOOST["DC-DC Boost<br/>(0.9-5V → 5V 600mA)"]
       ESP["ESP32 NodeMCU-32S<br/>VIN: 5V<br/>GND: Common"]
       SHT["SHT40 Temp/Hum<br/>SDA: GPIO 21<br/>SCL: GPIO 22<br/>VCC: 3.3V<br/>GND: Common"]
       SOIL["Soil Moisture<br/>(Capacitive)<br/>OUT: GPIO 32<br/>VCC: 3.3V<br/>GND: Common"]
       DS18["DS18B20 Soil Temp<br/>Data: GPIO 5 (OneWire)<br/>VCC: 3.3V/5V<br/>GND: Common<br/>Pull-up: 4.7kΩ"]
       SP --> CHG
       CHG -->|Charging| BAT
       BAT -->|3.0 to 4.2V| CHG
       CHG -->|~4.5V| BOOST
       BOOST -->|5V| ESP
       ESP --> SHT
       ESP --> SOIL
       ESP --> DS18
       subgraph Power["Power Subsystem"]
           SP
           CHG
           BAT
           BOOST
       end
       subgraph Core["Processing & Sensing"]
           ESP
           SHT
           SOIL
           DS18
       end
```

## 3. Circuit Diagram

![diagram](https://raw.githubusercontent.com/Tarun455/IoT-GDT/fdbe21a6d02bd1b1ef213f42686675bdf2f0059b/assets/circuit_diagram.svg)


## 4. Power System

### Components

| Component          | Model                  | Function                  |
|--------------------|------------------------|---------------------------|
| Solar Panel        | 5V / 6W Polycrystalline| Primary energy source     |
| Battery            | 3.7V 10000 mAh Li-ion | Energy storage            |
| Charge Controller  | BQ24074                | Battery charging/protection|
| Boost Converter    | DC-DC Boost            | Converts 3.7V → 5V for ESP32|

### Configuration

- Solar panel to BQ24074 input.
- Battery to BQ24074 battery terminals.
- BQ24074 output to boost converter input.
- Boost converter output fixed to 5.0 V.
- 5V line to ESP32 VIN.
- Common ground for all modules.

## 5. ESP32 Pin Configuration

These pins are specific to the NodeMCU board.

| Component          | Pin                              |
|--------------------|----------------------------------|
| Soil Moisture      | GPIO 32                          |
| DS18B20            | GPIO 5                           |
| SHT40              | I2C (SDA → GPIO 21, SCL → GPIO 22)|

All grounds (ESP32, sensors, power) connected together.

## 6. Sensors

### SHT40
Measures ambient temperature/humidity.  
Interface: I2C (3.3V logic).  
Connect to ESP32 GPIO 21 (SDA), GPIO 22 (SCL).  
Add 4.7 kΩ pull-up resistors if not onboard.

### Soil Moisture (Capacitive)
Output: Analog voltage (0–3V).  
Connect VCC → 3.3V, GND → GND, OUT → GPIO 32.  
Avoid resistive sensors (corrode quickly).

### DS18B20 (Soil Temperature)
Interface: OneWire (GPIO 5).  
Power: 3.3V or 5V.  
Add 4.7 kΩ pull-up between data and VCC if not onboard.

## 7. Future Hardware Enhancements

| Feature                  | Purpose                          | Status      |
|--------------------------|----------------------------------|-------------|
| LoRa module              | Long-range communication         | Planned     |
| GSM module               | Cellular backup connectivity     | Planned     |

## 8. Verification Checklist

| Test                          | Expected Result |
|-------------------------------|-----------------|
| Power from solar to ESP32 stable | ✅             |
| Sensor readings accurate      | ✅             |
| Deep sleep wake cycle works   | 🟡 under test  |
| Wi-Fi connection auto-reconnect| ✅            |
| Battery charges/discharges correctly | ✅        |

## 8. Purchased Materials Links

[Google Sheet Inventory](https://gramdisha.org/iot-agritech-smallholders/#:~:text=The%20first%20step)