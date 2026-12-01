# 12. Lua, Tools and Phone storage

[← Flight logs](11-flight-logs.md) · [Contents](README.md) · [Next: Recipes →](13-recipes.md)

UltraEdge has its own **Lua 5.4 engine on the phone**. EdgeTX Lua scripts (tools, telemetry screens, widgets) run on
the phone at full size, while talking to the radio and its RF module over USB.

## ExpressLRS and other tools

**System › Tools** lists the scripts in `SCRIPTS/TOOLS`. Tap one to run it. Below the script are big buttons for the
radio keys: **▲ ▼ ● Enter ☰ Menu Exit**.

![Tools](media/tools.jpg)

With the **ExpressLRS** script you can:

- set **Packet rate**, **Telem ratio** and **TX power** (including dynamic power),
- **[Bind]**,
- turn on **WiFi** for receiver or module updates,
- set **Model Match** (with the receiver number),
- see the **Other Devices** list (receiver, backpack).

> [!TIP]
> **ELRS Lua stuck on "Loading…"?**
> 1. Make sure the module is powered: the model's **Internal/External RF › Type** must be **CRSF**.
> 2. Use the **ExpressLRS.lua that matches your ELRS version**. Get it from the ELRS Configurator or the module's
>    WebUI.
> 3. For an external module, check the baud rate in the radio's hardware settings.

No tools listed? Import `ExpressLRS.lua` (see below) and choose **Tools** as the destination.

## UltraSim (FPV simulator)

**UltraSim** is UltraEdge's own simulator: fly a 5-inch quad or a flying wing on the phone's screen with your radio's
sticks. Open it from its own icon in the rail (the quad, just below **System**), or from **System › Tools › UltraSim**.
It runs only in the app, not on the radio's screen. With firmware v1.2.2 or newer the radio sends the sticks faster over USB,
so the simulator feels closer to a real quad; older firmware works too.

- **Race** the track (laps, best lap, a ghost of your best lap, up to three AI pilots), or fly **Freestyle**.
- **Aircraft** and **Track** pick what you fly. A quad flies the quad tracks, a wing the wing tracks.
- **Settings**: picture, field of view, camera tilt, rates, laps, sound, AI pilots, ghost.
- The picture is drawn on the phone's GPU, with lighting, surface detail, shadows and glow. **Renderer** switches
  between **GPU** and **Software**. **Look** sets the effects (**Auto**, **Plain**, **Lit**, **Shadows**, **Full**);
  **Auto** turns effects down when frames come late and back up when the phone keeps up.

The simulator comes with the app; its **tracks and aircraft are downloads**. Get **UltraSim tracks** and **UltraSim
aircraft** in **System › Downloads** (both, since an aircraft needs a track of its kind). With none installed, UltraSim
says *No tracks or aircraft yet* and **Open Downloads** takes you there. **Remove** on the same page deletes a pack's
files again; your best laps and your own tracks stay.

> [!WARNING]
> **The radio keeps transmitting while you fly UltraSim.** A powered model that is bound to the radio follows the
> sticks. UltraSim warns you when an RF module is on and won't start while a receiver answers. Unplug the model's battery,
> or use a model with both RF modules off.

Your own tracks and aircraft are Lua files in `SCRIPTS/TOOLS/UltraSim/tracks` and `/craft` in Phone storage; copy one of
the downloaded files and change it. A pack that doesn't load is named on UltraSim's menu.

## Telemetry screens & widgets (iNav OSD…)

Add a **Lua script** widget to a Home screen (long-press Home, tap a zone, *Lua script*). Pick an installed script or
**＋ Import script / zip…**. The script draws on a virtual radio screen; **System › Lua screens** sets that screen's size.

**EdgeTX colour widgets** (`WIDGETS/<name>/main.lua`, imported in a zip) are in the same list, after the scripts. A
widget with settings gets **Widget options…**: pick its source, colour, numbers or text there, as in the radio's widget
settings. A changed option restarts the widget. Switch and file options keep the widget's default.
**Double-tap** a Lua zone to open it full screen, where it takes taps and the buttons along the bottom; **‹ Close**
returns to Home.

**What doesn't run on the phone, and why the zone or tool says so:**
- **lvgl screens.** Widgets and tools made for EdgeTX 2.11 and later that build their screen with *lvgl* show "Built
  with lvgl…". Scripts that fall back to plain drawing when lvgl is missing (Betaflight, for example) still run.
- **Compiled scripts.** Packages shipped only as compiled `.luac` files (FM2M, TBS Agent Lite, Yaapu) show "Compiled
  for the radio…". The app needs the `.lua` source. They still run on the radio.
- **Function, mix and RGB LED scripts** (`SCRIPTS/FUNCTIONS`, `SCRIPTS/MIXES`, `SCRIPTS/RGBLED`) are stored by the app
  and run only on the radio.
- **Radio actions.** A script on the phone can't flip a sticky switch, write a telemetry sensor value or set the
  radio's LEDs. Those calls do nothing in the app.
- **Model changes from a script.** A tool in System › Tools can change GVs, curves, logical switches, special functions
  and flight-mode names. When you close it, the app lists the changes and asks before saving them to the model. It can't
  change the RF module or the outputs (reverse, limits), and Home screens and widgets can't change the model at all.

