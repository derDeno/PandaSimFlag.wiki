# Setup

## First connection

1. Power the board through USB-C.
2. Join the open Wi-Fi network **`PandaSimFlag-XXXX`** from a phone or computer. Keep the connection if your device reports that it has no internet.
3. Open **http://192.168.4.1** if the setup page does not open automatically.
4. Select **Settings → Wi-Fi setup**. Enter your **2.4 GHz** Wi-Fi name and password, then select **Save Wi-Fi and restart**. A blank password means an open network; it does not preserve an existing password.
5. Rejoin your normal Wi-Fi and open **http://pandasimflag.local**. If that fails, use the device's IP address from your router's client list.

The board tries saved Wi-Fi for about 15 seconds at startup. If it cannot connect, it opens its setup network again. Use the same reachable LAN for the board and the gaming PC or console; guest-network isolation can prevent telemetry from reaching it.

## Choose the input

Open **Settings → Device settings**:

| Setting | What to choose |
| --- | --- |
| Hostname | Default `pandasimflag`; letters, numbers, and hyphens, up to 30 characters. Give multiple boards different names. |
| Connection mode | **USB** for SimHub, **Wi-Fi** for native game telemetry or JSON |
| LED power | Brightness, 0–100%; default 25%. The USB power cap still applies. |

Select **Save device settings**. A hostname change changes the `.local` address. USB input can be used while Wi-Fi remains connected for device management; game settings are disabled in USB mode.

For Wi-Fi input, open **Game settings**, select the game and display option, and select **Save game settings**. GT7 also requires the PlayStation's IP address. Follow the matching [game instructions](Using-PandaSimFlag).

## Check the display

On **Home**, choose Green or a gear number and press **Preview**. Press **Stop** to clear it. Pause game telemetry or SimHub while testing so incoming frames do not overwrite the preview.

Settings survive normal restarts. **Settings → Reset device → Erase settings and reboot** removes all saved device and Wi-Fi settings and returns the board to setup mode. It does not reinstall the firmware.

[Next: Using PandaSimFlag](Using-PandaSimFlag) · [Web UI and OTA](Web-UI-and-OTA)
