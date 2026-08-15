# Device Setup

Setting up the clock takes about a minute and is done once from a phone. After that it connects automatically on every power-on.

## 1. Power On

Plug the clock into a USB power source. The OLED shows the startup screen:

```
SPORTS CLOCK
Starting...
```

![SCREENSHOT: OLED showing the startup screen]

## 2. First Boot — Connect to the Setup Network

If Wi-Fi has not been configured yet, the OLED shows:

```
SPORTS CLOCK
WiFi NOT CONFIGURED
Connect to:
SportsClock-XXXX
```

![SCREENSHOT: OLED showing "WiFi NOT CONFIGURED / Connect to: SportsClock-XXXX"]

On your phone, open **Wi-Fi settings** and join the network named `SportsClock-XXXX` (the `XXXX` is unique to your device).

## 3. Open the Setup Portal

A configuration page should open automatically (captive portal). If it does not, open your phone's browser and go to:

```
http://192.168.4.1
```

![SCREENSHOT: the setup portal configuration page]

## 4. Enter Your Details

Fill in the form:

| Field | What to enter |
|---|---|
| **Wi-Fi SSID** | Your home/venue Wi-Fi network name (2.4 GHz) |
| **Wi-Fi password** | Your Wi-Fi network password |
| **Device name** | A name for this clock, e.g. `BOKKE CLOCK` |

![SCREENSHOT: the setup portal form filled in]

## 5. Save

Tap **Save**. The clock connects to your Wi-Fi, synchronizes the time over NTP, shows a 5-second greeting ("GOOD MORNING <device name>"), and then displays the clock.

## 6. Subsequent Boots

The clock remembers your settings and skips straight to the greeting and clock display. Nothing to do.

## Reconfiguring Later

To change the Wi-Fi network, password, or device name without losing anything:

1. Power off the clock
2. Hold the **config button** (GPIO 3) and power it back on, keeping the button held
3. The OLED shows `CONFIG MODE` and the setup portal opens
4. Connect to the `SportsClock-XXXX` network and browse to `http://192.168.4.1` (or the captive portal)
5. Change what you need and tap **Save**

Saved settings are kept — only what you change is updated.