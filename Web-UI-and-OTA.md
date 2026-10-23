# Web UI and OTA

Open **http://pandasimflag.local**, your configured hostname, or the board's LAN IP address. During setup, join `PandaSimFlag-XXXX` and open **http://192.168.4.1**.

## Home and settings

**Home** shows connection mode, current game, Wi-Fi signal, hostname, MAC address, firmware/filesystem versions, USB current advertisement, LED power cap, uptime, and matrix colors.

Choose a flag or gear under **Live matrix**, optionally select Blink, then press **Preview**. Special patterns select their animation automatically. **Stop** clears the preview; it does not stop the telemetry source. The browser can show a local preview when the device is unavailable, so a browser animation alone does not prove the LEDs received it. The preview colors also do not measure actual LED brightness or current.

**Settings** contains Wi-Fi setup, device settings, game settings, firmware/filesystem updates, and reset. Wi-Fi saves restart the board; device and game settings apply when saved. Reset erases all saved settings after confirmation.

## OTA updates

OTA means uploading an update over the device's Wi-Fi connection. There are **two separate images**:

| File | Web UI field | Changes |
| --- | --- | --- |
| `PandaSimFlag-firmware-v<version>-ota.bin` | Firmware file | ESP32 program |
| `PandaSimFlag-filesystem-v<version>-ota.bin` | Filesystem file | LittleFS Web UI and filesystem version |
| `PandaSimFlag-v<version>-full.bin` | USB flashing only | Entire flash, including bootloader, partitions, and settings |

For local builds, the two OTA files are `firmware.bin` and `littlefs.bin` under `.pio/build/pandasimflag/`.

1. Download compatible files from the same [release](https://github.com/derDeno/PandaSimFlag/releases), or build both from the same source. Check the [PCB compatibility note](Flashing#check-hardware-compatibility).
2. Keep power connected and pause telemetry while updating. Record your settings before proceeding.
3. Open **Settings → Firmware update**.
4. Select the firmware OTA image under **Firmware file**, then press **Upload and install**.
5. Wait for the success message and automatic restart. Reopen the page.
6. If the release also updates the Web UI, select the filesystem OTA image under **Filesystem file**, then press **Upload filesystem**. Wait for its success message and restart too.
7. Reload the browser, using a hard refresh if needed, and check **both version fields** on Home. Firmware and filesystem versions are separate and may differ intentionally.

Normal OTA updates do not erase NVS settings. They do not install a new partition table; use USB flashing if a release changes the flash layout. Do not disconnect power during either upload. The filesystem has a single partition, so an interrupted filesystem update can require recovery over USB.

## Recovery without a working page

If the firmware is running but the Web UI is missing, use PlatformIO's `uploadfs` over USB, or POST a valid filesystem image directly to the running firmware. Example with `curl.exe` on Windows:

```sh
curl.exe --fail-with-body -F "update=@littlefs.bin" http://pandasimflag.local/api/update/filesystem
```

Replace the hostname and file path. The firmware endpoint is `/api/update/firmware`, using the firmware OTA image. Successful uploads restart the board; do them one at a time. Uploads must use multipart form data, not a raw binary POST.

If the firmware cannot boot or the network is unreachable, use [USB recovery](Flashing). The filesystem must contain `/index.html` and a non-empty `/version.txt`.

The current Web UI and update API have no login. Use them on a trusted local network and do not forward them to the internet.

[Setup](Setup) · [Troubleshooting](Troubleshooting)
