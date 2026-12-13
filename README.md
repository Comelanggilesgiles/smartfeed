<p align="center">
  <img src="assets/images/logo.png" alt="SmartFeed logo" width="160">
</p>

<h1 align="center">SmartFeed</h1>

<p align="center"><b>Feed your chickens on time, from anywhere: a phone app plus an ESP32 feeder that does the work.</b></p>

<p align="center">
  Flutter &middot; Firebase &middot; ESP32 (Arduino) &middot; Capstone Project
</p>

---

## About

**SmartFeed: A Mobile-Based Automated Feeding, Watering, and Inventory System with IoT Arduino Sensors for Choubert Poultry Farm**
(Brgy. Santol, San Miguel, Leyte). ITP 414L Capstone Project, Asian Development Foundation College.

On a small poultry farm, the owner and caretakers feed by hand, guess the amounts, and only find out that the
water or feed is low when they walk to the coop. SmartFeed fixes that with two parts that work together:

1. **A mobile app (Flutter).** The farm owner sets up layer zones, chickens, and feeding schedules. The app works out
   how much feed each group needs from the chickens' age. Caretakers get their own login and only see the zones
   they look after.
2. **A smart feeder (ESP32 + Arduino code).** It reads the schedule from Firebase, opens the feed gate at the right
   time for the right amount, measures the food and water levels with ultrasonic sensors, and sends the results
   back to the app. If the internet goes down, it keeps feeding on its saved schedule and uploads the logs later.

## Screenshots

Real screens from the app, running in demo mode with sample data from Choubert Poultry Farm.

| Splash | Welcome | Notifications | Login |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/01_splash.png" width="190"> | <img src="docs/screenshots/02_onboarding.png" width="190"> | <img src="docs/screenshots/03_notifications.png" width="190"> | <img src="docs/screenshots/04_login.png" width="190"> |

| Owner Dashboard | Feeding Schedule | Layer Zones | Inventory |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/05_dashboard.png" width="190"> | <img src="docs/screenshots/06_feeding.png" width="190"> | <img src="docs/screenshots/07_farm.png" width="190"> | <img src="docs/screenshots/08_inventory.png" width="190"> |

## Key Features

**Mobile app**
- **Two roles.** The Farm Owner has full access. Caretakers join with a QR code or invite and only see their assigned layer zones.
- **Age-based feeding.** The chickens' age counts up by itself each day, and a 6-stage feed chart (Chick Starter to Layer Mash 2) sets the grams per chicken.
- **Repeating schedules.** Feed every day, on chosen weekdays, or on one date. **Feed Now** sends a feeding right away.
- **Live food and water levels** from the feeder's sensors, with low-level alerts.
- **Inventory.** Tracks feed in each hopper and in storage, with a history of who added food and when.
- **Logs and reports.** Every feeding is logged. Export farm records to **Excel (.xlsx)** or **CSV**.
- **Notifications.** Phone pop-ups, feeding reminders, and push notifications even when the app is closed.
- **Works offline.** Changes are saved on the phone and sync when the internet is back.
- **Demo mode.** Runs with sample farm data and a simulated feeder, with no Firebase setup needed.

**Feeder (ESP32)**
- Feeds on schedule by opening a linear-actuator gate for a set time, based on the chickens' age.
- Food and water level checks with two HC-SR04 ultrasonic sensors.
- Wi-Fi setup from a phone (hotspot `SmartFeed-Setup`), with no password written in the code.
- Offline schedule runner plus a backup local web page at `http://smartfeed.local`.

## Tech Stack

| Part | Technology |
|---|---|
| Mobile app | **Flutter** (Dart 3.5+), Material Design, Nunito font |
| Login | **Firebase Authentication** (email/password and Google Sign-In) |
| Database | **Firebase Realtime Database** (live sync between phones and the feeder) |
| Server tasks | **Firebase Cloud Functions** (Node.js): push notifications and a nightly schedule job |
| Push notifications | Firebase Cloud Messaging and `flutter_local_notifications` |
| Other app packages | `geolocator`, `geocoding`, `excel`, `share_plus`, `image_picker`, `qr_flutter`, `mobile_scanner`, `shared_preferences` |
| Microcontroller | **ESP32 DevKit 30-pin** (ESP32-WROOM-32), Arduino framework |
| Firmware libraries | `WiFiManager`, `ArduinoJson 7`, `LittleFS`, `HTTPClient`, `WebServer`, `ESPmDNS` |
| Firmware tools | Arduino IDE or PlatformIO (VS Code) |

