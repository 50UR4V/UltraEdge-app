# 9. System

[← Logic, Functions, GVars & Flight modes](08-logic-functions-gvars-modes.md) · [Contents](README.md) · [Next: Models & backups →](10-models-and-backups.md)

**System** holds everything that isn't part of one model.
It fits on one screen, in three groups. Each card shows a live
one-line status, so the screen is also a quick check of the radio, the phone and the app.

![The System screen](media/system.jpg)

| **Radio** (as in EdgeTX) | **Models and files** | **App** (this phone only) |
|---|---|---|
| Radio Setup | [Manage Models](10-models-and-backups.md) | Call-outs and phone |
| Global Functions | [Flight Logs](11-flight-logs.md) | My Radios |
| Trainer | [Tools](12-lua-tools-sd-sounds.md) | Lua screens |
| Hardware (with Switches, Calibration and Ports) | [Files](12-lua-tools-sd-sounds.md#files) | Diagnostics |
| Analog inputs (firmware v1.3.1) | [Phone storage](12-lua-tools-sd-sounds.md#phone-storage) | [Feedback](14-troubleshooting-faq.md#getting-help) |
| About radio | [Downloads](12-lua-tools-sd-sounds.md#downloads) | About and licences |

Radio cards are dimmed until the radio is attached. **Analog inputs** shows only when the radio's firmware describes it
(v1.3.1).

With firmware v1.3.0 the radio refuses some of these changes while the model is live (stick mode, USB and AUX1
mode, starting a calibration); see [The radio protects a live model](15-safety-and-limits.md#the-radio-protects-a-live-model).

## Radio Setup

EdgeTX's *RADIO › SETUP*, in two panes: pick a section on the left; its fields appear on the right.

![Radio Setup › Sound](media/radio-setup.jpg)

| Section | Fields |
|---|---|
| **Sound** | Beeps mode, volume, beep volume and length, speaker pitch, wav volume |
| **Haptic** | Haptic mode, strength, length |
| **Alarms** | Battery low voltage, inactivity timer, RTC warnings |
| **Backlight** | Mode, **backlight off delay**, brightness, keys backlight |
| **Date, time & GPS** | **Radio clock**, timezone, adjust clock from GPS, GPS format |
| **Startup & language** | **Voice language**, silent boot, country, units |
| **Sticks & ports** | **Stick mode** (Mode 1–4), **default channel order**, **USB mode** (Ask / Joystick / Storage / Serial), jack mode |

The rows in bold, apart from Stick mode and USB mode, need firmware v1.3.1. On v1.3.0 the app shows "needs newer radio
firmware" in their place.

### Radio clock

The companion firmware has no Date and Time menu, so you set the clock from the app. **Date, time & GPS** shows the
**Radio clock** and the **Phone clock** side by side. **Set radio clock to phone time** sets the radio to the phone's
local time. Do it again after a change to or from summer time, or after the radio's clock battery was replaced.

### Voice language

**Voice language** is the radio's language setting. The phone speaks the call-outs with this language's voice pack
(**System › Downloads**), and **Call-outs and phone › Voice language** follows it. The radio itself keeps English:
the UltraEdge firmware carries only EdgeTX's English voice.

> [!TIP]
> **Using the radio as a simulator joystick?** Set **USB mode** to **Ask**. When you plug into a PC you can pick
> *Joystick*; when you plug into the phone, pick *Serial*. If USB mode is set to *Joystick*, UltraEdge can't connect.
> **Companion builds:** use ENTER on the UltraEdge screen instead
> (see [USB mode on companion builds](02-getting-started.md#usb-mode-on-companion-builds)).

## Global Functions

Special functions that run for every model. See [Global functions](08-logic-functions-gvars-modes.md#global-functions).

## Trainer

![Trainer](media/radio-trainer.jpg)

For each stick (Ail, Ele, Thr, Rud): **Mode** (*Off* = ignore the student, *+=* = add the student's input to yours,
*Replace* = the student flies that stick), **Source** (which trainer channel) and **Weight**. Under *Trainer input*,
**Calibrate trainer input** centres the student's sticks.

The *trainer mode* (master/slave, jack/Bluetooth/Multi) is a per-model setting:
[Model › Trainer](05-model-setup.md#trainer-buddy-box). You hand control over with a **Trainer** special function on
a momentary switch. See the [trainer recipe](13-recipes.md#trainer--buddy-box).

## Hardware

LCD contrast (black-and-white radios), **Battery**, Bluetooth mode, the warning switches (alarm, memory, RSSI-off) and FAI
mode. It also holds Switches, Calibration and, with firmware v1.3.1, the ports, as in EdgeTX.

### Battery

The radio's battery reading can be a little off. Measure the battery with a voltmeter, type the reading into
**Voltmeter reading**, and the radio sets its calibration so it shows the same. Firmware v1.3.1.

### Ports

*Firmware v1.3.1.* Select the internal module, Bluetooth or a serial port to set it up as in EdgeTX's Hardware menu.

| Row | Meaning |
|---|---|
| **Internal module** | The internal RF module's type (and its baud rate where it has one). Changing it starts the current model's internal RF settings afresh, as on the radio; the app asks first. |
| **Bluetooth name** | The name the radio's Bluetooth module shows to other devices. EdgeTX applies it when the module starts (switch Bluetooth off and on, or restart the radio). |
| **Serial ports** (AUX1, AUX2 and USB VCP, as your radio has them) | The mode of each port (only the modes your firmware has) and, where the radio has it, the port's power. Check what is connected before you change a mode or switch the power off. |
| **Antenna** (X-Lite) | Internal or external antenna. Choose external only with an antenna fitted to the external connector. |

The port that carries the UltraEdge link (USB, or AUX1 for the wireless module) can't be changed while the link runs
through it: change it over the other link, or with the USB cable unplugged. Ports, the internal module and the antenna
can't change while the model is live (a receiver is linked).

### Switches

Give each physical switch a name (up to 3 characters), for example **ARM** for SA. The name then appears in pickers
and on the radio instead of "SA".

### Calibration

Guided stick, pot and slider calibration, driven from the phone:

1. **Step 1 · Center:** leave the sticks centred and the pots in the middle, then tap **Set centre**.
2. **Step 2 · Move to extremes:** move every stick, pot and slider through its full range, then tap
   **Save calibration**.

**Cancel**, or leaving part-way, restores the previous calibration.

> [!IMPORTANT]
> On **companion builds** (black-and-white radios such as Pocket, Zorro, QX7) this is **the** place to calibrate; the
> radio's own calibration menu isn't there. Recalibrate after flashing new firmware or replacing a gimbal.

## Analog inputs

*Firmware v1.3.1.* EdgeTX's hardware setup for the sticks, pots, sliders and switches, on its own **System** card.

| Section | Fields |
|---|---|
| **Sticks** | A name for each stick |
| **Pots and sliders** | Type (the EdgeTX choices for your radio), **Invert**, and a name |
| **Switches** | The type of each switch, as in EdgeTX |

Leave a name empty for the radio's own label. Recalibrate after changing a type (**Hardware › Calibration**). Types and
invert can't change while the model is live (a receiver is linked).

## About radio

The radio's own Version page: **FW**, **Version** (`UE …`), **Git**, **Built** and the EdgeTX base. Include these
when you report a problem. Also here:

- **radio.yml:** a read-only overview of every global setting, as the radio stores it.
- **Back up radio settings:** shares the radio's `radio.yml` file. Keep it with your model backups.
- **Check for firmware update:** asks GitHub for the newest UltraEdge firmware (the release marked Latest). When it has
  a newer file of the same kind (companion or full) for your exact radio, **Download** saves it in Phone storage ›
  FIRMWARE after checking its SHA-256 and that the file is for your radio; then **Share the file…** and follow the
  steps on the page (copy it to the radio's SD card, flash it from the EdgeTX bootloader). The app never writes the
  firmware to the radio itself. A radio whose firmware doesn't say which radio it is: pick your radio from the list
  and confirm it (check the name on the radio; the Q X7 and the Q X7 ACCESS need different files).

## Call-outs and phone

Settings for this phone only; the radio's own sound, backlight and haptic settings are in Radio Setup.

- **Show mute button:** shows the 🔊/🔇 button on the flight screens. Turning it off also un-mutes.
- **Call-out volume:** voice and beep call-outs on the phone.
- **Voice language** and **voice pack:** the pack lives in [Phone storage › Sounds](12-lua-tools-sd-sounds.md#phone-storage).
- **Vibration strength:** haptic feedback on the phone.
- **Screen follows the radio** (on by default): while a radio is connected, UltraSim is open or a 3D replay plays, the screen stays on at **Brightness while flying** (Auto = the phone's own). Switch the radio off and the phone goes back to its own brightness and screen timeout, then locks as usual. Switch the radio on again and unlock the phone once: UltraEdge reconnects by itself. Off: the screen stays on whenever UltraEdge is open.
- **Focus while flying** (Android 10 or newer): while UltraSim is open or a radio is connected, calls and notifications don't pop up over the screen; starred contacts, repeat callers and alarms still ring. The first time a radio connects, UltraEdge offers to turn it on.
- **Connectivity:** UltraEdge uses the internet only when you ask: **System › Downloads** for a voice pack or a Lua script, and **About radio › Check for firmware update**. Everything else runs over USB.

## My Radios

*Firmware v1.2.0 or newer.*

![My Radios](media/my-radios.jpg)

Every radio this phone has connected to, identified by a fingerprint of its processor's **unique ID**, which never
changes, even after a firmware update or an SD-card swap. The list shows which one is **● attached**. Select a radio
to **name** it, see its last firmware, when it was first and last seen and what's kept for it on the phone, or
**Forget** it.

Each radio's model list and flight-log list are kept separately, so plugging in a different radio never shows the
previous radio's models or logs. A radio whose firmware can't identify itself shows as **Attached radio · unidentified** and
uses the shared lists: the v1.1.2.x full builds, and on v1.2.0 the QX7 and other STM32F2 radios (X9D, X9 Lite, T12,
TX12, T8 and similar; fixed in firmware v1.2.1). Only a short fingerprint is stored on the phone; the
processor ID itself is never stored or sent anywhere.

## Lua screens and Diagnostics

- **Lua screens:** the virtual-screen size Lua telemetry scripts draw on (small colour radio, Horus-class, large),
  and your phone's real panel metrics.
- **Diagnostics:** link status, protocol, SD content, and the app's log. **Share log** sends it to support; attach it
  to any bug report.
