# Changelog

*Production = Google Play production, tested in flight. Beta = Google Play open testing, early access to the next
version.*

## v1.8.2 — Production and beta · December 2026
Pairs with UltraEdge firmware **v1.3.1** (every radio). With v1.3.0 the app works as before, and each new radio setting
says "needs newer radio firmware".
- **Radio settings from the app** (firmware v1.3.1). The companion firmware has no radio menus, so these EdgeTX settings
  now live in the app:
  - **Radio clock:** System › Radio Setup › Date, time & GPS › **Set radio clock to phone time**.
  - **Battery calibration** from a voltmeter reading, **voice language** (the phone's call-outs follow it), **default
    channel order** and **backlight off delay**.
  - **System › Analog inputs:** pot, slider and switch types, invert, stick and pot names.
  - **System › Hardware:** serial port modes and power, the internal module, the Bluetooth name, the X-Lite's antenna.
  - **Model › Checklist:** the app shows the model's checklist and releases the radio's checklist check at model load;
    turning it on and making it interactive needs v1.3.1.
  - **Failsafe values** per channel, or **Set all from current outputs**.
  - **RF module detail:** protocol and subtype, receiver number, R9M power, MULTI options, PPM settings.
  - **Telemetry sensors:** every field, and **＋ New sensor**, **Copy sensor**, **Delete sensor**, **Delete all sensors**.
- **Baylink on the AUX port** (firmware v1.3.1): the standard file of every radio with an AUX port carries the AUX
  link: Boxer, GX12, MT12, TX12 MKII, Bumblebee, V14, V14 LCD, X9D, X9D Plus, X9E, X10/X10S, X12S, T15, T16, T18, F16, V16, TX15, GX15, TX16S MK3 and V12. On X9D and X9D Plus, AUX1 is the battery-bay port at RS-232 levels and needs an inverter. The app
  offers **AUX1 port** on any radio that reports one.
- **Wireless mod (AUXMOD)** (firmware v1.3.1): a Baylink soldered to the Bluetooth module's serial port becomes AUX1,
  keeping the module bay free (no Bluetooth trainer). The QX7 file is published; for the Q X7 ACCESS, X9D Plus 2019, X-Lite, X-Lite S/Pro, X9 Lite S and X10 Express, build it with the
  firmware builder's **Wireless mod (AUXMOD)** choice.
- **Switch with QR.** Manage Models › model › **▦ Print QR sticker** makes a sticker with the model's name and receiver
  number. **▦ Switch with QR** in the model switcher reads it with the front camera and switches to that model. For
  ExpressLRS the app can turn on Model Match while the receiver is connected. Stickers come as an A4 sheet or as
  50 × 30 mm labels for a label printer, for one model or every model, and **▦ Show QR on screen** shows the code
  full screen on the phone. Manual chapter 19 covers weatherproofing and how the switch finds the model.
- **USB mode per model:** Manage Models shows a model's own USB mode when it isn't the radio's, and what it does on an
  UltraEdge radio. With firmware v1.3.1 a model set to Storage no longer stops the app connecting over USB.
- **Firmware v1.3.1 starts and stops more reliably:** the wireless link opens after the radio has started, and a
  radio that stops responding restarts and reports where it stopped (shown in Diagnostics).
- **RF card on every model switch:** the confirmation shows the target model's RF modules (type, protocol, receiver
  number, failsafe, power) and warns about a type or protocol change and a shared receiver number. After an ELRS
  switch the app checks the module's settings.
- **Shared receiver numbers flagged** in Manage Models (same module type and protocol), with the next free number.
- **The model list follows the radio.** Models with the same name are told apart, and **⧉ Duplicate on radio** asks for
  a name. Verified on a QX7 over Baylink.
- **Phones without USB host** can install the app and connect over Baylink; the Connect screen says when USB isn't
  available.
- **Fixes:** Model setup's list showed External RF as OFF after a switch to MULTI; Lua `getModule()` now reports the
  MULTI protocol; **Let another phone pair** no longer lets its own phone reconnect straight away, and a failed Bluetooth
  scan is retried with a message; the app says when the Baylink module's firmware is too old to pair
  another phone; the app no longer calls firmware v1.3.1 newer than it knows.
- **Baylink module build 1328** is on ultraedge.app/flash and over the air, so **Pair a phone** on the radio and **Let
  another phone pair** in the app work with the case closed. Verified on a QX7 with an internal module.
- Updates keep your models, files and settings.

