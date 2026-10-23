# Using PandaSimFlag

Complete [Setup](Setup) first. Choose one telemetry source at a time; incoming frames can overwrite manual previews or another sender's output.

## USB with SimHub

1. Connect the board to the PC with a USB data cable.
2. In the device Web UI, select **Settings → Device settings → Connection mode → USB**, then save.
3. In SimHub's Arduino hardware configuration, manually select the board's USB serial port. Use the standard SimHub serial LED connection with **64 RGB LEDs**.
4. Configure a 64-pixel LED layout/effects in SimHub, then start a supported game and test the output.

The firmware already implements the SimHub serial LED protocol; retain the PandaSimFlag firmware. Branded-device auto-discovery is not supported. Close any serial monitor using the same port. SimHub sends the pixel colors, so the device's Wi-Fi game and display selection do not control USB frames.

The Home status changes to **USB / SimHub** when LED frames arrive. The current game may remain **Not reported**, because this protocol only supplies LED data.

For SimHub's LED editor, see the [official LED setup guide](https://github.com/SHWotever/SimHub/wiki/Arduino-WS2812b-RGBLEDS--Wiring-Setup); the Arduino flashing and wiring instructions there are for other hardware.

## F1 2024 / F1 2025 over Wi-Fi

1. Set the device's connection mode to **Wi-Fi** and save.
2. Under **Game settings**, select **F1 2024** or **F1 2025**, choose a display, and save.
3. In the game's telemetry settings, enable **UDP Telemetry**, turn **UDP Broadcast Mode off**, set the destination to **PandaSimFlag's LAN IP address**, and set the UDP port to **20777**.
4. Match the UDP format to the selected decoder: **2024** or **2025**. Start a driving session and check the display.

Use the board's address, such as `192.168.1.60`; `127.0.0.1` points back to the machine running the game. A router DHCP reservation helps keep the board's address stable.

The **2026 Season Pack format is not supported**. EA now offers a separate 2026 UDP mode; select 2025 when using this firmware's F1 2025 decoder. See [EA's UDP specification](https://forums.ea.com/blog/f1-games-game-info-hub-en/ea-sports%E2%84%A2-f1%C2%AE25-2026-season-pack-udp-specification/12187347).

| Display option | Output |
| --- | --- |
| Flag | Player flags and decoded race-control events |
| Gear | Current gear, N, or R |
| Flag & gear | Active flags take priority; gear is shown otherwise |
| Throttle & brake | Green throttle and red brake bars |
| Tyre temperatures | Four quadrants, ordered front-left, front-right, rear-left, rear-right |

Tyre colors currently use fixed thresholds: blue below 85 °C, green from 85–105 °C, red above 105 °C. **Blink normal flags** applies to flag displays, with an interval of 20–2000 ms. Special flags have their own animations.

## Gran Turismo 7 over Wi-Fi

1. Find the PlayStation's LAN IP address in its network settings.
2. Set PandaSimFlag to **Wi-Fi** input.
3. Under **Game settings**, select **Gran Turismo 7**, enter the **GT7 console IP address**, choose **Gear**, and save.
4. Start driving in GT7. The board requests telemetry automatically.

The board sends a heartbeat to console UDP port **33739** and receives on **33740**. Both devices must be able to reach each other. GT7 currently exposes **Gear** in the UI and does not decode race flags. If the console's IP changes, update it in Game settings.

## Other games and custom senders

Use SimHub over USB if it supports your game, or build a bridge using the [JSON API](Adding-games-and-functions#use-the-json-api-first). Native Wi-Fi support currently covers only the games above.

After about **30 seconds without Wi-Fi telemetry**, the matrix clears to idle. This timeout does not clear USB frames.

[Web UI and OTA](Web-UI-and-OTA) · [Troubleshooting](Troubleshooting)
