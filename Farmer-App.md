# HimSHIKHAR App

The HimSHIKHAR app serves as the primary user interface for farmers within the VARTA ecosystem. Initially designed as a comprehensive knowledge base for Natural Farming in Himachal Pradesh, it is being upgraded to serve as the dashboard for real-time IoT monitoring and AI-driven advisories.

* **Play Store Link**: [Him SHIKHAR - App on Google Play](https://play.google.com/store/apps/details?id=com.suspnf.him_shikhar&pcampaignid=web_share) 
* **Status**: Active (Knowledge Base) / In-Development (IoT Integration)

## 📱 Current Features (Knowledge Base)

The app currently functions as a digital extension of the Prakritik Kheti Khushhal Kisan Yojana (PK3Y), providing farmers with static and dynamic resources for sustainable agriculture.

### Key Functionalities

1. **Natural Farming Practices**:
   * Detailed guides on preparing bio-inputs like Jeevamrit, Beejamrit, Dashparni Ark and many more.
   * Protocols for insect-pest management using locally sourced botanical solutions.

2. **Crop Calendar**:
   * Dynamic, day-wise schedules for approved crops in Himachal Pradesh.
   * Reminders for sowing, input application, and harvesting based on local climate zones.

3. **Resource Library**:
   * Repository of documents and tutorial videos in English and Hindi.
   * Success stories from other farmers practicing Subhash Palekar Natural Farming (SPNF).

4. **Market Linkage**:
   * Features for Farmer Producer Companies (FPCs) to verify farmers and crops via the CETARA-NF system.

## 🚀 VARTA Integration (New Features)

To support the VARTA project, the app is being updated to communicate with the Firebase Realtime Database, transforming it into a "Digital Twin" of the farmer's field.

### 1. Real-Time Field Dashboard
Farmers will see a live card for each connected sensor node on their farm.

* **Soil Moisture**: Displayed as a percentage (0-100%). 
* **Micro-Climate**: Real-time ambient temperature and humidity readings from the SHT40 sensor.
* **Alerts**: Push notifications when critical thresholds are breached (e.g., "Frost Warning: Temp < 4°C" or "Irrigation Needed: Soil Moisture < 45%").

### 2. AI Agronomist (Chatbot)
The app will feature a chat interface powered by our fine-tuned Gemma 1B model.

* **Context-Aware**: When a farmer asks a question, the app can optionally attach the last 24 hours of sensor data to the prompt.
* **Example Query**: "My soil moisture is 60% but plants look wilted. Why?"
* **Example Response**: "Since the ambient temperature is high (32°C), this might be temporary heat stress rather than dry soil. Mulching can help retain surface moisture..."

## 🛠️ Technical Architecture

The app uses a hybrid data approach:

* **Static Data (Guides/Videos)**: Stored on the device or loaded from a CMS so it works offline in remote areas.
* **Live Data (VARTA)**: Synced in real-time via Firebase when internet connectivity is available.
* **Offline Mode**: If the field lacks internet but the farmer is nearby, the app can potentially sync directly via Bluetooth/local WiFi (planned feature).