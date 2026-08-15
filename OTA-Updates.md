# OTA Updates

The clock can update its firmware over Wi-Fi — no USB cable needed.

## How It Works

- Every time the clock powers on, it checks a manifest hosted on **GitHub Releases** for a newer firmware version
- If a new version is available, the OLED shows an **"Update Available"** notice briefly after the greeting
- The clock does **not** install automatically — installation happens from the setup portal

## Installing an Update

1. Power the clock off
2. Hold the **config button** (GPIO 3) and power it back on, keeping the button held
3. The setup portal opens — connect to the `SportsClock-XXXX` network and browse to `http://192.168.4.1`
4. Open the **Update** page (`http://192.168.4.1/update`)
5. Click **Check for update** to confirm a new version is available
6. Click **Install** — the clock downloads and applies the firmware, then reboots into the new version

![SCREENSHOT: the /update page with Check and Install buttons]

## Manual Upload (Fallback)

If the automatic update fails, you can upload a firmware file directly:

1. Open the portal as above and go to the **Update** page
2. Use the **upload** field to select a `firmware.bin` file
3. Upload — the clock flashes itself and reboots

You can also reach the portal via mDNS at `http://sportsclock.local` while on the same network.