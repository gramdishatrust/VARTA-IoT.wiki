Hardware design, wiring layout, and power system configuration for the VARTA IoT Node. Integrates sensing, power regulation, and communication for remote agricultural conditions in mountain regions.

## 🔭 System Overview

**Hardware Stack:**

1. **Power Subsystem** — Solar panel, CN3065 charge controller, Li-ion battery, voltage divider, boost converter.
2. **Processing Core** — ESP32 NodeMCU-32S microcontroller.
3. **Sensor Module** — SHT40, Soil Moisture, DS18B20 temperature sensors.
4. **Communication Interfaces** — Wi-Fi (built-in).

Assembled on a weather-protected board in an IP65 enclosure.

## 📐 Hardware Block Diagram

```mermaid
graph TD
    %% Power Subsystem
    subgraph Power ["🔋 Power Subsystem"]
        direction TB
        SP("Solar Panel") --> CHG("CN3065 Charger")
        CHG <--> BAT["Li-ion Battery"]
        BAT --> DIV("Voltage Divider")
        CHG --> BOOST("5V Boost Converter")
    end

    %% Processing & Sensing
    subgraph Core ["🧠 Processing & Sensing"]
        direction TB
        BOOST -->|5V| ESP("ESP32 NodeMCU")
        DIV -.->|Analog| ESP
        ESP -.->|I2C| SHT("SHT40 Air")
        ESP -.->|Analog| SOIL("Soil Moisture")
        ESP -.->|OneWire| DS18("DS18B20 Soil")
    end
    
    %% Styling - High Contrast & Sizing
    classDef defaultNode fill:#fff,stroke:#333,stroke-width:1px,color:#000;
    classDef batteryNode fill:#a3d977,stroke:#333,stroke-width:1px,color:#000;
    classDef mcuNode fill:#60a5fa,stroke:#333,stroke-width:1px,color:#000;

    %% Apply classes
    class SP,CHG,BOOST,SHT,SOIL,DS18,DIV defaultNode;
    class BAT batteryNode;
    class ESP mcuNode;
```

## 🔌 Circuit Diagram

![circuit_diagram](https://github.com/user-attachments/assets/296aa1d9-5caf-42eb-99fe-847b7b38a0d4)


## 🔋 Power System

### Components

| Component          | Model                          | Function                          |
|--------------------|--------------------------------|-----------------------------------|
| Solar Panel       | 5V / 6W Polycrystalline       | Primary energy source             |
| Battery           | 3.7V 10000 mAh Li-ion         | Energy storage                    |
| Charge Controller | CN3065                        | Battery charging/protection       |
| Boost Converter   | DC-DC Boost                   | Converts 3.7V → 5V for ESP32      |
| Voltage Monitor   | Resistor Divider              | Scales battery voltage for ESP32  |

### Configuration

* **Solar:** Panel connects to CN3065 inputs.
* **Charging:** Battery connects to CN3065 battery terminals.
* **System Power:** CN3065 output connects to Boost Converter input.
* **Logic Power:** Boost converter output (5.0V) connects to ESP32 VIN.
* **Monitoring:** Voltage Divider taps into the main battery line before the Boost Converter.
* **Grounding:** Common ground for all modules.

As you wire this up, how do you envision testing the power flow step-by-step to ensure reliability in variable mountain weather?

## 📌 ESP32 Pin Configuration

These pins are specific to the NodeMCU board.

| Component         | Pin                  | Notes                              |
|-------------------|----------------------|------------------------------------|
| Soil Moisture    | GPIO 34             | Analog Input Only (ADC1)           |
| Battery Voltage  | GPIO 32             | Analog Input (ADC1) via Divider    |
| DS18B20          | GPIO 5              | OneWire Data                       |
| SHT40            | I2C (SDA → GPIO 21, SCL → GPIO 22) | 3.3V Logic                         |

All grounds (ESP32, sensors, power) connected together.

## 📡 Sensors & Monitors

### SHT40 (Air)
- Measures ambient temperature/humidity.
- Interface: I2C (3.3V logic).
- Connect to ESP32 GPIO 21 (SDA), GPIO 22 (SCL).

### Soil Moisture (Capacitive)
- Output: Analog voltage.
- Connect VCC → 3.3V, GND → GND, OUT → GPIO 34.
- Note: GPIO 34 is an input-only pin, ideal for analog sensors.

### DS18B20 (Soil Temperature)
- Interface: OneWire.
- Connect Data → GPIO 5.
- Power: 3.3V or 5V.
- Add 4.7 kΩ pull-up resistor between Data and VCC.

### Battery Voltage Divider
- Method: Resistor Divider (1/2 Ratio).
- R1: 100 kΩ (From Bat+)
- R2: 100 kΩ (To GND)
- Output: Midpoint connects to GPIO 32.
- Calculation: Battery Voltage = Read Voltage × 2.

Reflecting on sensor integration, which calibration technique could you experiment with to minimize environmental noise in soil readings?

## 🚀 Future Hardware Enhancements

| Feature       | Purpose                        | Status  |
|---------------|--------------------------------|---------|
| LoRa module  | Long-range communication       | Planned |
| GSM module   | Cellular backup connectivity   | Planned |


## 🛒 Purchased Materials Links

[Inventory](https://gramdisha.org/iot-agritech-smallholders/#:~:text=The%20first%20step)