## v1.8.1 — Production and beta · December 2026
Pairs with UltraEdge firmware **v1.3.0** (Latest, every radio); v1.2.2 still works, without the v1.3.0 features.
Everything in v1.8.0 below is now in production, plus:
- **UltraSim and Lua tools** open normally again; in the 1.8.0 beta from Google Play they closed as soon as they started.
- **UltraSim** runs its flight model as compiled code inside the app; it flies the same, and aircraft and track packs
  are still downloads.
- **Manage Models › Drive** has a settings button for cloud backup.
- Updates keep your models, files and settings.

## v1.8.0 — Beta · December 2026
*Open testing only; production got all of this in 1.8.1.* Pairs with UltraEdge firmware **v1.3.0** (every radio);
v1.2.2 still works, without the v1.3.0 features.
- **Every flight is recorded on the phone.** While the radio is connected, the app saves each flight's telemetry as an
  EdgeTX log, so a lost model's last position is already on the phone. On by default.
- **UltraRadar** walks you to a downed model on foot by its radio signal (ExpressLRS). Start it from Recovery assist; the app guides
  you with turn and leg cues and restores your transmitter power when you find it.
- **Baylink:** pairing takes one prompt, the module reconnects by itself, and you can use several modules: the one
  switched on connects. With firmware v1.3.0 the radio's ULTRAEDGE screen has Pair a phone and Forget phones.
- **Start-up checks on the phone** (firmware v1.3.0): throttle, switch, failsafe and the other checks show in the app
  and can be cleared there; warnings sound on the radio and the phone.
- **The radio protects a live model** (firmware v1.3.0): while the receiver is linked, the radio refuses risky changes,
  and the app tells you why.
- **Downloads queue up**, with a notice when each one finishes or fails.
- **UltraSim** draws on the GPU: lighting, surface detail, shadows and glow.
- **Focus while flying** silences calls and notifications while you fly or use UltraSim, and turns off again after.
  **Screen follows the radio** keeps the phone's screen on and at full brightness while the radio is linked.
- **Setup Assistants** show a drawing of your model for each question, seen from behind or from the front.
- **Downloads** is a two-pane page with links to each item's original project.
- Telemetry sensors appear in every source list; Lua widgets run in the Home zones; the Home model image has Fit or
  Fill.
- **BLE bay and an external module** (firmware v1.3.0): choosing the BLE bay sets External RF to None, and the old
  module setup comes back when you switch away.
- Updates keep your models, files and settings.

## v1.7.1 — Production and Beta · November 2026
*Production and open testing run the same app again.* Pairs with UltraEdge firmware **v1.2.2**; v1.2.1 still works, and
the app says which features need v1.2.2.
- **UltraEdge goes wireless.** Connect over Bluetooth through an UltraEdge wireless module (ESP32-C3) in the radio's
  module bay: the nano bay of the RadioMaster Pocket and Zorro, the JR bay of the TX16S. On radios with an AUX1 port the
  module can be wired to AUX1 instead (do it yourself). Turn on System › Call-outs and phone › Wireless link and answer
  "Where is your wireless module?"; the radio saves the setting itself. USB always comes first: the app says when the
  radio is on its cable, and Bluetooth comes back when you unplug it. On the QX7 the bay link needs the model's Internal
  RF Off; the app explains it. The module firmware comes through ultraedge.app shortly, as registration opens.
- **Everything from beta 1.7.0 is now in production:** Google Drive backup with optional Google sign-in (now under
  System › Cloud backup, with the backups in an "UltraEdge Backups" folder per radio), 3D flight replay, Recovery assist,
  iNav and ArduPilot logs, Check for firmware update, and Play updates offered in the app.
- **UltraSim**, a quad and wing simulator flown with your radio's sticks, from its own icon in the rail. Tracks and
  aircraft are free downloads in System › Downloads. With firmware v1.2.2 the radio sends the sticks faster over USB.
- **Setup Assistants** (System › Tools): flying wing, V-tail, two ailerons, flaperons and 4-servo crow. Move each stick,
  say what the surfaces do, and the assistant writes the mixes with the right signs.
- **Trims as in EdgeTX.** Home shows each trim's value in µs and follows the model's Display trims; the TX16S shows its
  6 trims. New on the Trims and Outputs pages with firmware v1.2.2: Reset trims, Add all Trims to Subtrims, Copy trims
  and Copy axis to subtrim. Throttle gets Source and Trim switch.
- **An app save leaves the flight alone** (firmware v1.2.2): trims, global variables, running timers and telemetry
  stay as they were on the radio.
- **Missing voice files are spoken.** When a call-out's voice file isn't on the phone, the phone says its words.
- Updates keep your models, files and settings.

