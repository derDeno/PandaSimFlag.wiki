# Flashing

You need a PandaSimFlag, a **USB data cable**, and a computer. Native USB-C handles both flashing and normal use; no USB-to-serial adapter is required.

## Check hardware compatibility

Choose firmware that matches your PCB. As checked on 23 October 2026, the public `main`/`dev` source still uses matrix GPIO5, SDA GPIO2, SCL GPIO1, and TUSB320 address `0x60`. The corrected revision 1.0 mapping in the hardware work is matrix GPIO16, SDA GPIO1, SCL GPIO2, and TUSB320 address `0x47`.

Do not assume the existing v0.1.0 release contains those corrections. For a board with the corrected wiring, use a build containing the matching changes. A different pin mapping can leave the display dark or power detection unavailable even when flashing succeeds.

The tagged v0.1.0 image also predates the pedal and tyre displays described in this wiki. Use source/release notes to identify capabilities; current source still reports the same 0.1.0 version string.

## Option A: flash a release image

1. Open [Releases](https://github.com/derDeno/PandaSimFlag/releases) and select a compatible release.
2. Download `PandaSimFlag-v<version>-full.bin`. The full image includes the bootloader, partition table, firmware, and Web UI.
3. Install [Python](https://www.python.org/downloads/) and esptool:

   ```sh
   python -m pip install "esptool>=4,<5"
   ```

4. Connect USB-C. If the board does not enter download mode automatically, hold **BOOT (GPIO0)**, press and release **RESET (EN)**, then release BOOT.
5. Find its serial port, then flash the full image at **0x0**. Example for v0.1.0 on Windows:

   ```sh
   python -m esptool --chip esp32s3 --port COM5 write_flash 0x0 PandaSimFlag-v0.1.0-full.bin
   ```

   Replace the port, filename, and version as needed. Linux ports commonly look like `/dev/ttyACM0`; macOS ports like `/dev/cu.usbmodem...`.

6. Press RESET or reconnect USB, then continue with [Setup](Setup).

**Full-image flashing overwrites the entire 8 MiB flash, including saved settings.** Use [OTA updates](Web-UI-and-OTA#ota-updates) for normal upgrades. Never upload a `-full.bin` file through the Web UI.

The commands above intentionally use esptool 4 syntax. See [Espressif's esptool documentation](https://docs.espressif.com/projects/esptool/en/release-v4/esp32s3/esptool/basic-commands.html) for details.

## Option B: build and flash with PlatformIO

Install [PlatformIO](https://docs.platformio.org/en/latest/core/installation/index.html), or use its VS Code extension. Clone the public repository and open a terminal in the folder containing `platformio.ini`:

```sh
git clone https://github.com/derDeno/PandaSimFlag.git
cd PandaSimFlag
pio run -e pandasimflag
pio run -e pandasimflag -t upload --upload-port COM5
pio run -e pandasimflag -t uploadfs --upload-port COM5
```

Replace `COM5` with your port. The source must contain the mapping required by your board. In the PandaBoards monorepo, run the `pio` commands from `PandaSimFlag/firmware/` instead.

**Both uploads are required on a blank device.** `upload` installs the program; `uploadfs` installs the LittleFS Web UI from `data/`. If the port changes after the firmware starts, select the new port for the filesystem upload. Close SimHub and serial monitors before uploading.

To build files for later OTA installation without flashing:

```sh
pio run -e pandasimflag
pio run -e pandasimflag -t buildfs
```

The results are `.pio/build/pandasimflag/firmware.bin` and `.pio/build/pandasimflag/littlefs.bin`. The project targets an ESP32-S3 with 8 MB flash and its supplied OTA partition table. Keep `platformio.ini` and `partitions.csv` together.

[Next: Setup](Setup) · [Troubleshooting](Troubleshooting)
