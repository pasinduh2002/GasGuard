# 🔥 GasGuard

<p align="center">
IoT & Machine Learning-Based LPG Monitoring and Safety System
</p>

<p align="center">
Individual Design Project · 2026
</p>

<p align="center">
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white">
<img src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white">
<img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB">
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
</p>

<p align="center">
<img src="assets/gasguard-prototype.jpeg" width="55%">
&nbsp;
<img src="assets/gasguard-mobile-alert.jpeg" width="25%">
</p>

<p align="center">
<b>Smart Monitoring • Early Detection • Safer LPG Usage</b>
</p>

<p align="center">
<a href="https://github.com/Lilendra-Pasindu-Harsha/GasGuard">GitHub</a>
•
<a href="YOUR_DEMO_LINK">🎥 Watch Demo</a>
</p>

---

# 📌 Overview

GasGuard is an IoT-based LPG monitoring and safety system that combines ESP32, embedded sensors, Firebase Cloud, Machine Learning, and a React Native mobile application.

The system continuously monitors gas cylinder weight, detects LPG leaks, automatically closes the gas valve during emergencies, and predicts future refill dates using machine learning.

Leak detection and emergency shutoff continue to work locally even without an Internet connection.

---

# ✨ Project Highlights

- 🔥 Real-time LPG monitoring
- ⚠️ LPG leak detection
- 🔒 Automatic valve shutoff
- 📱 React Native mobile application
- ☁ Firebase cloud synchronization
- 📊 Usage history and analytics
- 🤖 Machine Learning refill prediction
- 🗺 Google Maps delivery support
- 📦 Customer & supplier dashboards

---

# 🏗️ System Architecture

```text
                    +----------------------+
                    |      MQ-5 Sensor     |
                    +----------+-----------+
                               |
                    +----------v-----------+
                    |       ESP32 MCU      |
                    +----------+-----------+
                               |
          +--------------------+--------------------+
          |                                         |
          |                                         |
          v                                         v
  Local Alarm System                      Firebase Cloud
(Buzzer • LCD • LEDs • Servo)                   |
          |                                     |
          +-------------------+-----------------+
                              |
                              v
                  React Native Mobile App
                              |
                              v
             Machine Learning Refill Prediction
```

---

# 🚨 Leak Detection Workflow

```text
Gas Leak Detected
        │
        ▼
Red LED + LCD Warning
        │
        ▼
Buzzer Activated
        │
        ▼
Servo Closes LPG Valve
        │
        ▼
Firebase Upload
        │
        ▼
Mobile Push Notification
```

---

# 🤖 Machine Learning

The machine learning model predicts the estimated number of days remaining before the LPG cylinder requires replacement.

| Item | Result |
|------|---------|
| Model | Multiple Linear Regression |
| Dataset | 180 Samples |
| Cylinder Size | 5 kg |
| Features | 9 |
| Train/Test Split | 80/20 |
| Test R² | 0.9883 |
| MAE | 1.618 Days |
| RMSE | 1.877 Days |
| 5-Fold CV R² | 0.9316 ± 0.1093 |

### Features Used

- LPG Weight
- Daily Usage
- Average Consumption
- Rolling Consumption
- Refill Interval
- Remaining Percentage
- Historical Usage
- Consumption Trend
- Time Since Refill

> Dataset collected from household LPG usage records for research purposes.

---

# 🧰 Technology Stack

## Embedded

- ESP32 DevKit V1
- Arduino IDE
- Embedded C++

## Mobile

- React Native
- JavaScript
- Android
- Google Maps API

## Cloud

- Firebase Authentication
- Firebase Realtime Database
- Firebase Cloud Storage

## Machine Learning

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

---

# 🔌 Hardware

| Component | Connection |
|------------|------------|
| ESP32 DevKit V1 | Main Controller |
| MQ-5 Gas Sensor | GPIO 34 |
| DHT22 | GPIO 27 |
| HX711 | DT 25 / SCK 26 |
| 20kg Load Cell | HX711 |
| LCD I2C | SDA 21 / SCL 22 |
| MG995 Servo | GPIO 13 |
| Buzzer | GPIO 19 |
| Green LED | GPIO 23 |
| Red LED | GPIO 32 |
| LM2596 | Power Regulation |

> Servo motor uses an external regulated power supply with a common ground.

---

# 📂 Repository Structure

```text
GasGuard/
│
├── assets/
├── Database/
├── GasGuard_App/
├── GasGuard_App Apk/
├── GasGuard_Diagnostics_Tools/
├── GasGuard_ML/
├── NewFullcode/
├── Testing_Codes/
├── LICENSE
└── README.md
```

---

# 🚀 Quick Start

## ESP32 Firmware

```bash
Open NewFullcode/
Configure WiFi credentials
Configure Firebase credentials
Upload to ESP32
```

---

## React Native App

```bash
cd GasGuard_App

npm install

npx react-native run-android
```

Configure Firebase and Google Maps API before running.

---

## Machine Learning

```bash
cd GasGuard_ML

pip install numpy pandas scikit-learn matplotlib

python gasguard_model_training.py
```

---

# 📸 Gallery

<p align="center">

<img src="assets/gasguard-prototype.jpeg" width="32%">

<img src="assets/gasguard-mobile-alert.jpeg" width="32%">

<img src="assets/gasguard-exhibition.jpeg" width="32%">

</p>

---

# 📈 Skills Demonstrated

- Embedded Systems
- IoT Development
- ESP32 Programming
- Embedded C++
- Sensor Integration
- Firebase
- React Native
- Machine Learning
- Python
- Data Analytics
- Cloud Integration
- Mobile Development

---

# 🔮 Future Improvements

- Support multiple LPG cylinder sizes
- Larger real-world datasets
- Battery backup
- MQTT support
- OTA firmware updates
- Edge AI anomaly detection
- Valve fault diagnostics
- Improved load cell filtering
- Firebase App Check
- Long-term field testing

---

# 🔐 Security

- Firebase Authentication
- Secure Database Rules
- API Key Restrictions
- Credentials excluded from Git

---

# ⚠️ Safety

GasGuard is a proof-of-concept prototype developed for academic research and demonstration purposes.

It is **not intended to replace certified commercial LPG detectors, certified shutoff valves, or professional safety inspections.**

---

# 👨‍💻 Developer

**WALP Harsha**

Electronic & Telecommunication Engineering Undergraduate

General Sir John Kotelawala Defence University

Sri Lanka 🇱🇰

---

# 📄 License

This project is licensed under the MIT License.

See the LICENSE file for details.

---

<p align="center">

🔥 <b>GasGuard</b><br>

Smart Monitoring • Early Detection • Safer LPG Usage

</p>
