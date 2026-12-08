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

<p align="center">
  <img src="docs/screenshots/09_hardware.png" alt="SmartFeed hardware prototype" width="420">
</p>

The hardware shown here is a **small prototype built for the capstone demonstration**. It proves that the full system works:
the app sends a schedule, the ESP32 opens the feed gate, and the sensors report food and water levels back to the phone.

**For a real farm installation**, the farm owner would need an investment of about **PHP 100,000** for a better, full-scale system. This covers:
- Stronger feeders and motors for every layer zone, not just one
- Weatherproof and dust-proof enclosures for the electronics
- More food and water sensors, and better-quality parts
- A stable power supply with battery backup for brownouts
- Installation, wiring, and testing on the farm

### Parts

| Part | Job |
|---|---|
| ESP32 30-pin DevKit | The brain: Wi-Fi, schedule, sensors |
| L298N dual motor driver | Channel A drives the gate actuator, channel B drives the circulator motor |
| 12 V linear actuator | Opens and closes the feed gate |
| 12 V DC motor | Pushes the feed down while the gate is open |
| 4-channel relay module | Switches feeder power during each feeding |
| 2x HC-SR04 ultrasonic sensor | Measures the food level and the water level |
| 12 V power supply (3 A or more), 5 V USB supply, resistors for the voltage divider, jumper wires | Power and signals |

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

Made by **[Comelanggilesgiles](https://github.com/Comelanggilesgiles)** as a capstone project for ITP 414L, Asian Development Foundation College.
