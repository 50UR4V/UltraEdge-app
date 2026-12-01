# 11. Flight logs

[← Models & backups](10-models-and-backups.md) · [Contents](README.md) · [Next: Lua, Tools and Phone storage →](12-lua-tools-sd-sounds.md)

EdgeTX writes a `.csv` log to the SD card while an **SD Logs** special function is active. UltraEdge copies those
logs to the phone and shows them without a PC.

The phone also records every flight by itself, with no SD Logs function and no copying: see
[Recorded flights on the phone](#6-recorded-flights-on-the-phone).

## 1. Turn logging on (once per model)

**Funcs › ＋ New function** → trigger **ON** (always) or your **arm switch** → function **SD Logs** → **Interval**
0.1–1.0 s. Lower intervals give finer detail and bigger files.

> [!TIP]
> Trigger logging from the **arm switch** so you get one log per flight instead of one long log of the model sitting
> on the bench.

## 2. Find and copy logs

**System › Flight Logs**:

![Flight Logs](media/flight-logs.jpg)

- **On the radio · newest first**: the radio's logs, 8 at a time, newest flight at the top. **Load 8 more** fetches
  older ones; **↻ Check for new logs** looks again.
- With **Copy new logs automatically** on (at the bottom of the Flight Logs page), new logs copy to the phone one at a time while the page is
  open. Each row shows *queued*, *copying…* with progress, or *✓ on phone*.
- **Saved on this phone**: logs already copied. **View**, **Share** or **Delete** each one.

> [!NOTE]
> **Copying never blocks the rest of the app.** If you open something that needs the link, such as a model in
> Manage Models, the copy **pauses** and tells you so. It resumes when you come back to Flight Logs.

## 3. View a log

![Flight logs: summary, GPS track, charts](media/clip-flight-logs.gif)

<sub>▶ [Full-quality clip](media/clip-flight-logs.mp4)</sub>

| View | Shows |
|---|---|
| **Flight summary** | Duration, samples, max altitude, max ground speed, max distance, max current, lowest RX/TX battery, link quality and RSSI |
| **GPS track** | The flight path drawn to scale, north up, with the first fix marked |
| **Any column** (Alt, RxBt, Curr, RQly, sticks, switches, channels…) | A chart with **minimum / average / maximum** |

![Log summary](media/log-summary.jpg)
![GPS track](media/log-track.jpg)
![Altitude chart](media/log-chart.jpg)

Everything is worked out on the phone. No upload and no account.

> [!TIP]
> **Lost a model?** Open the last log, go to **GPS track** and look at where the track ends. The end of the track is
> your best search point. To do this, the log must include GPS (enable GPS telemetry on the flight controller and
> [discover the sensors](04-home-monitor-telemetry.md#telemetry)).

> [!NOTE]
> **EdgeTX ↔ UltraEdge:** stock EdgeTX needs the SD card in a PC and Companion's log viewer (or a third-party tool).
> UltraEdge pages logs newest-first, so a card with hundreds of logs stays fast. To keep logs in your own Google
> Drive, see [Cloud backup](17-cloud-backup-and-account.md).

## 4. Import a flight-controller log
*App 1.7.0 beta or newer.*

You can open a log from your **flight controller**, as well as the radio's own logs. It gets the same viewer as a
radio log. Copy the file to the phone first, for example into **Downloads**.

| Flight controller | File | Where to get it |
|---|---|---|
| **ArduPilot** | `.BIN` (DataFlash) or a Mission Planner `.log` export | FC SD card › `APM/LOGS`, or Mission Planner › DataFlash Logs › *Download DataFlash Log Via Mavlink*, or QGroundControl › Analyze Tools › Log Download |
| **iNav** | `.TXT` (blackbox) | FC SD card › `LOGS`, or iNav Configurator › Blackbox › *Save flash to file* |

1. Open **System › Flight Logs** and scroll to **FLIGHT CONTROLLER LOGS · iNav · ArduPilot**.
2. Tap **＋ Import log…** and pick the file, for example from **Downloads**. Pick one file at a time.
3. The app shows *✓ imported …* and the log appears in the list below. **View**, **Share** or **Delete** it like a
   radio log.

The **ⓘ iNav**, **ⓘ ArduPilot** and **ⓘ EdgeTX** buttons show where to find each kind of log and which values
UltraEdge reads from it. The log is read on the phone and never uploaded.

> [!NOTE]
> **"isn't an iNav blackbox, ArduPilot DataFlash or EdgeTX log":** check the file type. An ArduPilot telemetry log
> (`.tlog`) isn't supported; use the `.BIN`. A file that was cut short while copying can also fail; copy it again.
> For the GPS track and replay, the log needs GPS (ArduPilot's default `LOG_BITMASK` includes it; on iNav, turn on
> blackbox logging with a GPS fitted).

## 5. 3D replay and Recovery assist
*App 1.7.0 or newer.* For a log with GPS (radio, iNav or ArduPilot):
- **3D replay** flies the log again on satellite maps, with place names and roads, at up to 20× speed. The first time,
  the app tells you that it loads the 3D engine from Cesium and map tiles from Esri and OpenStreetMap; the log itself
  stays on the phone.
- **Recovery assist** estimates where a lost model came down from the end of its log. **Refine with wind** asks
  Open-Meteo for that day's wind (the app sends only the launch point rounded to about 1 km, and the date). **Show my
  position** adds your own position and distance, after Android asks for location; it is used on the phone only.
  **Navigate**, **Copy** and **Share** hand the search point to an app you choose. **UltraRadar: find it on foot**
  takes you the last stretch: see [UltraRadar](#7-ultraradar-find-a-downed-model-on-foot).

> [!TIP]
> Screenshots of these screens show coordinates and your distance. Blur them before you post one.

## 6. Recorded flights on the phone
*App 1.8.0 or newer.*

While the radio is connected (USB or Bluetooth), the phone saves each flight's telemetry as an EdgeTX log. It is on
from the start; you set nothing on the radio.

- **What it records:** every telemetry sensor the model sends (GPS, altitude, speed, link, battery…), the sticks and
  the radio battery, 5 rows a second. A flight starts 2 s after the receiver's telemetry comes in and ends after 30 s
  without it. A short link drop continues the same file.
- **Where to find it:** **System › Flight Logs › Saved on this phone**. Phone logs end in `-phone.csv` and show
  *recorded on this phone*, or *● recording now* while you fly. **View**, **Share** and **Delete** work as for a
  copied log, and the log opens in the same viewer, 3D replay and Recovery assist.
- **If a model goes down,** its last position is already on the phone. Open the newest phone log and go to
  **Recovery assist**. The file is saved every second, so it is complete even if the app or the link stops.
- **Radio SD logs:** if the model also has an **SD Logs** function, you get both files. The radio's log has more
  columns (switches, channels); both are kept.
- **Space:** above 100 MB, the oldest phone recordings are removed. Logs copied from the radio and imported
  flight-controller logs are never removed. A deleted phone log has no other copy.
- **Turn it off:** **Record every flight on this phone** under **RECORDING** on the Flight Logs page.

> [!NOTE]
> Keep UltraEdge open on the phone while you fly. With the app in the background, it records only as long as the
> phone keeps the app and the link running.

## 7. UltraRadar: find a downed model on foot
*App 1.8.0 or newer.*

Recovery assist gives you a search area. UltraRadar takes you the last few hundred metres by the radio signal. With the
radio at your chest, your body blocks the signal when your back is to the model. The phone turns that dip into a
direction while you turn on the spot.

Open it from a log's Recovery assist with **UltraRadar: find it on foot**, or from **System › UltraRadar** (no log: no
search area or map, the radar where you stand). The radio must be connected and the model's receiver still powered.
The direction comes from the link's `1RSS` sensor, so it needs an ExpressLRS link.

**1. Calibrate (once per field, radio and module).** **RF calibration** walks you through 5 steps:
**Hold the radio like this** (phone flat on the radio, radio at your chest, antenna upright; keep this hold for the
whole search) → **Stand still** → **Walk straight out and back** (about 15 m) → **Turn slowly to the right** →
**Now turn slowly to the left**. It ends with *Ready, expect about ±N°* or *Not ready yet* with what to fix.
**Save as a profile…** names it, for example "Club field TX16S". Next time, pick the profile from the list instead
of calibrating, or tap **New calibration** or **Search without calibration**. **Skip calibration** is on every step.

**2. Walk to the area.** Outside the Recovery assist area the screen is a map (**Walk to the area**). Walk a few steps
in a straight line and the map turns with you. Tap **Satellite picture: off** to turn on Esri imagery (it needs
mobile data). Inside the area the screen switches to **Radar**. Tap the **Mode:** line to hold the map or the radar.

**3. Search: turn, walk, turn again.**
1. Stand still and turn slowly on the spot, one full turn. The turn starts by itself (or tap **Start a turn now**).
2. Turn until the blue line points up, then walk that way, facing forward. The screen gives the leg length.
3. **Turn now** (a buzz and a tone, so you can watch the ground): the leg is walked, the signal dropped, it rose
   (close in), or it is time for a fresh bearing. Turn again and repeat.

A weak dip gives a rough direction. With no dip at all, walk about 15 m in a straight line, any way you like, and
turn again: comparing the spots gives the direction.

**4. Low power search (close in).** At full power the signal is too strong to show a direction near the model.
**Low power search…** reads the module (ExpressLRS), then **Hold to switch to low power**. It sets Dynamic off,
telemetry 1:2 and the first of 100, 25 and 10 mW that is not above your Max Power, then steps between those levels
by itself as the signal changes. It is refused unless the throttle is at idle and the signal is −80 dBm or stronger
(further out, full power is right: keep following the turns); with GPS telemetry, the model must also be still.

> [!WARNING]
> Low power only with the model on the ground and disarmed. If lower power drops the link, the model goes to failsafe.

**5. Found it.** Tap **Found it** at the model. UltraRadar puts the module's power back and reads it back; Back and ✕
do the same. If that fails, the screen says **Power was not restored**: tap **Try again**, or set Max Power and
Dynamic in the ExpressLRS tool on the radio. UltraRadar also restores it the next time it opens with the radio
connected. Never fly with search power set.

**Share the log** sends the search log (calibration, turns, legs and power steps) through the share sheet. It stays
on the phone otherwise; nothing is uploaded and nothing is written to the radio's SD card.

> [!TIP]
> No radio connected? **Run a simulation instead** walks every screen with a pretend pilot, model and module.
