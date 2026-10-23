# PandaSimFlag Wiki

PandaSimFlag is a USB-C-powered 8×8 RGB display for sim racing. Use it with **SimHub over USB**, or receive **F1 2024, F1 2025, GT7, or JSON telemetry over Wi-Fi**.

## Start here

1. [Flash the device](Flashing) — install a full image or build from source.
2. [Set it up](Setup) — connect Wi-Fi and choose USB or Wi-Fi input.
3. [Use it in a game](Using-PandaSimFlag) — SimHub, F1, GT7, and display options.
4. [Use the Web UI and OTA updates](Web-UI-and-OTA) — preview patterns, change settings, and update firmware or the Web UI.

For development, see [Adding games and functions](Adding-games-and-functions). For recovery, see [Troubleshooting](Troubleshooting).

## What works today

| Input | Current support |
| --- | --- |
| USB / SimHub | Standard SimHub serial LED protocol, 64 RGB pixels; select the serial port manually |
| F1 2024 / 2025 | Flags, gear, flag & gear, throttle & brake, tyre temperatures |
| Gran Turismo 7 | Gear display; requires the PlayStation's IP address |
| JSON API | Custom senders over HTTP or UDP; flags, gear, pedals, tyres, RPM, proximity |

The device does not switch input modes automatically. Other games can work through SimHub or a JSON bridge; they do not have native Wi-Fi decoders yet. The 2026 F1 packet format is not supported.

These guides describe the current `main`/`dev` source and Web UI, checked on 23 October 2026. The older **v0.1.0 release does not include every current feature**; for example, it lacks the pedal and tyre displays. The version string is still 0.1.0 in current source, so check the release/source revision as well as the version number.

This is bring-up software; hardware, game telemetry, and update recovery still need testing on real devices. Check the [hardware compatibility note](Flashing#check-hardware-compatibility) before choosing an image.

[Source code](https://github.com/derDeno/PandaSimFlag) · [Releases](https://github.com/derDeno/PandaSimFlag/releases) · [Report an issue](https://github.com/derDeno/PandaSimFlag/issues)
