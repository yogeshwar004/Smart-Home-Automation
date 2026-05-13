# Home Automation System using Sensors, Arduino, MQTT, and Node.js

## Overview

This project is a home automation demo that reads temperature, humidity, and motion sensors using an ESP32/Arduino sketch (`semi.ino`) and sends updates over MQTT to a Node.js server (`node.js`). The Node.js app subscribes to MQTT sensor topics and exposes a small API for device control.

## What You Need to Update

### 1. Wi-Fi Credentials in `semi.ino`
Open `semi.ino` and update these values:

```cpp
const char* ssid = "WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

Replace with your Wi-Fi network name and password.

### 2. MQTT Broker Settings in `semi.ino`
Update your MQTT broker details here:

```cpp
const char* mqtt_server = "MQTT_BROKER_ADDRESS";
const int mqttPort = 1883;
const char* mqttuser = "MQTT_USERNAME";
const char* mqttpassword = "MQTT_PASSWORD";
```

Use the address of your MQTT broker, standard port `1883`, and any valid username/password credentials.

### 3. MQTT Credentials in `node.js`
Open `node.js` and update the broker settings:

```js
For Example:
const mqttBroker = 'mqtt://mqtt.mqtt_address_provider.com';
const mqttUser = 'mqtt_user';
const mqttPassword = 'mqtt_password';
```

Replace these values with your own MQTT broker URL, username, and password.

### 4. MQTT Topics
The ESP32 publishes to these topics in `semi.ino`:

- `ctrlFreaks/LED` for LED control
- `ctrlFreaks/Sensors/Proximity` for motion detection
- `ctrl/Sensor/Temperature` for temperature
- `ctrl/Sensor/Humidity` for humidity

The Node.js app subscribes to the same topics. If you change one side, update the other to match.

## Setup Guide

### 1. Install Arduino Libraries
Make sure the following Arduino libraries are installed in the Arduino IDE:

- `WiFi.h` (ESP32 built-in)
- `PubSubClient` for MQTT
- `DHT` for the DHT11 sensor

### 2. Upload `semi.ino`

1. Open `semi.ino` in the Arduino IDE.
2. Select the correct board (e.g. ESP32 board) and port.
3. Build and upload the sketch.
4. Open the Serial Monitor to verify Wi-Fi connection and MQTT broker connection.

### 3. Install Node.js Dependencies

Run this command in the project folder:

```bash
npm install express mqtt body-parser cors
```

> If you have not installed Node.js, download it from https://nodejs.org/ and install it first.

### 4. Run the Node.js Server

From the project root directory:

```bash
node node.js
```

The server listens on port `3000` and prints the local IP address at startup.

### 5. Verify the System

- Confirm the ESP32 connects to Wi-Fi and the MQTT broker.
- Confirm the Node.js app connects to the same MQTT broker.
- Use serial console logs or MQTT client tools to verify messages on the configured topics.

## Optional: Local Web Interface
If you want a local web interface, place static files in a `public` folder next to `node.js`. The server currently serves files from `./public`.

Example folder layout:

```
Home_Automation_System-main/
  node.js
  public/
    index.html
    styles.css
    app.js
```

## Helpful Notes

- If your MQTT broker is on the same Raspberry Pi, use `mqtt://localhost` or `mqtt://127.0.0.1` in `node.js`.
- If the ESP32 cannot connect to Wi-Fi, verify the SSID and password exactly.
- If the Node.js app cannot connect to MQTT, verify the broker URL format and credentials.
- Keep topics consistent between `semi.ino` and `node.js`.

## Quick Start Summary

1. Update Wi-Fi and MQTT details in `semi.ino`.
2. Update MQTT credentials in `node.js`.
3. Upload `semi.ino` to your ESP32.
4. Run `npm install`.
5. Start the server with `node node.js`.

## Contact

If you need help, update the placeholders above with your own contact details.