## v1.7.0 — Beta · November 2026
*Open testing only; production stays on 1.6.6.* Pairs with UltraEdge firmware **v1.2.1**, as before.
- **Google Drive backup.** Sign in with Google (optional) under System › Cloud backup. Each radio gets its own folder
  for models, flight logs and settings; you choose the sync direction per radio, and restore or replace a model from
  Manage Models. Signing in is only needed for Drive; everything else works without an account.
- **3D flight replay** on satellite maps, with place names and roads, playback speed up to 20×, and a settings panel for
  what's shown. Open a flight log, then 3D replay. Works with EdgeTX, iNav and ArduPilot logs.
- **Recovery assist** estimates where a downed model came down from the end of its log, using the wind at the time, and
  can show your own position next to it (optional, used on the phone only).
- **About radio › Check for firmware update** compares your radio's firmware with the latest release and downloads the
  right file for that radio, with the flashing steps.
- **Play updates:** the app offers a newer Play version itself and restarts only when nothing is being written.
- Optional anonymous install info (asked once) helps with support.
- Updates keep your models, files and settings.

## v1.6.6 — Production · v1.6.7 — Beta · November 2026
- Pairs with UltraEdge firmware **v1.2.1**, as 1.6.4 did. No firmware update needed.
- **Lua works more like on the radio.** Lua screens and widgets animate smoothly, and their call-outs play on Home
  (iNav's armed, GPS and battery call-outs were silent since 1.5.1). Values come back as the radio gives them, so
  iNav shows "14" satellites, not "14.0". Maths such as `atan2` works, and more EdgeTX scripts run.
- **Lua tools** draw sharp and fast and read your sticks live, so StickTime can be flown as a tool.
- **A script that misbehaves can't spoil the session.** A stuck script is stopped with a message and the app keeps
  running. A widget that hits an error stops instead of repeating its call-outs, and starts again when the radio
  reconnects or the model changes.
- **System › Downloads** now reads its list from UltraEdge's public GitHub page, so new entries appear without an app
  update. New: the StickTime simulator and the ExpressLRS V3 and V4 Lua scripts.
- Lua widgets can draw at the widget's own size.
- Updates keep your models, files and settings.

## v1.6.4 — Production · v1.6.5 — Beta · November 2026
- Pairs with UltraEdge firmware **v1.2.1** on both tracks ([GitHub](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.2.1)).
  Firmware v1.2.0 still works; the app then says which features need the update and how to get it.
- **Saves take about a second.** A small change (a weight, a name) is shown at once and saved in the background, with a
  thin line at the top while it runs; nothing locks. The change stays on the phone until the radio confirms it.
- **Special functions work as on the radio.** New function opens the full editor on the first free slot, and you can set
  the function before the trigger or the other way round. The trigger list is the radio's own: switches, trims,
  logical switches, ON, One, flight modes, telemetry, Act and Trn, with Invert. Play Track and Background music list the
  radio's sounds, Play Script only its `SCRIPTS/FUNCTIONS` scripts. The row menu says Clear, which is what it does.
- **Your radio's own names.** The app lists only the switches your radio has, by the radio's names (on a QX7 the fifth
  switch is SF), without a middle position on a two-position switch, and shows inputs by their names (Ail, Ele…).
- **New mix and New input go on the channel you pick**, from the list of channels or inputs without lines, as on the
  radio. Before, New mix added a line to the selected line's channel.
- **System › Files:** the radio's SD card on the phone. Copy files between the radio and the phone, make folders, and
  delete files and empty folders (long-press a folder). The radio's MODELS and RADIO folders are never written.
- **Move a stick or switch to find it**, in every source and switch list: its row is highlighted; tap it to choose it,
  or go back to keep what was there (as on a colour EdgeTX radio).
- **Calibration shows every pot, slider and 6-position switch** your radio has, by its own names. The 6-pos counts 1–6
  as you press its buttons, and the app warns before saving with only some of them. With firmware v1.2.1 a 6-pos that a
  settings reset left uncalibrated works again at start-up (TX16S and similar).
- **QX7 and similar radios are recognised** (STM32F2 radios, with firmware v1.2.1), so each keeps its own lists.
- **Home screens survive the firmware update.** Screens saved while the radio couldn't identify itself (firmware v1.2.0
  on a QX7 and similar) or by an older app come back when the radio first identifies itself. When there is more than one
  saved copy, **Upgrade saved Home screens** lists each with its date and widgets so you pick. Nothing is deleted.
- Back from older versions: the live output bar on each Mixes channel, text fields that stop at the radio's length
  limit, every voice language in Sounds, and model backups that include the radio settings.
