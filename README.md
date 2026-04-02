# 🌍 EcoSense: The Waze for Air Conditioning
> **KitaHack 2026 Submission** | **Main Developer:** Irtiza Aziz | **Tagline:** Empowering a Human Sensor Network to eliminate campus energy waste.

🎥 **[Watch the EcoSense Pitch & Live Demo on YouTube](https://www.youtube.com/watch?v=lc799QCIkdw)**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Gemini](https://img.shields.io/badge/Gemini_1.5_Flash-8E75B2?style=for-the-badge&logo=googlebard&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)](https://cloud.google.com/maps-platform/)

---

## 📖 Table of Contents
1. [The Problem & Our Solution](#-the-problem--our-solution)
2. [Hackathon SDG Alignment](#-sdg--judging-alignment)
3. [System Architecture (A to Z)](#-system-architecture-a-to-z)
4. [The AI Brain (Gemini)](#-the-ai-brain)
5. [Anti-Spam Gamification (Eco-Points)](#-anti-spam-gamification)
6. [Technical Implementation Details](#%EF%B8%8F-technical-implementation-details)
7. [How to Run the App & Pitch Demo](#-how-to-run-the-app--pitch-demo)

---

## 💡 The Problem & Our Solution

### The Blind Spot of Building Management
Malaysian universities spend **millions of ringgit annually** cooling empty rooms or over-cooling occupied spaces. Facility managers lack real-time visibility into building conditions. Installing traditional IoT thermostat sensors across a 500-room campus costs roughly **RM 750,000** and takes months of infrastructure work. Because of this cost barrier, universities simply absorb the financial loss of wasted electricity.

### The EcoSense Solution
**EcoSense** bypasses expensive hardware by empowering the thousands of students already on campus to act as a **Human Sensor Network**. 
Through a 5-second mobile app interaction, students report thermal anomalies ("Too Cold", "Too Hot", or "Ghost Room"). Our Cloud AI Brain (powered by **Gemini 2.5 Flash & Vision**) ingests these reports, cross-references them with live weather data, filters out noise, and delivers actionable, prioritized insights to facility managers via the **Eco-Command Dashboard**.

---

## 🎯 SDG & Judging Alignment

### 1. Societal Impact (60% Weight)
- 🏙️ **SDG 11 (Sustainable Cities and Communities):** Retrofits legacy campus infrastructure to be resilient, energy-efficient, and data-driven without restrictive hardware investments.
- ♻️ **SDG 12 (Responsible Consumption and Production):** Directly targets and reduces HVAC energy waste, which accounts for up to 60% of university electricity bills.
- **Financial Accountability:** The Admin Dashboard features a **Live Ringgit Wasted Counter**. It mathematically calculates exact financial losses per hour (e.g., *4 AC units × 2.5kW × 1.5 hours × RM 0.509/kWh = RM 7.63* per incident), giving administrators an exact ROI on resolving anomalies.

### 2. Google Technology Stack (20% Weight)
EcoSense is built 100% on the Google ecosystem:
- **Google AI (Gemini 2.5 Flash & Vision):** The core reasoning engine. It processes JSON payloads of crowdsourced reports, analyzes user-submitted photos, and outputs precise HVAC recommendations.
- **Flutter:** A unified UI codebase generating both the Student iOS/Android reporting app and the Admin Windows/Web dashboard.
- **Firebase Firestore:** A Real-time NoSQL database providing sub-second reactivity. When an admin resolves an issue, data syncs globally and UI markers turn green instantly.
- **Google Maps Platform:** Powers the live vector-based "Neural Twin" Campus Heatmap.

---

## 🏗️ System Architecture (A to Z)

EcoSense operates as a continuous, closed-loop feedback engine.

1.  **Data Collection (Student UI):** Students scan a QR code at the door and submit one of three reports: Too Cold, Too Hot, or Ghost Room (empty room with AC/Lights on). For Ghost Rooms, camera proof is required.
2.  **The Listener (Node.js Backend):** The `ai_brain.js` Node script constantly monitors the Firebase database and aggregates reports to prevent single-user bias.
3.  **Contextual Analysis (Gemini):** Once threshold volume is met, Gemini constructs a dynamic prompt. Gemini factors in external variables like live weather reports to determine whether an issue is a true mechanical failure or just preference.
4.  **Admin Visualization (Admin UI):** Gemini formats its response as a JSON payload, immediately updating the status color on the Admin's live Maps dashboard. The Admin reads the "Neural Diagnostic View" and executes the recommended action.
5.  **Automated Reward Cycle:** Upon resolution, the Node.js backend issues a secure transaction to deposit **Eco-Points** into the digital wallets of the students who accurately reported the problem.

---

## 🧠 The AI Brain & Security Defenses

### Gamification vs Exploit Prevention (Anti-Spam)
EcoSense mitigates abuse through strict filtering architecture:

| The Exploit | Defense Layer Implemented |
| :--- | :--- |
| **The Lazy Reporter** (Reporting from bed) | **Location Anchoring:** Ghost room reporting requires physically scanning a GPS-anchored QR code. |
| **The Fake Photographer** (Photographing the floor) | **Gemini Vision Verification:** The AI analyzes the submitted room photo. If it detects a generic wall or human presence during a "Ghost Room" claim, the report is rejected entirely. |
| **The Spammer** (Tapping "Too Cold" 50 times) | **Temporal Filtering:** 30-minute cooldowns per user/room to prevent spam-flooding. |
| **The Farmer** (Farming points with friends) | **Admin Escrow:** Points are never granted automatically upon reporting. They are held in escrow and awarded only *after* a Facility Manager confirms the AI logic and resolves the issue. |

---

## ⚙️ Project Structure

```text
Ecosense/
├── android/            # Native Android runner configurations
├── backend/            # AI Engine (Node.js) integrating Gemini
│   ├── ai_brain.js         # The main Gemini loop listening to Firebase
│   └── generate_dataset.py # Script used for interactive pitch demos
├── demo/               # Scripts to easily simulate campus data for judges
├── lib/
│   ├── main.dart           # Entry point for Student and Admin apps
│   ├── screens/            # UI Pages (Wallet, Admin Insights, Map, Login)
│   └── services/           # Firebase & Local database abstractions
├── pubspec.yaml        # Flutter dependencies
└── README.md           # You are here!
```

---

## 🖥️ How to Run the App Locally

### 1. Add Your Keys
For security, all private API keys have been removed. You must provide your own:
1.  **Flutter:** Add a `.env` in the root folder with `FIREBASE_API_KEY` and `GOOGLE_MAPS_API_KEY`.
2.  **Android:** Add your Maps key to `android/local.properties` (or inject it directly into the manifest if compiling).
3.  **Backend:** Add your Gemini key to `backend/.env` under `GOOGLE_API_KEY_1`, and paste your Firebase `serviceAccountKey.json` inside the `/backend` folder.

### 2. Start the AI Engine (Terminal 1)
The backend must run concurrently to process Gemini requests and sync Firebase.
```bash
cd backend
npm install
node ai_brain.js
```

### 3. Launch the Client (Terminal 2)
Launch the Flutter app on an Android Emulator or local desktop target.
```bash
flutter pub get
flutter run
```

### 4. Running the Interactive Pitch Demo
A curated demo sequence designed for judging exists in the `demo/` folder, which simulates live reports coming in dynamically.
```bash
cd demo
start_demo.bat
```

---
*EcoSense — Real-time visibility. AI-driven action. Zero hardware. ⚡🍃*
