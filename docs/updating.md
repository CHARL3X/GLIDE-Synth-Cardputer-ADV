# Updating GLIDE

A new build is a file. From 4.0 on, GLIDE Studio installs it in about a
minute over the USB cable. Before that (or without a computer that runs
Chrome or Edge): ten minutes with a card reader, or two minutes over WiFi
through Launcher. Everything you've made survives it.

There's a printable version of this page (Owner's Guide No. 01, the one that
ships in the box with a device) at
[`docs/guides/GLIDE-Updating.pdf`](guides/GLIDE-Updating.pdf).

## Which way to update

| your GLIDE | do this |
|---|---|
| on 4.0 or later, and shows **LINKED** in GLIDE Studio | **From Studio** (below): about a minute. |
| a version before 4.0 | **From Studio too**: press **Update**, pick **GLIDE** when the browser asks, and Studio puts it in update mode, makes room and brings Launcher up to date itself. Or once from Launcher with the card (the rest of this page). |
| will not start, or Studio cannot see it | **Recovery** (near the end). |

The card works like every release before it. After that one update, every
later update can come from Studio.

## From GLIDE Studio (4.0 and later)

Plug GLIDE into a computer with the USB-C cable from its box and open
**studio.atomiccreations.co** in Chrome or Edge. When a newer GLIDE is out, a dot appears on the menu button. Menu, **Your
GLIDE**, **Update GLIDE**, then **Update**. The first time on a computer the
browser asks which device to use: click **GLIDE** (it may be listed
as "USB JTAG/serial debug unit"), then **Connect**. Studio then:

1. saves a backup of the unit's settings on this computer,
2. writes the new GLIDE (keep the cable in),
3. checks every byte, restarts GLIDE, and says "Done. GLIDE is running the
   new version. Your sounds and settings are as they were."

It takes about a minute. GLIDE's own space is written, and Launcher too if
it is out of date (Studio says which). If GLIDE's space is too small for the
new version (true for every unit coming from 3.9), Studio makes room first and
says **Making room**. Your other apps, your sounds and your
settings stay as they are. If GLIDE's screen is on and Studio has not linked,
unplug it and plug it back in: some computers need that after an update. If
your GLIDE already has that version, Studio says so (and offers
**Reinstall**, which repairs a unit that misbehaves).

Updating needs Chrome or Edge on a computer. Not Safari or Firefox; phones
are untested, and updating cannot work on one.

## Before anything else: it only charges switched ON

**A switched-off Cardputer does not charge.** With the switch off the battery
is disconnected from the circuit entirely: the device just runs off the cable,
and the cell ends the night exactly as empty as it started. Slide the switch to
**ON** first, then plug in. That's how M5 built it (their own Cardputer-Adv
documentation says so); it isn't a fault, and nothing is wrong with your device.

It charges slowly (think hours, not minutes), but the 1750 mAh cell lasts a
long time once it is full.

You can leave GLIDE running the whole time it charges. It dims itself after a
while and then drifts into a screensaver, so nothing burns into the panel, and
any key wakes it *and* plays the note. If you'd rather have the screen off,
restart into Launcher, open **CFG**, and choose **charge mode**: a dim battery
percentage and nothing else.

If it has been run completely flat, the battery-only symptom is dramatic: the
Launcher logo shows for a moment, then the device restarts, over and over.
That loop is an empty battery, not a broken unit. Switch **ON**, plug in,
choose **charge mode**, and give it a full hour. A flat battery takes charge
slowly at first, and the on-screen percentage isn't honest while the cell is
empty: it can read full the moment the cable goes in. Trust the hour, not the
number.

### The two triggers, on the top edge

They look identical and do completely different things.

- **Left, marked `BTN RST`**: restarts the whole device. Nothing is lost; your
  sounds and settings live outside the program. This is the
  reliable way back to Launcher, and you'll use it every time you update.
- **Right**: GLIDE's trigger macro while you play (a wah, latched, out of the
  box; settings swaps it for a muffle, a pitch dive, a gate, harmony and
  more). It never restarts anything.

Below 25% the perform screen warns you, and at 10% it blinks red; once it
appears it stays put rather than flickering, so you can trust it. Settings
always shows the exact percentage.

## First, the thing worth knowing

GLIDE runs from the Cardputer's **own flash**, not from the card. You install it
once from the SD card, and from then on it starts the moment you power the
device on. That's the GLIDE tile in Launcher's menu.

Which means a newer `GLIDE.bin` sitting on the card **does nothing on its own**.
The card is where the file arrives; installing is what puts it into the device.
Every step below exists because of that one fact.

## Your sounds are not in the app

Your settings, the sound you're playing and the odometer live in the device's own storage, outside the
program you're replacing. The sounds you save onto the ten slots live on the
card, as files beside your `.gpat` library. Deleting and reinstalling GLIDE
touches none of it.

There is nothing to back up, and nothing to restore afterwards.

## Part one: put the new file on the card

1. **Power the Cardputer off, then pop the card out.** The slot is
   spring-loaded: press the card in until it clicks and it springs back out.
   Power off first: pulling a card out of a running device is how cards get
   corrupted.
