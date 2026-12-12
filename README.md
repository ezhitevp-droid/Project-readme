# 🔐 Secure IoT Device Using ESP32 and MQTT TLS

## 📌 Project Overview

This project demonstrates a secure IoT communication system using an ESP32, DHT22 temperature and humidity sensor, and HiveMQ Cloud MQTT broker.

The ESP32 collects environmental data and publishes it to the MQTT broker through an encrypted TLS connection. The project also demonstrates secure credential management and protection of sensitive information in GitHub repositories.

## 🎯 Objectives

- Establish Wi-Fi connectivity using ESP32.
- Read temperature and humidity using DHT22.
- Implement MQTT communication over TLS.
- Authenticate using unique MQTT credentials.
- Verify the broker's trusted CA certificate.
- Protect passwords and sensitive information from public repositories.

## 🧰 Components Required

| Component | Quantity |
|---|---:|
| ESP32 DevKit V1 | 1 |
| DHT22 Sensor | 1 |
| Jumper Wires | 3 |
| Wokwi Simulator | 1 |

## 🔌 Circuit Diagram

### ESP32 and DHT22 Connections

| DHT22 Pin | ESP32 Pin |
|---|---|
| VCC | 3V3 |
| GND | GND |
| DATA | GPIO 15 |

**Circuit working:**

The DHT22 measures temperature and humidity and sends the readings to the ESP32 through its digital data pin.

The ESP32 processes these readings and securely transmits them to HiveMQ Cloud using MQTT over TLS.

## 🖥️ Software Requirements

- Arduino IDE
- Wokwi Simulator
- HiveMQ Cloud Account
- PubSubClient Library
- DHT Sensor Library
- Adafruit Unified Sensor Library

## ⚙️ Project Setup

### Step 1: Create Wokwi Project

1. Open https://wokwi.com
2. Create a new ESP32 project.
3. Add the DHT22 sensor.
4. Connect the components according to the wiring table.

### Step 2: Install Libraries

Add the following libraries in `libraries.txt`:

```text
PubSubClient
DHT sensor library
Adafruit Unified Sensor
```

### Step 3: Configure HiveMQ Cloud

1. Create a HiveMQ Cloud account.
2. Create a free MQTT cluster.
3. Generate unique MQTT credentials.
4. Obtain the broker hostname.
5. Configure MQTT over TLS using port 8883.

### Step 4: Configure Credentials

Create a separate `secrets.h` file containing:

- Wi-Fi credentials
- MQTT broker hostname
- MQTT username
- MQTT password

Use dummy credentials in publicly shared simulation projects.

### Step 5: Run the Project

1. Upload the Arduino code.
2. Verify the trusted CA certificate.
3. Start the simulation.
4. Open the Serial Monitor.
5. Observe secure MQTT connection status and sensor readings.

## 🔐 Security Features

| Security Feature | Implementation |
|---|---|
| Data Encryption | MQTT over TLS |
| Authentication | Unique MQTT credentials |
| Certificate Validation | Trusted Root CA |
| Secret Protection | Separate credentials file |
| Repository Security | `.gitignore` |

## 📡 MQTT Configuration

| Parameter | Value |
|---|---|
| Protocol | MQTT over TLS |
| Port | 8883 |
| Broker | HiveMQ Cloud |
| Topic | `vp/secure/sensor` |
| Data Format | JSON |
| Publishing Interval | 5 seconds |

Example sensor message:

```json
{
  "temperature": 28.5,
  "humidity": 65.0
}
```

## 📷 Project Photos and Screenshots

Add your actual Wokwi screenshots in this section.

Suggested images:

1. Complete ESP32 and DHT22 circuit.
2. Wokwi simulation running.
3. Serial Monitor showing Wi-Fi connection.
4. MQTT TLS connection success.
5. Sensor readings published to HiveMQ Cloud.

Example Markdown:

```markdown
![Circuit Diagram](images/circuit.png)

![Wokwi Simulation](images/simulation.png)

![Serial Monitor](images/serial-monitor.png)
```

## 📁 Project Folder Structure

```text
Secure-IoT-Device/
│
├── sketch.ino
├── diagram.json
├── libraries.txt
├── secrets.h
├── .gitignore
│
├── images/
│   ├── circuit.png
│   ├── simulation.png
│   └── serial-monitor.png
│
└── README.md
```

## 🚀 Applications

- Secure smart home monitoring
- Industrial IoT systems
- Environmental monitoring
- Smart agriculture
- Connected embedded devices

## 📚 Learning Outcomes

- ESP32 Wi-Fi configuration
- DHT22 sensor interfacing
- MQTT protocol implementation
- TLS encryption and certificate verification
- Secure credential management
- GitHub repository security

## 🏁 Conclusion

This project demonstrates how to develop a more secure IoT communication system using ESP32 and MQTT TLS.

It highlights the importance of encryption, authentication, certificate verification, and protecting sensitive credentials when developing real-world IoT applications.

---

**Technologies:** ESP32 | Arduino C++ | MQTT | TLS | HiveMQ Cloud | Wokwi

**Domain:** Electronics and Communication Engineering (ECE) | Embedded Systems | IoT Cybersecurity
