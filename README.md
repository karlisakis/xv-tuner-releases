# XV Tuner — Downloads

Installers and the user manual for **XV Tuner V3**, the ECU tuning and
diagnostics tool for Aprilia SXV / RXV.

**Get the newest version from the [latest release](../../releases/latest).**

| File | For |
|---|---|
| `XV_Tuner_V<version>_Windows_x64_Setup.exe` | Windows 10 / 11 (64-bit) |
| `XV_Tuner_<version>_macOS_arm64.dmg` | macOS 11 or later, Apple Silicon |
| `XV_Tuner_V3_User_Manual.pdf` | User manual |

XV Tuner needs an XV cable and the license file that came with it.

Already installed? The app updates itself: **Tools → Settings → Software Update**.
Updates are digitally signed and verified by the app before they are installed.

Support: support@xvtuner.com — or use **Tools → Diagnostics → Report Issue**
inside the app.

---

## What's new in 3.1.4

**Windows and macOS: [download 3.1.4](../../releases/tag/v3.1.4).**
Already on 3.1.x? The app offers this update itself.

Downloaded 3.1.4 for Mac before 28 December 2026, 23:01 (Riga time)? Please download and install it again. The new file fixes **+ Add gauge**, which did not work while live data was running. The app does not offer this by itself, because the version number is the same.

Downloaded 3.1.4 for Windows before 29 December 2026, 02:30 (Riga time)? Please download and install it again. The new installer has the same **+ Add gauge** fix.

This version is tested in software and against our ECU simulator. Live tuning with the engine running has not been confirmed on a bike yet. If you try it, please tell us how it went: support@xvtuner.com.

### Live tuning while live data runs
- Cylinder Offsets, Idle Fuel Trim and Fuel Offset can be changed while live data is streaming or recording. Each change pauses the stream for a moment, writes, reads the value back from the ECU and resumes. The recording carries on.
- If the ECU will not pause, nothing is written and the app says so.
- Fixed: tuning stayed locked after stopping a recording and live data with the engine running.

### Live Data page
- Choose your own gauges: 1 to 8, in any order. The layout is remembered.
- Each gauge shows its value and a live graph of the last 1 to 30 minutes.
- Values are grouped into Engine, Front cylinder and Rear cylinder. Rarely used channels are under **Advanced channels**.
- Fuel trims are shown in exact ECU steps. The % next to them is an approximation, not yet confirmed on a bike.
- **Reset All** under Cylinder Offsets no longer resets Fuel Offset and Idle Fuel Trim as well.
- Stopping no longer hangs on "Stopping…" when the ECU keeps sending.

### Tools
- TPS wizard: Cancel never writes. It shows the live throttle reading, and unusual values need an explicit "Write anyway".
- Engine hours and key cycles can also be edited on firmware C1XVT_39, and more than once.
- The upload counter says "Not recorded by this ECU" when the ECU keeps no count.

### Maps and Map Editor
- Map files are named after the map, so you can find and send them. Older files are renamed once, at the next start.
- Read from ECU asks first and can be cancelled.
- Compare works between different firmware versions and says which tables cannot be compared.
- You can no longer type into Diff or % cells by mistake.
- Edits in the raw hex view can be undone.
- Escape closes every dialog.

### Reliability
- Windows: more exact cable timing. A late or slow ECU reply could be cut short or mistaken for the next answer, which showed up as checksum errors or "UNKNOWN".
- Windows: ECU backup files are saved correctly when they contain special characters.
- A deleted map no longer comes back at the next start.

### New app icon
One clean icon everywhere, readable at small sizes.

---

## What's new in 3.1.3

**Windows and macOS: [download 3.1.3](../../releases/tag/v3.1.3).**
Already on 3.1.x? The app offers this update itself.

Each change below says what was wrong and why it mattered.

### Map Editor: comparing maps
Testers could not tell what the compare numbers meant.

- **The difference now states its direction.** The screen used to show a blue
  "-3" without saying which way it went, so it could be read either way. It now
  says it in words ("Diff = My Tune − Stock") with a colour legend, numbers
  carry a sign (+2.0), and a **Swap** button reverses the comparison.
- **Percentages on ignition tables are now meaningful.** 2°→6° used to show
  "+200%" while 50°→54° showed "+8%". Degree and offset tables now show the
  change as a % of the table's range.
- **The 3D and 2D views follow compare mode.** They always drew the loaded
  map, even when you were comparing.
- **Maps are shown by name.** A 64-character file fingerprint used to appear
  instead and pushed toolbar buttons off the window.

