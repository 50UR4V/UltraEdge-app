# 5. Model setup & RF

[← Home, Monitor & Telemetry](04-home-monitor-telemetry.md) · [Contents](README.md) · [Next: Inputs, Mixes & Outputs →](06-inputs-mixes-outputs.md)

The **Model** page is EdgeTX's *MODEL › SETUP*. It always shows the model that is **active on the radio**. To work on
a different model, switch to it first (see [Models & backups](10-models-and-backups.md)).
It uses the same two panes as the other model pages:
the sections on the left, each with a one-line summary, and the selected section's fields on the right.

![Model setup](media/model-setup.jpg)

| Section | | Fields |
|---|---|---|
| **Model name** | Edit in place | Up to the radio's name length |
| **Timer 1 / 2 / 3** | Timer page | Name, Mode, **Switch**, Start, Minute beep, Countdown, Persistent, Direction |
| **Trims** | Trims page | Trim Step, Extended trims, Display trims, **Reset** |
| **Throttle** | Throttle page | Reverse, Source, Trim idle only, Trim switch |
| **Pre-flight checks** | Pre-flight page | **Throttle warning**, custom throttle position, the **position each switch must be in**, and **pot/slider** positions at power-on |
| **Other** | Other page | ADC jitter filter, **Use global functions** (whether this model runs the radio's [global functions](08-logic-functions-gvars-modes.md#global-functions)) |
| **Checklist** | Checklist page | The model's checklist text; **Checklist** and **Interactive checklist** (firmware v1.3.1) |
| **Internal RF / External RF** | Module page | Type, protocol and receiver number, RX channels, First channel, **Failsafe**, plus the **receiver card** with Bind and Range test |
| **Trainer** | Trainer page | **Mode** (master/slave and how the radios connect), plus PPM settings for Slave/Jack |

The list shows a summary of each row (for example *"THs 5:00"* for a timer), so you can check a model without
opening anything.

## Timers

![Timer 1](media/model-timer.jpg)

| Mode | Runs when… |
|---|---|
| **OFF / ON** | Never / always |
| **Strt** | From the first time the throttle leaves idle |
| **THs** | Whenever the throttle is above idle (*"motor run time"*) |
| **TH%** | At a speed proportional to the throttle (a fuel-style countdown) |
| **THt** | From the first throttle movement, then keeps running |

**Switch** gates the timer: it only counts while the switch is on (in **Strt** mode, flipping it starts the
timer). Pick it by flipping the switch. Leave it at **---** (none) for a timer that ignores switches.

Set **Start** for a countdown (for example 5:00), **Countdown** to hear beeps or voice as it ends, **Minute beep** for
a call every minute, and **Persistent** to keep the time across power cycles (*Flight* or *Manual* reset).

> [!TIP]
> **Flight timer for a quad:** Mode **ON** + Switch = your **arm switch**. It runs exactly while you're armed. See
> [A flight timer](13-recipes.md#a-flight-timer-that-runs-with-the-throttle).

## Trims

EdgeTX's trim settings, with EdgeTX's own names on every radio:

| Field | Meaning |
|---|---|
| **Trim Step** | How far one trim click moves: Exponential, Extra Fine, Fine, Medium, Coarse |
| **Extended trims** | Trims reach ±512 instead of ±128 |
| **Display trims** | Whether the trim value is shown: **No**, **Change** (for 2 seconds after it moves) or **Yes**. Home follows it ([Trims on Home](04-home-monitor-telemetry.md#trims-on-home)) |
| **Reset** | Sets every trim of every flight mode back to zero, after you confirm. Firmware v1.2.2 |

The app lists as many trims as your radio has: 6 on a TX16S (T5 and T6 as trims and trim switches), 4 on Pocket,
Zorro and QX7. Trim *values* are set with the radio's trim buttons; the app shows them (see
[Flight modes](08-logic-functions-gvars-modes.md)).

> [!NOTE]
> **Saving from the app keeps your trims** (firmware v1.2.2). Trims and global-variable values set on the radio, running
> timers and telemetry stay as they were when the app saves the model. With older firmware the app reads the model
> again before saving if a trim moved on the radio, so a trim isn't lost either.

## Throttle

- **Reverse**: for radios or pilots who use a reversed throttle stick.
- **Source**: what the throttle timers and throttle warnings follow: the throttle stick, a pot or slider, or an output
  channel.
- **Trim idle only**: the throttle trim adjusts idle without moving full throttle (planes and helis).
- **Trim switch**: which trim works as the throttle trim.

## Pre-flight checks

EdgeTX's *Pre-start checks*: what the radio insists on before it starts sending to the model. When you switch the
radio on, or select this model, and something is in the wrong position, the radio shows a warning and waits until you
fix it. That stops a model from starting up armed or at full throttle.

![Model › Pre-flight checks](media/model-preflight.jpg)
![Pre-flight checks: pots & sliders and "Use current positions"](media/model-preflight-pots.jpg)

| Row | Meaning |
|---|---|
| **Throttle warning** | Warn if the throttle isn't at idle. Leave it **on** for anything with a propeller. |
| **Custom throttle position** / **Throttle position** | Warn unless the throttle is at *this* position instead of idle (for example 0% on a centre-sprung throttle) |
| **SA, SB, SC…** (one row per switch) | **No check**, or the position (**Up / Middle / Down**) the switch must be in. 2-position switches have no Middle. |
| **Pots & sliders** | **Off**, **Manual** (warn if a checked pot isn't where you saved it), or **Auto** (warn if it isn't where it was when the model was last used) |
| **S1, S2…** (one row per pot/slider, when not Off) | Turn the check on for that pot or slider |
| **Use current positions** | Put the switches (and, in *Manual*, the pots) where they should be, then tap this. Every checked switch and pot takes its current position. |

> [!TIP]
> **Planes & gliders:** check the **flap slider** or a **rate pot** in *Manual* so a knocked pot can't give you full
> flaps on take-off. *Auto* is handy for a pot you set per flight, such as a gyro gain: it warns only if the pot has
> moved since you last flew.

> [!TIP]
> **Quads:** give your **arm switch** a check in its *disarmed* position. Then the radio won't start sending while
> you're armed, which is the classic "props spin at power-on" accident. Do the same for a throttle-cut switch on a
> plane (*cut* position).

> [!NOTE]
> **EdgeTX ↔ UltraEdge:** this is EdgeTX's switch-warning row. Each switch gets a clear Up/Middle/Down choice instead
> of cycling letters with the scroll wheel, and one "Use current positions" tap replaces EdgeTX's long-press of ENTER
on each switch and each pot. The throttle
> warning only checks the throttle *stick*. Arming is handled by your arm switch and the flight controller (see the
> [arm switch recipe](13-recipes.md#arm-switch-for-betaflight--inav-aux1--ch5)).

## Checklist

A model's checklist is a text file in the radio's `/MODELS` folder, named after the model (EdgeTX's model notes).
**Checklist** shows the text in the app, read from the radio's SD card; if the model has no checklist, the page says
so. This works with firmware v1.3.0 too.

When the checklist is on, the radio holds the model at load until you have read it. The companion firmware has no
screen for the text, so the app shows it with the other start-up checks, and **Continue** releases the radio, as the
radio's key would. With **Interactive checklist**, the lines that start with `=` in the file must be ticked one by one
first.

Turning **Checklist** and **Interactive checklist** on or off from the app needs firmware v1.3.1.

## RF modules: binding, range check and failsafe

Open **Internal RF** (the built-in module, for example ExpressLRS on a Pocket or Zorro) or **External RF** (a module in
the bay).

![Internal RF](media/model-rf.jpg)

| Field | Meaning |
|---|---|
| **Type** | The module protocol: CRSF (ExpressLRS/Crossfire), MULTI, PPM, the FrSky protocols, or OFF. The list is the one your radio's firmware supports. |
| **RX channels** | How many channels to send (8–16) |
| **First channel** | Usually CH1 |
| **Failsafe** | *Not set · Hold · Custom · No pulses · Receiver* (see below). Used by FrSky (ACCST D16, ISRM), MULTI and AFHDS modules; ExpressLRS and Crossfire ignore it. |
| **Bind receiver** | Puts the module in bind mode. Power the receiver in its bind mode as well. |
| **Range test** | Reduced-power range check (walk 30 m away with the model; controls must still respond) |
| **Stop** | Ends bind or range test |

**Module detail** (firmware v1.3.1). Below Type, the page shows the rows EdgeTX's radio menu shows for that module
type and protocol: protocol and subtype (for example XJT D16/D8/LR12, the R9M region, the MULTI protocol and subtype),
the **receiver number**, the R9M's power, the MULTI option, low power and autobind, and the external PPM frame length,
delay and polarity. MULTI protocols are listed by name, A to Z.

The **receiver number** keeps receivers apart: with Model Match a receiver answers only the model with its number. Give
each model on the same module and protocol its own number; Manage Models flags shared ones (see
[Shared receiver numbers](10-models-and-backups.md#shared-receiver-numbers)). Changing the type or protocol re-reads
the page. RF settings can't change while the model is live (a receiver is linked). If the app saves the whole active
model while it is live, the radio keeps its own RF, failsafe and receiver number settings, and the app says so.

ACCESS registration and receiver slots stay on a radio with its own menus for now.

**The receiver card** (with firmware v1.2.0 or newer) shows what the module is doing:

- **Binding… N s**, then **Receiver connected ✓** as soon as telemetry comes in (or a MULTI module reports the bind
  finished).
- **Range check… N s** with the live **signal** reading. After a minute the app asks whether to stop.
- Only the buttons your module supports: EdgeTX has no range check for CRSF (ExpressLRS/Crossfire), and ExpressLRS
  binds from the radio only from version 3.4.
- Leaving the page, putting the app in the background or unplugging the cable stops a bind or range check, so the
  module is never left at reduced power. On older firmware the card shows a timer and all three buttons.

![Binding from the Model page](media/clip-bind.gif)

<sub>▶ [Full-quality clip](media/clip-bind.mp4)</sub>

### Failsafe, explained

| Setting | What the receiver does when the link is lost |
|---|---|
| **Hold** | Keeps the last received positions |
| **Custom** | Moves each channel to a stored position |
| **No pulses** | Stops sending signal. The flight controller (Betaflight/INAV/ArduPilot) sees "no signal" and runs *its own* failsafe. |
| **Receiver** | Uses whatever failsafe is stored in the receiver itself |
| **Not set** | Nothing chosen yet. EdgeTX warns about this on modules that use failsafe (FrSky ACCST D16, ISRM, MULTI, AFHDS), never on ExpressLRS or Crossfire. |

**Custom failsafe values** (firmware v1.3.1). With **Custom**, **Set failsafe** opens one row per channel: a value, or
**Hold** (keep the last) or **No pulses** for that channel. **Set all from current outputs** (EdgeTX's
*Channels => failsafe*) gives every channel of the module its current output: put the sticks and switches where the
model should go when the link is lost, then tap it. Hold and No pulses stay as they are.

> [!IMPORTANT]
> **ExpressLRS and Crossfire (CRSF):** EdgeTX has no failsafe for CRSF modules, so the Failsafe row does nothing here
> and the radio never warns "Failsafe not set". When the link drops, the receiver stops sending and the **flight controller's**
> failsafe takes over. Set that up in Betaflight/INAV (e.g. *Drop* or *GPS Rescue*). For ELRS **PWM** receivers,
> failsafe positions are set in the receiver's own settings (ELRS Lua or WebUI).
>
> **FrSky / MULTI to a plane with servos:** choose **Custom** and store throttle at idle, or **No pulses** if your
> ESC cuts on signal loss. Test it on the bench: switch the radio off and check that the motor stops.

### Binding, by system

- **ExpressLRS:** if transmitter and receiver share the same **bind phrase** (set in the ELRS Configurator), they
  connect on their own. To bind without a phrase, put the receiver in bind mode (three quick power cycles, or its
  button) and press **Bind receiver**. You can also use **[Bind]** in the ELRS Lua (**System › Tools › ExpressLRS**).
- **FrSky ACCST/ACCESS, MULTI:** set **Type** and the sub-protocol, put the receiver in bind mode, press **Bind
  receiver**, then **Stop** and power-cycle the receiver.

See the step-by-step [binding recipe](13-recipes.md#bind-or-re-bind-a-receiver).

## Trainer (buddy box)

**Model › Trainer** sets how *this model* uses a trainer link (EdgeTX's MODEL SETUP › Trainer).

![Model › Trainer](media/model-trainer.jpg)

| Mode | Use it when |
|---|---|
| **OFF** | No trainer |
| **Master/Jack** | You're the instructor; the student's radio plugs into your trainer jack |
| **Slave/Jack** | You're the student; your radio sends PPM out of its jack. Extra rows appear: **First channel**, **Channels**, **PPM frame**, **PPM delay**, **Polarity**. The defaults suit most radios. |
| **Master/SBUS Module**, **Master/CPPM Module** | Student signal arrives through the module bay |
| **Master/Serial** | Student signal arrives on a serial port (wireless SBUS receivers) |
| **Master/Bluetooth**, **Slave/Bluetooth** | Radios with Bluetooth trainer. Pairing is still done on the radio (TX16S). |
| **Master/Multi**, **Master/CRSF** | Wireless trainer through a Multi or CRSF module |

The list shows **only the modes your radio supports** (for example, no Bluetooth on a radio without it). Which stick
the student controls, and how much, is set radio-wide under [System › Trainer](09-radio-settings.md#trainer). Handing
over control is a **Trainer** special function. See the [trainer recipe](13-recipes.md#trainer--buddy-box).

> [!NOTE]
> **EdgeTX ↔ UltraEdge:** the module page combines EdgeTX's Internal/External RF block, and the **Bind** and
> **Range** buttons work the same way. Receiver number / model match, power and packet rate for ExpressLRS live in the
> ELRS Lua, which runs full-size on the phone (**System › Tools**).
