# Ultra-Low-Power Battery IoT Smart Home & Climate Node (ESP32)

A self-contained, cordless smart home security and environmental monitoring prototype housed inside a transparent miniature enclosure. Engineered around the **ESP32-WROOM-32**, this project focuses on **battery power optimization (Deep Sleep)**, **hardware interrupt wake-up triggers**, and **instant mobile alerting** without continuous tethered USB power.

*(Hardware assembly, firmware upload, and demo media scheduled for release post-January 2027)*

---

## System Architecture & Planned Features

* **Ultra-Low-Power Deep Sleep Management:** Utilizes `esp_deep_sleep_start()` to minimize idle current draw on battery power (`2× AA` / regulated `3.3V`), waking periodically on an RTC timer for climate telemetry.
* **Hardware External Interrupt (`EXT0` / `EXT1`) Wake-Up:** Configures hardware interrupt pins on the **HC-SR505 PIR motion sensor** and **IR Flame sensor** to wake the ESP32 instantaneously from deep sleep upon intrusion or thermal/fire events.
* **Ambient Visual & Acoustic Feedback:** Integrates interior status LEDs inside the transparent enclosure to signal system armed, occupancy detected, and critical fire/intrusion alert states alongside an acoustic buzzer.
* **Cloud / Mobile Push Notifications:** Connects briefly over Wi-Fi upon an interrupt event to dispatch real-time emergency alerts to a mobile device before returning to low-power sleep.

---

## Hardware Bill of Materials & Pin Mapping

| Component | Function | ESP32 GPIO | Notes |
| :--- | :--- | :--- | :--- |
| **ESP32-WROOM-32** | Main Microcontroller & Wi-Fi SoC | — | RTC Deep-Sleep & `EXT0` Wake-Up |
| **HC-SR505 PIR Sensor** | Occupancy / Intrusion Wake-Up Trigger | `GPIO 33` (RTC GPIO) | Wakes MCU from Deep Sleep (`HIGH`) |
| **IR Flame Sensor (`D0`)** | Fire Hazard Wake-Up Trigger | `GPIO 32` (RTC GPIO) | Active-LOW hardware trigger |
| **DHT11 Sensor** | Indoor Temperature & Humidity Telemetry | `GPIO 4` | Sampled on RTC timer wake cycle |
| **Status LEDs (`220Ω`)** | Ambient Enclosure Lighting & Alerts | `GPIO 16, 17, 5` | Visible through transparent walls |
| **Active/Passive Buzzer** | Local Intrusion / Fire Alarm | `GPIO 23` | Pulsed alarm output |

---

## Development Roadmap
- [x] Enclosure selection & battery/switch power path planning
- [x] System architecture & RTC GPIO pin mapping
- [ ] Firmware implementation (Deep Sleep + Interrupt Service Routines + Mobile Alerts)
- [ ] Hardware integration inside transparent enclosure & demo video

---

## Author
**Mohamed Habib Haddad**  
Final-Year Electronics, Electrical Engineering & Automation (LEEA) Student  
*Faculty of Sciences of Tunis (FST) — University of Tunis El Manar*
