# Troubleshooting

| Symptom | What to check |
| --- | --- |
| No USB port | Use a data cable and another PC port. Enter download mode with BOOT held while resetting, then release BOOT. The port can change between download mode and normal firmware. |
| Upload cannot open the port | Close SimHub and serial monitors. Select the current port and retry. |
| `PandaSimFlag web files missing` | Flash the filesystem too: `pio run -e pandasimflag -t uploadfs`, or use the [direct filesystem OTA endpoint](Web-UI-and-OTA#recovery-without-a-working-page) if the firmware is reachable. |
| Setup network has no internet | This is expected. Stay connected and open `http://192.168.4.1` manually. |
| Board returns to setup mode | It failed to join saved Wi-Fi within about 15 seconds. Check the 2.4 GHz SSID, password, and signal, then save again. |
| `.local` address does not work | Use the IP from the router's client list. Check your network connection and any hostname change. |
| Web UI works, LEDs stay dark | Try Home → Preview with telemetry paused. Check LED power is above 0%, matrix power/data wiring, and the [firmware/PCB pin mapping](Flashing#check-hardware-compatibility). Idle output is black. |
| LEDs are dim | Brightness and the USB current cap both apply. Default/unrecognized USB current uses a 200 mA LED cap, 1.5 A advertisement uses 800 mA, and 3 A uses 2000 mA. Check the source/cable and Home's power status. |
| SimHub sees no device | Manually select the USB CDC port and save USB mode on the board. Branded auto-discovery is unsupported. Keep PandaSimFlag firmware installed. |
| F1 shows no data | Match Wi-Fi mode, selected game, and UDP format 2024/2025. Send to the board's IP on port 20777. Check guest-network isolation and start driving. Format 2026 is unsupported. |
| GT7 shows no data | Check Wi-Fi mode, GT7 selection, PlayStation IP, and Gear display. Allow UDP between the devices on ports 33739/33740. |
| Display clears after a while | Wi-Fi telemetry clears after 30 seconds without accepted input. Check the sender and network. |
| Preview differs from physical output | Incoming telemetry can overwrite previews. The browser also supports local preview when offline and does not model the physical power cap. |
| Firmware updated, UI looks old | Install the matching filesystem image, hard-refresh, and check both version fields. |
| Filesystem update failed | Verify it is a LittleFS image for this partition layout, containing `index.html` and `version.txt`. Recover over USB if the page is missing. |

## Reset or recover

If the page works, **Settings → Reset device** erases saved Wi-Fi and device settings and restarts into setup mode. Record anything you want to restore first.

If the firmware does not start, use [USB flashing](Flashing). A full image overwrites saved settings. Flashing only the application or filesystem normally preserves NVS, but does not repair an incompatible partition table.

For an [issue report](https://github.com/derDeno/PandaSimFlag/issues), include PCB revision, firmware and filesystem versions, input mode, game/UDP format, expected behavior, and what happened. Include power status if LEDs are affected. Do not post Wi-Fi passwords.
