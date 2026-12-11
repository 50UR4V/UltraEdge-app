# 19. Switch with QR

[← Setup Assistants](18-setup-assistants.md) · [Contents](README.md)

*App 1.8.2.* Put a QR sticker on each model. At the field, hold the model up to the phone: the app finds that model on
the radio, shows its RF settings and switches to it with one large button. No scrolling a list with gloves on.

## Make the stickers
Open **System › Manage Models**. The app needs a copy of each model, so open every model once with the radio attached.

| You want | Tap |
|---|---|
| One model, on an A4 sheet | the model › **Print QR sticker** |
| One model, for a label printer | the model › **QR label (50 × 30 mm)** |
| Every model on one A4 sheet (3 × 6) | **QR stickers for every model** |
| Every model, one label each | **QR labels for every model** |
| The code on the phone's screen | the model › **Show QR on screen** |

The PDFs open the phone's share sheet: print, save or send them. 50 × 30 mm is the common label size on Brother, Dymo
and Niimbot printers. **Show QR on screen** shows the code full screen, black on white, for photographing and printing elsewhere,
or for scanning with a second phone.

Each sticker has the code, the model's name and its receiver numbers in plain text ("Ext RX 3"), so you can still read
it without a phone.

**Outdoors:** print on vinyl or waterproof label stock, or cover a paper sticker with clear tape. Put it somewhere flat
that stays clean: the fuselage side or under the wing, not near the exhaust or the prop wash. A scratched or curved
sticker still reads; a torn one may not.

## Switch
1. Tap the **Model** button at the top of the app, then **Switch with QR**.
2. Hold the sticker 15–30 cm in front of the phone's **front** camera. It reads by itself; there is no shutter button.
   The screen goes to full brightness to light the sticker.
3. The app shows the model it found and its RF settings. Tap **Switch**.
4. Power the model. Its receiver connects when its receiver number matches.

The radio refuses a switch while a receiver is connected: switch first, then power the model.

## How it finds the model
EdgeTX has no fixed ID for a model: files are named by slot, and copying or moving a model renames them. So the sticker
describes the model instead: its name, its file name and, for each RF module, the type, protocol and receiver number.
The app compares that with the models on the radio:

1. the same module type, protocol and **receiver number**: the strongest match, and it survives renaming the model;
2. else the same **name**;
3. else the same **file name**.

If several models fit, you pick one. If none fits, the app says the model isn't on this radio.

## Why it is safe
- **The sticker is not a key.** It holds no bind phrase, no receiver ID and nothing that lets anyone take control of a
  model. Anyone who scans it learns only the model's name and receiver numbers, which are printed on it anyway.
- **A scan changes nothing on its own.** It only selects a model already on your radio, and you confirm it with
  **Switch**. The app never changes a model's receiver number from a sticker: if they differ, it tells you
  ("sticker RX 4, model RX 2") and you decide, by re-printing the sticker or changing the number on the RF page.
- **The radio has the last word.** It refuses to switch while a receiver is connected, and its own start-up checks
  (throttle, switches) run after the switch as usual.
- **Model match closes the loop.** With model match on, a receiver connects only to the model with its receiver number.
  The right sticker selects the right model, and the wrong model can't fly that receiver.

## Model match, by system
The receiver number only protects you when the receiver checks it.

| System | What the sticker does | What you do once |
|---|---|---|
| **ExpressLRS** | finds and switches; after the switch, offers to turn **Model Match** on while the receiver is connected | power the model for that step |
| **TBS Crossfire** | finds, switches, checks the number | rebind if you change the number |
| **FrSky ACCST** (D16, LR12) | finds, switches, checks the number | rebind if you change the number (D8 has no model match) |
| **FrSky ACCESS** | finds, switches, checks the number | register and bind once |
| **Multi-protocol** | finds, switches, checks the number where the protocol uses it | rebind if you change the number |
| **Spektrum DSM2/DSMX, FlySky AFHDS3** | finds, switches, checks the number | rebind if you change the number |
| **Ghost, PPM, SBUS** | finds and switches | nothing: these have no model match |

The sticker never binds a receiver.

## If it doesn't work
| You see | Do this |
|---|---|
| "That code isn't an UltraEdge model sticker" | It's another QR code. Print one from Manage Models. |
| "… isn't on this radio" | The model was deleted, or this is another radio. Restore it from your library, or scan on the right radio. |
| "Several models fit this sticker" | Two models share a receiver number and name. Pick one, then give each its own receiver number. |
| A sticker/model receiver number warning | Re-print the sticker if the model is right; else fix the number on the RF page and rebind. |
| The radio refuses the switch | Power the model off and try again. |
| Nothing reads | Hold it 15–30 cm away, flat to the camera; clean the front camera. |