- Beta 1.6.5 is the same app as 1.6.4.

## v1.6.2 — Production · v1.6.3 — Beta · November 2026
- Pairs with UltraEdge firmware **v1.2.0** on both tracks ([GitHub](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.2.0)).
  Older firmware works, with a simpler receiver card.
- Pocket, Zorro and QX7 move to the companion build, where the phone holds the menus. Want the radio's own menus? Use
  the [v1.1.2.4](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.1.2.4) full builds.
- New in production from the 1.4 beta: flight-log viewer (charts and GPS track) with automatic newest-first log copy,
  My Radios, Radio Setup in two panes, flight-mode trim modes, curve presets and mirror, live response preview, model
  Trainer mode, timer switch, pre-flight checks (throttle, switches, pots/sliders), GVar values per flight mode,
  telemetry alarms and vario, global functions, New model, the radio's firmware version in About radio and My Radios,
  and the USB mode kept until power-off.
- Beta 1.6.3 is the same app as 1.6.2.

One look everywhere:
- **Model** uses the same two panes as the other model pages, with a one-line summary per section.
- **Bind and range check** show what's happening: a timer, *Receiver connected ✓* when telemetry comes in, the live
  signal during a range check, and only the actions your module supports.
- **System** fits on one screen in three groups (Radio, Models and files, App). **Phone storage** replaces SD Card and
  Sounds, with one Import for scripts, sounds, images and packs. Switches and Calibration sit under Hardware, as in
  EdgeTX. **About radio** shows the firmware version and backs up `radio.yml`.
- **My Radios** fixed: a radio whose firmware can't identify itself no longer uses the last radio's lists; each radio
  can be named or forgotten.
- **Plug into another radio and its models are there.** Every time a radio attaches, the app reads its model list by
  itself (Manage Models and the top-bar list show the progress) and never shows the previous radio's models or
  settings meanwhile.
- **All settings** lists every setting in the radio's own words (Multi-module, Per model, Off) instead of stored
  names, and long values such as the firmware line in My Radios wrap instead of squeezing their label.
- **Switch models from the top bar.** The model the radio is flying shows on every page. Tap it for a short list
  (favourites and recent models first), then **press and hold** a model to switch. A tap never switches, and the radio
  still refuses while the throttle isn't at idle.
- **The app always shows the radio's real model.** After a switch, a refused or unanswered switch, a reconnect, or a
  switch made on the radio itself, the app reads the model again and says so until it knows. Firmware v1.2.0 tells the
  app at once; with older firmware a switch on the radio is noticed within about 2 s by the model's name.
- **Voice packs and iNav Lua in the app** (System › Downloads, or Phone storage › Get packs): the EdgeTX voice pack and
  iNav's Lua telemetry, downloaded only when you ask, with size, version and licence shown first and every file checked.
- **GPS on Value and Big value widgets**, in the radio's own format (degrees-minutes-seconds or NMEA).
- **One change at a time.** While the app writes to the radio (a save, a new mix or input, a model switch, duplicate,
  delete or restore, radio settings, calibration) it shows what it is doing and can't be tapped until the radio
  confirms, so two changes never cross. If a save fails, the card offers Retry, Discard and Diagnostics; unplugging
  mid-save keeps your change on the phone for a Retry.
- **The radio is identified first.** On every connect the app asks the radio who it is before reading anything, so on
  firmware that identifies the radio (all except STM32F2 radios until v1.2.1, see Known issue) one radio's models, Home
  screens and settings never show up on another. The model list in the top bar loads by itself.
- **Report a bug / Request a feature** (System › Feedback): share a bug report with the diagnostic log wherever you
  choose, or open a GitHub issue with your versions filled in. The app sends nothing by itself.

Fixes:
- Changes made in the app could be lost on the radio when you moved to another page while a save was finishing, or
  when a save failed. They are now kept and sent, and the app says when one couldn't be.
- **Home** came back empty after an update or restart on some phones. Your screens are now kept per radio and model,
  and screens saved by older versions are carried over.
- **＋ New mix / ＋ New input** now show progress and open the new line; a refusal says why, with Retry.
- Trim and key beeps on Android sounded like one flat tone and most were skipped. The phone now plays the radio's own
  tones: the pitch follows the trim, with your Speaker pitch and Beep length.
- Model-tab changes could be undone by a later edit on another model page.
- A bind or range check now stops when you leave the page, background the app or unplug.
- Text fields open ready to type.
- **Manage Models** lists the radio's active model first. On a radio with many models it was far down the list.
  A radio that doesn't answer with its model index now also finds models saved as `model1.yml`…`model9.yml`
  (colour radios).
