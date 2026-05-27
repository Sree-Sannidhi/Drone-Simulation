# ADDC 2026 - Autonomous Egg Drop Mission Simulator

**A Real-time Interactive Web Simulation** of the Autonomous Drone System for SAEINDIA ADDC 2026 Competition.

---

## 🎯 Project Overview

This is a **modern, interactive web application** that visually simulates the complete autonomous drone mission for dropping an egg payload onto a QR code-marked target.

It demonstrates the full 6-phase approach in real-time with animations, live telemetry, and camera feed simulation — without needing actual hardware.

**Purpose**: To showcase the complete system behavior, mission flow, and precision control in an impressive, user-friendly interface for judges and evaluators.

---

## ✨ Key Features

- **User-Friendly Coordinate Input** — Enter Home and Target GPS coordinates easily
- **Real-time Mission Visualization** — Animated drone movement on map
- **6-Phase Live Simulation**:
  1. Vertical Takeoff to 15m + Straight-line Navigation
  2. Archimedean Spiral Search Pattern
  3. QR Code Detection via simulated camera feed
  4. Visual Servoing + Precision Alignment
  5. Altitude Reduction + Zero-Tilt Lock + Egg Payload Drop
  6. Return to Launch (RTL)
- **Live Telemetry Dashboard** — Altitude, Speed, GPS, Battery, IMU (Pitch/Roll), LiDAR distance
- **Simulated Camera Feed** — With OpenCV-style QR detection overlay and decoded data display
- **MAVLink Communication Logs** — Shows messages between companion computer and flight controller
- **Play / Pause / Reset** controls
- **Final Mission Report** — Drop accuracy, corrected coordinates, decoded QR data