## Quick Start (about 5 minutes, demo mode)

> **Source code:** this public page shows the project description only. The full source code (app, firmware, and Cloud Functions) is kept in a private repository. The steps below are for anyone who has been given access.

Demo mode runs the whole app with sample data. You do **not** need Firebase or the feeder.

**What you need**
- [Flutter SDK](https://docs.flutter.dev/get-started/install) **3.32 or newer**
- An Android phone with USB debugging on, **or** an Android emulator (from Android Studio), **or** Google Chrome

**Steps**

```bash
# 1. Download the project
git clone https://github.com/Comelanggilesgiles/SmartFeed-App.git
cd SmartFeed-App

# 2. Check that Flutter is ready
flutter doctor

# 3. Get the packages
flutter pub get

# 4. Run the app (pick your phone, emulator, or Chrome when asked)
flutter run
```

**Demo logins** (any password works):

| Email | Role |
|---|---|
| `giles@choubertfarm.ph` | Farm Owner (full access) |
| `jessie@choubertfarm.ph` | Caretaker (Layers 1-2) |
| `von@choubertfarm.ph` | Caretaker (Layers 3-4) |

## Usage

1. Open the app, go through the welcome screens, and allow notifications.
2. Log in as the **Farm Owner**.
3. **Farm tab:** add a layer zone and set the number of chickens and their age.
4. **Feeding:** make a schedule (every day, chosen weekdays, or one date), or tap **Feed Now**.
5. **Home dashboard:** check food and water levels, feeder status, and the next feeding.
6. **Profile > Caretakers:** add a caretaker and give them a layer zone.
7. **Reports:** export your farm records to Excel or CSV.

## Use Your Own Firebase (optional)

The app switches from demo mode to real data when it finds a Firebase config file.

1. Create a project in the [Firebase console](https://console.firebase.google.com/).
2. Add an **Android app** with package name `ph.choubert.smartfeed`.
3. Turn on **Authentication** (Email/Password and Google) and **Realtime Database**.
4. Download `google-services.json` and put it here: `assets/firebase/google-services.json`
5. Paste the rules from `firebase/database.rules.json` into Realtime Database > Rules and press **Publish**.
6. Stop the app and run `flutter run` again.

`google-services.json` is in `.gitignore`, so your keys are never uploaded to GitHub.
For the full setup (SHA-1, Google sign-in, Cloud Functions), see `docs/FULL_GUIDE.md`.

## The Arduino Feeder (Hardware)

### Hardware Prototype (Demonstration Only)

The hardware is a **small prototype built for the capstone demonstration**. It proves that the full system works:
the app sends a schedule, the ESP32 opens the feed gate, and the sensors report the food and water levels back to the phone.

**1. Prototype design.** The plan we drew before building: hopper on a wooden stand, orange PVC feed tube, actuator gate, wooden trough, and the electronics box.

<p align="center">
  <img src="docs/screenshots/09_prototype_design.jpg" alt="SmartFeed prototype design" width="720">
</p>

**2. Actual build.** The real feeder our team built and tested: blue food container on top, orange PVC feed line, and the electronics being wired.

<p align="center">
  <img src="docs/screenshots/10_actual_build.jpg" alt="SmartFeed actual hardware build" width="360">
</p>

**3. Wiring design.** How the ESP32, the L298N motor driver, the relay module, the sensors and the actuators connect.

<p align="center">
  <img src="docs/screenshots/11_wiring_design.jpg" alt="SmartFeed ESP32 wiring design" width="720">
</p>

### Hardware Items

| # | Item | Description |
|---|---|---|
| 1 | **ESP32 30-pin DevKit** | The brain of the feeder. It connects to Wi-Fi, reads the schedule from Firebase, controls the motor and actuator, reads the sensors, and sends results back to the app. |
| 2 | **L298N dual motor driver** | Lets the ESP32 control 12 V motors. Channel A moves the linear actuator (gate), channel B runs the DC motor. |
| 3 | **12 V linear actuator** | Opens and closes the feed gate at the end of the PVC tube. The gate stays open longer for older chickens, so more feed comes out. |
| 4 | **12 V DC motor** | Pushes the feed down the tube while the gate is open, so the feed does not get stuck. |
| 5 | **4-channel relay module** | An electric switch. It turns the feeder power ON only during a feeding, then OFF again. |
| 6 | **HC-SR04 ultrasonic sensor (food)** | Mounted on top of the food container, pointing down. It measures how full the container is and shows the food % in the app. |
| 7 | **HC-SR04 ultrasonic sensor (water)** | Mounted above the water bucket. It measures the water level and shows the water % in the app (monitoring only). |
| 8 | **Food container (hopper)** | Stores the chicken feed on top of the stand. Feed falls from here into the PVC tube. |
| 9 | **Orange PVC feed tube (about 50 mm)** | Carries the feed from the container down to the trough. |
| 10 | **Wooden food trough (about 120 cm)** | Where the feed lands and the chickens eat. |
| 11 | **Water bucket** | The chickens' water supply, checked by the water sensor. |
| 12 | **Wooden stand and frame** | Holds the food container up high (about 75 cm) so feed flows down by gravity. |
| 13 | **Electronics box** | Keeps the ESP32, motor driver, relays and wires safe from dust and water. |
| 14 | **12 V battery / power supply (3 A or more)** | Powers the motor, the actuator and the relays. The ESP32 runs on 5 V USB. |
| 15 | **Resistors, breadboard, jumper wires** | Voltage divider for the sensors (5 V to 3.3 V) and all the connections. |

### Budget for a Real Farm System

This prototype is for **demonstration only**. If the farm owner wants to invest in a better, full-scale system for the whole farm, it needs about **PHP 100,000**. This covers:
- Stronger feeders and motors for **every** layer zone, not just one
- Weatherproof and dust-proof boxes for the electronics
- More food and water sensors, and better-quality, longer-lasting parts
- A stable power supply with battery backup for brownouts
- Installation, wiring, and testing on the farm

### Pin Map

| ESP32 GPIO | Connects to |
|---|---|
| 13 / 14 | L298N IN1 / IN2 (actuator direction) |
| 25 | L298N ENA (actuator enable) |
| 26 / 27 | L298N IN3 / IN4 (motor direction) |
| 32 | L298N ENB (motor speed, PWM) |
| 16 / 17 / 18 / 19 | Relays 1 to 4 |
| 21 / 34 | Food HC-SR04 TRIG / ECHO (ECHO through a voltage divider) |
| 22 / 35 | Water HC-SR04 TRIG / ECHO (ECHO through a voltage divider) |
| 2 | On-board status LED |

### How one feeding works

Relay ON, then the gate opens (the time depends on the chickens' age), then a short pause so the last feed falls, then the gate closes, then relay OFF. The result is sent to the app.

### Upload the firmware

1. Copy `firmware/SmartFeed_ESP32/config.example.h` to `firmware/SmartFeed_ESP32/config.h`.
2. In `config.h`, fill in your Firebase API key, database URL, the feeder's login, and your `FARM_ID` (app > Profile > Feeder).
3. **Arduino IDE:** install the board **esp32 by Espressif**, choose **ESP32 Dev Module**, install the libraries **WiFiManager** and **ArduinoJson 7**, open `SmartFeed_ESP32.ino`, and press **Upload**.
   **Or PlatformIO:** open the `firmware/` folder in VS Code and click **Upload**.
4. On your phone, connect to the Wi-Fi hotspot **SmartFeed-Setup** and choose your farm's Wi-Fi.

`config.h` is in `.gitignore`, so your passwords stay on your computer.
More details: `firmware/README.md`, `docs/WIRING.md`, `docs/HARDWARE_TEST.md`.

## Project Structure

```
SmartFeed/
├── lib/                 Flutter app code
│   ├── data/            Firebase, demo data, notifications, location
│   ├── logic/           Feeding calculator, schedule planner, Excel/CSV export
│   ├── models/          Data models
│   ├── screens/         Owner, caretaker, login, and shared screens
│   ├── theme/           Colors and fonts
│   └── widgets/         Reusable UI parts
├── assets/              Images, fonts, and the Firebase config folder
├── firmware/            ESP32 Arduino code (SmartFeed_ESP32.ino)
├── functions/           Firebase Cloud Functions (Node.js)
├── firebase/            Realtime Database security rules
├── docs/                Wiring, architecture, hardware test, full guide
├── android/  web/       Platform files
└── test/                Unit tests
```

## Run the Tests

```bash
flutter test                         # app tests
cd functions && npm install && npm test   # Cloud Functions tests
```

## Author

Made by **[Comelanggilesgiles,Von Machier contreras](https://github.com/Comelanggilesgiles)** as a capstone project for ITP 414L, Asian Development Foundation College.
