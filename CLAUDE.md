# Working on this repository

ESPHome firmware that turns an ESP32-A1S audio board (ES8388 codec) with a
1.47" ST7789V screen into a Sendspin speaker for Music Assistant / Home
Assistant. Layout and how-tos are in [README.md](README.md); this is the
checklist. Infrastructure (Home Assistant, servers) is not in this
repository.

## Ground rules

- **Start with `git pull` on `dev`.** The owner works from more than one
  computer.
- **Work on `dev`, commit and push to `dev`.** `main` gets releases only,
  when the owner asks.
- **Push and copy to Home Assistant without asking once the compile
  check passes** (owner, 2026-10-29): push `dev`, then copy to HA as in
  *Home Assistant copy* below. Still ask before anything else with side
  effects: flashing, merging to `main`, other changes in Home Assistant.
- **One change = one commit** with the YAML, the version bump, README and
  CHANGELOG.
- **The owner flashes.** Never upload to the device unasked.
- **No secrets in the repo** (it is public). `secrets.yaml` is ignored;
  passwords and keys only as `!secret`.

## Checking a change

ESPHome checks run on the build server (CT 117 on pve_rptu_dev), never
locally while it is reachable:

```bash
bash ../claude-setup/scripts/esphome-check.sh speaker.yaml config    # every change
bash ../claude-setup/scripts/esphome-check.sh speaker.yaml           # + compile
```

## Home Assistant copy

The ESPHome app builds `/homeassistant/esphome/speaker-test.yaml` (device
`speaker-1`), with the fonts from `/homeassistant/esphome/fonts/` and
the boot chime from `/homeassistant/esphome/sounds/boot.wav` (v0.6.0 on): a plain
copy of `speaker.yaml` (v0.8.0, flashed 2026-12-04 19:40 with ESPHome 2026.11.2). The shared `secrets.yaml`
there has `speaker_1_key` and `speaker_1_ota_password`. Copy every new version
whose compile check passed (no need to ask): back up the old file to
`/config/project-backups/esphome/esp32-sendspin-speaker/` first, copy with
`git show <commit>:speaker.yaml` (and `sounds/` if it changed), check the
files match.

## Hardware (`hardware/`)

Three KiCad 10 projects for the custom PCB: `main/` (module, audio,
power), `ui/` (front panel: OLED + buttons) and `usb/` (USB-C board),
sharing `hardware/lib/`. Boards, connectors, parts and pin plan in
[hardware/README.md](hardware/README.md), kept current with every change.

- **Off-board parts connect by JST** (owner, 2026-10-30): front panel,
  USB-C board, LiPo, speakers and status LED. USB-C can also sit on the
  main board (both footprints, fit one). The connector table in
  `hardware/README.md` is the contract: a pin-order change goes into both
  schematics and the table in the same commit.
- **0805 wherever possible** for SMD resistors, capacitors and LEDs
  (owner, 2026-10-30); exceptions only where the part doesn't exist in
  0805, noted in the README.

- **KiCad runs on HX99G-BKG only** (KiCad 10 and the `kicad` MCP are
  there), not on the dev box. Push a `wip/` branch before switching PCs.
- **Pins are shared with the firmware.** A pin change goes into the
  schematic, `hardware/README.md` and `speaker-diy.yaml` in the same
  commit. GPIO12, 16, 17 and 35 stay unused.
- **Right footprint right away** (owner, 2026-10-30): every symbol gets its
  final footprint (and `LCSC` field where known) the moment it is placed,
  as listed in `hardware/README.md` → *Parts and footprints*. A part
  KiCad 10 doesn't have is imported from LCSC with easyeda2kicad
  (`~/.venvs/easyeda2kicad` on HX99G-BKG) into a scratch folder, checked,
  then merged into `hardware/lib/lcsc.*` with the fixes listed in the
  README (3D path, NPTH pegs, keepouts); add it to `THIRD_PARTY_NOTICES.md`.
- **Libraries are project-local** (`hardware/lib/`, tables use
  `${KIPRJMOD}/../lib`). Only our own parts or ones with a compatible
  licence; note any third-party part in `THIRD_PARTY_NOTICES.md`.