- A radio that offers more than one USB connection still connects: Android picks the UltraEdge serial link.
- The link reconnects faster after a cable blip.
- Lua screens: EdgeTX's full set of key events is defined, so the iNav stick menu no longer opens on any stick move.

Known issue: FrSky QX7 and other radios with an STM32F2 processor (X9D, X9D+, X9 Lite, T12, TX12, T8 and similar) can't
tell the app who they are on firmware v1.2.0, so My Radios and per-radio lists use one shared set for them. Fixed in
firmware v1.2.1.

Updates keep your models, SD card files and settings, including from production 1.3.2. (1.5.0–1.5.2, 1.3.3 and
1.6.0/1.6.1 were built but never released; their changes are included here.)

## v1.4.3 — Beta (open testing) · October 2026
Needs UltraEdge firmware **1.1.22** ([GitHub pre-release](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.1.22), 56
radios). Fixes a Special Function set to play once (1x) replaying every second (the Repeat type-in box turned "1x" into
1 s). Background music stops, pauses and resumes with its switch. New App Settings option to show or hide the mute
button. Companion firmware: the USB mode is set on the radio's UltraEdge screen and kept until power-off ([ENTER]
switches it now, a long [ENTER] saves the default), so a loose cable reconnects without asking. About › Radio firmware
and My Radios show the radio's UltraEdge firmware version, commit and build date. Dev builds install separately as
"UltraEdge Dev". Updates keep the virtual SD card, model screens and settings. (1.4.1 and 1.4.2 were never released.)

## v1.3.2 — Production · October 2026
Pairs with firmware **v1.1.2.3** ([GitHub](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.1.2.3)). Fixes a Special
Function set to play once (1x) replaying every second: tapping the Repeat value and saving turned "1x" into 1 s. Background
music now stops and pauses with its switch (needs firmware v1.1.2.3). New App Settings option to show or hide the mute
button. Diagnostics now record the sounds the radio asks the phone to play and each Special Function's repeat setting. Updates keep
the virtual SD card, model screens and settings. (1.3.1 was never released; its changes are included here.)

## v1.4.0 — Beta (open testing) · October 2026
Needs UltraEdge firmware **1.1.18** ([GitHub pre-release](https://github.com/50UR4V/edgetx-ue/releases/tag/v1.1.18)). Adds companion-only firmware for Pocket / QX7 / Zorro (the
phone holds the menus), a built-in flight-log viewer (charts and GPS track) with automatic newest-first log copy,
My Radios (each radio recognised, separate caches), Radio Setup in two panes, flight-mode trim modes, curve presets
and mirror, live response preview, model Trainer mode, timer switch, pre-flight checks (throttle, switches,
pots/sliders), GVar values per flight mode, telemetry alarms and vario, global functions and New model. Also: model
saves confirmed chunk by chunk ("push out of sequence" fixed), the Special Function list taken from the radio, and the
UltraEdge version on the radio's Version page.

## v1.3.0 — Production (first public release) · October 2026
The hardware-verified v1.2.13 feature set, for Google Play production, with: corrected open-source licence notices
(EdgeTX GPL-2.0-only, UE Protocol MIT, fonts under the SIL OFL), User Manual / issue / firmware links and a tappable
contact in About, and Android app-data backup turned off (matches the privacy policy). Pairs with firmware **v1.1.2**.

## v1.2.13 — Manage Models, restore, full model editing, new Monitor
Manage models on the radio from your phone (select, copy, delete), back them up to a library on the phone and
restore them to the radio. Every model page now has an EdgeTX-matched two-pane editor (inputs, mixes, outputs,
curves, logical switches, special functions, GVars, flight modes). Also: Trainer setup, a Monitor showing your
physical sticks, pots and switches, Back that steps back instead of exiting, per-control calibration display,
phone-side backlight/volume/haptics and many fixes. Needs UltraEdge firmware v1.1.2.

## v1.0.7 — Lua tools in the app
Run EdgeTX Lua tools in the app: ExpressLRS (elrsV3.lua) loads, navigates and edits on the phone with the on-radio
look. Smoother Lua imports (choose Tools / Telemetry / Functions), a clearer full-screen tool view, readable errors,
and the "new input nests in the previous line" bug fixed. Pairs with firmware v1.0.1.

## v1.0.0 — first release (testers)
First public release: connect an Android phone to an EdgeTX radio over USB to edit models, view
telemetry, calibrate, and pull flight logs. See the User Manual to get started.
