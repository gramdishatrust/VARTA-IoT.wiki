# Cloud and Data Pipeline

The VARTA system relies on a robust telemetry pipeline to transport environmental data from the edge (agricultural fields) to the cloud. The architecture is built around the **MQTT** protocol — chosen for its lightweight overhead and reliability in constrained network environments — and extends into **Firebase** for real-time application access.

## 📡 Data Flow Architecture

```mermaid

%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px'}, 'flowchart': { 'htmlLabels': true, 'curve': 'basis', 'padding': 40, 'nodeSpacing': 80, 'rankSpacing': 120 }}}%%
graph LR
    %% === Edge / Field Layer ===
    subgraph Field["Edge / Field Layer"]
        direction TB
        Sensors["Sensors<br/><small>SHT40 • Soil Moisture<br/>DS18B20 • Light • Rain</small>"]
        MCU["Microcontroller<br/><small>ESP32 / ESP8266<br/>Frugal-IoT Firmware</small>"]
        LoRaNode["LoRa Mesh Node<br/><small>Long-range<br/>low-power</small>"]
        Gateway["WiFi Gateway<br/><small>Internet bridge</small>"]
    end
    
    %% === Transport ===
    subgraph Transport["Transport Layer"]
        Broker["MQTT Broker<br/><small>frugaliot.naturalinnovation.org</small>"]
    end
    
    %% === Integration ===
    subgraph Integration["Integration Layer"]
        Logger["Frugal IoT Logger<br/><small>MQTT → Firebase<br/>Bridge Service</small>"]
    end
    
    %% === Application ===
    subgraph App["Data & Application Layer"]
        direction TB
        DB[(Firebase<br/>Realtime DB)]
        Mobile["Farmer Mobile App<br/><small>Real-time view<br/>+ Push Alerts</small>"]
        AI["AI Advisory Engine<br/><small>Pest • Disease • Irrigation<br/>Yield prediction</small>"]
    end
    
    %% === Connections ===
    Sensors -->|"Raw data"| MCU
    Sensors -->|"Raw data"| LoRaNode
    MCU -->|"WiFi → MQTT"| Broker
    LoRaNode -.->|"LoRa Mesh"| Gateway
    Gateway -->|"WiFi → MQTT"| Broker
    Broker -->|"Subscribe<br/>varta/#"| Logger
    Logger -->|"JSON sync"| DB
    DB <-->|"Real-time"| Mobile
    DB -->|"Historical data"| AI
    AI -->|"Advisories"| DB
    
    %% === Styling ===
    classDef edge fill:#bbdefb,stroke:#1976d2,stroke-width:3px,color:#000
    classDef cloud fill:#ffe082,stroke:#ff8f00,stroke-width:3px,color:#000
    classDef storage fill:#e1bee7,stroke:#7b1fa2,stroke-width:3px,color:#000
    classDef app fill:#c8e6c9,stroke:#388e3c,stroke-width:3px,color:#000
    
    class Sensors,MCU,LoRaNode,Gateway edge
    class Broker cloud
    class Logger,DB storage
    class Mobile,AI app
    
    %% Force wide nodes to prevent text cutoff on GitHub
    style Sensors   min-width:340px
    style MCU       min-width:340px
    style LoRaNode  min-width:340px
    style Gateway   min-width:340px
    style Broker    min-width:360px
    style Logger    min-width:360px
    style DB        min-width:320px
    style Mobile    min-width:340px
    style AI        min-width:360px
```

1. **Acquisition**  
   Sensors (SHT40, Soil Moisture, DS18B20) collect raw environmental data.

2. **Processing**  
   The ESP32 firmware (**Frugal-IoT**) processes readings and formats them for transmission.

3. **Transmission**
   - **WiFi Nodes**: Publish directly to the MQTT broker over the internet.
   - **LoRa Mesh Nodes**: Relay data hop-by-hop to a WiFi-connected gateway, which then bridges the message to the MQTT broker.

4. **Ingestion**  
   The MQTT broker receives the data stream.

5. **Bridging**  
   The **Frugal IoT Logger** subscribes to the broker and forwards data to the Firebase Realtime Database.

6. **Consumption**
   - **Mobile App**: Farmers view live sensor readings.
   - **AI Model**: Historical data is analyzed to generate crop advisories.

## ☁️ MQTT Configuration

The system is pre-configured to communicate with the Frugal-IoT public broker. The firmware overrides the default settings to use the dedicated VARTA organization namespace.

| Setting          | Configuration                        |
|------------------|--------------------------------------|
| Broker Host      | frugaliot.naturalinnovation.org     |
| Port             | 1883 (Default TCP)                   |
| Organization     | varta                                |
| Username         | varta                                |
| Password         | notverysecret                        |

## 🔗 Storage & Integration

### Frugal IoT Logger
- **Role**: Subscribes to the `varta/#` MQTT topics and pushes updates to a Firebase Realtime Database.
- **Benefit**: Decouples low-level embedded communication (MQTT) from high-level application logic (HTTP/REST/WebSockets).

### Firebase Realtime Database
Data is stored in a JSON tree structure, enabling low-latency synchronization with client apps. This serves as the **source of truth** for the application layer.

## 📱 Application & AI Layer

The data stored in Firebase powers two critical components:

1. **Farmer's Companion App**
   - Real-time monitoring of soil moisture, temperature, etc.
   - Instant alerts when soil moisture drops below critical thresholds (e.g., <50%).

2. **AI Advisory Engine**
   - **Input**: Historical environmental data from Firebase.
   - **Output**: Agronomic advisories (e.g., “Irrigation recommended in 24 hours”, “Frost warning”).
   - **Feedback**: Advisories are pushed back to the app for farmer decision-making.

## 🗂️ Topic Namespace & Structure

The Frugal-IoT framework organizes data hierarchically using the pattern:  
`varta/<project>/<device_id>/<topic>`

### Published Topics

| Sub-Topic           | Data Description                        | Unit |
|---------------------|-----------------------------------------|------|
| SHT/temperature     | Ambient Air Temperature                 | °C   |
| SHT/humidity        | Ambient Relative Humidity               | %    |
| soil/value          | Volumetric Water Content (Calibrated)   | %    |
| ds18b20/value       | Soil Temperature                        | °C   |
| system/voltage      | Battery/Supply Voltage                  | V    |

## 🔄 Control Pipeline (Bi-directional)

The pipeline allows commands to be sent from the cloud back to devices.

- **Actuator Topic**: `ledbuiltin/on`
- **Logic**: Used locally by the hysteresis control loop to toggle the built-in LED based on moisture thresholds, but can also be triggered remotely for testing or manual override.

---

