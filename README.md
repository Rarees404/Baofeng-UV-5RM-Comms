# Baofeng UV-5RM Comms

A complete kit for running custom firmware on a **Baofeng UV-5RM (hardware variant 5RHNRF)**: a prebuilt firmware image with Motorola-style tones, a set of on-radio apps, a boot logo, a browser-based channel programmer, and the Python tools to back up, flash and verify everything over the normal programming cable.

> **Read this first**
> - The firmware image is built for the **5RHNRF** board only (AT32F421 MCU, KDH bootloader). The tools were verified against stock firmware **5RHNRF v0.21**. Do not flash it to other UV-5RM variants or other radios.
> - Flashing replaces the stock firmware. **Back up the factory calibration before you flash** (step 2). Once the custom firmware is running, the stock read protocol no longer answers.
> - You are responsible for transmitting legally. The built-in transmit plan follows US allocations (see [Frequency coverage](#frequency-coverage)); several of those ranges are not available to amateurs or licence-free users in other countries.
> - No warranty. See [Licence](#licence).

## What is in the repository

Folder names are Romanian; the numbers follow the order you use them in.

| Folder | Meaning | Contents |
|---|---|---|
| `1_firmware/` | firmware | `UV-5RM_5RHNRF_Motorola_TPT_v4.BF`, the application image to flash |
| `2_unelte/` | tools | Python scripts: stock backup, bootloader probe, flasher, app installer |
| `3_aplicatii/` | apps | Nine `.app` overlay packages that run on the radio |
| `4_logo_craniu/` | skull logo | Boot logo (PNG and raw RGB565) and the script that uploads it |
| `5_programare_canale/` | channel programming | `AR-5RM_CPS.html`, a single-file channel and appearance programmer |
| `6_sursa_GPL/` | GPL source | The source patch against the upstream firmware, plus the GPLv3 text |

## Features

### Firmware (`UV-5RM_5RHNRF_Motorola_TPT_v4.BF`)

A build of the open `bf5rh-fw` Rust firmware for the UV-5RM with the changes in `6_sursa_GPL/motorola_tpt_5rhnrf.patch` applied:

- **Motorola mode.** The `ROGER` setting's `MDC1200` option is repurposed. With it selected:
  - **Talk permit tone** on PTT press: the four-note MOTOTRBO-style chirp (G5 C5 G5 E5, about 40 ms each, each note with its octave) plays on the local speaker before the transmitter keys. It is never transmitted, and it only plays when transmit is actually allowed on that frequency in FM.
  - **End-of-transmission tone** on PTT release: 660 Hz then 520 Hz, 45 ms each, sent over the air so the other station hears it. This replaces the real MDC1200 burst.
  - **Channel-free tone**: a short 660 Hz note on your speaker when the station you were receiving stops, so you know the channel is clear. It is skipped for noise blips (the squelch must have been open at least 0.4 s), while monitor is held, and while transmitting.
- **TX inhibit is remembered.** The upstream firmware forces `TXINH` on at every power-up. This build keeps whatever you saved. A radio that has never been configured still starts with transmit inhibited, and band limits always apply.
- **Boot logo at power-up.** The logo stored in SPI flash is painted full screen and held for 0.8 s. The startup tune stays removed.
- **App arena pinned in RAM**, so the prebuilt apps in `3_aplicatii/` (linked at a fixed RAM address) load correctly on this build.

From the base firmware you also get an app launcher, 1000 memory channels with 12-character names, FM/NFM/AM (plus USB receive), dual watch, VOX, CTCSS/DCS including cross tones, and preset scan ranges (weather, air, railroad, repeaters, FRS/GMRS/MURS, custom range).

### Apps (`3_aplicatii/`)

Apps are `OVL1` overlay packages stored in the radio's SPI flash, in **8 slots of 32 KB** each. The repository ships nine packages, so not all of them fit at once.

| File | Name on radio | What it does |
|---|---|---|
| `SETTINGS_AR5RM_DAYNIGHT.app` | SETTINGS | The settings menu (radio, audio, scan, display, beep, VOX, roger/ANI, side-key assignments), with Classic/Blue/Purple/Sun themes and an automatic day/night theme |
| `chanmgr.app` | CHAN MGR | Create, edit and delete channels on the radio: frequency, name, shift/offset, CTCSS, power, wide/narrow, scan |
| `spectrum.app` | SPECTRUM | Spectrum display with pan, step and dBm readout |
| `bandsweep.app` | BAND SWEEP | Sweeps VHF, UHF, air band, 220, 350 or a custom range in 12.5/25 kHz steps and shows received level |
| `searchqt.app` | SEARCH/QT SCAN | Finds a nearby transmitter's frequency, and scans for the CTCSS/DCS tone in use |
| `rptfinder.app` | RPT FINDER | Waits for repeater traffic, checks the standard-offset input, reads the tone, and saves the result to a channel |
| `foxhunt.app` | FOX HUNT | Signal-strength direction finding with closer/farther feedback and a distance estimate |
| `fm.app` | FM | Broadcast FM receiver with seek and station save |
| `text.app` | TEXT | Short text messages between radios with T9-style entry, delivery confirmation and a message log |

### Channel programmer (`5_programare_canale/AR-5RM_CPS.html`)

One self-contained HTML file. It talks to the radio through the browser's Web Serial API, so nothing needs installing, but it only works in **Chrome or Edge on a desktop**.

- Read the radio, edit channels in a table, search, and show only channels that differ from the radio.
- Open and save **CHIRP-format CSV** files. Rows you did not edit are saved back byte for byte.
- Per channel: name (12 characters), receive frequency, simplex / offset up / offset down / receive only, CTCSS tone, tone squelch or DCS with polarity, FM/NFM/AM, power (High / Mid / Low), scan include, and a note kept only in the CSV.
- Channels whose transmit frequency falls outside the firmware's transmit plan are flagged.
- **Safe upload**: it reads the radio first, shows exactly what will be added, changed and removed, waits for confirmation, re-reads to make sure nothing changed meanwhile, downloads a `radio-backup-*.bin` of the old channel table, writes only the flash sectors that changed, and reads them back to verify. A `.bin` backup can be opened again to restore.
- **Radio appearance** dialog: startup screen and menu background artwork (any image, auto-converted to 160x128 RGB565, or a raw `.rgb565` file), colour theme, boot sound on/off, and an editable startup tune with browser preview. Every write first downloads a `radio-appearance-*.json` backup and is verified by read-back. Options the installed firmware does not support are detected and disabled.

### Boot logo (`4_logo_craniu/`)

- `skull_logo.png` (160x128) and `skull_logo.rgb565` (the same image as 40,960 raw bytes, little-endian RGB565).
- `push_boot_logo.py` converts any image Pillow can read and uploads it. Options: `--fit cover|contain|stretch`, `--preview OUT.PNG` to save what will be written, `--no-push` to only preview, `--no-reboot`.
- `cps_proto.py` is the Python implementation of the custom firmware's programming protocol (`PROGRAMBF-5RH` handshake, `0xA6` frames with CRC16-XMODEM) used by the logo script.

### Tools (`2_unelte/`)

| Script | Purpose | Writes to the radio? |
|---|---|---|
| `radio_read.py` | Backs up a **stock** radio's memory, or its factory calibration with `--calibration`. Refuses to send anything except the handshake and read frames. | No |
| `bootloader_probe.py` | Sends only the bootloader handshake and reports whether the radio is in bootloader mode. | No |
| `flash_bf.py` | Validates the `.BF` image (SHA-256, header, stack pointer and reset vector) and sends it to the bootloader in 1 KB packets. Has `--check-only`. | Yes, the application area only |
| `install_new_apps.py` | Installs apps into empty slots only, reads every byte back, and confirms the other apps and the logo are untouched. | Yes, see [Known issues](#known-issues) |

## Installation on the Baofeng UV-5RM

### What you need

- A UV-5RM, variant **5RHNRF**, with a charged battery.
- A Baofeng/Kenwood two-pin (K-plug) USB programming cable. The CH340 type is what the tools expect.
- Python 3.9 or newer with `pyserial` and `Pillow`.
- Chrome or Edge on a desktop, for the channel programmer.

Close CHIRP and any other program that might hold the serial port before each step.

### 1. Set up the computer

```bash
git clone <this repository>
cd Baofeng-UV-5RM-Comms
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install pyserial pillow
```

Plug in the cable and find its port name:

- **macOS**: `ls /dev/cu.*` and look for `/dev/cu.wchusbserial...` or `/dev/cu.usbserial...`
- **Linux**: `/dev/ttyUSB0` (add yourself to the `dialout` group if access is denied)
- **Windows**: `COM3`, `COM7` and so on, listed in Device Manager under Ports

The commands below use `PORT` for that name.

### 2. Back up the stock radio

Do this while the radio still runs the stock firmware. Turn it on normally, push the cable in firmly, then:

```bash
python3 2_unelte/radio_read.py PORT backups/stock_memory.bin
python3 2_unelte/radio_read.py PORT backups/stock_calibration.bin --calibration
```

The first command saves channels and settings. The second saves the factory calibration blocks (448 bytes). Keep both files somewhere safe; the calibration is unique to your radio. If the script prints `Radio did not acknowledge`, reseat the cable and try again.

### 3. Put the radio in bootloader mode

1. Turn the radio off.
2. Hold **PTT and the side key directly below it (SK1)**, and turn the radio on while holding them. The screen stays dark. This is the usual combination on the UV-5RM; the next command tells you for certain whether it worked.
3. Confirm:

```bash
python3 2_unelte/bootloader_probe.py PORT
```

Continue only when it prints `BOOTLOADER ANSWERED`. `NO BOOTLOADER RESPONSE` means the radio is not in bootloader mode or the cable is not seated.

### 4. Flash the firmware

Check the file first. This does not touch the radio:

```bash
python3 2_unelte/flash_bf.py 1_firmware/UV-5RM_5RHNRF_Motorola_TPT_v4.BF PORT bd9dfed5ce985427 --check-only
```

Expected output:

```
file ok: sha bd9dfed5ce98542706d1fc2488d1762698ac0e144584b484ed4a05df358b0d8b, 58176 bytes, 57 packages
```

Then flash, with the radio still in bootloader mode:

```bash
python3 2_unelte/flash_bf.py 1_firmware/UV-5RM_5RHNRF_Motorola_TPT_v4.BF PORT bd9dfed5ce985427
```

It prints progress up to `57/57`, then `Restart acknowledged`. The radio reboots into the new firmware. Do not unplug the cable or remove the battery while it runs.

If the update stops partway, nothing is lost: the bootloader itself is never overwritten (the application starts at `0x08001000`). Turn the radio off, enter bootloader mode again, and repeat this step from the start.

### 5. Install the apps

```bash
python3 2_unelte/install_new_apps.py PORT 4_logo_craniu/skull_logo.rgb565 CHUNK 3_aplicatii/chanmgr.app 3_aplicatii/spectrum.app
```

The radio must be on and running the custom firmware, at its normal screen. `CHUNK` is the firmware's raw-read block size. The script lists what is in each of the 8 slots, refuses before writing anything if there are not enough empty slots, writes each app, reads it back, and checks that the other apps and the boot logo are unchanged. Use `--preserve-stock PORT -` instead of a logo file to require completely blank slots and skip the logo check.

**This script does not run from a fresh clone yet.** See [Known issues](#known-issues).

### 6. Upload the boot logo

With the radio on at its normal screen:

```bash
cd 4_logo_craniu
python3 push_boot_logo.py skull_logo.png PORT
```

To use your own picture, pass any image file. Add `--preview preview.png --no-push` to see the result before writing it. The radio restarts when the upload finishes.

The channel programmer's **Radio appearance** dialog can do the same thing, and it accepts `skull_logo.rgb565` directly.

### 7. Program channels

1. Open `5_programare_canale/AR-5RM_CPS.html` in Chrome or Edge.
2. Turn the radio on and leave it on its normal screen.
3. Click **Read radio** and pick the cable's port (`USB-SERIAL CH340`).
4. Add or edit channels, or use **Open CSV or backup** to load a CHIRP CSV.
5. Click **Upload to radio**, review the list of changes, and confirm. A backup of the previous channels is downloaded before anything is written.

### 8. First-time settings on the radio

- **Enable transmit.** A freshly flashed radio starts with TX inhibit on. Turn `TXINH` off in SETTINGS. This build remembers your choice across power cycles.
- **Turn on Motorola mode.** In SETTINGS, set `ROGER` to `MDC1200`. You now get the talk permit tone on PTT press, the end-of-transmission tone on release, and the channel-free tone on receive. Set `ROGER` to `OFF` or `ROGER` to go back to no tone or the standard roger beep.

## Frequency coverage

- **Receive**: 16-560 MHz and 740-1120 MHz (the range the channel programmer accepts).
- **Transmit** is limited by a plan compiled into the firmware. Outside it the radio shows `TX PROHIBITED`:

| Range (MHz) | Service |
|---|---|
| 144-148 | 2 m amateur |
| 222-225 | 1.25 m amateur |
| 420-450 | 70 cm amateur |
| 462.550-462.725, 467.550-467.725 | GMRS |
| 151.820-151.940, 154.570-154.600 | MURS |

These are US allocations. Check what your own licence and country permit before transmitting.

## Troubleshooting

| Symptom | What to check |
|---|---|
| `Radio did not acknowledge` or `The radio didn't answer` | Radio on, at its normal screen, cable pushed fully in, no other program using the port |
| `NO BOOTLOADER RESPONSE` | The radio booted normally. Power off and repeat the key combination |
| `no handshake ACK ... radio isn't running bf5rh-fw` | The logo and app tools need the custom firmware; flash it first |
| `Update stopped: file SHA-256 is ...` | The `.BF` file is not the one this README describes. Do not flash it |
| `Calibration read requires the stock 5RH programming response` | Calibration backup only works on stock firmware |
| CPS buttons are greyed out | The browser has no Web Serial. Use desktop Chrome or Edge |
| Radio will not transmit | `TXINH` is on, or the frequency is outside the transmit plan |

## Known issues

- `2_unelte/install_new_apps.py` loads a file named `cps_tool.py` from its own folder, and that file is **not in the repository**. The script fails with `FileNotFoundError` until it is added. `4_logo_craniu/cps_proto.py` implements the same protocol (including `push_app`) but uses different names, so it is not a drop-in replacement.
- Nine apps are provided for eight slots.
- `4_logo_craniu/__pycache__/` is committed and can be removed.

## Building from source

`6_sursa_GPL/motorola_tpt_5rhnrf.patch` is a unified diff against the upstream firmware's `firmware-source/` tree (Rust, `at32f421-pac`). Apply it there and build with the upstream project's instructions:

```bash
cd "UV-5RM Custom Firmware"
patch -p2 < /path/to/6_sursa_GPL/motorola_tpt_5rhnrf.patch
```

## Licence

The firmware is derived from GPL-licensed code. The modifications are published in `6_sursa_GPL/` together with the full text of the **GNU General Public License v3** (`LICENSE` and `LICENSE-GPL3` are identical). The software is provided without warranty of any kind; flashing third-party firmware is at your own risk.
