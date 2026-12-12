<div align="center">

# Argus — Monolithic Ambient Comfort Station

**Personal indoor air quality & light intelligence platform built around a custom ESP32 desktop station, adaptive physiological comfort corridors, and a unified Web · iOS · Android control app.**

![Hardware](https://img.shields.io/badge/Hardware-ESP32%20%C2%B7%20MicroPython-0F766E?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Django%205.1%20%C2%B7%20TimescaleDB%20%C2%B7%20MQTT%20v5-0F172A?style=flat-square)
![Client](https://img.shields.io/badge/Client-Flutter%20(Web%20%C2%B7%20iOS%20%C2%B7%20Android)-0284C7?style=flat-square)
![Portal](https://img.shields.io/badge/Portal-Astro%205%20(EN%20%2F%20RU)-475569?style=flat-square)
![Workflow](https://img.shields.io/badge/Workflow-AI--Driven%20Engineering-7C3AED?style=flat-square)
![Repository](https://img.shields.io/badge/Source%20Code-Private%20Repository-B45309?style=flat-square)

<br />

https://github.com/user-attachments/assets/49bf89ef-541e-4e05-bf71-268b99e752e6

*51-second product film generated with **Google Flow AI** and edited in **CapCut**.*

</div>

---

## Why Argus?

Most air-quality monitors rely on generic one-size-fits-all thresholds — showing the same "green" status whether you suffer from dry eyes, respiratory sensitivity, migraines, or work under harsh desk lighting.

**Argus** replaces generic norms with **individual physiological comfort corridors**:

- **Clinical Sensitivity Profile:** Users select personal sensitivity markers (dry skin & mucosa, respiratory care, vision strain, photophobia/glare, migraine/vascular, heat/cold sensitivity, cognitive focus) to compute a conflict-free baseline across **CO₂**, **Humidity**, **Temperature**, and **Illuminance**.
- **Per-Room Autonomy:** Each physical station inherits the physiological baseline and layers room presets (`Bedroom`, `Living Room`, `Office`, `Nursery`), per-metric overrides, sensor toggles, and display brightness — synced bidirectionally over **MQTT v5** and **WebSockets**.
- **Single-Box Hardware:** One compact desktop enclosure combining all sensors, a `240×240` full-color IPS radial comfort gauge, autonomous offline alerting, and flash-backed store-and-forward backfill when Wi-Fi drops.

---

## Product Showcase

### 1. Public Marketing Portal (Astro 5 · Bilingual `EN` / `RU`)
Built for sub-second load times with `AVIF`/`WebP` assets, strict WCAG 2.1 AA contrast (`#0F766E`), and seamless locale handoff into the unified web application.

![Argus Marketing Portal — One Box Hardware Overview](./landing-hardware-overview.png)

---

### 2. Real-Time Environment Control Panel (Web & Mobile)
A single unified **Flutter** workspace serves **Web**, **iOS**, and **Android** — rendering live sensor cards against each station's effective comfort rules alongside multi-horizon **TimescaleDB** `min / avg / max` trend corridors (`24h` · `7d` · `30d`).

#### Desktop Cockpit
![Argus Desktop Dashboard — Live Metrics and 30-Day CO2 Comfort Corridor](./dashboard-desktop.png)

#### Native iOS Adaptive Layout
<div align="center">
  <img src="./dashboard-ios.png" alt="Argus Native iOS Dashboard" width="340" />
</div>

---

### 3. Zero-Friction Wireless Onboarding (Bluetooth LE & LAN Wi-Fi Discovery)
Pair brand-new stations out of the box via **BLE GATT** (`Argus-XXXX`) or reclaim unpaired LAN boards in one click via **Zero-Touch Wi-Fi Discovery** — with cryptographic per-device credentials (`SHA-256` + dynamic `PBKDF2-SHA512` Mosquitto ACLs) and verified hardware handshakes before marking any station `Online`.

![Argus Station Management and Bluetooth LE / Wi-Fi Pairing Modal](./devices-ble-onboarding.png)

---

### 4. Environment Alert Center
Three-state hysteresis engine (`NORMAL` · `WARNING` · `CRITICAL`) with 15-minute anti-spam cooldowns, consolidated offline outage summaries (zero alert storms), real-time WebSocket delivery, and native push notifications (**FCM HTTP v1 OAuth2** + **iOS/Android** local channels).

![Argus Environment Alert Center](./alerts-center.png)

---

### 5. Working Physical ESP32 Hardware Prototype
Real desk-bench prototype running custom **MicroPython** firmware with live telemetry streaming, autonomous edge comfort evaluation, and real-time rendering on a **`240×240` full-color IPS TFT (`ST7789VW`)** display.

![Argus ESP32 Hardware Prototype Bench with Live SBC-LCD01 Display and Sensors](./hardware-prototype-bench.jpg)

| Subsystem | Hardware Component | Role |
| :--- | :--- | :--- |
| **MCU** | `ESP32` (`ESP-WROOM-32`, 30-pin) | Wi-Fi + BLE GATT provisioning, edge comfort evaluator, LittleFS ring buffer |
| **Onboard Display** | `Joy-IT SBC-LCD01` (`240×240` IPS `ST7789VW`, SPI) | Live radial CO₂ comfort gauge (`OK / WARN / ALERT`), PWM brightness & sleep |
| **Climate** | `DHT22 / AM2302` (`GPIO 4`) | Ambient temperature (`°C`) & relative humidity (`%`) |
| **Light** | `Seeed Grove TSL2561` (`I²C 0x29`) | Full-spectrum & IR compensated illuminance (`lx`) |
| **Air Quality** | `MikroElektronika Air Quality Click` (`MQ-135`, `ADC1`) | Gas/air-quality sensing (`CO₂` / `VOC`) via precision `1:2` `1%` voltage divider |
| **Power & Controls** | `Seeed Lipo Rider Plus` + `1050 mAh LiPo` + Dual BLE Reset | Uninterruptible `USB-C` / battery power + 3s hardware BLE reset (`GPIO 0` / `D14`) |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Edge["Physical Station (ESP32 MicroPython)"]
        Sensors["DHT22 · TSL2561 · MQ-135"] --> Eval["Autonomous Edge Evaluator & LittleFS Ring Buffer"]
        Eval --> Display["240x240 IPS Gauge (ST7789VW)"]
    end

    subgraph Broker["Authenticated Edge Bus"]
        MQTT["Mosquitto 2.0 (MQTT v5 + Per-Device %u ACL)"]
    end

    subgraph Backend["Modular Monolith (Django 5.1 + DRF + Channels + Celery)"]
        API["6 Isolated Contexts: Identity · Devices · Telemetry · Intelligence · Commands · Notifications"]
        TSDB[("PostgreSQL 16 + TimescaleDB (7d compress / 60d retention)")]
        Redis[("Redis 7 (Pub/Sub · Cache · One-Time WS Tickets)")]
        API --- TSDB
        API --- Redis
    end

    subgraph Clients["Unified Cross-Platform Experience"]
        Gateway["Non-Root Nginx / Cloud Caddy Edge Gateway"]
        Portal["Astro 5 Marketing Portal (EN / RU)"]
        App["Unified Flutter App (Web / iOS / Android)"]
        Gateway --> Portal
        Gateway --> App
    end

    Eval <-->|"QoS 1 Telemetry · Config · Commands · Offline Sync"| MQTT
    MQTT <--> API
    API <-->|"OpenAPI REST + /ws/live/ WebSockets"| Gateway
```

---

## Engineering & Quality Standards

- **AI-Driven Full-Stack & Hardware Engineering:** Built end-to-end with an **AI-driven, specification-first workflow** — pairing human product direction and physical hardware assembly with AI-assisted architecture design, code generation, PCB Design Rule Checking, security auditing, and strict automated verification gates.
- **Contract-First Monorepo:** OpenAPI 3.0 & AsyncAPI 3.0 specs deterministically generate Python, Dart, and ESP32 C++17 wire models with zero drift.
- **Modular Monolith Boundaries:** 6 strictly isolated backend bounded contexts (`presentation -> application -> domain`) verified by `import-linter`, `mypy --strict`, and `ruff`.
- **Unified Design System (`argus_ui`):** Zero-magic-number tokens, tabular figures (`tabular-nums`), adaptive responsive breakpoints (`360dp` mobile to desktop cockpit), and pixel-exact Golden tests.
- **Hardened IoT & Privacy-by-Design:** Non-root multi-stage Docker containers, secret scrubbing at MQTT ingress, `ActiveUserJWTAuthentication` with blacklisted refresh rotation, one-time 30s WebSocket tickets, and password-verified multi-jurisdiction account erasure (`GDPR / PIPL / CCPA-CPRA / APP 11.2`) with `HMAC-SHA256` receipt and `4401` socket termination.
- **Automated Verification:** Real TimescaleDB/Redis/Mosquitto `pytest` suite, mathematical ESP32 PCB Design Rule Checker (DRC), Flutter unit/widget/Golden suites, Astro SEO/WCAG tests, and full-stack Playwright Chromium E2E tests.

---

## Source Code Availability & Contact

This repository is a **public showcase** highlighting the Argus product concept, hardware prototype, system architecture, and visual interface.

The full source code (backend modular monolith, unified Flutter application, Astro portal, ESP32 MicroPython firmware, PCB DRC tooling, and CI/CD infrastructure) is maintained in a **private repository**.

> Interested in a technical deep dive, live hardware demo, or collaboration? Reach out directly via email at [zelinskyi2aleksandr@gmail.com](mailto:zelinskyi2aleksandr@gmail.com) or on GitHub ([@OleksandrRetro](https://github.com/OleksandrRetro)).
