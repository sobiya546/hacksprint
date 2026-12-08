# RescueGrid - AI-Driven Disaster Intelligence and Resource Coordination System with ESP32-Based Real-Time Monitoring
## Problem Statement

In flood-prone, fire-prone and landslide-prone areas, warnings often reach people late because disaster data is collected manually or from a few distant weather stations. Once a disaster starts, rescue teams, ambulances, boats and relief supplies are assigned by phone calls and guesswork, so some affected zones receive help twice while others receive none. Village panchayats, local disaster management cells and rescue volunteers have no low-cost way to see what is happening on the ground in real time or to decide where limited resources should go first. This delay costs lives and property.

## Description
RescueGrid is a low-cost disaster monitoring and response coordination system built around ESP32 hardware nodes. Each node is placed in a risk zone (riverbank, hill slope, residential block) and continuously reads environmental sensors for water level, rainfall, temperature, humidity, smoke/gas, flame and ground vibration. The ESP32 sends these readings over Wi-Fi using MQTT to a central server, along with its GPS location.
On the server, an AI model analyses the incoming sensor stream, detects abnormal patterns and classifies every zone as Safe, Warning or Critical. When a zone becomes Critical, the system automatically raises a local alarm on the node (buzzer and LED), sends SMS/Telegram alerts to the officials, and runs a resource allocation algorithm. This algorithm ranks affected zones by severity and population, then suggests which rescue team, ambulance or relief stock should be sent to which zone, based on distance and availability. All of this is shown live on a web dashboard with a map, so the control room can act within minutes.

## Key Features
-ESP32 sensor nodes that measure water level, rainfall, temperature, humidity, smoke/gas, flame and vibration in real time
-GPS-tagged readings so every alert shows the exact location of the affected zone
-AI-based risk classification (Safe / Warning / Critical) with anomaly detection on live sensor data
-On-site alarm using buzzer and LED, which keeps working even if the internet is down
-Automatic SMS and Telegram alerts to officials and registered volunteers when a zone turns Critical
-Resource coordination engine that matches rescue teams, ambulances and relief supplies to zones by severity, distance and availability
-Live dashboard with map markers, sensor graphs and an alert history log
-Offline buffering on the node: readings are stored and uploaded once the connection returns

## Technologies Used
-Embedded: C/C++ (Arduino framework) on ESP32
-Communication: Wi-Fi, MQTT protocol (Mosquitto broker)
-Backend: Python, FastAPI
-AI/ML: scikit-learn (Random Forest classifier, Isolation Forest for anomaly detection), pandas, NumPy
-Database: MongoDB
-Frontend: React, Leaflet.js (maps), Chart.js
-Alerts: Twilio SMS API, Telegram Bot API

## Tools Used
-Arduino IDE / PlatformIO (ESP32 programming)
-Visual Studio Code
-Git and GitHub
-Postman (API testing)
-MQTT Explorer (debugging MQTT messages)
-Jupyter Notebook (model training)
-Fritzing / draw.io (circuit and system diagrams)
-Multimeter and breadboard setup (hardware testing)

## Team Members
| Name       | Roll Number  | Role                                              |
|------------|------------- |---------------------------------------------------|
| OVIYA S    | 7376241CS314 | Team lead, ESP32 firmware and sensor programming  |
| SOBIYA P   | 7376241CS399 | AI model (risk classification, anomaly detection) |
| PARKAVI C  | 7376241CS315 | Hardware circuit design and sensor integration    |
| SARUTHI V  | 7376241CS372 | Backend, MQTT broker and database                 |
| SHIVANI S  | 7376241CS385 | Frontend dashboard and map interface              |
| GAYATHRI A | 7376241CS181 | Alert system, hardware testing and documentation  |

## How to Run
To be added
