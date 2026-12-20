<div align="center">

# 🦶 NeuroStep — Smart Rehabilitation Gait & Pressure Dashboard

**Real-time plantar pressure monitoring, bilateral gait symmetry analytics, and predictive haptic feedback dashboard.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-nureo--step.vercel.app-38BDAE?style=for-the-badge&logo=vercel&logoColor=white)](https://nureo-step.vercel.app)
![React](https://img.shields.io/badge/React_19-161B22?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-161B22?style=for-the-badge&logo=vite&logoColor=646CFF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-161B22?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4)
![Chart.js](https://img.shields.io/badge/Chart.js-161B22?style=for-the-badge&logo=chartdotjs&logoColor=FF6384)
![Firebase](https://img.shields.io/badge/Firebase_RTDB-161B22?style=for-the-badge&logo=firebase&logoColor=FFCA28)

</div>

---

## Overview

**NeuroStep** is the companion web application for a smart rehabilitation insole prototype (`ESP32` + `FSR402` pressure sensors + haptic feedback motor). It streams bilateral gait metrics from **Firebase Realtime Database**, visualizes left/right plantar pressure distributions, tracks rehabilitation progress, and provides an interactive gait insights assistant.

---

## Features & Views (`src/pages/`)

| View | Route | Functionality |
|:--|:--|:--|
| **Splash & Onboarding** | `/onboarding` | Initial patient profile setup persisted to `neurostep/profile` with device ID, firmware, and battery metadata |
| **Live Dashboard** | `/home` | Real-time `neurostep/live` listener displaying instability score (`Stable`, `Mild Instability`, `Moderate Risk`, `High Fall Risk`), `step_left`, `step_right`, bilateral `symmetry`, `cop_left` / `cop_right`, and haptic `vibration` status |
| **Analytics** | `/analytics` | Bilateral step-timing `Chart.js` visualizations, custom SVG `FootPressureMap` plantar heatmap (`Low` / `Med` / `High` pressure zones), and reverse-geocoded location context |
| **AI Insights** | `/rehab` | Clinical gait-analysis chat summarizing live instability, step timing, symmetry, and center-of-pressure metrics |
| **History** | `/history` | Chronological log of past rehabilitation sessions (`neurostep/history`) |
| **Profile** | `/profile` | Patient metrics (age, height, weight, condition) and wearable diagnostics (`device_id`, `battery`, `firmware`) |

---

## Architecture & Data Flow

```text
Smart Insole Prototype (ESP32 · FSR402 Sensors · Haptic Motor)
         │
         ▼
Firebase Realtime Database (Anonymous Auth)
  ├── neurostep/live      → Live instability, symmetry, COP%, step timing & vibration state
  ├── neurostep/history   → Recorded session snapshots
  └── neurostep/profile   → Patient & wearable hardware metadata
         │
         ▼
NeuroStep React App (React · Framer Motion · Chart.js · Tailwind CSS)
```

---

## Local Setup

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Build for production
npm run build
```

---

<div align="center">
Built by <a href="https://github.com/Kebadan-2704">Keba Daniel J</a> · <a href="https://nureo-step.vercel.app">Live App</a> · <a href="https://keba-2704.vercel.app/">Portfolio</a>
</div>
