  # EEE 491: IoT-Based Smart Socket (Home Energy Management) Project

This repository contains all code and simulation files developed for the 'IoT-Based Smart Socket' project as part of the **EEE 491 Engineering Design I** course.

**Project Goal:** To accurately measure the instantaneous power consumption of household devices, manage consumption based on 3-tariff time slots, and deliver proven energy savings.

## ⚙️ Engineering Requirements and Solutions

The key requirements presented in the Design Report and their proofs of success:

| Requirement | Target | Proof File | Success |
| :--- | :--- | :--- | :--- |
| **Measurement Error** | $\le \pm 2\%$ | `HLW8012_Accuracy_Calibration.m` | ✅ Simulation Result: $\mathbf{1.64\%}$ |
| **Energy Savings** | $\ge 10\%$ | `Energy_Savings_Proof.m` | ✅ Simulation Result: $\mathbf{50.00\%}$ |
| **Latency** | $< 300 \text{ ms}$ | Theoretical Analysis | Achieved |

## 🧩 Key Components

* **Microcontroller:** ESP32 (For Wi-Fi connectivity and MQTT communication)
* **Measurement Module:** HLW8012 (For high-accuracy power, current, and voltage measurement)
* **Switching:** 10 A Relay (For load management and control)
* **Communication Protocol:** MQTT (For real-time data exchange with the mobile App/Dashboard)

## 📁 MATLAB Simulation Files

This folder contains the two core simulation files used to prove that the project has met its fundamental engineering goals.

### 1. HLW8012_Accuracy_Calibration.m
* **Purpose:** To verify the performance of the HLW8012 and demonstrate that the measurement error successfully remains $\mathbf{below \ 2\%}$ after applying the **Least Squares Method** for linear calibration.

### 2. Energy_Savings_Proof.m
* **Purpose:** To mathematically demonstrate that the key marketing requirement of **10% or more** energy savings is achieved through the implementation of the 3-tariff (Peak, Normal, Cheap) management strategy.

## 🔗 Communication and Proofs

* **MATLAB Simulation Proofs:** The `.m` files contained in this repository.
* **Teamwork Management:** Trello (Used for project planning and task assignment.)
* **Design Report:** (The location/link for the final report will be added here.)
