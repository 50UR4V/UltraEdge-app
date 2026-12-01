# 2. Getting started

[← Overview](01-overview.md) · [Contents](README.md) · [Next: Finding your way →](03-finding-your-way.md)

## What you need

- **A supported radio** with UltraEdge firmware. See [Supported radios](#supported-radios).
- **An Android phone**: Android 7.0 or newer with USB host (OTG) support. Most phones made since about 2017 have it.
- **A USB data cable** from the phone to the radio's USB port. Some cables only carry charge; if the radio is never
  detected, try a different cable first.
- *Optional:* a phone mount for the radio.

## Supported radios

UltraEdge is **made for any EdgeTX radio**. Firmware v1.2.2 (production) and v1.3.0 (beta) are ready for 56 EdgeTX
radios and tested in flight on the four below. [Supported radios](https://ultraedge.app/radios)
shows each radio's build. For another language or build option, build your own file with the
[firmware builder](https://github.com/50UR4V/ultraedge-firmware-builder) (a form on GitHub, nothing to install), or ask on
[GitHub issues](https://github.com/50UR4V/UltraEdge-app/issues).

| Radio | Firmware v1.2.2 / v1.3.0 | Full-build fallback ([v1.1.2.4](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.1.2.4)) |
|---|---|---|
| RadioMaster **Pocket** | Companion build | Full build: all EdgeTX menus *plus* UltraEdge |
| RadioMaster **Zorro** | Companion build | Full build |
| FrSky **QX7 / QX7S (not the ACCESS model)** | Companion build | Full build |
| RadioMaster **TX16S** | Full build | Not needed: already a full build |

App 1.8.0 also works with firmware v1.2.2. You then don't get the firmware 1.3.0 features:
[start-up checks on the phone](04-home-monitor-telemetry.md#start-up-checks-and-radio-alerts) and
[the radio protecting a live model](15-safety-and-limits.md#the-radio-protects-a-live-model).

**Companion builds** remove the radio's own model and radio-settings menus. That frees space for UltraEdge, and on a
128×64 screen you'd use the phone for those settings anyway.

The radio still flies and still shows its main view, and you can still pick a model on it. If you open a settings
menu on the radio, it shows:

```
      ULTRAEDGE
 Model & radio settings
 are in the UltraEdge app.
```

> [!NOTE]
> **EdgeTX ↔ UltraEdge:** on a companion build, **stick calibration is done from the phone**
> (System › Hardware › Calibration). If the radio needs
> calibration at boot, it tells you so: *"Connect the phone and calibrate in
> UltraEdge: System > Calibration"*.

## 1. Back up first

Before flashing, copy the whole SD card (especially `/MODELS` and `/RADIO`) to a computer. Flashing replaces the
firmware; EdgeTX converts your models on first load, so keep the backup: going back needs it.

Firmware v1.3.0 is built on the current EdgeTX main line. EdgeTX converts each model to the new format the first time
it loads it, and keeps the old file as a `.bak` copy. To go back to v1.2.2, flash v1.2.2 and restore the SD card
backup you made before flashing v1.3.0.

## 2. Flash the UltraEdge firmware

Download the `.bin` (or `.uf2` for H750 radios) for your radio from the
[latest release](https://github.com/50UR4V/edgetx-ue/releases/latest) (production, app 1.7.1) or the
[v1.3.0 pre-release](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.3.0) (beta, app 1.8.0), and check it against
`SHA256SUMS.txt`.
Flash it with **EdgeTX Buddy** (<https://buddy.edgetx.org>, *Flash local firmware*, radio in DFU mode) or from the
radio's own bootloader (copy the file to `/FIRMWARE` on the SD card, then *Write Firmware*; this works on companion
builds too). The steps for each method, including STM32 DFU tools and `.uf2` radios, are in FLASHING.md on the same
release page.

After flashing, the radio boots into EdgeTX as normal. To confirm what's installed: full builds show
`ultraedge-<radio>` and `UE <version>` on **SYS › Version**; companion builds show the same lines on the **UltraEdge**
screen (open any settings menu on the radio).

## 3. Install the app

Install **UltraEdge** from Google Play.

## 4. First connection

1. **Full builds:** on the radio, set **USB mode** to **Serial** (no question on connect) or **Ask**.
   Later you can change it from the app under System › Radio Setup › Sticks & ports.
   **Companion builds:** nothing to set. The radio connects
   to UltraEdge without asking. See [USB mode on companion builds](#usb-mode-on-companion-builds).
2. Plug the phone into the radio's USB port.
3. Android asks *"Open UltraEdge for this USB device?"*. Tap **OK**. Tick *use by default* to skip the question next
   time. If the radio asks for a USB mode, choose **Serial**.
4. The app shows its start-up screen while it prepares the phone and reads the radio. Then the status pill at the
   top right turns to **ATTACHED**.

| Pill | Meaning |
|---|---|
| **DETACHED** | No radio connected. You can still browse cached models, logs and your library. |
| **LINKING** | Radio found; the app is agreeing a protocol with it. |
| **ATTACHED** | Ready. Edits are written straight to the radio. |

> [!TIP]
> **First plug-in after installing doesn't connect?** Unplug and plug back in once. If Android says *"USB permission
> not confirmed"*, unplug and replug, then accept the prompt.

### USB mode on companion builds
*Firmware v1.2.0 or newer.*

- **Flying days:** plug in and go. The radio connects to UltraEdge without asking. If the cable drops out, it
  reconnects in the same mode by itself, also without asking. Every UltraEdge build keeps the USB mode until you
  switch the radio off.
- **Simulator practice:** press any settings key on the radio (Pocket and Zorro: **SYS** or **MDL**; QX7:
  **MENU**) to open the **UltraEdge** screen, then press **ENTER**. "USB now" steps through **UltraEdge → Simulator
  (joystick) → SD card** and switches straight away, with no need to replug. It lasts until you switch the radio off,
  so your next flying day starts in UltraEdge again.
- **Make it permanent:** hold **ENTER** to save the current mode as the **Default**. **EXIT** goes back.

| Open the screen | Press ENTER | Press ENTER again | Hold ENTER (here on Simulator) |
|---|---|---|---|
| ![UltraEdge screen: USB now UltraEdge, Default UltraEdge](media/radio-ue-screen-1-flying.svg) | ![USB now Simulator](media/radio-ue-screen-2-simulator.svg) | ![USB now SD card](media/radio-ue-screen-3-sdcard.svg) | ![USB now Simulator, Default Simulator](media/radio-ue-screen-4-saved.svg) |
| Flying: the phone app connects. | Simulator: the PC sees a joystick. | SD card: the PC sees the card as a drive. | Saves the current mode as the Default. |

*Simulated screens of a 128×64 radio (Pocket, Zorro, QX7). The version lines show your own build.*

## 5. Calibrate (companion builds, first time)

Open **System › Hardware › Calibration** and follow the two
steps (centre, then move to the extremes). Switch the receiver off first: with firmware v1.3.0 the radio won't start
a calibration while a receiver is linked. See [Calibration](09-radio-settings.md#calibration).

## 6. Learn your way around

Read [Finding your way around](03-finding-your-way.md). Or jump to the
[Recipes](13-recipes.md) if you have a specific job to do.