- **The A1S has no GPIO32/33/25/26/27/35 pads** (codec I²C/I²S are inside
  the module) and every other pad is used: a new signal means giving up
  one. Mind the straps (12 low, 2 low/floating, 15 high).
- **Don't commit production files** (Gerbers, BOM, CPL; `hardware/production/`
  is ignored). They go on a GitHub release tagged `hw-rev-a`, … — the owner
  says when. The revision is also on the silkscreen and in the title block.
- **References per sheet**: MCU 1xx, Power 2xx, USB 3xx, Audio 4xx,
  Connectors 5xx, front panel 6xx, USB-C board 7xx.
- **Drawing sheets**: the `kicad` MCP's `build` profile only places net
  labels, so first drafts come from `hardware/scripts/` (one `make_<sheet>.py`
  per sheet). Never regenerate a sheet that has been edited in KiCad.
  After any file change, close and reopen KiCad (it doesn't reload).
  Check: ERC, the netlist (`kicad-cli sch export netlist`) for the nets you
  meant, and a look at the sheet.
- **Board edits**: the `kicad` MCP can't write boards without KiCad's IPC
  server, so first placements come from `hardware/scripts/place_*.py`
  (KiCad's own `python.exe`, KiCad closed). Its SWIG bindings are fragile:
  load library footprints before `LoadBoard()` (`preload()`), keep removed
  items referenced until saved, run with `-u -X faulthandler`. Schematic →
  board goes through *Update PCB from Schematic* (F8) in KiCad.
  Check after every change: `kicad-cli pcb drc`, and look at
  `kicad-cli pcb render` output.
- **Don't use the MCP's `vcs_commit_checkpoint`**: commits are made by
  hand, one per change, like the firmware.
- Check before committing: `kicad-cli sch erc` and `kicad-cli pcb drc`
  (`D:\Programs\KiCad\10.0\bin\kicad-cli.exe`). Hardware-only changes need
  no ESPHome check and no firmware version bump; they go into
  `## Unreleased` → *Under the hood* until a board revision is released.
- Hardware licence CERN-OHL-P-2.0 (`hardware/LICENSE`); the firmware stays
  MIT.

## Versions to bump

| Change | Bump |
|---|---|
| fix | patch: `speaker.yaml` (`esphome.project.version`), README badge, CHANGELOG |
| new feature or setting | minor, same three places |
| breaks setups (new secrets, renamed entities) | major (minor while 0.x) |
| docs only | none; `## Unreleased` → *Under the hood* |

## Conventions

- Files use LF line endings (`.gitattributes`). Writing files from Python on
  Windows: `open(..., newline="\n")`.
- A new icon on the screen must also go into the `glyphs` of `mdi_icons`.
- The screen is `update_interval: never`: anything that changes what it
  shows calls `component.update: tft_display` (and respects
  `playback_starting`, which keeps it quiet while the audio pipeline
  starts).
- The player's `on_state` also fires on volume changes: start/stop logic
  goes through `was_playing` and the `playback_started` /
  `playback_stopped` scripts, never straight into `on_state`.
- **Auto off** (v0.8.0 / v0.3.0, owner 2026-12-04): `idle_timer` counts
  *Auto Off* minutes while not playing, then `power_off` enters deep
  sleep. Anything new that counts as use (a key, a control) calls
  `script.execute: idle_timer`; playback start stops it. Asleep, the
  speaker is unreachable for MA/HA/OTA: set *Auto Off* to 0 before a
  long OTA session or wake it with its key first.
- Keys call the device's own player (`media_player.next` etc.), not Home
  Assistant: the speaker must keep working without HA.

## sendspin-cpp fork

**Dropped in v0.8.1** (2026-12-17, owner): ESPHome 2026.12.0 (in HA's app)
pins sendspin-cpp 0.10.0, which has #265's YieldPacer. 0.10.0 does **not**
have our sync-task busy yield (only in the fork; #224 closed unmerged), so
if the task watchdog comes back in `SsSync` (e.g. `send_pending_silence`
after a reconnect), read the crash record and consider a fork tag with the
busy yield on 0.10.0 (fork branch `fix/sync-task-busy-yield` has it on
0.9.x). History below.

Until v0.8.0 `speaker.yaml` overrode ESPHome's sendspin-cpp with the fork
`Boisti13/sendspin-cpp` (`esp32: framework: components:`, tag
`v0.9.3-yield-pacer.1`, branch `esphome-2026.10/yield-pacer`, since v0.7.8;
before `v0.9.3-busy-yield.1` on `esphome-2026.10/busy-yield`): 0.9.3 plus
upstream's #265 YieldPacer (backported 2026-11-19) plus the
sync-task busy yield (Sendspin/sendspin-cpp#223; upstream PR #224, branch
`fix/sync-task-busy-yield`). Plain upstream 0.9.4 was tested in v0.7.6
(maintainer's request) and still hit the task watchdog on 2026-11-08, in
the initial-sync silence priming after a reconnect. When ESPHome moves to
a newer sendspin-cpp, check whether it has the fix, then drop the override
— an old fork tag against a newer ESPHome component may not compile.

**Upstream fix** (2026-11-16): #224 was closed unmerged and #223 closed by
PR Sendspin/sendspin-cpp#265 (merged to `main`, not in a release yet;
v0.9.5 is the latest). It replaces the per-task yield with a shared
`YieldPacer`: after 50 ms busy, the httpd receive, client transport and
protocol task stay out of a 25 ms window every 100 ms, phase-aligned so
all leave the CPU together (the sync task is not paced). That also covers
the httpd/protocol-task starvation ishai-levy reported on #223, which our
fork does not. The maintainer also advises 240 MHz (we have it) and a
smaller audio buffer to shrink stream-start bursts (our 1 MB try in
v0.7.2 gave worse dropouts). Once a release with #265 reaches ESPHome,
drop the fork. The backport of #265 is in since v0.7.8 (2026-11-19;
conflicts only in `sync_task.cpp`, which keeps our busy yield, and the
test list; host tests 704/704).
**Flashed 2026-11-20 07:52** (OTA from HA's app, which built it with
ESPHome **2026.11.0**; that still pins sendspin-cpp 0.9.3, and the build's
`dependencies.lock` shows the fork at `622f889`, so the override applies).
The gap the night before (22:35 to the morning) was the owner switching
it off: a power cut shows in MA as *No PONG received after 15 s*, the
same as a hang, so check with the owner before counting one as a fault.
**Audio Kit v2.2 power path** (from its schematic, 2026-11-22; PDF in
GitHub `RaceNJason/ESP32_A1S_Audio_Kit_Media_Player`; parts are only
designators, identified by pinout): TP4056 charger (U1), no cell
protection on the board; load sharing: VBUS through diode D1 or the cell
through P-FET Q1 onto VCC5V; 3.3 V from a SOT-23-5 buck (U2, 0.6 V ref,
looks like SY8089); 2× NS4150 on VDD5V (= VCC5V), no boost. On USB the
amps and the buck share VBUS minus D1, so a weak adapter or cable sags
under bass peaks — fits the brownouts while playing.

**Drops on the hour, 2026-11-20**: 08:00:14 an 11 s send stall (close
1006 at 08:00:59, no restart), right after the Dash XS's 08:00 wake. It
ran ESPHome 2026.10.2, which entered deep sleep still associated, so the
ESP32 repeated its disassociation up to 32 times (WPA3/PMF,
esp-idf#19443). Its firmware now leaves Wi-Fi first (Dash XS repo `dev`);
once it is flashed, watch whether the :00 stalls stop.

**2026-11-19**: v0.7.7 still hit the task watchdog twice on 2026-11-14
(20:27, 21:48), in the protocol task (`NoiseSession::decrypt` →
poly1305; decoded with the check build's ELF on CT 117) — the case the
fork's sync-task yield does not cover and #265 does. Separately the
*Reset Reason* sensor shows power trouble since 2026-11-15: eight
1–2 s *power-on* restarts that day and a **brownout** while playing on
2026-11-19 18:31 — check the supply (adapter, cable, connector) before
blaming firmware.
