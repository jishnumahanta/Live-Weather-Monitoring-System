# Live Weather Monitoring System

Real-time environmental monitoring platform combining local sensor data with external API intelligence using a modular IoT architecture.

---

## Project Overview

**Role:** IoT Engineer  
**Microcontrollers:** ESP32, NodeMCU  
**Sensors:** BME280 (Temperature, Humidity, Pressure)  
**External Data Source:** OpenWeatherMap API  
**Language:** C / C++

This system bridges the gap between hyper-local environmental sensing and global weather intelligence by fusing real-time sensor data with API-based forecasts.

---

## Problem Statement

Local weather stations provide accurate hyper-local readings but lack predictive or regional context.

Weather APIs provide broad atmospheric insights but may not reflect microclimate conditions.

Relying on either independently results in incomplete or inconsistent environmental reporting.

---

## Solution Architecture

Designed a hybrid weather monitoring station that:

- Collects real-time local environmental data
- Fetches remote weather data via API
- Calibrates and compares datasets
- Displays synchronized results on a real-time interface
- Supports modular sensor expansion

---

## Technical Approach

### 1. Local Data Acquisition

- Integrated BME280 sensor for:
  - Temperature
  - Humidity
  - Barometric Pressure
- Implemented I2C communication protocol
- Applied sampling rate optimization for stable readings

### 2. API Data Integration

- Connected to OpenWeatherMap API
- Parsed JSON weather responses
- Extracted temperature, humidity, pressure & forecast data

### 3. Sensor Fusion Logic

Implemented a lightweight calibration algorithm that:

- Compares local readings with API values
- Identifies deviation thresholds
- Flags inconsistencies
- Prioritizes hyper-local readings when significant variance exists

### 4. Modular System Design

- Designed firmware to allow easy addition of sensors
- Abstracted sensor handlers for scalability
- Ensured low memory footprint for embedded reliability

---

## System Flow

```
[BME280 Sensor]          [OpenWeatherMap API]
        ↓                         ↓
   Local Data Read        Remote Data Fetch
        ↓                         ↓
           Sensor Fusion & Calibration Engine
                         ↓
                Display / Dashboard Output
```

---

## Key Achievements

- Accurate real-time temperature, humidity, and pressure monitoring
- Combined hyper-local sensor data with cloud-based API data
- Built scalable architecture for additional air-quality or light sensors
- Ensured stable Wi-Fi connectivity with ESP32 & NodeMCU

---

## Repository Structure

```
live-weather-monitoring/
│
├── firmware/
│   ├── main.cpp
│   ├── sensor_manager.cpp
│   ├── api_client.cpp
│   ├── fusion_engine.cpp
│   └── config.h
│
├── hardware/
│   ├── wiring_diagram.png
│   └── component_list.md
│
├── docs/
│   └── system_design.md
│
└── README.md
```

---

## Potential Enhancements

- Air quality monitoring (MQ135)
- Light intensity sensor integration
- Historical trend visualization dashboard
- Edge-based predictive analytics
- Battery-backed outdoor deployment model

---

## Author

Jishnu Mahanta  
Full-stack & IoT Engineer  
Building intelligent systems & calm UX.

---

## License

MIT License 
