# System Overview

## Objective
Enable farmers to monitor soil, weather, and crop conditions in real time and receive AI-assisted recommendations for irrigation and fertilization.

## Architecture
![Architecture Diagram](https://github.com/oz/varta/wiki/images/architecture.png)

**Key Layers**
1. **Edge (ESP32 Node)**
   - Reads sensors: SHT30 (Temp/Humidity), Soil Moisture, Soil Temperature.
   - Uses deep sleep for low power.

2. **Communication**
   - MQTT over Wi-Fi for local broker or Firebase for cloud storage.
   - Telegram Bot for manual control and notifications.

3. **Cloud + AI**
   - Central data store for all farms.
   - ML models generate irrigation and disease alerts.
   - Farm-specific data views and summaries.

4. **User Interface**
   - Android app in vernacular language.
   - Displays sensor data, insights, and advisories.

## Multi-Farm Architecture
Each farm has an independent ESP32 node with a unique device ID.  
Data is tagged and routed to individual farm dashboards.