**Phone storage, not the radio's SD.** A script that reads or writes files works on the app's own SD folder (*Phone
storage* below). A log viewer sees the logs you copied to the phone, and a logger writes on the phone while its screen
is open.

## Files

**System › Files** shows the radio's SD card (firmware v1.2.1 or newer). Copy files between the radio and the phone,
make folders, and delete files and empty folders (long-press a folder).

- The app writes only to SOUNDS, SCRIPTS, WIDGETS, IMAGES, THEMES and LOGS. It never writes to MODELS or RADIO.
- With firmware v1.3.0 the radio refuses changes in SCRIPTS and WIDGETS while the model is live. See
  [The radio protects a live model](15-safety-and-limits.md#the-radio-protects-a-live-model).
- It doesn't write to LOGS while the radio is recording a flight log.
- Don't change files that a running Lua script is writing.

## Phone storage

**System › Phone storage** is the phone's own UltraEdge folder: the scripts, sounds and images the app uses. These
files are on the phone, not on the radio's SD card.

![Phone storage](media/sd-card.jpg)

- Folders on the left: Telemetry scripts, Tools, Function scripts, Mix scripts, Sounds (your voice language) and
  Images. Files on the right; tap one to **Play** (sounds), **Run** (tools), **Share** or **Delete**.
- **Import** takes any file and puts it in the right place: a `.lua` asks which script folder, a sound goes to
  Sounds (converted if needed), an image to Images, and a `.zip` voice or script pack unpacks into its folders.
- Copied flight logs and model backups have their own pages: [Flight Logs](11-flight-logs.md) and
  [Manage Models](10-models-and-backups.md).

> [!NOTE]
> The radio itself plays only `.wav` files from its own SD card. The phone plays the call-outs it gets from the radio.
> If a voice file is missing, the phone **speaks it with text-to-speech** so you still hear the warning. Import the
> matching voice pack to get the real voice.

> [!TIP]
> **"Track list is empty" / call-outs say the wrong thing:** the voice pack must be in a folder that matches your
> language (`SOUNDS/en`, `SOUNDS/de`…). Import the pack again with **Phone storage › Import**.

> **Beeps** (trims, keys, timers) play on the phone the way the radio makes them: a trim beep rises and falls with the
> trim, using the radio's **Speaker pitch** and **Beep length** (Radio Setup › Sound). *Trim centre* and the other
> spoken system sounds come from the voice pack.

## Downloads

**System › Downloads** (also **Phone storage › Get packs**) fetches packs into Phone storage. The page has two panes,
like Inputs and Mixes. On the left is the download list, grouped by kind, with a **search box** (type
"czech", "elrs" or "glados"). On the right is the item you tap. The groups:

- **Voice packs**: EdgeTX's spoken call-outs for the phone, one row per language and voice. The voice for your
  call-out language is listed first.
- **Lua tools**, such as the **StickTime** FPV simulator and the **ExpressLRS** configuration tools (run them from
  **System › Tools**).
- **Telemetry**: the **iNav Lua telemetry** screen and its tool.
- **UltraSim**: **UltraSim tracks** and **UltraSim aircraft** for [UltraSim](#ultrasim-fpv-simulator).

For the selected item the right pane shows what it is, its **author**, **licence**, **version** and **size**, and
what is **on this phone**, then one action:

- **Download** when it isn't on the phone yet,
- **Update to …** when the list has a newer version than the one on the phone (the row on the left says **Update**),
- **Download again** when it's up to date, and
- **Remove**, which asks first and then deletes exactly the files that download put on the phone, nothing else.

You can ask for more downloads while one is running. They queue and run one at a time, in the order you asked. While
the queue runs, a **Queue** group heads the list: the running download, then the waiting ones. A waiting item says
*Waiting. Starts after n other downloads.* **Cancel** takes a waiting item off the queue, or stops the running one
(it picks up where it stopped next time) and starts the next. **↻ Refresh** and **Remove** are hidden while the queue
runs. The queue keeps running when you leave the page.

Each finished download shows a short notice at the top right of any page (*✓ name downloaded*). A failed one shows
its reason and **↻ Retry**, which puts it back in the queue; on the Downloads page the item says **Failed** with
**↻ Try again**.

Downloads keep a record of what they installed. Something you downloaded with an app before 1.8.0 shows **version
not recorded** and has no **Remove**; download it once more and both work.

Each item ends with a **Source** link to the project's own release page (for example *github.com/juricabi/sticktime ·
release v1.11.0*). Every file comes from that release, at a fixed version, and is checked against its published
checksum before it is installed. The list of what you can download is read from UltraEdge's public GitHub page each
time you open the page, so new entries appear without an app update; offline, the page shows the last list it read.
Nothing about you or your radio is sent.

On a full build the radio plays sounds and runs Lua from its own SD card, so it needs the pack there too. Each item's
**On the radio** note says how: download the same file from its **Source** page, then unzip it to the top folder of
the radio's SD card (a single ExpressLRS `.lua` goes in `SCRIPTS/TOOLS/`).