2. **Put the card in your computer**, with an SD adapter or a USB reader.
3. **Download the newest build.** The link always points at the latest:
   [`GLIDE.bin`](https://github.com/CHARL3X/GLIDE-Synth-Cardputer-ADV/releases/latest/download/GLIDE.bin).
   Some browsers are suspicious of `.bin` files and ask whether to keep it.
   Keep it.
4. **Drag it into `/apps/` on the card**, replacing the file already there.
   Keep the name exactly `GLIDE.bin`; if your browser saved it as
   `GLIDE(1).bin`, rename it.
5. **Eject the card properly**, then slide it back into the Cardputer until it
   clicks. Ejecting is what guarantees the write finished; skipping it is the
   most common cause of "the new version isn't there".

## Part two: swap the copy on the device

6. **Power on and press any key immediately**, before the GLIDE splash appears.
   That keeps you in Launcher. If the synth starts instead, press the left
   trigger on the top edge (marked `BTN RST`) to restart the device and tap a
   key as it comes back up. Holding `` ` `` inside GLIDE will *not* get you
   here: it restarts GLIDE, and you land back at its splash.
7. **Delete the installed GLIDE.** It's the tile on its own row at the bottom of
   Launcher's menu, drawn in red. Select it and choose *Delete*. This removes the
   program, not your sounds. **Don't skip it:** Launcher doesn't replace an
   installed app, it adds another one. Install without deleting first and you
   end up with two GLIDE tiles and nothing to tell them apart. **Keep GLIDE
   plugged in or charged** until the menu is back: after a delete Launcher
   tidies the rest of its space, and losing power then can leave the device
   unable to start.
8. **Return to that menu**: press any key at the start screen again.
9. **Install the new one:** select **SD** (its hint line reads *Launch from or
   mng SDCard*), open `apps`, select `GLIDE`, and choose *Install*. Let it
   finish; don't power off while it works.

Power-cycle. The splash shows the version top-right. If it's the number you
downloaded, you're done.

## The first start after an update

The first time an updated GLIDE starts, it asks which mode you want. Two cards
sit side by side, and **ADVANCED** is lit: it keeps everything exactly as you
had it, so just press `enter`. `,` and `/` move to **BASIC**, a calmer GLIDE
with the essentials. Not sure? Pick either: you can switch any time with `tab`,
then *Mode*, the first row of settings, and switching never loses a sound or a
setting.

## The shortcut

Launcher can fetch and install a build over WiFi with no computer and no card
shuffling: press a key at the start screen, open **OTA**, join your network,
pick GLIDE. Same result. The card method above stays as the fallback, and is
the only one that works with no network.

## Recovery: when GLIDE will not start or Studio cannot see it

Only needed if Studio cannot put GLIDE in update mode by itself.

1. Unplug GLIDE.
2. Hold the **G0** button and plug it back in. The screen stays dark: that is
   update mode.
3. In Studio: Menu, **Your GLIDE**, **Update GLIDE**, **Update**. If the browser asks, pick
   **GLIDE** (USB JTAG/serial), then **Connect**.

Studio finds GLIDE's place on the unit and finishes the job. If an update was
interrupted (the cable came out), this same path completes it.

## If something goes sideways

| What you see | What it is |
| --- | --- |
| GLIDE starts before you can press a key | Press the left trigger (`BTN RST`) to restart the device, then tap a key as it comes up. Don't reach for `` ` `` inside GLIDE: that restarts GLIDE, not Launcher. |
| No GLIDE in the card's `apps` folder on the device | Wrong folder or a renamed file. It must sit inside `apps`, named `GLIDE.bin`. |
| The version on the splash didn't change | Either the file never finished copying (eject properly), or part two didn't take. Repeating part two is safe. |
| Deleted GLIDE, nothing to play | Nothing is lost: the program is on the card, and your sounds and settings are safe. Go to step 9. |
| Plugged it in and nothing happened | The side switch was off. Slide it to **ON** and plug in again. |
| The computer can't see the card | Try another adapter, reader, or port. If it offers to "repair" or "format" the card, decline. That erases your saved sounds and patch library. |
| Two GLIDE tiles in the menu | You installed without deleting first; Launcher duplicates rather than replaces. Delete both (plugged in or charged), then install once from `SD` → `apps`. Your sounds don't care. |
| The menus don't match the pictures | Launcher moves its labels between versions. The job is the same: remove the installed GLIDE, then install from `SD` → `apps`. |
| Studio says **GLIDE not found** | Studio's screen lists the likely reasons. Use the cable from GLIDE's box (some cables only charge). Try another USB port. Is GLIDE running (not Launcher's menu)? Switch it off, plug it in, switch it on. |
| After an update, GLIDE's screen is on but Studio has not linked | Unplug GLIDE and plug it back in. Some computers need that after an update. |
| **Connected but silent** | Unplug GLIDE and plug it back in. Studio finds it by itself. |
| The browser never asks for MIDI, or the knobs stay asleep | Allow MIDI and SysEx for the page (the icon left of the address bar), then reload. |
| No **Backing tracks** panel | It shows only with a GLIDE linked that has 4.0. Demo shows a sample track (silent). |
| **That device is not a GLIDE in update mode** | Unplug, hold G0 while plugging in, press Update again. |
| Linux: the port will not open | Add yourself to the dialout group: `sudo usermod -aG dialout $USER`, log out and in. |
| **Not updated** with a reason | Nothing was written and GLIDE restarts as it was. The reason says what to do; most often, update with the card (the rest of this page). |
| GLIDE's space is too small for the new version | Studio makes room by itself (**Making room**), or moves GLIDE to free space if another app sits right after it. Only if the device has no free space left does it stop, write nothing and say so: then install once from Launcher (the card). |

Screens in the printable guide are drawn from **Launcher 2.7.2**.