### Map Editor: editing
These bugs stored a value other than the one you typed, without warning.

- A decimal comma broke edits: Multiply "0,95" set every cell to 0, and "12,5"
  was stored as 12. Comma and dot now both work, and invalid input is refused
  with a message.
- Interpolate spaced values by cell count and ignored the RPM and throttle
  axis. It now follows the axis.
- On/off tables accepted values like "2.0". They now accept only valid settings.
- Switching tables wiped your undo history. Undo is now kept per table.
- The first save of a map lost its name. New **Save as new map** option.
- Typing "-2" into a cell stored +2. "1 2" was pasted as 12. Both are fixed.
- Compare hid one-step differences in large-value tables. It now shows them.

### Maps and flashing
This is the riskiest area: a mistake here can lose a bike's map.

- Renaming a map read from the ECU let Save overwrite the bike's **only
  original map**. The first save of an ECU read now always creates a new map.
- **Upload Anyway** accepted one warning and silently skipped the rest,
  including the solenoid-wiring check. It now lists every warning, and the
  wiring check is never skipped.
- "Map written and verified" could appear when no read-back had run. It now
  appears only after a real read-back.
- After a failed flash and an app restart, the recovery screen forgot which
  map to re-flash. It now remembers.

### Flash recovery and safety
These make an interrupted flash recoverable instead of leaving a bike stuck.

- If a flash was cut off (the app closed or crashed, or the computer lost
  power), the erased ECU was left with **no Recover button**, because recovery
  mode only turned on when a failure was reported. The app now records that a
  flash is in progress, and recovery turns on the next time it starts. The Maps
  page also has a new "ECU silent after an interrupted flash?" entry.
- If an hours or key-cycle write failed after the erase, the app reported the
  ECU as fine and cleared recovery mode. It now stays in recovery.
- The firmware saved to retry that write could be re-used later, after the ECU
  had been flashed with something else. It is now discarded as soon as anything
  else is written to the ECU.
- Recovery could offer a map whose upload you had declined. It now offers only
  a map whose upload actually started, and refuses a map file that has been
  moved or deleted.
- Variant detection could invent a variant from stray text, so the safety
  check compared against the wrong one. It now reads only the real ID fields.
- ECU reads saved before 3.1.3 lost their protection when you edited their
  notes. They keep it now.

### Live data and logging
Logs you could not trust for tuning.

- Settings → "Log STF Data" wrote empty files.
- Stock-firmware bikes showed a fake "-128" fuel correction (and other
  WRD-only values) decoded from empty data. These now show "n/a".
- A recording started in the same second as the previous one overwrote it.
- Rows from one batch shared a timestamp, and screen stalls looked like data
  gaps. Each row now has the time its frame arrived, and data reaches the disk
  every 0.25 s.
- In replay, the cursor showed the **next** sample's value. It now shows the
  value at the cursor.

### Tools
The app reported success when the action had failed.

- "Fault codes cleared" appeared while codes were still present, and a failed
  fault read got a green ✓. Both now report the real outcome and the reason.
- ECU buttons stayed active during live data, then failed or hung. They are
  now disabled, with the reason shown.
- Identity **Read Back** compared against values in the app's own memory. It
  now reads hours and key cycles back from the ECU.
- **Retry** after a failed hours / key-cycle write re-read the ECU, which had
  already been erased. It now re-flashes the firmware saved before the write.
- The TPS wizard never told you to reset the idle screw and throttle cable.
- Write Settings froze the window for 2–4 seconds. It no longer does.
- Engine hours could show one minute low (10h 59m as 10h 58m).
- Keyboard: Tab, Space/Enter and Esc now work in Tools.
- A second message no longer replaces the first: messages queue.
- **Send Report** never sent anything. It is now **Create Report** and tells
  you where to send the file.

### Installer and quality
- **The macOS disk image is now signed** as well as notarized. In 3.1.2 only
  the app inside was signed, so Gatekeeper's check on the disk image failed.
- Every launch logged a warning about the button component, and a missing
  license was logged 11 times. Both are fixed.
- Live-data timestamps on Windows were off by up to 9 ms per frame (the
  Windows clock only steps every 15.6 ms). They are now accurate.
- Holding Enter on a button clicked it repeatedly. Error messages could be
  dropped. Both are fixed.
- Exporting a map could overwrite an existing file of the same name without
  asking. It now asks.
- 711 automated tests pass. Each fix above has its own test.
- **Not yet tested on a bike with a real cable.**
