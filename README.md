<div align="center">

# Smart Pay Parking

**An ESP32 parking system with automated gates, live slot detection, web dashboards and token-based exit**

![ESP32](https://img.shields.io/badge/Board-ESP32-000000?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Firmware-Arduino%20C%2B%2B-00979D?style=flat-square&logo=arduino&logoColor=white)
![Network](https://img.shields.io/badge/Network-Wi--Fi%20%2B%20mDNS-444444?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-IoT-444444?style=flat-square)
![Status](https://img.shields.io/badge/Status-Prototype-lightgrey?style=flat-square)

[Overview](#overview) · [Architecture](#system-architecture) · [Flow](#system-flow) · [Hardware](#hardware) · [Setup](#getting-started) · [API](#web-pages-and-api) · [Limitations](#known-limitations)

<img src="Prototype.jpeg" alt="Working prototype with four IR sensors, two servo gates, an ultrasonic sensor and an LCD" width="760">

*Working prototype*

</div>

---

## Overview

Smart Pay Parking runs entirely on one ESP32. It detects a vehicle at the entry, records it as pre-booked or walk-in, tracks four parking slots, calculates the fare and opens the exit gate once a valid token is presented. The web pages are stored in the sketch and served by the board itself.

| Feature | How it works |
|---|---|
| **Vehicle detection** | HC-SR04 triggers entry when an object is closer than 30 cm |
| **Slot monitoring** | Four IR sensors watch slots B1 to B4 |
| **Automated gates** | Two SG90 servos open to 90° and close after 4 seconds |
| **Reservations** | Book a slot from the web dashboard |
| **Billing** | ₹10 for every started 30 minutes |
| **Payment** | Demo UPI QR followed by a single-use exit token |
| **Local display** | 16×2 I2C LCD shows slot count, prompts and fare |

## System architecture

```mermaid
flowchart LR
    US[Ultrasonic HC-SR04] --> ESP
    IR[4 x IR slot sensors] --> ESP
    PC[Serial Monitor<br>operator] <--> ESP
    ESP((ESP32))
    ESP --> S1[Entry gate servo]
    ESP --> S2[Exit gate servo]
    ESP --> LCD[16x2 I2C LCD]
    ESP <-->|Wi-Fi / HTTP| WEB[Admin, User<br>and Guest pages]
```

## System flow

<div align="center">
<img src="Smart_Parking_Flow.png" alt="Flowchart covering entry, parking and billing, payment and exit" width="900">
</div>

### Walk-in journey

```mermaid
sequenceDiagram
    actor D as Driver
    actor O as Operator
    participant E as ESP32
    participant G as Gates
    D->>E: Arrives (ultrasonic detects)
    E->>O: Booked? (Y/N)
    O->>E: N, vehicle number, W to confirm
    E->>G: Open entry gate
    D->>E: Parks, later leaves (IR clears)
    E->>E: Calculate fare
    D->>E: Pay on /guest
    E-->>D: Exit token
    O->>E: Enter token
    E->>G: Open exit gate
```

### Slot states

```mermaid
stateDiagram-v2
    [*] --> Free
    Free --> Reserved: web booking
    Free --> Occupied: walk-in or IR detects
    Reserved --> Occupied: booked entry or IR detects
    Reserved --> Free: cancelled or expired
    Occupied --> Free: IR clears or manual exit
```

## Hardware

| Component | Qty | ESP32 pin |
|---|:-:|---|
| ESP32 DevKit (30-pin) | 1 | – |
| HC-SR04 ultrasonic sensor | 1 | TRIG `13`, ECHO `14` |
| IR obstacle sensors (B1 to B4) | 4 | `32`, `33`, `34`, `35` |
| SG90 servo, entry gate | 1 | `16` |
| SG90 servo, exit gate | 1 | `15` |
| 16×2 LCD with I2C backpack (`0x27`) | 1 | SDA `21`, SCL `22` |

**Circuit, block and schematic diagrams:** [Circuit&Block_Diagrams.pdf](Circuit%26Block_Diagrams.pdf)

> [!WARNING]
> The HC-SR04 ECHO pin outputs 5 V. Use a voltage divider (1 kΩ and 2 kΩ) before GPIO14. If the board resets when a gate moves, give the servos a separate 5 V supply with a common ground.

## Getting started

1. Install **Arduino IDE 2.x** and add the ESP32 boards URL:
   ```text
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
2. Install the libraries **ArduinoJson** (v6), **LiquidCrystal_I2C** and **ESP32Servo**.
3. Set your Wi-Fi details in `smart_pay_parking.ino`:
   ```cpp
   const char* ssid     = "YOUR_WIFI_SSID";
   const char* password = "YOUR_WIFI_PASSWORD";
   ```
4. Select **ESP32 Dev Module**, then upload. The sketch folder must be named `smart_pay_parking`.
5. Open the Serial Monitor at **115200 baud** with line ending set to **Newline**.
6. From a device on the same network, open `http://smartparking.local` or the IP address shown on the LCD.

### Operator commands

| Input | When | Action |
|---|---|---|
| `Y` / `N` | Vehicle detected | Booked or walk-in |
| `W` / `N` | After a walk-in number | Confirm or decline |
| `STATUS` | Idle | Show slots and bookings |
| `TOKENS` | Idle | List exit tokens |
| `TOKEN` | Idle | Enter a token to open the exit gate |

Prompts time out after 30 seconds.

## Web pages and API

| Page | Purpose |
|---|---|
| `/` | Login for Admin or User |
| `/app` | Admin dashboard: slots, gates, bookings, payments |
| `/userpage` | Reserve a slot, view and pay bookings |
| `/guest` | Walk-in payment, no login |
| `/qr` | Printable QR sticker for the guest page |

<details>
<summary><b>API endpoints</b></summary>

| Endpoint | Purpose |
|---|---|
| `/api/login` | Check credentials |
| `/api/stats`, `/api/available-slots` | Slot and gate status |
| `/api/reserve`, `/api/cancel` | Create or cancel a booking |
| `/api/lookup`, `/api/bookings` | Find and list bookings |
| `/api/entry`, `/api/exit` | Manual entry and exit |
| `/api/get-fare`, `/api/payment` | Fare and payment |
| `/api/generate-token` | Issue an exit token |
| `/api/guest-lookup`, `/api/guest-pay`, `/api/guest-regen-token`, `/api/guest-feed` | Guest flow |
| `/api/events` | Dashboard notifications |
| `/gate/open?token=…` | Open the exit gate with a valid token |

</details>

### Fare

| Parked time | Fare |
|---|---|
| Up to 30 min | ₹10 |
| 31 to 60 min | ₹20 |
| 61 to 90 min | ₹30 |
| Each further 30 min | + ₹10 |

## Known limitations

This is a demonstration prototype.

- Payment is simulated. No money is collected or verified.
- Bookings and tokens are held in memory and are lost on restart.
- Limits: 30 reservations and 10 stored tokens. Tokens last 10 minutes and work once.
- Traffic is plain HTTP, and the API does not enforce login. Use it only on a trusted network.
- Default logins are written in the sketch. Change them before any demonstration on a shared network.
- GPIO27 is reserved for an exit IR sensor but is not read yet.
- Web fonts and QR images come from online services, so they need internet access.

## Future scope

- Real payment gateway with server-side verification
- Persistent storage for bookings
- Camera-based number plate recognition in place of manual entry
- Cloud dashboard for multiple parking sites

## Repository contents

```text
.
├── smart_pay_parking.ino          Firmware and web pages
├── Circuit&Block_Diagrams.pdf     Block, circuit and schematic diagrams
├── Smart_Parking_Flow.png         System flowchart
├── Smart_Parking_Flowchart.pdf    Original flowchart
├── Smart_Pay_Parking_pptx.pptx    Presentation with interface screenshots
├── Prototype.jpeg                 Photo of the model
└── README.md
```

## Team

**HighWings** · Team ID `HA26077` · HackAura
Domain: IoT · Problem statement: Smart Parking and Traffic Management
