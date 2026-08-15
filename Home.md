# Sports Clock

A Wi-Fi-enabled digital clock for sports fans, built for the South African market. It runs on an **ESP32-C3 Super Mini** with a **128x64 SSD1306 OLED**, is configured once from a phone via its setup portal, and thereafter simply shows a personalized greeting followed by the current time whenever it is powered on.

## Getting Started

- [Device Setup](Device-Setup) — power on, connect to the setup portal, configure Wi-Fi and the device name
- [OTA Updates](OTA-Updates) — how firmware updates are delivered
- [Troubleshooting](Troubleshooting) — common problems and fixes

## At a Glance

- Time synchronized from an NTP server using the `Africa/Johannesburg` timezone
- Personalized ~5 second greeting on boot ("GOOD MORNING <device name>")
- Large clock display with seconds and date/day-of-week (24-hour format)
- Runtime Wi-Fi reconnection — keeps the time if the network drops
- Over-the-air updates via GitHub Releases

For the feature list and project status, see the [repository README](https://github.com/cw-flemmer/SportsClock).