# Adding games and functions

## Source layout

In the [public repository](https://github.com/derDeno/PandaSimFlag), `platformio.ini` is at the root. In PandaBoards, these paths are inside `PandaSimFlag/firmware/`.

| File | Purpose |
| --- | --- |
| `src/main.cpp` | Input, game decoders, rendering, settings, HTTP API, OTA |
| `data/index.html` | Web UI HTML, CSS, and JavaScript served by the board |
| `data/version.txt` | Web UI/filesystem version |
| `platformio.ini` | ESP32-S3 build, libraries, native USB, LittleFS |
| `partitions.csv` | Two application slots and one LittleFS partition |

The flashed Web UI comes from **`data/`**. The monorepo's `website/export/` is a separate design/export tree and is not automatically packaged by this firmware build.

## Use the JSON API first

For a game that can be adapted on a PC, a small bridge avoids adding another native decoder. Set **Connection mode → Wi-Fi**. A native game selection is not required for JSON input; stop other telemetry senders while testing.

Send JSON to **HTTP `POST /api/game`** or as one UDP datagram to **port 20777**. The UDP receiver accepts packets up to 1472 bytes. Do not include `source: "webui"` in normal telemetry: that value is reserved for manual preview and skips the HTTP telemetry timeout refresh.

Working example using only Python's standard library:

```python
import json
from urllib.request import Request, urlopen

device = "http://pandasimflag.local"  # Or the board's LAN IP
payload = {"game": "My game", "display": "yellow", "animation": "blink", "period": 250}
request = Request(
    device + "/api/game",
    data=json.dumps(payload).encode("utf-8"),
    headers={"Content-Type": "application/json"},
    method="POST",
)
with urlopen(request, timeout=5) as response:
    print(response.status)  # 204: JSON accepted; inspect the display too
```

For UDP, send the same payload with:

```python
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as udp:
    udp.sendto(json.dumps(payload).encode("utf-8"), ("192.168.1.60", 20777))
```

Replace the example IP. Send regular updates while the source is active; Wi-Fi input clears after 30 seconds without telemetry.

| Payload | Behavior / prerequisite |
| --- | --- |
| `{"display":"green"}` | Explicit flag: green, yellow, doubleyellow, blue, red, white, black, blackwhite, checkered, rain, or idle |
| `{"display":"gear-3"}` | Explicit gear glyph; also 1–9, N, R |
| `{"flag":"yellow","gear":"3"}` | Choose **Flag & gear** to give flags priority and show gear otherwise |
| `{"throttle":75,"brake":10}` | Choose **Throttle & brake**; values are percentages, 0–100 |
| `{"tyreTemps":[90,91,92,93]}` | Choose **Tyre temperatures**; °C, front-left/front-right/rear-left/rear-right |
| `{"rpm":6000,"maxRpm":8000}` | RPM bar when the selected display is neither Flag nor Flag & gear |
| `{"proximity":"left"}` | Blue edge indicator; left, right, or both |
| `{"display":"idle","animation":"none"}` | Clear display |

For pedals/tyres/RPM in a JSON-only setup, configure the display through `POST /api/game-settings` with `{"wifiGame":"","displayType":"pedals"}` (or `tyres` / `gear`). The Web UI disables the display selector until a native game is selected. The request uses the same JSON content type as the example above.

Flags also accept `marshalFlag` or `raceFlag` as field names. `animation` accepts `none`, `blink`, `invert`, `doubleyellow`, and `rain`, but special patterns control which animations apply. Avoid unrelated telemetry fields in one message: the renderer processes several fields in sequence and later output can overwrite earlier output. A 204 response confirms JSON parsing, not that every field is supported.

Inspect **`GET /api/state`** for current input mode, game, display configuration, active flag, versions, power cap, and the 64 RGB pixels.

## Add a native game decoder

1. Obtain the protocol specification and representative packets. Check packet sizes, version identifiers, byte order, player index, and units before reading fields.
2. Add a stable game ID to **both** settings validators: `handleSettingsSave()` and `handleGameSettingsSave()`. Add its name in `selectedGameName()`.
3. Add the game option and supported display options in `data/index.html`, including `updateDisplayOptions()` and any connection-specific fields.
4. Add packet dispatch in `handleGameUdp()`, or a dedicated UDP socket/handler if the protocol uses another port. Initialize that socket in `setupWeb()` and service it from `loop()`.
5. Follow `handleF1Packet()` / `handleGt7Packet()`: require Wi-Fi input and the selected game, validate the complete packet before decoding, refresh `markWifiTelemetry()` for accepted input, and update game/connection status. Add any heartbeat without blocking the main loop.
6. Convert game data to existing rendering functions or `applyTelemetry()`. Keep USB input, animation, HTTP handling, and the power cap working. Clear game-specific state when switching games.
7. Test valid, truncated, malformed, unsupported-version, and wrong-player packets; then check game switching and the 30-second timeout. Confirm actual packet layout against the game's current specification.

## Add a display or Web UI function

For a new display, follow `fillGear()`, `fillPedals()`, or `fillTyres()`. Update `pixels`, `frame`, `activeFlag`, animation state, and call `showFrame()` consistently. Keep FastLED's brightness and current limiting in place.

Add persistent settings to validation, NVS save/load, `sendState()`, and the UI form together. A new display option also needs the backend display validator and frontend option list. Add manual-preview behavior separately if it should be selectable on Home.

For UI-only changes, edit `data/index.html`, update `data/version.txt`, run **`pio run -e pandasimflag -t buildfs`**, and upload `littlefs.bin`. For C++ changes, build and upload firmware; if API or UI behavior changes too, build and install both images. The firmware version is `VERSION` in `src/main.cpp`.

Before publishing, build both images, exercise changed behavior, check existing USB/Wi-Fi modes, and verify OTA on target hardware. The current release workflow creates a draft when a `dev` pull request is merged into `main`; inspect its images and notes before publishing.

[Flashing](Flashing) · [Web UI and OTA](Web-UI-and-OTA)
