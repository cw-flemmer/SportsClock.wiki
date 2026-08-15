# Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| OLED stays on "WiFi NOT CONFIGURED" | No saved Wi-Fi credentials yet, or the clock can't find the saved network | Connect to the `SportsClock-XXXX` network and complete the setup at `http://192.168.4.1` |
| The `SportsClock-XXXX` network does not appear | The clock already has saved credentials and is trying to connect | Hold the config button (GPIO 3) while powering on to reopen the setup portal |
| Clock connects to Wi-Fi but shows "TIME SYNC ERROR" | NTP server unreachable | Check that the network has internet access; the clock retries automatically |
| Time is wrong | Timezone is fixed to `Africa/Johannesburg` in v1 | Nothing to change — verify the clock has synced once after connecting |
| Update shows an error / won't install | Network is 5 GHz only, or the release isn't published as "latest" | Use a 2.4 GHz network; confirm the release is public and non-draft |
| Manual upload fails | Wrong `.bin` file, or portal not reachable | Use the `firmware.bin` from the matching release; browse to `http://192.168.4.1/update` |
| Clock loses time after power off for long | RTC is NTP-synced, not battery-backed | It will re-sync automatically within moments of connecting to Wi-Fi |
| Nothing on the OLED | Display not initialized (I2C) | Check the SDA/SCL wiring (pins 8/9) and power; the device logs `[OLED]` errors over Serial |