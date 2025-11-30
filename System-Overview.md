## 🎯 Objective
The primary objective is to provide a low-cost, robust, and energy-efficient monitoring solution that delivers actionable insights.          
By continuously tracking critical parameters—specifically soil moisture, soil temperature, and ambient microclimate—VARTA empowers farmers to:
- Optimize irrigation schedules (reducing water usage).
- Prevent crop stress due to temperature extremes or drought.
- Make data-driven decisions to improve crop yield and quality.


## 🏗️ Architecture
```mermaid
   graph LR
    subgraph Power["⚡ Power System"]
        direction TB
        SolarPanel["Solar Panel<br/>(5W, 5V)"]
        Battery["Battery<br/>(3.7V 10000mAh)"]
        PowerAdapter["Power Adapter"]
        
        SolarPanel --> Battery
        PowerAdapter --> Battery
    end

    subgraph Edge["📟 Edge Device - ESP32"]
        direction TB
        ESP32["ESP32<br/>Controller"]
        SHT40["SHT40<br/>(Temp & Humidity)"]
        SoilTemp["Soil Temp<br/>Sensor"]
        SoilMoisture["Soil Moisture<br/>Sensor"]
        
        ESP32 --> SHT40
        ESP32 --> SoilTemp
        ESP32 --> SoilMoisture
    end

    subgraph Gateway["🔌 Power Management"]
        direction TB
        WakeUp["Wake Up"]
        ReadSensors["Read Sensors"]
        SendData["Send Data"]
        DeepSleep["Deep Sleep<br/>(15-30 min)"]
        
        WakeUp --> ReadSensors
        ReadSensors --> SendData
        SendData --> DeepSleep
        DeepSleep -.-> WakeUp
    end

    subgraph Connectivity["🌐 Network"]
        direction TB
        LoraMesh["LoRa Mesh<br/>(Optional)"]
        WiFi["WiFi"]
        
        LoraMesh --> WiFi
    end

    subgraph Cloud["☁️ Cloud Services"]
        direction TB
        MQTTBroker["MQTT<br/>Broker"]
        DataLogger["Data<br/>Logger"]
        Firebase["Firebase<br/>DB"]
        CSVFiles["CSV<br/>Files"]
        GoogleSheets["Google<br/>Sheets"]
        HTTPServer["HTTP<br/>Server"]
        
        MQTTBroker --> DataLogger
        DataLogger --> Firebase
        DataLogger --> CSVFiles
        DataLogger --> GoogleSheets
        CSVFiles --> HTTPServer
    end

    subgraph AIAdvisory["🤖 AI Advisory"]
        direction TB
        ProactiveMonitor["Proactive<br/>Monitor"]
        EnvAnalysis["Environmental<br/>Analysis"]
        LLMModel["LLM/SLM<br/>Model"]
        ReactiveAdvisor["Reactive<br/>Advisor<br/>(Farmer Queries)"]
        
        ProactiveMonitor --> EnvAnalysis
        EnvAnalysis --> LLMModel
        LLMModel --> ProactiveMonitor
        LLMModel --> ReactiveAdvisor
    end

    subgraph UserInterface["👤 User Interface"]
        direction TB
        
        subgraph FrugalDashboard["Option B: Frugal IoT"]
            direction TB
            WebDashB["Frugal IoT<br/>Web Dashboard"]
            DirectMQTT["MQTT<br/>Feed"]
            DirectHTTP["HTTP/CSV<br/>Access"]
            
            WebDashB --> DirectMQTT
            WebDashB --> DirectHTTP
        end
        
        subgraph GDTDashboard["Option A: GDT"]
            direction TB
            WebDashA["Web Dashboard<br/>(Desktop/Mobile)"]
            RealTimeAlerts["Real-time<br/>Alerts"]
            AIRecommendations["AI<br/>Recommendations"]
            FarmerQueries["Farmer<br/>Queries"]
            
            WebDashA --> RealTimeAlerts
            WebDashA --> AIRecommendations
            WebDashA --> FarmerQueries
        end
    end

    %% Main horizontal flow
    Battery -.Power.-> ESP32
    ESP32 --> Gateway
    Gateway --> Connectivity
    
    %% Specific connections
    WiFi --> MQTTBroker
    Firebase --> ProactiveMonitor
    
    %% Option A connections
    Firebase --> GDTDashboard
    ReactiveAdvisor --> GDTDashboard
    
    %% Option B connections
    MQTTBroker -.Alternative.-> FrugalDashboard
    HTTPServer -.Alternative.-> FrugalDashboard
    ReactiveAdvisor -.Alternative.-> FrugalDashboard

    %% Styling
    classDef powerStyle fill:#fff9e6,stroke:#f4a300,stroke-width:3px,color:#000
    classDef edgeStyle fill:#e6f3ff,stroke:#0066cc,stroke-width:3px,color:#000
    classDef connectStyle fill:#f0e6ff,stroke:#8b5cf6,stroke-width:3px,color:#000
    classDef cloudStyle fill:#e6ffe6,stroke:#00cc66,stroke-width:3px,color:#000
    classDef aiStyle fill:#ffe6f0,stroke:#ff1493,stroke-width:3px,color:#000
    classDef userStyle fill:#e6f9ff,stroke:#00a3cc,stroke-width:3px,color:#000
    classDef gatewayStyle fill:#fff0e6,stroke:#ff6b35,stroke-width:3px,color:#000
    
    class Power,SolarPanel,Battery,PowerAdapter powerStyle
    class Edge,ESP32,SHT40,SoilTemp,SoilMoisture edgeStyle
    class Connectivity,WiFi,LoraMesh connectStyle
    class Cloud,MQTTBroker,DataLogger,Firebase,HTTPServer,CSVFiles,GoogleSheets cloudStyle
    class AIAdvisory,ProactiveMonitor,EnvAnalysis,LLMModel,ReactiveAdvisor aiStyle
    class UserInterface,GDTDashboard,FrugalDashboard,WebDashA,WebDashB,RealTimeAlerts,AIRecommendations,FarmerQueries,DirectMQTT,DirectHTTP userStyle
    class Gateway,WakeUp,ReadSensors,SendData,DeepSleep gatewayStyle
```

**Key Layers**
1. **Edge (ESP32 Node)**
   - Reads sensors: SHT40 (Temp/Humidity), Soil Moisture, Soil Temperature.
   - Uses deep sleep for low power.

2. **Communication**
   - MQTT over Wi-Fi for local broker or Firebase for cloud storage.

3. **Cloud + AI**
   - Central data store for all farms.
   - ML models generate irrigation and disease alerts.
   - Farm-specific data views and summaries.

4. **User Interface**
   - Android app in vernacular language.
   - Displays sensor data, insights, and advisories.

## 🌐 Multi-Farm Architecture
Each farm will have an independent ESP32 node with a unique device ID.  
Data is tagged and routed to individual farm dashboards.
