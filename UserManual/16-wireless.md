# 16. Wireless (Bluetooth)

[← Safety & current limits](15-safety-and-limits.md) · [Contents](README.md) · [Next: Cloud backup & account →](17-cloud-backup-and-account.md)

*App 1.8.2 and UltraEdge firmware v1.3.1. Firmware v1.3.0 has the bay link on Pocket, Zorro, QX7 and TX16S and AUX1 on
Pocket, Zorro and TX16S only. Firmware v1.2.2 also works, without the radio's **Pair a phone** and **Forget phones** (section 5) and without the
External RF step for the bay (section 3).*

An **UltraEdge Baylink** (the wireless module) in the radio's module bay links the radio and the app over Bluetooth.
Everything you do over USB works the same way: read and save models, telemetry, Lua, flight logs.

The radio still flies on its own. The module only carries the app's messages, exactly like the USB cable does; the
radio checks and saves every change itself.

## 1. What you need

| | |
|---|---|
| **Radio** | **In the bay:** RadioMaster **Pocket** or **Zorro** (nano bay), RadioMaster **TX16S** (JR bay), FrSky **QX7 / QX7S** (JR bay, only with the model's Internal RF Off, section 3). **On AUX1:** Pocket, Zorro and TX16S, the QX7 with the wireless mod, and with firmware v1.3.1 every radio with an AUX port (section 4). **Wireless mod:** radios whose Bluetooth module sits on a serial port (section 4). The **Wireless** column of [Supported radios](https://github.com/50UR4V/edgetx-ue/blob/ultraedge/SUPPORTED-RADIOS.md) says which link your radio's file has |
| **Firmware** | One file per radio, nothing to choose when you flash. Pocket, Zorro and TX16S files carry the bay link and AUX1, the QX7 file the bay link; the files of the other radios with an AUX port carry AUX1 (v1.3.1). A radio with the wireless mod needs its AUXMOD file: the QX7's is published (`-auxmod`), the others are built with the firmware builder |
| **Module** | An UltraEdge Baylink: an ESP32-C3 board in a printed shell that fits the bay ([2-in-1 or Pocket shell](https://github.com/50UR4V/ultraedge-mounts/tree/main/baylink), CC BY-SA 4.0). Do-it-yourself option, a **Baylink on AUX1**: the same kind of board wired to the radio's **AUX1** port, on radios that have one (TX16S, Pocket, Zorro); section 4 has the steps |
| **Phone** | Android with Bluetooth LE. Android asks for **Nearby devices** (Android 12 and later) or **Location** (Android 11 and older, only to find the module) |

## 2. Get the module firmware
The Baylink is flashed once over USB, before it goes into its shell, from a desktop browser (Chrome or Edge) or Android
Chrome on the web flasher, **https://ultraedge.app/flash**. No sign-in is needed. The page asks **where the module will go: Module bay or AUX1
port**; pick the right one, because a Bluetooth update can't change it later (only another USB flash can).

Activating the Baylink is free and happens in the app over Bluetooth, signed in with Google (or by email): the shell
stays closed (section 6). A Baylink that isn't activated still works in this release. Its licence belongs to the module, not to a phone or a
radio.

> [!NOTE]
> The printable shells are in [ultraedge-mounts](https://github.com/50UR4V/ultraedge-mounts) (CC BY-SA 4.0).

## 3. Module in the bay
The bay belongs to the model first. The radio gives the bay to the module only while the current model's **External RF**
is **Off**. A model with an external RF module in the bay, or a trainer that uses the bay (Master/SBUS Module,
Master/CPPM Module), takes the bay back, and the Bluetooth link stops while that model is loaded.

**Turn it on**, with the radio off, the module in the bay, and a model with External RF Off:
1. Switch the radio on and connect the phone by **USB** once.
2. In the app, **System › Call-outs and phone › Wireless link:** turn it on. With it off, the app never uses Bluetooth.
3. The app asks **Where is your wireless module?** Tap **Module bay**. The app sets this model's External RF to
   **UE-BLE**; the radio checks the request, turns its bay link on and saves the setting itself. From then on every model
   with External RF Off shows UE-BLE. Setting External RF back to **Off** on such a model turns the bay link off for the
   radio.

   Or on the radio: open the **ULTRAEDGE** screen (black-and-white radios: hold **MDL** or **SYS**; TX16S: **SYS › Radio
   settings › UltraEdge**) and set **Connect: BLE bay**. On a black-and-white radio a long **ENTER** saves it as the
   default for the next start; on the TX16S use **Save as default**.
   If this model's External RF uses the bay, see **An external RF module in the bay** below.
4. Unplug the USB cable. On the connect screen, tap **Connect over Bluetooth**. The app searches for the module and
   connects. The radio's status line says **Bay on, waiting for phone** until it does.

**An external RF module in the bay (firmware v1.3.0).** If you choose **Connect: BLE bay** on the radio while this
model's External RF uses the bay, the radio sets External RF to Off (its messages call it None) so the Baylink can
connect. The TX16S asks first
(**External RF uses the bay**); the Pocket, Zorro and QX7 do it and show **Ext RF set to None (kept)**. This happens only
while the model is not live (no receiver linked, no bind or range check); otherwise the radio shows **Model live: link
off first** and changes nothing. The radio keeps the model's previous module setup. When you choose a USB mode or
**BLE AUX** again, it offers that setup back: the TX16S asks **Put External RF back?**, the other radios put it back and
show **Ext RF restored**. If you changed External RF yourself in the meantime, the kept setup is dropped. The internal
RF module is never touched.

**Switching models.** Before the app switches to a model that uses the bay (an external RF module or a bay trainer), it
warns you: switching ends the Bluetooth link; reconnect by USB. The radio asks the same before it loads such a model from
its own model list (**ENTER** to continue, **EXIT** to cancel). Switch back to a model with External RF Off and
Bluetooth comes back.

**FrSky QX7 / QX7S: Internal RF Off.** On the QX7 the internal XJT module shares its wire with the bay, so the bay link
runs only while the model's **Internal RF** is Off as well. The app tells you and offers **Turn Internal RF off**. With
Internal RF Off the model has no RF link, so on a QX7 the Baylink is a **bench link**: set the model up, then turn
Internal RF back on before you fly that model (the Bluetooth link then ends). The radio's status line says **Bay: internal RF on** while it blocks the link.

## 4. Module on AUX1 (do it yourself)
On radios with an **AUX1** port the module can be wired to AUX1 instead of sitting in the bay: TX16S, Pocket and Zorro,
and with firmware v1.3.1 also the Boxer, GX12, MT12, TX12 MKII, Bumblebee, V14, V14 LCD, X9D, X9D Plus, X9E, X10/X10S, X12S, T15, T16, T18, F16, V16, TX15, GX15, TX16S MK3 and V12. The AUX link stays dormant until you set AUX1 to UltraEdge (step 2).

> [!NOTE]
> **X9D and X9D Plus:** AUX1 is the battery-bay serial port, at RS-232 levels. The Baylink needs an inverter between
> it and the port.

**Wireless mod (AUXMOD).** On the QX7 / QX7S and, with firmware v1.3.1, the Q X7 ACCESS, X9D Plus 2019, X-Lite, X-Lite S/Pro, X9 Lite S and X10 Express, the Bluetooth module sits on a
serial port inside the radio. A Baylink soldered to that port becomes AUX1, and the module bay stays free for an RF
module. The radio gives up its Bluetooth trainer, and a factory-fitted Bluetooth module is held off (removing it is the
sure way). Flash the radio's AUXMOD file: the QX7's is published (`-companion-auxmod.bin`); for the others, use the
[firmware builder](https://github.com/50UR4V/ultraedge-firmware-builder) and choose **Wireless mod (AUXMOD)**. Only for
a radio that has the mod. Then follow the steps below.
1. Connect the phone by **USB** and turn on **Wireless link** (section 3, step 2).
2. When the app asks **Where is your wireless module?**, tap **AUX1 port**. If AUX1 is off, the app asks the radio to set
   it to **UltraEdge (wireless)**; the radio checks the request and saves the setting itself. If AUX1 is already used for
   something else (trainer, telemetry, GPS), the app says so and changes nothing; change it on the radio if you want
   wireless.
3. On the radio's ULTRAEDGE screen, **Connect: BLE AUX** is offered once AUX1 is UltraEdge.
4. Unplug the USB cable and tap **Connect over Bluetooth**.

**Moving a bay module to AUX1.** You can reuse the same board. Take it out of its shell, flash it again over USB on the
flasher page (section 2) and choose **AUX1 port**, with **Erase the whole chip first** left off. Its registration and
paired phones stay. Then wire it to AUX1 and follow the steps above. Moving it back to the bay works the same way.

**USB always comes first.** Plug the cable in and the app uses it; the app shows **Radio is on its USB cable. Bluetooth
comes back when you unplug it.** Unplug it and the wireless link is used again. The radio never switches links in the
middle of a save.

## 5. Pairing
The module talks only to phones it has paired with, and the link is encrypted. A phone can pair only while the module's
**pairing window** is open, for **2 minutes**:
- after the radio is switched on, while the module has **no paired phone yet** (a new module, or after **Forget
  phones**, below);
- after **Pair a phone** on the radio's ULTRAEDGE screen, **Let another phone pair** in the app, or a short press of the
  module's BOOT button. The phones already paired stay paired.

While the window is open the module's LED blinks fast. It lets in one phone, then closes.

**On the radio (firmware v1.3.0).** The ULTRAEDGE screen shows **Pair a phone** and **Forget phones** while Connect is on
**BLE bay** or **BLE AUX** and the module answers the radio. On a black-and-white radio, move to them with the roller (or
UP/DOWN) and press **ENTER**; **Forget phones** asks again (**ENT again: forget phones**), and **EXIT** cancels. On the
TX16S, tap the button; **Forget phones** asks first (**Forget phones?**). The status line then counts the 2 minutes
down.

**First time:**
1. Turn off Do Not Disturb (Focus) on the phone. Android's pairing request arrives as a notification, and Do Not
   Disturb hides it. The app's own **Focus while flying** stays off by itself while the phone pairs.
2. Switch the radio on and keep the phone close. If more than 2 minutes have passed, choose **Pair a phone** on the
   radio, press the module's BOOT button once, or switch the radio off and on again (a module with no paired phone).
3. Connect over Bluetooth (section 3 or 4). The app lists the UltraEdge modules in range: **Choose your radio's wireless
   module**. Each line says **ready to pair** or **pairing closed**; pick yours (ready to pair, usually the strongest
   signal).
4. Accept Android's pairing request. It is the only one. No pop-up? Pull down your notifications and tap the Bluetooth
   pairing request.

The app **remembers** that module and from then on connects to it without asking. Other pilots' modules at the field
never pop up a chooser; only a module **ready to pair** (a new one, or with its window open) is offered.

**Reconnecting.** Once you have tapped **Connect over Bluetooth**, the app keeps searching while no radio is connected
and shows **Searching for UE-…** with the names of your modules (**Stop searching** ends it). It connects as soon as one
of them is switched on, with no tap. After a drop (out of range, the radio switched off and on), it goes straight back
to the same module. If a link fails right after connecting, the app tries once more by itself, then keeps searching.
**Search now** starts the search over at once and tries every module again, including one held back by a failed pairing
(the search line names it).

**Several Baylinks.** Pair each module once, as above. The app remembers all of them and connects to whichever one is
switched on. With two or more on, it takes the one you chose with **Use this one**, else the one you used last.

**A second phone:** on the phone that is already paired, open **System › Call-outs and phone › Wireless module** and tap
**Let another phone pair**. Or choose **Pair a phone** on the radio. The window opens for 2 minutes; pair the new phone
as above. Meanwhile the paired phone steps aside and shows **UE-… is pairing another phone — reconnects when it's
done**, with **Connect now** to take the link back at once. A module remembers up to 4 phones; when a fifth pairs, the
oldest is forgotten.

**A new phone, the old one lost or reset:** choose **Pair a phone** on the radio (or press the module's BOOT button once),
then pair the new phone.

**Your modules:** **System › Call-outs and phone › Wireless module** lists every module this phone remembers: its name,
serial, radio, when you last used it, its licence and how many of its 4 phone places it uses. Each has:
- **Use this one**: ends the current link and connects to this module, and prefers it whenever it is on;
- **Forget this module**: while the app is connected to it, the module forgets this phone and the phone forgets the
  module, both at once. When it isn't connected, the app only removes it from the list: both keep their pairing, so
  choosing it again connects at once. Neither side ever forgets alone.

**Make the module forget every phone:** on the radio's ULTRAEDGE screen choose **Forget phones** and confirm, or hold
BOOT for **10 seconds**. The module restarts and accepts a new phone for 2 minutes. Every phone has to pair again. Do this when
you sell or lend the module, or when a lost phone must never connect again. Switching the radio on and off does not
clear phones.

**Try it on a friend's radio.** Your friend's radio needs UltraEdge firmware first (stock EdgeTX can't talk to the
Baylink). They back up their SD card and firmware, flash UltraEdge ([FLASHING](https://github.com/50UR4V/edgetx-ue/blob/ultraedge/FLASHING.md))
and can flash their old firmware back later. Then move your Baylink into their bay and use **your own phone**: it
remembers the module, not the radio, so it connects without pairing and shows their models. Their model needs External
RF Off (**Module bay** in the app sets UE-BLE).

**Giving away or selling your Baylink:** make it forget every phone first, and tap **Release this Baylink** (section 6)
to free your slot. Its licence belongs to the module, so it works for the new owner, who can move it to their own name
with **Activate on my account**.

A short hiccup never costs you the pairing. If the module has forgotten your phone and its pairing window is open, the
app pairs again by itself: accept the one pairing request. A problem with one module shows on that module's row and
doesn't stop the app connecting to your other modules. The app says what happened and what to do:

| The app says | What to do |
|---|---|
| **… isn't accepting a new phone** | The pairing window is closed. Press the module's BOOT button once or choose **Pair a phone** on the radio's ULTRAEDGE screen, then tap **Retry**. The app doesn't start a pairing while the window is closed, so no pairing request appears. |
| **… doesn't recognise this phone** | The module has forgotten this phone. Press BOOT once or choose **Pair a phone** on the radio, then tap **Retry**: the app pairs again by itself. |
| **Pairing with … didn't finish** | Tap **Retry** and accept the phone's pairing request (section 5, **First time**, steps 1 and 4) |

> [!NOTE]
> While the window is open, anyone in range could pair first. The window closes after one phone, so you would notice:
> your phone can't pair. Clear the module's pairings and pair again.

## 6. The module page
**System › Call-outs and phone › Wireless module** shows, while you are connected over Bluetooth:
- the module's firmware version, its chip ID and its licence state;
- **Update module firmware**: tap **Get the update file** to open the web flasher's update files
  (ultraedge.app/flash), download the `.ueimg` for your kind of module (bay or AUX1), then tap **Choose image file** and
  pick it. The app checks the file's UltraEdge signature first, and
  the module checks it again before it changes anything. Keep the phone close to the radio and the app open; if the
  update stops, the module keeps its current firmware. The radio link pauses during the update and comes back after
  the module restarts.

A module that isn't activated yet still works in this release; the page says so.

**Flashed before app 1.7.1?** A module flashed with an earlier test build needs one step: on
**ultraedge.app/flash**, download the update file marked for modules still on a test build, install it with **Update
module firmware**, then activate the module again (below). After that, use the normal update files.

### Activate your Baylink
Activation ties the module to your Google account (or your email address) so support can help you and a stolen module
can be blocked. It is free.
1. Connect over Bluetooth and open **Wireless module**. Tap **Activate this Baylink**.
2. Not signed in yet? Tap **Sign in with Google** and pick your account.
3. The module makes its own key, and the app gets the activation code from UltraEdge and writes it to the module. It
   takes a few seconds; keep the phone close to the radio. The private half of the module's key never leaves it.
4. The page shows **✓ Activated** and then **Registered** with its serial number.

The phone needs an internet connection for this. One account can have up to 5 Baylinks. If the app says activations are paused for a
little while, try again in an hour or use email instead.

**By email instead:** tap **Use email instead** (beside Sign in with Google, or after a step that didn't finish).
1. Tap **Email support**. Your email app opens with the activation request filled in; send it. (Or **Copy request** and
   paste it into an email to 50ur4v.x@gmail.com.)
2. You get an activation code back by email. Copy it, tap **Enter activation code**, paste it and tap **Activate**.

Until the code arrives the module works as before. If you tap **Activate this Baylink** again, the module keeps the same
key, so the request you sent stays good. **Make a new request** gives it a new key (only when support asks for it).

### Selling, buying, losing it
- **Bought or were given a Baylink?** Tap **Activate on my account**. It moves to your account at once; the previous
  owner's slot frees up.
- **Selling or giving it away?** Tap **Release this Baylink** and send the email. Your slot frees up; the module keeps
  working for the next owner.
- **Stolen?** Email support with the module's serial or its licence details. It goes on the stolen list that comes with
  the next app update; the app then shows it as reported stolen.
- **Deleting your data** removes your email address and Google account from the record; the module keeps working.

### Licence details for support
**Copy licence details** puts the module's licence card on the clipboard: chip ID, serial, kind, firmware, key set,
licence state, issue date and the licence itself. Paste it into any email to support. Nothing in it is secret: the
licence only works on its own module, and the module's private key never leaves it.

## 7. Power and the settings file (advanced)
The link is **always on at low power** by default: about 0 dBm on air, well below what a typical RC link transmits.
UltraEdge Wireless is **cleared for flight** at the default power: in our RF test the module did not affect the
ExpressLRS link ([test report](https://github.com/50UR4V/UltraEdge-app/blob/main/docs/rf-tests/2026-11-11-tx16s-ble/README.md)).
Range-check your RC link with the module fitted before you fly, as you would after any change to the radio.

On its first start with wireless, the radio writes **`/UE/WIRELESS.TXT`** on its SD card, with a note for each option:

| Line | Default | Meaning |
|---|---|---|
| `arm_switch=` | `none` | A switch that turns the link off while it is on, written as in the model file (`SF2` = SF down, `!SA0`, `L5`). `none` = always on |
| `power_dbm=` | `2` | The module's Bluetooth power. The module uses 3 dB steps and rounds down: `2` gives 0 dBm, `9` gives 9 dBm, `20` gives 18 dBm |

Edit it on a computer (a card reader, or the radio's USB storage mode); the app doesn't write to `/UE/`. The radio reads it again every 5 seconds and never overwrites it.
If you used `/UE/AUXARM.TXT` before, its switch is carried over the first time.

> [!WARNING]
> Raising the power above the default is your choice. Check your RC link's range with the module on, at the power you
> set, before you fly.

## Troubleshooting

| Problem | Try |
|---|---|
| **No UltraEdge radio in Bluetooth range** | Is the radio on, and its Connect line on **BLE bay** (or **BLE AUX** for an AUX1 module)? Is the module powered? Move the phone closer |
| **Radio is on its USB cable. Bluetooth comes back when you unplug it.** | A USB cable has the link. Unplug it to go back to Bluetooth |
| **The radio says Bay used by model RF** | This model has an external RF module or a bay trainer. Load a model with External RF Off |
| **The radio says Bay: internal RF on** (QX7) | Set this model's Internal RF to Off for the bay link (section 3). Turn it back on before you fly that model |
| **Bluetooth permission is needed** | Allow Nearby devices (or Location on Android 11 and older) for UltraEdge in Android's settings |
| **The Bluetooth link to the module dropped** | Out of range, or `arm_switch` turned it off. The app reconnects by itself when the module is back; **Search now** starts at once. An edit that wasn't confirmed offers **Retry** |
| **AUX port used for something else** | AUX1 is set to another mode on the radio. Change it there if you want wireless |
| **Couldn't reach the UltraEdge server** | Check the phone's internet connection and tap **Try again**, or tap **Use email instead** |
| **Activation was refused** (reported stolen, already used for another account, 5 Baylinks already) | The page says why. Tap **Email support** if you think it is wrong. For a request already used, tap **Make a new request** first |
| **The module didn't answer** (activating) | Keep the phone close to the radio and tap **Try again**. If it keeps happening, tap **Share diagnostics** and send the log |
| **This code is for an older request** / **for another Baylink** | Use the code from the reply to your latest request, for this module. Copy the whole code |
| **This module's firmware can't be activated from the app yet** | Update the module firmware first (section 6), then activate |
| **This module's firmware is too old to activate or update over Bluetooth** | Update it once over USB with the web flasher on ultraedge.app (section 2), then activate |
| **Support asked for a new request** | Tap **Make a new request** and send it. The request you sent before stops working |
| **The app doesn't find my module, but another one** | The app connects only to modules it remembers. To add a module, choose **Pair a phone** on that radio (or press its BOOT button once): the app offers it as **ready to pair** (section 5) |
| **No pairing request appears** | Do Not Disturb hides it, or it went to the notifications (section 5, **First time**, steps 1 and 4) |
| **It connects to the wrong radio** | Two of your radios are on. Tap **Use this one** on the right module (section 5), or switch the other radio off |
