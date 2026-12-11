# 4. Home, Monitor & Telemetry

[← Finding your way](03-finding-your-way.md) · [Contents](README.md) · [Next: Model setup & RF →](05-model-setup.md)

## Home: your flight screens

**Home** is a set of swipeable screens. The first is the **Instrument** layout: model photo, battery, timer and an
outputs strip. Add as many more screens as you like.

![Home](media/home.jpg)

- **Swipe** left and right between screens.
- The **🔊 / 🔇** button mutes all call-outs at once, for example to silence a repeating alarm on the bench. Your
  phone's own volume isn't touched.
- **Upgrade saved Home screens:** after a firmware update, Home may show this once for a model that has older saved
  screens. Pick a copy and tap **Restore selected**, or **Keep current**. Nothing is deleted. There is no System entry
  for it.

### Trims on Home

The trim bars show where each trim sits and, next to it, its value in **µs** at the output ("+12µs"); a centred trim
shows no number. One trim step is 1 µs for a 100 % input. Beyond ±128 (only with **Extended trims**) the bar turns
amber. Home follows the model's **Display trims** (Model › Trims): **No** hides the values, **Change** shows a value
for 2 seconds after it moves, **Yes** always shows it.

### Editing a screen

**Long-press** a screen to edit it. The edit bar appears:

![Home in edit mode](media/home-edit.jpg)

| Button | Does |
|---|---|
| **Layout** | Full screen, 2 columns, 2 rows, 2×2, 1+2, 2×3, Instrument |
| **Settings** | Top bar on/off, show trims, show sliders, show flight mode; *Set up top-bar widgets…* (three cells: battery, RSSI, a timer, flight mode or any sensor) |
| **＋ Screen** | Add a screen |
| **Reset Home / Delete** | Reset the first screen, or delete this one (at least one screen always stays) |
| **Done** | Leave edit mode |

In edit mode, tap a zone (**＋ Add widget**) to place one of these widgets:

- **Battery**
- **Value** / **Big value**: RSSI, battery or any telemetry sensor
- **Gauge**: with a min and max
- **Timer**: Timer 1, 2 or 3
- **Outputs**
- **Text**
- **Model image**: import one from the phone or use the model's photo
- **Lua script**: a telemetry/OSD script such as iNav OSD (compiled `.luac` packages like Yaapu aren't supported yet). See [Lua](12-lua-tools-sd-sounds.md).

![A Lua telemetry/OSD screen running on the phone](media/photo-osd.jpg)

> [!TIP]
> **EdgeTX ↔ UltraEdge:** on a 128×64 radio you get one small telemetry screen. Here, any EdgeTX Lua telemetry
> screen runs **on the phone** at full size, and colour-radio-style widget layouts work on mono radios too.

## Monitor

A read-only live view of everything the radio is doing: **CH1–CH16** output bars, the **sticks** (labelled for your
stick mode), **pots/sliders** with your radio's real names, and every **switch** position.

![Monitor](media/monitor.jpg)

> [!TIP]
> **Something moves the wrong way, or not at all?** Open Monitor and move the stick or switch. If the output bar
> doesn't move, the problem is in your Inputs or Mixes. If it moves but the servo goes the wrong way, reverse it in
> [Outputs](06-inputs-mixes-outputs.md#outputs). If it moves but the flight controller doesn't see it, check the
> receiver protocol and the flight controller's channel map.

## Telemetry

**Telem** shows a live tile for every sensor the model knows about.

![Telemetry](media/telemetry.jpg)

- **↻ Discover** starts EdgeTX's sensor discovery. Sensors appear as the receiver reports them: RSSI, LQ, RxBt,
  GPS, current and more. Switch the receiver on and wait a few seconds.
- **⚙ Sensors** opens the sensor list, where you can set each sensor's label, unit and precision.
- **⚠ Alarms** sets the link alarms: a **low** and a **critical** threshold for the signal (EdgeTX's RSSI alarms),
  and **Disable telemetry alarms**. The radio names them for your link: **RQly** (link quality, %) on ExpressLRS and
  Crossfire, **RSSI** (dB) on most others. When the signal drops below a threshold, the radio warns, and so does the
  phone.

![Telemetry alarms & vario](media/telemetry-alarms.jpg)

On radios with a vario, the same page sets it up: **Vario source** (a climb-rate sensor such as *VSpd*), the **range**
(the climb/sink rates where the tone tops out) and the **centre** band (where it stays quiet, or plays a steady tone).
Turn the vario on with a **Vario** special function.

> [!TIP]
> **Starting points:** ELRS *RQly* low **70 %**, critical **50 %**. FrSky *RSSI* low **45 dB**, critical **42 dB**.
> Range-check, then raise them if the warnings come too late.

### The sensor editor

*Firmware v1.3.1.* **⚙ Sensors** edits every field EdgeTX has for a sensor: type, ID and instance, ratio and offset,
formula and sources (calculated sensors), filter, logging, persistent, auto offset, only positive, cell index and the
rest. Each sensor shows only the rows its type and formula use, as on the radio.

- **＋ New sensor** adds a **Custom sensor** or a **Calculated sensor** (for example a sum, a cell voltage or a
  distance) in the first free slot.
- **Copy sensor** puts a copy in the first free slot.
- **Delete sensor** and **Delete all sensors** ask first.

Sensors keep their slots: deleting one doesn't move the others, so the special functions and logical switches that use
them still point at the right sensor. On firmware v1.3.0 you can set label, unit and precision, and the app says the
rest needs newer radio firmware.

> [!TIP]
> **No sensors showing up?** The receiver must be bound and powered, and telemetry must be enabled on the link. For
> ExpressLRS, check the *Telem Ratio* in the ELRS Lua (**System › Tools**). Then press **↻ Discover**.

## Call-outs and sounds

UltraEdge plays the radio's sounds **through the phone**: the start-up welcome, number call-outs, Special-Function
tracks and warnings. Phone-side Lua scripts can also speak (`playFile`, `playNumber`, `playTone`).

If a voice file isn't on the phone, UltraEdge **says its words with text-to-speech** instead (for example "acro
mode", in the chosen voice language), for the radio's call-outs and for Lua scripts alike, and reminds you to import the
voice pack (**System › Phone storage › Import**). The app carries the words only; the recorded voices come from the
voice pack.

Mute everything with the 🔊 button on Home or **System › Call-outs and phone › Show mute button**.

## Start-up checks and radio alerts
*Firmware v1.3.0.*

The radio's start-up checks and warnings show on the phone, over any page. Warnings sound on the radio and on the
phone. The radio's own screen keeps showing them too.

- **Checks** (*Throttle not idle*, *Switches not in position*, *Failsafe not set* and the other start-up checks) fill
  the screen until they are cleared. While the radio holds its RF output, the screen says **The radio is not
  transmitting.** Fix the cause on the radio, or clear the check on the phone:
  - **Throttle and switch checks:** press and hold **Hold to clear** for about 1.5 seconds. A tap sends nothing. The
    line under the button says what happens next, for example *The radio will transmit with the throttle where it is.*
  - **Other checks:** tap **Continue**.
  - A check that says **This one clears on the radio.** can only be cleared on the radio.

  The radio beeps when a check is cleared. If the radio refuses to clear it from the phone, the screen says
  **Clear it on the radio.**
- **Notices** (for example *Bind done*) appear as banners at the top. **Dismiss** closes one on the phone and on the
  radio.
- **Conditions** (for example *Signal low*, *Telemetry lost*) show as small labels at the top while they last.

A model switch from the app runs the full start-up checks, and the radio holds RF until they are cleared. See
[Switching models](10-models-and-backups.md#switching-models-top-bar).
