# Handoff — state of play

Last updated: 2026-11-30 ~00:20 UTC — **the next session starts with a fresh context window; read START HERE first** (newest item: "RESUME HERE — 2026-11-30 magnetic reports DONE and sent"). Written so a fresh session (or a future you) can pick up
without re-deriving anything.

---

## START HERE (written 2026-11-02, snapshot refreshed 2026-11-11, for a fresh context window)

Everything a new session needs, in one place. Older sections below are history
and evidence; this section is the current truth.

**Most recent work (2026-11-12 ~00:20-00:50 UTC): the camera "all white"
problem re-examined from the flight video — it is NOT just clipping; see
"Camera white-outs re-examined" below, which corrects the 11 Nov overexposure
section. Before that (2026-11-11 ~20:50): two autonomous GUIDED flights in the
20 ft netted cage — see "Cage flights". The camera in sunlight is still the
open item for the 2026-11-12 morning lecture.**

### RESUME HERE — 2026-11-30 magnetic reports DONE and sent; purpose is the NEW cage (written 2026-11-30 ~00:20 UTC)

**Where we are:** the analysis and write-ups are finished and the user has
emailed colleagues the cage-vs-field summary. No flying or analysis is owed.
This section supersedes "Next job: a per-waypoint field map and a written
report" in the section below.

**Why the user cares (stated 2026-11-30):** a new, larger flight cage is to be
built in the open field. The existing 20 ft cage stands on a concrete slab with
rebar (user's statement). The user wants the builders not to "poison" the field
of the new cage with magnetic material. Lead with cage vs field. **The user does
not trust the walk survey** ("i do not trust walk") and rejected a summary built
on walk vs flight; leave the walk out of colleague-facing material unless asked.
Students report compass trouble in the 20 ft cage; the user plans to collect
their cage and ARC logs for analysis, so expect more `.bin` files.

**Deliverables, all in `~/inbox/`:**
* `cage-vs-field-magnetic-summary-2026-11-30.{pdf,md}` — THE colleague document
  (sent): one-page summary + 3 pages of flight plots. Flight logs only.
* `magnetic-field-report-2026-11-29.pdf` — full 10-page report written to the
  user (BLUF, cage comparison, file list); `.md` and `-md.zip` are the
  colleague-voice Markdown versions of it.
* `walk-vs-flight-motor-corrected-2026-11-29.pdf` — walk vs flight maps with the
  motor field subtracted and standard-deviation error bars (8 pages).
* `walk-vs-flight-{1-absolute,2-deviation,3-overlap}.png` — the earlier,
  uncorrected maps (superseded by the PDF above).

**Code and data, in `~/magnet/report/`** (run with `~/magnet/venv/bin/python`;
`extract.py` alone needs `~/dronefly-env/bin/python -I` for pymavlink):
* `extract.py` — one `.bin` -> `data/<name>.pkl` (MAG, ATT, CTUN, POS, GPS, BAT,
  RCOU, MODE, ARM, MSG, FNCE, CMD, VIBE + params). 22 logs extracted; `jobs.txt`
  lists source -> pickle name.
* `analyze.py` — calibration handling, per-session statistics, figures
  `out/f1..f9`, numbers in `out/results.json`. `report.py` builds the full PDF,
  `report_md.py` the colleague Markdown.
* `wvf_corrected.py` + `wvf_pdf.py` — motor-field estimate, corrected maps, PDF.
  `walk_vs_flight.py` is the earlier uncorrected version (made by a subagent).
* `cage_onepage.py` — the colleague summary (PDF + MD). `onepage.py` is the
  rejected walk-vs-flight one-pager; its output was deleted.

**Which log is what** (the controller has no clock; dates come from GPS
day-of-week/time in the log plus the folder it arrived in):
* Open field, 2026-11-29: `~/magnet/flightlogs/2026-11-29/5.bin` (test), `6.bin` (survey).
* Cage, 2026-11-12 (Thursday 20:30-00:21 UTC): same folder, `1.bin`-`4.bin`.
* Cage, 2026-09-14: `~/inbox/16Sept2026/` logs 5, 6. Cage, a Thursday (17 or 24
  Sep): `~/inbox/25Sept2026LogFiles/` logs 3, 4. Cage, 2026-09-25: logs 6-9
  there, plus `~/inbox/26Sept2026/log_010.bin` (late session, reads 7% high).
* Not used: no-GPS-fix logs (16Sept 1-4, 25Sept 1-2), and 25Sept log 5, whose
  GPS position is in the open field, not the cage.
* Cage GPS position is about 26 m west and 30 m south of the survey box centre.

**Results (flight logs, common gain):**
* Open field: 455 mG on the ground, 458-460 mG flying; under 1 mG change between
  resting spots; 2 m cells within a layer differ by 0.5-1.0 mG; six layers
  457.6 (10 m) to 461.7 mG (1.5 m), i.e. about 0.4 mG/m stronger toward the
  ground, not a time or battery effect (10 m read 457.7 at the start, 458.3 at
  the end). Low layers are 2-3 mG stronger toward the south, fading above 3.5 m.
* Cage: 442-449 mG at throttle zero and 441-452 mG flying in four of five
  sessions (roughly 1-4% lower); 5-9 mG change between resting spots; in-flight
  scatter 6.8 mG against 2.5 mG. Two rests on 25 Sep read about 421 mG (possibly
  against the cage roof; barometer was faulty, not certain).
* Motor field: 4.9 +/- 2.5 mG at hover along body-down (13.7 mG per unit
  throttle), from 9 take-off/landing transitions; `5.bin` gives about 3 mG and
  `6.bin` about 7.5 mG, cause unknown. Corrected flight layers 453.6-457.6 mG.

**Gotchas found (do not re-derive):**
* **Three compass calibrations.** `COMPASS_SCALE` is 0 (not applied) in the
  September logs, 1.064 on 12 Nov, 0.993 on 29 Nov; offsets 207.8/-130.4/25.0,
  166.8/-111.5/20.9, 166.6/-118.3/11.8. Compare sessions only after putting them
  on one gain (multiply logged field by 0.993/scale). Applying the 29 Nov
  calibration in full to September data gives an implausible 408-419 mG, so the
  hard-iron offsets really changed between September and November.
* The gain undo assumes ArduPilot applies offsets, then scale, then the
  diagonal/off-diagonal matrix. From memory; NOT checked against source.
* **Compass looks tilted about 4 deg in pitch relative to the autopilot**
  (inference): the levelled horizontal field traces a circle off-centre by
  23-26 mG forward in both walk and flight spin, while |B| barely changes with
  heading. Circle radius (true horizontal field) 241-246 mG and dip about
  58 deg, matching the model (242 mG, 58.4 deg). The "dip 56.0 deg" figures in
  the reports are before this correction.
* Where the 12 Nov calibration was done is unknown (asked, no answer). Its 7%
  gain difference means the raw field at that spot was about 7% weaker than at
  the 29 Nov mid-field spot.
* Horizontal motor-field components cannot be measured from transitions: 1 deg
  of heading change moves them about 4 mG.
* Model Earth field used: pymavlink 2.4.50 table, 461.4 mG, dip 58.37 deg,
  declination 11.30 deg.

**Open, if the user comes back to it:**
1. Settle the cage level: one calibration left untouched, one minute props-off
   at the field centre and at 4-5 spots on the cage floor. Same procedure on a
   grid of spots before and after the new cage is built.
2. Analyse student cage/ARC logs when they arrive (reuse `extract.py` and the
   gain handling in `analyze.py`).
3. Cause of the ground-level gradient in the field is not identified.

**User preferences learned this session:** scp commands use the tailnet name,
never the IP (`scp orangepi@orangepi:inbox/<file> C:\Users\pjbca\Downloads\`);
for edits to the user's own text, list the words to change, do not rewrite;
error bars on plots are standard deviations of the samples.

**Nothing was sent to the flight controller in this session.** Battery
failsafes are still disabled and the current sensor is still uncalibrated.

### RESUME HERE — 2026-11-29 survey mission FLOWN, data good, flying finished for the day (written 2026-11-29 ~19:15 UTC)

**Where we are:** the survey flight is done and the user was told "yes, wrap up
flights". They are going home to continue the analysis. **Next job: a
per-waypoint field map and a written report** (like the walking-survey report
in `~/inbox/magnetic-walk-survey-2026-11-29.{md,pdf}`). Neither exists yet.
This section supersedes the "about to fly" section below.

**The log:** `~/magnet/flightlogs/2026-11-29/6.bin` (17.6 MB, 1064 s; arrived
in `~/inbox/` as `6 12-31-1979 4-00-00 PM.bin`; the other `N 12-31-1979...bin`
files there are byte-identical re-sends of `2.bin`–`5.bin`). Log times:
* 9.7–155 s: Loiter flight, 140 s airborne, up to 13.2 m.
* 217 s: "Flight plan received" — the survey mission was loaded.
* 314–927 s: **the survey in AUTO: 607 s airborne, every item 1–89 reached,
  landed by the mission's own Land, no ERR messages.**
* 964–1049 s: a second Loiter flight, 85 s, up to 4 m.

**Survey flight quality (AUTO segment):** horizontal position error median
0.05 m, max 0.33 m; altitude error p95 0.08 m (max 0.81 m, during layer
changes); vibration max 4.4, no clipping; compass healthy throughout; 21–25
sats, HDOP 0.9–1.2; EKF variances max SV 0.76, others under 0.15; closest
approach to the polygon fence 2.9 m, no breach; hover throttle 0.36.

**Field result (earth frame, attitude-corrected, samples within 0.3 m of each
layer, log time 372–893 s):**

| Layer (m) | \|B\| mG | Samples |
|---|---|---|
| 10 | 457.6 ± 2.0 | 727 |
| 7 | 459.7 ± 2.1 | 680 |
| 5 | 460.3 ± 2.0 | 774 |
| 3.5 | 460.1 ± 1.9 | 763 |
| 2.5 | 460.8 ± 2.1 | 722 |
| 1.5 | 461.7 ± 2.2 | 857 |

Inclination 56.0° ± 0.4 and declination about 6.9° ± 0.7 at every layer; box
covered about 10 m (E) × 13 m (N). No anomaly. The 4 mG rise from 10 m to
1.5 m is in the data but is **not** established as a ground effect. Accuracy
limit: during the 360° spin at 10 m the horizontal components moved about
±17 mG with heading (N 239 ± 17, E 47 ± 16), i.e. residual compass offset;
|B| itself stayed 457.8 ± 2.3. Correlation of |B| with logged current 0.33
(current barely varied, 8.5 ± 0.3 A, so motor interference is not separated).
Logged CTUN altitude sits about 0.25 m above each commanded layer (desired
altitude shows the same offset), so heights above takeoff are as planned.
Not yet done: per-waypoint breakdown, comparison with the walk survey (~453 mG)
point by point, figures.

**Battery — charge before any flight:** 8.21 V resting at log start, 7.90 V
before the survey, 7.03 V minimum and 7.17 V at the end of the survey under
load, 6.52 V minimum in the last Loiter flight, **6.75 V resting at log end**
(2S, about 3.37 V per cell). `BATT_LOW_VOLT` is 6.1 and the battery failsafes
are still off. The endurance risk is now measured: about 14 min of flying
across three flights took the pack from 8.21 V to 6.75 V resting.

**Earlier risks, outcome:** endurance — survey completed, see battery above;
barometer drift — the 1.5 m layer was flown and logged at a steady height, no
ground contact; fence margin — 2.9 m minimum, as planned.

**Tools:** `~/magnet/flightlogs/scripts/survey6.py` is the analysis that
produced the numbers above (segment times hard-coded for `6.bin`). Run
`detail.py 6.bin out.pkl` first, then `survey6.py out.pkl`, both with
`~/dronefly-env/bin/python -I`. The pickle was in a scratch directory and is
gone after a reboot; regenerate it (about a minute).

**Nothing was sent to the flight controller in this session.** The controller
now holds the 90-item survey mission (loaded by the user at log time 217 s).

### RESUME HERE — 2026-11-29 test flight analysed, user about to fly the survey mission with Claude Code shut down (written 2026-11-29 ~18:45 UTC)

**Where we are:** the user flew a simple waypoint test, sent five logs, got a
"yes, fly the survey" verdict, and is now shutting this machine down, changing
the battery, flying the 90-item survey mission, then powering up and sending
the new `.bin`. **Next job on restart: analyse that `.bin` and build the field
map** (analysis plan is in the 2026-11-28 section below).

**How the logs arrive:** the user runs, on the Windows laptop,
`scp C:\Users\pjbca\Downloads\* orangepi@orangepi:inbox/` (tailnet name, no IP).
Mission Planner's USB download saved the logs as `1.bin` ... `5.bin` in
Downloads. Expect the survey log as a new numbered `.bin` in `~/inbox/`; copy
it to `~/magnet/flightlogs/<date>/`. Older logs will be re-sent with it —
identify the survey flight by its `Mission: N` messages (90 items).

**Logs from today, in `~/magnet/flightlogs/2026-11-29/`:**
* `5.bin` — the test flight (273 s log). Loiter hop to 6.4 m + RTL, a short
  0.8 m hop, then AUTO: takeoff 5 m, 2 waypoints, RTL, 37 s airborne. The
  mission on the controller was the old 4-item one, **so the survey mission
  had been overwritten and the user must load it again** (told to load
  `~/inbox/MagnetWaypointTest.txt`, which is their Mission Planner save of the
  survey mission: all 90 items match `~/magnet/magsurvey.waypoints` in every
  coordinate and altitude; only unused fields and the home point differ).
* `1.bin`–`4.bin` — older bench and cage sessions (2 and 4 are 80 min each),
  not analysed beyond a summary; `2.bin` was used for barometer drift.

**Test flight numbers (AUTO segment of `5.bin`):** horizontal position error
max 0.18 m; altitude error max 0.21 m; vibration max 5.0 (Y), no clipping;
compass healthy, |B| 452–464 mG in flight and 454–466 mG on the ground at the
field (agrees with the walk survey's ~453 mG); 18–20 sats, HDOP 1.0–1.4; EKF
variances all well under 0.5; no ERR messages; hover throttle 0.34–0.36.
Battery: 8.25 V resting at start, 7.73–7.89 V under load, 7.98 V at the end;
logged current ~8 A and 352 mAh used (current sensor is uncalibrated, do not
trust these two).

**Risks told to the user (all still open):**
1. Endurance unproven: longest continuous flight today was 50 s; the survey is
   about 10 min by estimate. Battery failsafes are off (`BATT_FS_*_ACT`=0,
   `BATT_LOW_VOLT`=6.1). User was told to pick their own abort voltage.
2. Barometer drift: about 0.7 m per 10 min on the bench (`2.bin`, 6 m over
   83 min). The 1.5 m and 2.5 m layers are flown last, so the 1.5 m layer may
   really be under 1 m. User told to be ready on the mode switch.
3. Survey waypoints are 3.0–3.2 m inside the polygon fence (checked against
   the FNCE records in `5.bin`; polygon unchanged). Breach action is land.

**Changed since the 2026-11-28 read:** `FENCE_ALT_MAX` is now 15 (was 25); not
changed by Claude. Survey top layer is 10 m, so it still fits.

**Walk-survey oddity explained:** the 495–501 mG "resting spot" reading was the
drone sitting on the user's desk next to a laptop and a battery bank (user,
2026-11-29). Likely cause, not measured. Nothing wrong at the field.

**Tools:** `~/magnet/flightlogs/scripts/` — `overview.py` (modes, arming,
messages per log), `detail.py` (extract to pickle + key params), `stats.py`
(tracking, vibration, battery, compass, EKF per segment; segment times are
hard-coded for `5.bin`), `fence.py` (waypoints vs logged fence), `baro.py`.
Run with `~/dronefly-env/bin/python -I` (has pymavlink, no numpy or
matplotlib); `~/magnet/venv` has numpy and matplotlib but no pymavlink — for the
map, install pymavlink into `~/magnet/venv` or export CSV from dronefly-env.

**Nothing was sent to the flight controller in this session.**

### RESUME HERE — 2026-11-29 field day: walking magnetic survey done, user flying test missions with Claude Code closed (written 2026-11-29 ~17:55 UTC)

**What the user will do next:** swap the battery, fly test waypoint missions from Mission Planner with no Claude
session, then bring the dataflash `.bin` logs back (`~/magnet/` or `~/flightlogs/`) and ask for further
magnetic field analysis. Nothing is running on the Pi for this; the walking logger and its cron watchdog are removed.

**Analysing the `.bin` files (plan):**
- The controller logs what is needed: `LOG_BITMASK` 180222 (compass bit 13 set), `LOG_BACKEND_TYPE` 1,
  `LOG_DISARMED` 0 (so logs only cover armed time). Read-back 2026-11-29 ~17:50 UTC, before the battery swap.
- Use `MAG` (field), `GPS`/`POS` (position), `ATT`, `BARO`, `BAT`, `RCOU`. Analysis venv with numpy, matplotlib,
  fpdf2: `~/magnet/venv`. pymavlink is only in `~/dronefly-env`; install it into `~/magnet/venv` to read `.bin`.
- `COMPASS_MOTCT` is 0 (no motor compensation), so in-flight field = ambient + motor/ESC interference. The walking
  survey is the motors-off baseline (about 453 mG). Compare flight `|B|` against it, and regress the difference on
  throttle (`RCOU`); battery current is uncalibrated, so use it only as a relative signal.
- Reuse `~/magnet/walk/analyze.py` (2 m cells, level split, heading-offset fit, map figures) and
  `~/magnet/walk/report.py` (Markdown with embedded images + PDF into `~/inbox/`).

**Walking survey results (2026-11-29 17:33–17:39 UTC, disarmed, hand-carried):**
- Passes at 3, 6, 9 ft by the user's own estimate (barometer steps were about 3 ft then 2 ft). Perimeter plus
  crossings over about 20 m x 21 m; compass 10 Hz, GPS 5 Hz, no gaps through a Wi-Fi drop.
- Field is uniform: level means 451.5 / 454.4 / 454.1 mG; 2 m cells differ by about 1.5 mG (1 sd); repeat
  crossings agree to about 1.0 mG. Weak repeatable pattern: about 2 mG low in the NW, 2–4 mG high in the SW.
- **The resting spot read 501 mG before pick-up and 495 mG after set-down**, about 10% above the carried field,
  changing within 2 s of pick-up. What the drone was sitting on or near was NOT identified (asked the user; no
  answer yet). Advice given: do not arm or take off from that spot until known.
- Compass calibration is good: leftover heading-dependent error about 2 mG. One compass in use
  (`COMPASS_DEV_ID` 855297, external), offsets 166.6 / -118.3 / 11.8, calibrated by the user at about 6 ft mid-field.
- Files: `~/magnet/walk/` (raw `walk_20261129_173057.jsonl`, `markers.csv`, `walklog.py`, `load.py`, `analyze.py`,
  `report.py`, `out/`); reports `~/inbox/magnetic-walk-survey-2026-11-29.md` and `.pdf`.
- To the controller this session: telemetry stream requests (SET_MESSAGE_INTERVAL, not persistent) and parameter
  reads only. No parameter writes, no mission change, never armed.

**Network audit (2026-11-29 ~17:17 UTC, Starlink Wi-Fi "BurkeStarlink", report `~/inbox/network-audit-2026-11-29.md`):**
- Internet and tailnet fine (34 ms, 0.8% loss, direct LAN path to `win11surfacepro` 100.109.85.83).
- **Wi-Fi link is weak: -77 to -81 dBm, 13–22 Mbit/s link rate, about 9 down / 8 up Mbit/s.** The user reports the
  Orange Pi antenna may be broken at the board connector; not repaired. Expect link drops in flight.
- Claude Code runs inside tmux on the Pi, so the session survived the drop during the walk.

**Still open:** battery failsafes disabled and current sensor uncalibrated (unchanged); ground-station-loss and
RC-loss failsafe settings not read this session (offered, not taken up); the 2026-11-28 survey mission below is
uploaded but, as far as this file knows, not yet flown.

### RESUME HERE — magnetic field survey, mission uploaded, user flies 2026-11-29 (updated 2026-11-28 ~19:40 UTC)

**What the user wants:** map the magnetic field (onboard compass) from ground
level up to where it stops changing, inside the geofence volume, by flying an
autonomous waypoint mission and analysing the log afterwards. They do NOT want
hand surveying, and do NOT want Claude Code running during the flight.

**Agreed sequence (user's decision, 2026-11-28):**
1. User quits Claude Code before the flight.
2. User flies the waypoint mission from Mission Planner.
3. User downloads the `.bin` dataflash log over USB with Mission Planner.
4. User pushes the `.bin` to this machine, into `~/magnet/`.
5. User restarts Claude Code and asks for the analysis.

**Mission status: UPLOADED to the controller 2026-11-28 ~19:30 UTC (user said
"go ahead and upload"), NOT FLIGHT-TESTED, never simulated.** Controller
accepted all 90 items (MISSION_ACK 0) and the read-back matches on every
command, coordinate, altitude, hold time, speed and yaw. Read-back differences
are how ArduPilot reports unused fields, not changes to the flight: DO commands
come back as frame 0, LOITER_TIME param3 and LAND param4 come back as 1.
Fence polygon was re-read before the upload and is unchanged. The mission that
was on the controller just before the upload (5 items, waypoints slightly
different from the earlier backup — edited by someone in between) is saved as
`previous_mission_2026-11-28_before_upload.waypoints`.
**Gotcha found:** Mission Planner was connected as sysid 255 / compid 190; a
script using the same IDs got NO replies to mission or parameter requests. Use
`source_system=250, source_component=1` and `MAVLINK20=1` (needed for the
fence, mission_type 1). Mission Planner's Plan screen still shows the old
mission until the user presses Read.

**Files in `~/magnet/`:**
* `magsurvey.waypoints` — the mission, QGC WPL 110, 90 items.
* `make_mission.py` — generator (run with `~/dronefly-env/bin/python3`); edit
  the constants at the top to change layers, lanes, speed or fence inset.
* `magsurvey_mission.png` — picture of the mission (top view + side view).
* `previous_mission_2026-11-28.waypoints` — backup of the mission that was on
  the controller.

**Mission profile (about 10 min estimated, user budgets 15 min of flight):**
takeoff to 10 m -> corner A -> one clockwise 360 deg spin in three 120 deg steps
(reference field) -> six layers flown top-down at 10, 7, 5, 3.5, 2.5, 1.5 m,
each three 12.4 m lanes spaced 2.7 m, 0.75 m/s, 2 s stop at each lane end ->
centre at 1.5 m -> climb to 10 m -> LAND at centre (0.5 m/s all the way, a
continuous vertical profile). Survey box 12.4 m x 5.4 m, every waypoint at
least 3.0 m inside the fence polygon. Heading held at 322 deg by a
CONDITION_YAW after every waypoint (no controller parameters were changed);
whether that holds heading on firmware 4.7.0 is UNVERIFIED.

**Read from the controller 2026-11-28 (read-only, nothing changed on the FC):**
* ArduCopter 4.7.0 (renamed params: `WP_SPD`=10, `WP_SPD_UP`=2.5, `WP_SPD_DN`=1.5,
  `WP_RADIUS_M`=2, `LAND_SPD_MS`=0.5, `LAND_ALT_LOW_M`=10, `RTL_ALT_M`=7).
* Fence: `FENCE_ENABLE`=1, `FENCE_TYPE`=5 (alt max + polygon), `FENCE_ACTION`=2
  (always land), `FENCE_ALT_MAX`=25, `FENCE_MARGIN`=2. Polygon, 4 vertices:
  33.6442558,-117.8399113 / 33.6441240,-117.8397913 /
  33.6441865,-117.8396887 / 33.6443194,-117.8398154
  (about 18.6 m x 11.6 m, 216 m2, long axis 143/323 deg).
* Compass: one external compass in use, `COMPASS_MOTCT`=0 (no motor
  compensation), `EK3_SRC1_YAW`=1 (compass), `EK3_SRC1_POSZ`=1 (baro), no
  rangefinder. `LOG_BITMASK`=180222 includes compass; `LOG_DISARMED`=0, so
  logging only while armed.
* Flight modes on channel 6: RTL / Stabilize / Loiter — **AUTO is not on the
  transmitter switch**; it must be set from Mission Planner.
* Battery 2S, `BATT_ARM_VOLT`=7.3, battery failsafe still disabled, current
  sensor still uncalibrated (use voltage only).
* At the time of reading the drone was about 1 km from the fence (not at the
  site), GPS 8 sats, HDOP 2.4.

**Field checklist given to the user:** charged battery; place drone near corner
A (north end of the box, 33.6442802,-117.8398196) at least 3 m inside the fence;
wait for a solid GPS fix (suggested 12+ sats, HDOP < 1.2); pilot on the sticks
with the mode switch on Loiter; arm in Loiter, set AUTO from Mission Planner,
raise throttle to mid; abort by switching out of AUTO; suggested abort voltage
7.0 V (Claude's suggestion, not a measured limit).

**Analysis to do when the `.bin` arrives in `~/magnet/`:** from MAG, ATT,
POS/GPS, BARO, CTUN and BAT messages compute field magnitude |B| and dip angle
(angle between the field and gravity — both independent of the compass
heading); estimate and remove the motor effect by regressing against throttle;
use the 10 m spin to check compass offsets; plot |B| and dip against height and
a map per layer; report the height above which the field is within about 2% of
the 10 m reference. Compare with the World Magnetic Model value for the site
(look it up; roughly 0.46 gauss, 58 deg dip was quoted from memory).
matplotlib is not installed in `dronefly-env`; the plot was made from a
throw-away venv (do not pip install into the tutorial environments).

**Also done this session — Claude Code backup to GitHub:** `~/.claude` is now a
git repo pushed to the PRIVATE repo `github.com/PeterJBurke/claude-backup`
(session transcripts, memory, settings, skills; credentials excluded by a
whitelist `.gitignore`). Update it with `~/.claude/backup.sh`. Its README is
the recover-from-scratch tutorial. The user's instruction: back up only the
Claude material; do not change the student tutorials or the directory
structure of this machine.

**Reply style the user asked for (twice):** succinct — a few lines, not a page.

### RESUME HERE — powered down for a battery swap 2026-11-12 ~22:32 UTC

**Do these first after the Pi boots (nothing below survives a power cycle
except the stream config):**

1. **Camera settings are lost.** Reapply:
   `~/camstream/exposure.sh sun` then
   `v4l2-ctl -d /dev/video0 -c brightness=-64 -c gamma=72 -c backlight_compensation=0`
2. **Check the RTSP stream is not frozen** (known after-boot fault): grab two
   frames 3 s apart from `rtsp://127.0.0.1:8554/cam`; if identical,
   `sudo systemctl restart camstream-rtsp`, then redo step 1.
3. **Check Wi-Fi after the antenna fix:** `iw dev wlan0 link` — expect about
   -30 to -50 dBm, 300+ Mbit/s on 5805 MHz. If it is back near -70, the
   antenna moved during the battery swap.
4. **Restart the flight monitor** (run in background; 40 min; read-only):
   `python3 ~/netaudit/flightmon2.py ~/netaudit/fm2_$(date -u +%Y%m%d_%H%M%S).csv 2400`
   (add a third argument `something.mkv` to also record the stream).
5. `tailscale status | grep surfacepro` — want `direct` (laptop on the phone
   hotspot; on UCI Mobile it can only relay).

**State of the investigation (details in the sections just below):**
* Wi-Fi dropouts: FIXED by the antenna adjustment, verified in two flights.
* Stream: 640x480, 15 fps, 500 kbit/s (persists in `mediamtx.yml`).
* Remaining problem: short Starlink blips stall the TCP video for 6–25 s;
  Mission Planner then played the backlog without skipping, so delay piled
  up (47 s by flight #3).
* **Fix under test:** user changed Mission Planner's GStreamer line at
  ~22:30 UTC to end `appsink name=outsink sync=false max-buffers=1
  drop=true` (copy in `~/inbox/mp_pipeline_live.txt`). MP reconnected
  22:30:23. **NOT yet flown** — the battery swap came first. Next flight:
  ask whether the picture stays near live and whether it skips forward
  after a blip (that is the wanted behaviour). If delay still accumulates,
  the fallback is `~/camstream/mode.sh h264` (UDP push; user declined it
  once, before the evidence).
* Reply style: **one screen per reply, the user cannot scroll.** Do not
  chat with the user mid-flight (each turn uploads ~1.5 MB on the same link).

### Session 2026-11-13 ~00:12–00:16 UTC — new context window, "something fun" pending (nothing changed, nothing sent to the FC)

Short session; no FC commands, no parameter reads or writes, no config edits.

* **User tried to enable skip-permissions by typing the flag as a prompt**
  (with an en dash). It is a launch flag: `claude --dangerously-skip-permissions`
  (two plain hyphens; add `--continue` to resume). Whether the user relaunched
  is not known.
* **User asked for "something fun" with the drone in the 20 ft netted cage,
  then said "hold that thought".** Five ideas were offered; no choice made yet:
  1. Buzzer jukebox, props off (new tune via the PLAY_TUNE recipe).
  2. Camera hop: ~1 m hover, slow 360° yaw, frames stitched into a panorama.
  3. Spoken-style preflight report from live telemetry, with buzzer beeps.
  4. Dance: hover with yaw wiggles and ±30 cm bobs, timed to a buzzer tune
     (recommended).
  5. 1.5 m box at 1 m altitude (needs a solid position source).
* **Two questions asked and NOT yet answered:** which idea, and what the
  aircraft uses for position hold in the cage. (The 12 Nov 23:06 flight
  showed 27–29 sats, so GPS probably works there — not confirmed with the
  user.) Do not fly #2/#4/#5 before that answer.
* Battery failsafe warning was raised once this session (per the "once per
  session" rule above).
* **Live state 00:14 UTC (read-only):** up 1 h 17 min; `mavlink-router`,
  `camstream-rtsp`, `tailscaled` all active; Wi-Fi `dishy` **-35 dBm**,
  433/390 Mbit/s, now on **5240 MHz** (was 5805 MHz in the checklist above —
  channel changed, signal still good); no client on TCP 5678; no flight
  watcher running. Battery voltage not read this session (last: 7.82 V at
  ~23:40 UTC on 12 Nov). Camera settings and stream-freeze check from the
  RESUME HERE list were not re-verified this session.
* `docs/HANDOFF.md` has a large uncommitted diff (this section plus the
  12 Nov sections). Not committed or pushed — the user has not asked.

### Session 2026-11-12 ~23:05 – 2026-11-13 ~00:10 UTC — one hop logged, remote-flight network test (nothing changed on the FC)

User in the lecture hall on `win11surfacepro` (UCI Mobile); Pi on the drone
behind Starlink. **No commands and no parameter writes were sent to the FC
this session** — telemetry reads only.

* **Flight logged 23:06:02–23:06:23 UTC (22 s):** armed STABILIZE at 8.05 V,
  GUIDED to 2.1 m, LAND, disarmed. Min 7.78 V under load, 7.95 V after.
  27–29 sats. Commanded by the user's side, not by this session and not by
  `~/autoland/dronefly.py`. Log: `~/flightlogs/flight-20261112-230548.log`.
  Only that one flight was captured (the watcher exits at first disarm).
* **New tool: `~/flightlogs/watch.py <logfile>`** — read-only watcher (run
  with `~/dronefly-env/bin/python`, in background). Logs voltage, altitude,
  sats, mode changes and STATUSTEXT every 10 s while armed; exits at disarm
  or after 25 min. Lighter than `~/netaudit/flightmon2.py`; no network data.
* **FC text before arming:** `Terrain: clamping offset -40 to -30`. Not
  investigated.
* **Failsafes re-read ~23:40 UTC, still all off:** `BATT_FS_LOW_ACT 0`,
  `BATT_FS_CRT_ACT 0`, `BATT_LOW_VOLT 6.1`, `BATT_CRT_VOLT 6.0`,
  `FS_GCS_ENABLE 0` (`FS_GCS_TIMEOUT 5`), `FENCE_ENABLE 0`; `FS_THR_ENABLE 3`.
  The user said the failsafes were done; the FC did not show it. The user
  then said to ignore the safety warnings — raise once per session, not
  every reply. `ARMING_CHECK` gave no reply to three param reads (unexplained).
* **Network, drone side (Starlink):** 6 s test 30/30, avg 38 ms; 40 s test
  **190/200 (5 % loss)**, 16–118 ms, avg 31 ms. Loss is intermittent;
  whether it was scattered or one burst was not captured.
* **Network, Pi to laptop:** `tailscale ping` 30/30, avg 45 ms, worst
  ~126 ms, **every reply via DERP(lax)**, never direct (expected on UCI
  Mobile). Plain ICMP to the laptop gets 0 replies — assumed Windows
  firewall, not confirmed; use `tailscale ping` instead.
* **No ground station was connected** during the tests: no client on TCP
  5678, only the FC heartbeat on the link. The laptop-to-FC MAVLink path
  from the lecture hall is therefore untested this session.
* **Battery at last read:** 7.82 V (3.91 V/cell), disarmed, STABILIZE.
* Still open from the section above: the Mission Planner `drop=true`
  pipeline fix has not been confirmed in flight by this session.

### Typing lag over SSH 2026-11-12 ~21:35–21:50 UTC — DERP relay, not Starlink (read-only, nothing changed)

User reported ~0.5 s keystroke lag in the terminal. Laptop
`win11surfacepro` (100.109.85.83) on **UCI Mobile**; Pi now directly on the
Starlink Wi-Fi, SSID `dishy`, 5 GHz ch 161, `192.168.1.253` (not the GL-MT3000).

**Verdict: Starlink and the Pi are fine. The laptop<->Pi tailnet path is stuck
on the DERP `lax` relay; no direct connection forms.**

* Relay latency, 60 `tailscale ping`s: median 50 ms, p90 73 ms, max **940 ms**,
  1 lost. The spikes are the typing stalls.
* Pi side (`tailscale netcheck`): UDP true, public IPv6 yes,
  MappingVariesByDestIP **false**, behind Starlink CGNAT (98.97.x).
* Laptop side (user ran netcheck on UCI Mobile): UDP true, **IPv6 no**,
  MappingVariesByDestIP **true** (hard NAT, 128.195.x), DERP lax 12.6 ms.
  Hard NAT + CGNAT + no IPv6 on the laptop = relay unavoidable on UCI Mobile.
  (First guess "UCI blocks UDP" was WRONG — it does not.)
* Starlink from the Pi: gateway 1.8 ms; 1.1.1.1 21 ms avg, 0/200 lost (one
  earlier 30-packet burst lost 1–2); DERP lax 34 ms; api.anthropic.com TTFB
  196 ms. Wi-Fi -64 dBm, 26–40 Mbit/s single stream, power save off.
* Pi had booted ~2 min before the test (uptime 2 min at 21:35).
* `ping` to 100.x addresses from the Pi always fails: tailscaled runs
  `--tun=userspace-networking` (no tailscale0). Use `tailscale ping` instead.

**Next step (in progress when written):** user is switching the laptop to
**eduroam**. On reconnect, check from the Pi:
`tailscale status | grep surfacepro` — want `direct`, not `relay "lax"` — and
`tailscale ping 100.109.85.83`. If eduroam gives the laptop IPv6 or easier
NAT, the link should go direct. Fallbacks: phone hotspot; or `mosh` (needs a
Windows client, e.g. WSL) to hide relay spikes with local echo.

**Result ~21:58 UTC: eduroam not set up on the laptop; user switched to a
phone hotspot instead. Link went DIRECT over IPv6** (laptop on a cellular
2600:383:: address -> Pi's Starlink IPv6). 39 pings: median 65 ms, p90 97 ms,
max **190 ms**, 1 lost. Median is slightly higher than the relay (cellular
hop) but the 940 ms spikes are gone; user reports typing lag is lower.
Conclusion confirmed: UCI Mobile's hard NAT + no IPv6 forces the relay.

**Flight on the hotspot (~22:00 UTC): video "SUPER laggy"** — still showed
air footage seconds after landing; a second SSH window froze. Laptop link was
direct but 50–380 ms and erratic (cellular). Inferred, not measured: hotspot
dipped below the 1.5 Mbit/s stream, RTSP-over-TCP queued frames, SSH starved.
**CHANGED: `~/camstream/mediamtx.yml` now 640x480, 15 fps, 500 kbit/s,
bufsize 500k, keyint 15** (was 1280x720, 30 fps, 1500k; backup
`mediamtx.yml.bak-720p1500k`; restore = copy back + `sudo systemctl restart
camstream-rtsp`). Verified locally: 640x480, 15 fps, 511 kbit/s, ffmpeg CPU
~36% (was ~100%). **Not yet viewed by the user in Mission Planner.** Camera
left in `exposure.sh sun` (still washed out in sun: YAVG 238).

**CORRECTION ~22:10 UTC — the hotspot was NOT the bottleneck.** User's
laptop speedtest on the hotspot: 40 ms, 30 Mbit/s down. Measured from the Pi
(8 MB POSTs to speed.cloudflare.com): **upload only 3.9 / 1.7 / 3.8 Mbit/s**,
download 20.8 Mbit/s. So the Pi's UPLINK is the weak link: a 1.5 Mbit/s
stream (bufsize 3000k bursts) sat at the edge of a 1.7–3.9 Mbit/s uplink.
Not yet separated: Starlink Mini upload vs the Pi's Wi-Fi hop to `dishy`
(-63 dBm, 1 stream; driver gives no retry counters). Test to do: laptop on
`dishy` Wi-Fi, run a speedtest and read the UPLOAD figure; or check the
Starlink app for obstructions. The 500 kbit/s stream is still the right fix.
Journal for the flight window showed no Wi-Fi roam/disconnect events.

**Camera look improved ~21:56 UTC:** on top of `exposure.sh sun`, set
`brightness=-64 gamma=72 backlight_compensation=0` (v4l2-ctl; lost on power
loss; NOT yet in exposure.sh). YAVG 216 -> 144; user: "much better".

**Video stall audited ~21:59–22:01 UTC (480p/500k stream, hotspot, direct
path) — UNRESOLVED, and it is NOT raw bandwidth.** Viewer's socket on the Pi
(mediamtx -> tailscaled netstack, 127.0.0.1) had 571 KB unsent at 21:59:50,
2.6 MB by 22:01:07; mediamtx dropped the viewer 22:01:11 ("write ... i/o
timeout"). Meanwhile: laptop disco ping 50–110 ms with no loss, gateway and
1.1.1.1 no loss, wlan0 TX only ~80 kbit/s, `tailscale ping --size` 64–1300
all pass (no MTU black hole), service never restarted (up since 21:50:45).
22:00:25 magicsock flipped the laptop path to the phone's IPv4 endpoint, later
back to IPv6. So video bytes were not leaving tailscaled although the path was
open. Suspects, unseparated: (a) tailscaled userspace netstack TCP stalling
(it terminates the laptop's TCP; no /dev/net/tun on this kernel), (b) the
laptop not reading (Mission Planner player), (c) loss on full-rate flows that
single pings don't show. Next tests: view the same stream in VLC/ffplay on the
laptop; try `mode.sh h264` (UDP RTP push, no TCP queue). Monitor CSVs:
`~/netaudit/flightmon_*.csv` (col vid_queue_bytes = unsent video on the Pi).

**POST-FLIGHT AUDIT, flight ~22:09:50–22:11 UTC — CAUSE FOUND: the Pi's
Wi-Fi hop to the Starlink router (`dishy`, 5 GHz ch 161) drops out in
flight.** Read-only 1 Hz monitor `~/netaudit/flightmon2.py` (new; column
legend in its docstring), data `~/netaudit/fm2_20261112_220557.csv` (+ .mkv
local recording of the stream). User: "SUPER laggy, even the mavlink
commands". Evidence:
* **Pings to the router 192.168.1.1 itself were LOST** (>1 s) at 22:10:19,
  :33, :34, :36, :39 — zero lost in the 4 min 20 s before. Same seconds: dish
  API unreachable, 1.1.1.1 lost, laptop disco ping lost. First hop = Wi-Fi.
* 22:10:19–22:10:45 (~26 s): wlan0 TX fell from ~700 to ~70 kbit/s, tailscale
  outbound ~40 kbit/s; video backlog on the Pi grew to 472 KB, then flushed
  22:10:46–56 at 1.2–2.1 Mbit/s (laptop then plays ~25 s of stale video).
* Wi-Fi degraded through the flight: signal -64 avg before, -67 during, -69
  after (min -74); TX PHY rate median 60 -> 29 -> 15 Mbit/s (MCS 0), still
  15 Mbit/s / -70 dBm after landing (drone had been rotated/moved).
* NOT the cause: camera/encoder/mediamtx (local reader got a steady ~495
  kbit/s all through), Pi CPU (tailscaled <=19%), Starlink (pop ping 22–26
  ms, drop <=0.05, never obstructed), hotspot, MTU, tailscale relay (path
  stayed direct IPv6; magicsock re-probed at 22:10:22 after the dropout).
* The 21:59–22:01 stall was very likely the same thing (magicsock re-probe
  at 22:00:25 fits) but the monitor then was too coarse to prove it.
* Side note: each Claude Code turn uploads ~1.5 MB (3–4 Mbit/s for ~4 s seen
  at 22:10:08) over the same Wi-Fi/Starlink uplink — avoid chatting with the
  Pi's Claude session during a flight.
* Fix is physical/RF, nothing changed yet: router closer / line of sight to
  the cage, Pi antenna clear of battery/carbon/motors, or try 2.4 GHz.
  Re-run flightmon2.py to verify (watch gw_ms LOST and txrate).

**After the audit (~22:15 UTC) — where things stand:**
* User: the Starlink router is only **a few feet** from the cage. Yet the Pi
  reads **-70 to -72 dBm, MCS 0 (13.5 Mbit/s)** on 5 GHz. At that distance it
  should be about -30 to -45 dBm ⇒ **antenna strongly suspected** (loose
  u.FL, damaged, or shielded by battery/frame). User will adjust the antenna.
  On "check": read `iw dev wlan0 link`; want about -50 dBm or better.
* Rescan (22:14): `dishy` has **two radios** — 5 GHz BA:4F:CA:36:82:5A
  5805 MHz signal 47%, and **2.4 GHz BA:4F:CA:26:82:5A 2437 MHz (ch 6)
  signal 79%**. The Pi is on the 5 GHz one (NM profile `wififailsafe-dishy`,
  band unset). Also seen: "DroneBridge for ESP32" 2412 MHz at 100%.
* **Switch to 2.4 GHz is PREPARED BUT NOT DONE — user said "not yet".** Do
  it only on the user's word "switch", drone on the ground:
  `nmcli con modify wififailsafe-dishy 802-11-wireless.band bg` then
  `nmcli con up wififailsafe-dishy` (undo: band `""`). Session freezes
  5–20 s; small risk the hotspot failsafe fires if reconnect is slow. Not
  checked whether nmcli needs sudo here.
* Still in force: 480p/15 fps/500k stream; camera sun + brightness -64,
  gamma 72 (lost on power cycle). Monitor flightmon2 runs until ~22:46 UTC
  then exits by itself; restart it before the next flight.
* View direction matters for the picture: shaded wall = good (26% clipped),
  sunlit side = 69% clipped; one view showed lens glare/haze (sun on lens).
* HANDOFF.md has uncommitted changes from today (user has not asked to commit).

**Antenna adjusted ~22:17 UTC — Wi-Fi FIXED on 5 GHz:** -70 dBm / 13.5
Mbit/s -> **-46 dBm / 390 Mbit/s** (later -34 dBm), router ping 1.4 ms, no
loss. 2.4 GHz switch no longer needed (still not done). NOT yet verified in
flight.

**SSH session dropped again 22:19:56 UTC (user reconnected 22:20:18) —
this one is NOT the Pi's Wi-Fi; cause unresolved.** In the 60 s before:
signal -45..-51 dBm, 390 Mbit/s, router pings 0 lost, laptop disco pings
50–106 ms 0 lost, path direct IPv6. tailscaled log: "terminating SSH
session ... context canceled" (closed from the client side). What the log
does show:
* **Starlink itself drops pings in short bursts**: dish pop-ping drop rate
  >=0.2 in 16 of 787 s (e.g. 22:17:53–54 0.45–0.50, 22:18:44–45 0.25,
  22:20:12–13 0.45–0.50), with matching 1.1.1.1 losses. Never "obstructed".
* Laptop pings lost 22:14:31–39 (5 in a row; path flipped to the phone's
  IPv4 at 22:14:37, back to IPv6 22:15:37) while the Pi's router pings were
  fine ⇒ that burst was upstream of the Pi (Starlink or cellular).
* Recurring signature (also the 22:00 video stall): single pings pass again
  within seconds, but an established TCP session through tailscaled (SSH,
  RTSP) stays stuck / dies. Suspect, unproven: tailscaled's userspace
  netstack + Tailscale SSH recovering badly from short loss bursts; the
  laptop's cellular side is the other candidate. Needs a packet capture
  (`sudo tailscale debug capture`, not in sudoers) or a laptop-side log.
* Mitigation for the user: run the Claude session inside tmux (already so —
  session `claude`), so a dropped SSH only needs `tmux attach -t claude`.

**POST-FLIGHT AUDIT #2, flight ~22:22:50–22:23:56 UTC (after the antenna
fix).** Data: same CSV `~/netaudit/fm2_20261112_220557.csv`, rows from
22:22:40. User's impression of this flight not yet given.
* **Antenna fix HELD in flight:** router pings 0 lost of 69 (1.2–2 ms),
  signal -28..-51 dBm, PHY 292–433 Mbit/s. Internet and laptop pings 0 lost.
  The Wi-Fi dropout problem is solved.
* **One 16 s video stall remained, 22:23:12–22:23:28 — NOT Wi-Fi.** Tailscale
  outbound fell from ~580 to ~42 kbit/s; inbound from the laptop fell from
  ~40 to 1–2 packets/s (i.e. only ping replies). Meanwhile router ping
  1.3 ms, 1.1.1.1 ~25 ms, laptop disco ping 44–170 ms, none lost. Then
  22:23:28–32 the backlog flushed at 2–4.4 Mbit/s (~1 MB) — laptop plays
  stale video = "lag". mediamtx socket queue stayed 0 (backlog sat inside
  tailscaled's netstack). Local reader got steady ~500 kbit/s throughout.
* **Trigger:** Starlink dish reported pop-ping drop 0.25 at 22:23:14–15,
  the start of the stall. A ~2 s uplink blip became a 16 s TCP stall.
* Why recovery took 16 s is unproven: TCP retransmit backoff in tailscaled's
  userspace netstack, or the laptop side (Windows Tailscale / cellular /
  Mission Planner not reading). Path was asymmetric: Pi sends to the phone's
  IPv4 endpoint 70.243.124.113:4557, receives over IPv6; magicsock flipped
  to v4 at 22:22:37.
* **Recommendation (user declined once at ~22:03, before this evidence):**
  `mode.sh h264` = RTP over UDP pushed to the laptop — a blip then costs a
  moment of broken picture, not seconds of delay. Note h264.env targets the
  laptop's Tailscale IP; check it is 100.109.85.83 (Surface), sampler.sh
  still names the ROG 100.123.80.42 as the MP laptop.

**FLIGHT #3 (~22:26:30–22:27:40 UTC, same config) — user: "no freezes,
video smooth, but delayed by longer than the length of the flight".**
Explained by the log: ONE viewer session since 22:22:50 (never reconnected),
and three stalls inside it, each starting at a Starlink blip: 22:23:13–28
(16 s), 22:24:48–53 (6 s), 22:25:58–26:22 (25 s; dish drop 0.38–0.48 at
22:25:59–26:00). ~47 s total. Each backlog was delivered late in a burst and
**Mission Planner plays every frame in order, never skipping, so delay only
accumulates.** Wi-Fi again clean (router pings 0 lost of 269, -28..-51 dBm).
* MP's pipeline (`~/camstream/mp_pipeline.txt`) ends `appsink name=outsink
  sync=false` — appsink default is unlimited queue, no dropping.
* **Proposed laptop-side fix, Pi config untouched: `~/inbox/
  mp_pipeline_live.txt`** = same pipeline + `max-buffers=1 drop=true` on the
  appsink, so stale frames are discarded and the picture snaps back to live
  after a blip. UNTESTED. Assumes the user's MP uses this pipeline string
  (not confirmed today).
* Zero-change workaround: reconnect video in MP right before takeoff.

**User cannot scroll in this terminal — keep every reply to one screen.**

### Network audit 2026-11-12 ~21:11–21:27 UTC — Starlink day, cage demo (read-only, nothing changed)

**Read this before the 11 Nov audit below (the SSH typing-lag section above is newer).** Lecture
demo ~23:10 UTC: user in the lecture hall, drone in the 20 ft cage. Uplink is a
**Starlink Mini**, with the Pi on `GL-MT3000-e23` (2.4 GHz ch 6, 192.168.9.143).
Running log + raw ping/dish files: `~/netaudit/audit_20261112/AUDIT_LOG.md`.

**Verdict: the Pi is healthy; the GL-MT3000 path is the fault. Starlink itself
is fine** (user's laptop directly on Starlink Wi-Fi: ~50 Mbit/s, 10 ms).

* Board lost power 2–3 times in the hour (loose power lead): boots 20:28,
  20:39, 21:02. All services returned each time. FC link clean (52 msg/s, 0
  comm errors, 7.88 V, 25 sats). 46 °C.
* **MT3000 deauthed the Pi twice, reason 6** (AP no longer considers the
  station authenticated) at 21:23:46 and 21:24:18, after ~55 s in which every
  NEW TCP connection failed (even to the dish on the LAN side) while an
  already-running ping kept flowing. Reconnect <1 s, DHCP 2–9 s. Same family
  as the 11 Nov AP-initiated deauths. The stall coincided with my speed tests,
  which may have helped trigger it.
* Through the MT3000: upload 0.7–3.5 Mbit/s (a paced 2 Mbit/s upload achieved
  only 0.74 and pushed internet ping to p50 862 ms / p90 4 s while the router
  itself stayed ~100 ms), download 0.1–0.3 Mbit/s, 1–4 % loss in short bursts.
  720p video + telemetry needs 2.0 Mbit/s up.
* **Correction made during the session:** I first blamed Starlink for the slow,
  lossy far side. The user's direct laptop result shows the bad hop is the
  MT3000 or MT3000↔Mini. Inference (not confirmed): the MT3000 is *repeating*
  the Mini's Wi-Fi — it sits on ch 6 together with two hidden BSSIDs
  (BA:4F:CA:46/66:82:5A) that are probably the Mini, and a repeater is forced
  onto its upstream's channel. The user never answered cable-vs-Wi-Fi.
* Air: `DroneBridge for ESP32` on ch 1 at 100 % beside the board; no 5 GHz
  SSID from the MT3000. Pi link rate swings HE-MCS 0–9 at −46 dBm.
* Dish local API works from the Pi without tools: grpc-web POST to
  `http://192.168.100.1:9201/SpaceX.API.Device.Device/Handle`
  (`req_status.bin` + `dishpoll.py` in the audit folder; field names decoded
  from memory of the public proto — treat as probable). It reported: Mini
  lying flat (elevation 89°, wants ~63° toward az −18), 9.8 % sky obstructed,
  pop latency 19 ms. Real, but evidently not limiting at 50 Mbit/s.
* Tailscale healthy; only `win11surfacepro` online, DERP-relayed (lax, briefly
  sfo), 43–149 ms, never direct. `win11rogasus` offline 5 days —
  **`sampler.sh` still pings it**, so the laptop columns in `health.csv` are
  all `timeout` (not a fault; repoint if the Surface is now the MP laptop).
* The user's SSH (Tailscale SSH from UCI mobile net) kept dropping; they moved
  the laptop onto the cage LAN and run Claude inside `tmux new -s claude`
  (`tmux attach -t claude` after a drop). A stale `claude` process from before
  the drop may still be running.
* Camera was all white during the audit (YAVG 241.6 on every frame) — see the
  camera sections; the user did not want camera items in this audit.

**Plan agreed (not yet done when this was written):** take the MT3000 out and
put the Pi directly on the Starlink Mini Wi-Fi. Order matters:

1. User adds `"StarlinkSSID|password"` to `/etc/wifi-failsafe.conf` (root-only;
   user edits it, credentials never go through Claude; no commas between
   entries) **while the MT3000 is still on**.
2. `sudo reboot` so check_wifi loads it. Then power off the MT3000; laptop
   joins Starlink Wi-Fi too.
3. Traps: MT3000 off before step 1 ⇒ Pi joins `Burkephone` if on, else
   `OPiRescue` hotspot after ~6 min. The Starlink SSID may be hidden —
   check_wifi has no hidden-SSID handling, make it visible in the app. LAN IP
   will change (probably 192.168.1.x); keep using 100.92.72.14.
4. Then rerun the tests with LIGHT load (`tri.sh` in the audit folder pings
   router / dish / internet together; paced upload with
   `curl --limit-rate 250k`). The laptop's 50 Mbit/s does not prove the Pi's
   weaker radio next to the ESP32 will match it.

Offered, not done: drop video to the 640x480 preset (~0.8 Mbit/s) in
`~/camstream/mediamtx.yml`.

### Snapshot 2026-11-11 18:07 UTC (verified live, nothing changed since 2 Nov)

*(Superseded on the network side by the 20:00 audit below: the board rebooted
again ~19:27 and the GL-MT3000 LAN is now 192.168.9.x.)*

* Board rebooted 17:41, up 26 min, all services came back on their own:
  `mavlink-router` active, `camstream-rtsp` active (boot default), `camstream`
  and `camstream-h264` inactive as intended, `netaudit` active (333 samples).
* Wi-Fi: **`GL-MT3000-e23`** (the GL.iNet travel router, 192.168.8.143) —
  not the phone, not the home router. Tailscale 1.104.4, health OK, 100.92.72.14.
* **Flight controller is powered and connected**: heartbeat on :5678, mode
  STABILIZE, still 57600 baud.
* `tcp_retries2 = 8` survived the reboot.
* `netaudit` laptop ping shows `timeout` — the MP laptop (win11rogasus) is
  simply off/asleep, not a fault.
* Nothing in `~/inbox/` is newer than 2 Nov; the tutorial PDF/docx (15 pages,
  footer Nov. 2) and `camstream-files.zip` are the final deliverables.
* The only edit after the 2 Nov handoff was the tutorial footer date
  (Nov. 1 → Nov. 2) and a rebuild; no config changed.

### Network audit 2026-11-11 ~20:00 UTC — "internet unstable" on GL-MT3000 (read-only, nothing changed)

User reported an unstable connection while on `GL-MT3000-e23`. Audit of
journald (NM, wpa_supplicant, tailscaled, kernel) plus a 60 s live ping test.
**Conclusion: the fault is the GL-MT3000 and/or its uplink, not the Pi and not
Tailscale.** The board rebooted ~19:27 real time (chrony stepped the clock
+4080 s at 19:28, so journal entries stamped 18:19–18:20 are really ~19:27).

| UTC | event |
|---|---|
| ~19:27 | joins GL-MT3000 on ch 1, lease 192.168.**8**.143 |
| 19:37:40 | AP deauths the Pi (reason 2) → fails over to `Burkephone` (10.101.196.25) |
| 19:44:36 | phone drops the Pi (reason 1) → back on GL-MT3000, now ch 11, lease 192.168.**9**.143 |
| 19:53:01–19:54:06 | Wi-Fi still associated but upstream dead: netcheck "UDP is blocked", control + DERP lax timeouts |
| 19:55:05 | AP deauths again (reason 2); back 9 s later on ch 4 |
| 19:58–20:01 | four more "UDP is blocked" netchecks with the link up; TCP resets/timeouts to control and DERP |

* Every drop is a deauth **sent by the AP**, and it returns on a different
  channel each time (1 → 11 → 4). Reading (inferred, router logs not seen): the
  MT3000 is in repeater mode and its uplink keeps dropping/re-acquiring,
  dragging its own AP with it.
* The MT3000 LAN moved 192.168.8.x → **192.168.9.x** mid-session — GL.iNet does
  this when the upstream is itself 192.168.8.x, so it probably hopped onto
  another GL.iNet router (the MT6000?). Public IP 128.195.95.45 (UCI).
  **The Pi's LAN address is now 192.168.9.143, router admin http://192.168.9.1.**
* Live test 20:01: gateway 0% loss / 5 ms avg; 1.1.1.1 1.7% loss ⇒ loss is
  upstream of the router.
* Pi side is clean: −50 dBm, power save off, no aic8800 driver errors, 55 °C,
  5.2 GB free. Only 3 APs visible on 2.4 GHz (`DroneBridge for ESP32` on ch 1
  at full signal, right next to the board).
* Tailscale healthy but everything remote is relayed via DERP lax (~15 ms):
  campus NAT is hard (`MappingVariesByDestIP: true`). Only `win11surfacepro`
  on the same LAN is direct (192.168.9.190). Each Wi-Fi drop forces a rebind,
  which is what kills SSH and RTSP sessions.
* Kernel `ping 100.x` from the Pi shows 100% loss — that is userspace
  networking (no `tailscale0`, no `/dev/net/tun`), not a fault. Use
  `tailscale ping`.
* The one stint on `Burkephone` lasted only 6.5 min before the phone dropped
  the Pi; cause unknown (hotspot switched off, idle timeout, or a real drop).

Advice given to the user (none of it applied yet):

1. Check the MT3000 admin page: repeater status + system log around 19:37,
   19:53, 19:55 to confirm the uplink and why it drops.
2. Give the MT3000 a steady uplink: Ethernet, or a 5 GHz repeater uplink
   locked to one upstream network.
3. Short term the user asked "should I just use my phone hotspot": yes as a
   test, with the **laptop on the hotspot too** (otherwise laptop↔Pi goes via
   DERP over cellular), and check the hotspot's turn-off-when-idle setting.
   No config change needed — Burkephone already has priority 100. If it holds
   30+ min, that confirms the router uplink as the cause.
4. Offered, not done: lower Burkephone's priority below the routers so the
   phone is last resort only (changes failsafe behaviour — needs the user's OK).

### Camera overexposure 2026-11-11 ~20:20–20:40 UTC — "washed out / all white" in Mission Planner (NOT fixed; hardware limit)

> **CORRECTED 2026-11-12 — read "Camera white-outs re-examined" further down.**
> "No software fix / hardware limit" below was too strong. The all-white state
> is a separate failure from ordinary overexposure, and the manual-exposure
> rows in the table may have been taken while the camera was stuck in it.

User reported the USB camera stream washed out outdoors, "sometimes all white,
sometimes exposed properly", with a **lecture demo the morning of 2026-11-12**.
**Conclusion: the camera (Arducam 1080P Low Light UC684) is healthy and its
auto exposure works, but its shortest exposure is too long for anything in
direct sun. There is no software fix.** Shaded scenes expose correctly; sunlit
scenes clip to white whether or not the sun is behind the camera.

Measured on the live RTSP stream (`ffmpeg ... -vf signalstats`, luma 0–255;
~246 is this camera's white ceiling):

| condition | YAVG | result |
|---|---|---|
| defaults, auto exposure, sunlit scene | 243 | almost all white |
| manual, `exposure_time_absolute=1` (100 µs, the minimum), `gain=0`, `backlight_compensation=0` | 242 | no real change |
| manual exposure 50 → 1 (50× less) | 245 → 242 | barely moves ⇒ many stops over |
| `brightness=-64` | 178 | white turns grey, no detail returns (clipped at the sensor) |
| gamma 72 / 300, contrast 64 | 176–241 | no detail recovered |
| `power_line_frequency=0`, `exposure_dynamic_framerate=1` | 242 | no change |
| direct capture MJPG 1080p / 640x480, YUYV 640x480 (service stopped) | 240–242 | same ⇒ not the encoder or the pipeline |
| ffmpeg tone curve on a minimum-exposure frame | — | grey instead of white; nothing to recover |
| gain/exposure "kicks", service restart, 6 s USB autosuspend then restart | 245 | no change ⇒ not a latched-up AE |
| camera pointed **into** the sun | 245 | uniform white; only the lens-shading pattern visible |
| turned so the sun is behind it, sunlit scene | 242 | still white |
| one frame in transit showing a **shaded** building front | 200 | façade properly exposed, sunlit ground in the same frame blown |

* The last row is the decisive one: shade works, sun does not. That matches the
  user's "sometimes fine, sometimes white". A hand-over-lens test was
  inconclusive (one 5 s sample dipped 245 → 225).
* Kernel log clean: no USB disconnects, no uvc errors. Controls do respond
  (`gain=50` makes it uniformly 246).
* Foliage looked unusually pale in one frame — possibly no IR-cut filter.
  Inference from one frame, not confirmed.
* Not tried, deliberately: the camera's Sonix vendor extension units (XU GUIDs
  `28f03370-…` 24 controls, `dddf7394-…` 8 controls) which can reach sensor
  registers. The sensor's shortest shutter would gain under ~2 stops where 4+
  are needed, and it risks upsetting the camera the day before a lecture.
* USB reset not possible without the user: `/dev/bus/usb/001/002` is root-only
  and `usbreset` is not in the passwordless sudo list.

State left: all camera controls at defaults **except
`backlight_compensation=0`** (default 1; made no visible difference; V4L2
controls are not persisted, a replug/power cycle restores 1). Auto exposure on.
`camstream-rtsp` running; it was stopped twice for ~10–20 s during the tests.
`mediamtx.yml` unchanged. Test frames were in the Claude scratchpad (lost at
reboot).

Advice given to the user (user said a filter is not available):

1. **Indoors (lecture hall)**: expected to just work — a room is far dimmer
   than the shade it already handles. **Not yet verified indoors**; ask the
   user to check Mission Planner inside before the lecture.
2. **Outdoors**: aim only at a fully shaded scene with little or no sunlit
   ground or sky in frame. Sun-behind-the-camera is not enough.
3. Fallbacks: a different ordinary USB webcam (then change the
   `/dev/v4l/by-id/...Arducam...` input path in `~/camstream/mediamtx.yml` and
   restart `camstream-rtsp`), or black tape with a ~1 mm pinhole over the lens.
   The proper fix is an ND filter (guess ND16–ND64) and possibly an IR-cut.

Re-measure recipe:
`ffmpeg -hide_banner -loglevel error -y -rtsp_transport tcp -i rtsp://127.0.0.1:8554/cam -frames:v 1 -vf "signalstats,metadata=print:file=st.txt" f.jpg; grep YAVG st.txt`
— a well-exposed frame is roughly YAVG 90–160; ≥ 240 is blown.

### Cage flights 2026-11-11 ~20:47–20:50 UTC — GUIDED takeoff / yaw / land, with video (WORKED)

User flew in a **20 ft netted cage** (outdoors, by the deck) and asked for the
flights directly; each was an explicit go-ahead. Both ran from the Pi through
mavlink-router (`tcp:127.0.0.1:5678`) with pymavlink in `~/dronefly-env`.

| | Flight 1 | Flight 2 |
|---|---|---|
| Script | `~/dronetest/hop90.py` | `~/dronetest/spin360.py` |
| Sequence | takeoff 1.2 m → yaw 90° CW at 30°/s → LAND | takeoff 1.2 m → 360° CW at 15°/s → LAND, camera recorded |
| Armed → disarmed | ~18 s | ~39 s |
| Yaw result | 38° → 128°, exactly +90° | +360°, ended on 130° = start heading |
| Altitude (reported) | peak +1.38 m, then ±5 cm | **rose to +1.98 m in the first quarter-turn**, then steady ~1.15–1.2 m |
| Battery rest → min under load | 7.38 → 7.15 V | 7.36 → 7.06 V |

* **Pre-flight state that was accepted:** GPS 3D fix, 23 sats, h_acc 0.75 m,
  EKF flags 831, `EK3_SRC1_POSXY 3` (GPS), `EK3_SRC1_POSZ 1` (baro), no
  rangefinder, no optical flow, `FENCE_ENABLE 0`, `FS_THR_ENABLE 3`,
  `FS_GCS_ENABLE 0`, RC present (throttle low, mode switch on ch6).
* **What the scripts do:** refuse to start unless disarmed, 3D fix, EKF
  position OK, resting voltage ≥ 7.0 V and the altitude estimate wanders
  < 0.3 m over 5 s. Then DO_SET_MODE GUIDED → ARM → NAV_TAKEOFF (each ack
  checked). In flight they LAND on: climb > target + 0.8 m, voltage < 6.4 V,
  unexpected disarm, or any exception; if the mode leaves GUIDED they stop
  sending (pilot has taken over). Altitude guard is relative to the reading
  captured at arming, not the raw baro value.
* **360° turn:** `CONDITION_YAW` relative 360 would be a no-op, so
  `spin360.py` sends four **absolute** targets (start+90/180/270/360, CW,
  15°/s), issuing the next when within 10° of the current one. Motion was
  continuous enough; total 24 s.
* **Video:** `spin360.py` records by pulling the existing RTSP feed
  (`ffmpeg -rtsp_transport tcp -i rtsp://127.0.0.1:8554/cam -c copy`), so the
  camera service is not disturbed and Mission Planner can keep watching. It
  aborts before arming if the file is not growing. Result:
  `~/inbox/flight360_20261111_204944.mp4` (48 s, 1280x720 H.264, 8 MB; `.mkv`
  original beside it). Picture is usable but overexposed in the sun (same
  hardware limit as the section above).
* **Unresolved observations:**
  1. Flight 2 altitude excursion to +1.98 m was 2 cm under the 2.0 m abort
     ceiling. Baro-only altitude, so real climb vs pressure blip is unknown —
     check the video / the FC `.BIN` log. Consider a rangefinder, or a wider
     margin only if the video shows it was not a real climb.
  2. Flight 1 reported descent 1.2 m → 0.1 m in ~2.5 s after LAND. User has
     not said whether the touchdown was hard.
  3. Pack ended at ~7.26 V resting (2S, 3.63 V/cell). **Charge before the
     next flight.** `BATT_FS_*_ACT` are still 0; the script's 6.4 V floor is
     the only battery guard.
* The older `~/dronetest/takeoff.py` (raw-socket MAVLink, Sept) still works
  but the two scripts above supersede it for demos.

### Camera white-outs re-examined 2026-11-12 ~00:20–00:50 UTC (corrects the 11 Nov section)

User: "it seems more than clipping, sometimes it goes all white". Correct.

**1. Flight video analysis** (`~/inbox/flight360_20261111_204944.mp4`, every
frame through `signalstats`; camera in auto exposure throughout):

| video time | phase | picture |
|---|---|---|
| 0–9.3 s | on the ground | solid white, YMIN 236 (even dark net lines gone) |
| 9.4–22.6 s | climb, first part of turn | real picture + 13 white flashes of 0.03–0.7 s (one 2 s) |
| 22.6–40.6 s | rest of turn | 18 s steady picture, no flashes, heavily washed (YAVG 233–242) |
| 40.6–42.2 s | descent | picture, 2 short flashes |
| 42.3–48 s | on the ground | solid white |

* Flashes snap in within **one frame** (visible part-way down a frame — rolling
  shutter) and out in 2–3. Darkest pixel jumps ~50 → ~236 in 1/30 s, so the
  camera itself changes exposure/gain by a large factor; the scene did not.
* At 17–20.5 s they recur every ~1.07 s, ~0.3 s each ⇒ looks like a control
  loop hunting.
* Good frames exist in sun: blue sky + net at 14–16 s, deck detail at 18 s.
* **Working hypothesis (unproven):** when the scene is brighter than AE can
  handle at its floor, the camera's AE overshoots into a fully saturated state
  instead of settling; in flight it recovers and repeats, on the ground it
  stays latched.

**2. The RTSP stream was FROZEN after boot — separate fault, cause unknown.**
~8–14 min after a power-up the stream served a stale image (a different view
from what the camera saw; frames 4–9 s apart bit-identical) while
`camstream-rtsp` reported `active`. This made a first control sweep look like
"controls do nothing" (YAVG 100.5 for every setting). `sudo systemctl restart
camstream-rtsp` fixed it. **Demo risk: if the picture looks stuck, restart the
service.** Not yet reproduced or diagnosed (journal showed nothing; `dmesg`
needs root).

**3. Manual controls DO reach the sensor** (indoors, workshop lighting, after
the restart; same result direct from `/dev/video0` and through RTSP). Unclipped
desk patch, gain 0, `auto_exposure=1`:

| `exposure_time_absolute` | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 |
|---|---|---|---|---|---|---|---|---|
| patch YAVG | 66 | 70 | 78 | 91 | 114 | 146 | 189 | 238 |

* Monotonic and repeatable (back to 1 ⇒ 66). Gain works: at exposure 4,
  gain 0/25/50/100 ⇒ 78/112/146/214.
* Exposure 1 does **not** flip to white ⇒ the minimum manual value is not
  itself the white-out trigger.
* **Real range is small:** 128 → 1 is nominally 128× but only ~17× in light;
  below ~8 the control barely acts. The true shortest exposure is far longer
  than the nominal 100 µs. So in direct sun a locked minimum exposure will
  still be badly washed out (agrees with the 11 Nov sunlit reading of 242) —
  the lock can only cure the flashing, not the overexposure.
* Gotcha: `v4l2-ctl -c exposure_time_absolute=N -c auto_exposure=3` in one
  call fails with "Permission denied" (exposure is inactive once auto is on).
  Set them in separate calls / only set exposure while in manual.

**4. What was built**

* `~/camstream/exposure.sh sun|auto|status` — `sun` = manual, exposure 1,
  gain 0; `auto` = aperture-priority (default). Works while streaming. Camera
  forgets it on power loss.
* `~/dronetest/spin360.py` now calls `exposure.sh sun` before starting the
  recording/arming and `exposure.sh auto` at exit (after the recorder stops,
  also on abort). A failed switch only prints a warning. **Not yet flown with
  this change**; compiled and the switch tested standalone. `hop90.py`
  unchanged.
* State left: camera in auto, gain 0, `backlight_compensation` 1 (default
  again after the power cycle), `camstream-rtsp` active (restarted ~00:30).

**5. ND filter research** (user asked; then said every physical option was
"too hard", so nothing is being bought/fitted for now)

* User's listing "Arducam 2MP Webcam, Low Light USB Camera with Holder" maps
  (per `~/inbox/ArducamSpecs.md`) to datasheet **B0630 inVisCam**: 1/2.8"
  sensor, **M12-S** mount, fixed focus 3.7 mm **F2.5**, 95° D FOV, **integral
  650 nm IR-cut** (so the "maybe no IR-cut" guess in the 11 Nov section is
  probably wrong). The USB name is "Arducam 1080P Low Light UC684"; that it is
  the same hardware as B0630 is NOT confirmed.
* No ND filter is made for it; M12 lenses have no front filter thread.
  Workable: ND gel (Lee/Rosco 0.9 / 1.2, stackable) taped or in a printed cap;
  FPV push-on NDs only if the barrel diameter happens to match; DJI filter
  glass or a sunglasses lens taped over the lens. Estimated need ND16–ND64.
* `~/inbox/Arducam_2MP_Low_Light_Outdoor_Sunlight_Report.md` (uploaded by the
  user 2026-11-12) is a generic report saying auto exposure / short manual
  exposure should cope with sun. Measurements here contradict that for this unit.

**6. Next test (needs sunlight):** fly `spin360.py` (or just sit the drone in
sun with `exposure.sh sun`) and check the recording for white flashes. If they
are gone, the lock stays; the washed-out look then needs shade or an ND.
Zero-hardware advice given: fly when the cage is shaded, overcast, or late
afternoon.

### The machine and how to reach it

* Orange Pi Zero 3W, Allwinner **A733 (`sun60iw2`)**, 8 cores, 6 GB, Ubuntu,
  kernel `6.6.98-sun60iw2`. **No RTC** — clock is days stale until NTP; log
  timestamps before the step are wrong. journald is **volatile** (wiped at
  reboot). `~/netaudit/` persists what matters (see below).
* User `orangepi`. `sudo -n` without password ONLY for
  `apt-get systemctl udevadm usermod reboot` and the two repo install scripts.
  Anything else in `/etc` needs the user. (Units live in home dirs and are
  `systemctl link`ed; **`systemctl disable` on a linked unit deletes the link —
  re-`link` afterwards.**)
* Internet check 2026-11-11 ~20:20 UTC on GL-MT3000 (192.168.9.143): up but
  slow — 0% ping loss, 1.1.1.1 avg 175 ms and jittery (44–291), 8.8.8.8 31 ms,
  10 MB download at ~480 KB/s (~3.9 Mbit/s). Upload not measured.
* Addresses: Tailscale **100.92.72.14** (stable, use this), MagicDNS `orangepi`
  (does not resolve via the phone hotspot's DNS). Home Wi-Fi `TP-Link_FD78_5G`
  → 192.168.1.146. Phone hotspot `Burkephone` (Galaxy S24 Ultra) → 10.204.231.x.
  Wi-Fi priority in `/etc/wifi-failsafe.conf`: Burkephone 100 > GL-MT3000 90 >
  TP-Link 80 > GL-MT6000 70 — the Pi prefers the phone whenever it is on.
* Tailscale **1.104.4**, `--tun=userspace-networking`: the Pi cannot dial its
  own 100.x address; inbound connections show as 127.0.0.1 in `ss`.
* Laptops: Mission Planner is **`win11rogasus` 100.123.80.42**. The Surface
  `win11surfacepro` 100.109.85.83 is a different machine. Phone 100.96.100.123.
* Resume: `cd ~/mlinstall/installmavlinkrouterorangepizero3w && claude --model fable`
  (fresh context by request; `--continue` restores the old window and its model).
* A `tailscaled` restart/upgrade kills a Claude session running over the
  tailnet. Do it last or from the LAN.

### Services (all enabled at boot unless noted)

| service | what | port | notes |
|---|---|---|---|
| `mavlink-router` | FC `/dev/ttyS2` @ **57600** ↔ TCP :5678 + **UDP server :14550** | 5678, 14550 | config `/etc/mavlink-router/main.conf` (copy in `~/inbox/main.conf`) |
| `camstream-rtsp` | **boot default camera mode**: mediamtx + ffmpeg, H.264 **1280x720@30 1.5 Mbit/s**, pull `rtsp://100.92.72.14:8554/cam` | 8554 | `~/camstream/mediamtx.yml` (presets commented) |
| `camstream` | MJPEG + overlay page, LAN only, 15 Mbit/s | 8080 | linked, not enabled; `mode.sh mjpeg` |
| `camstream-h264` | RTP push to a fixed laptop IP (MP default pipeline) | →5600 | linked, not enabled; user rejected push; `h264.env` still points at the Surface |
| `netaudit` | persists tailscaled/NM/service logs + 30 s health CSV | — | `~/netaudit/journal.log`, `health.csv` |
| `check_wifi` (boot) | wifi-failsafe; hotspot `OPiRescue` after ~5 min 45 s with no known SSID | — | repo `OrangePiHotspotIfNoWifi` |

Camera modes are **exclusive by decision** (`Conflicts=`), switch with
`~/camstream/mode.sh mjpeg|h264|rtsp|status`. Do not build a splitter.

### Mission Planner (working, confirmed 2026-11-01 ~23:30)

* Telemetry: connection type **UDPCl**, host 100.92.72.14, port 14550. Healthy
  at ~77 pkt/s each way; relayed via DERP lax at 14 ms when the laptop is off-LAN.
* Video: Flight Data → right-click HUD → Video → Set GStreamer Source → paste
  **`~/inbox/mp_pipeline.txt`** (one line, `latency=100`, `do-rtcp=false
  buffer-mode=none`, ends `appsink name=outsink sync=false`). **Copy from
  Notepad**; a wrapped paste breaks it silently. Restart MP if an old pipeline
  lingers. VLC: `rtsp://100.92.72.14:8554/cam` (its 1 s lag is VLC's cache).
* Measured with video + telemetry: **2.0 Mbit/s out**, 0.2 in, encoder 112% of
  one core, load 1.8/8 ⇒ ~900 MB/h on cellular. Presets 800x600 (~1.4) and
  640x480 (~0.9) are in `mediamtx.yml`.

### Deliverables (in `~/inbox/`, copies in `~/camstream/`)

* `HelloWorldOrangePiUSBcamFall2026.docx` / `.pdf` — the student tutorial,
  **rewritten 2026-11-02** for the final configuration: Phase I verify camera,
  II browser MJPEG, **III install both services + mode switch + overlay**,
  **IV Mission Planner via RTSP (UDPCl telemetry note, pipeline table)**,
  quality presets with measured CPU/bandwidth, troubleshooting incl. the
  banding causes, appendix. Built from the course template by
  `~/camstream/build_tutorial.py`; PDF via `soffice --headless --convert-to pdf`.
  No grading/Canvas (user's decision). Pictures on page 2, directions from 3.
* `camstream-files.zip` — the student config set (both units, mediamtx.yml,
  mode.sh, mp_pipeline.txt, www/index.html, README). Not the mediamtx binary.
* `main.conf` — full mavlink-router config incl. the UDP server block and the
  commented-out `Baud = 500000` with the UART note.
* `Params08Aug2026_CRSF.param` — the class FC config from Canvas.

### Open items, in priority order

0000. **Network for the cage demo (2026-11-12)** — see "Network audit
   2026-11-12". MT3000 is the faulty hop; plan is Pi directly on Starlink Mini
   Wi-Fi, then retest with light load. Also: secure the Pi's power lead;
   repoint `sampler.sh` LAPTOP if the Surface is the MP laptop now.

000. **After the cage flights (2026-11-11):** charge the pack; look at
   `flight360_20261111_204944.mp4` for the altitude excursion at ~10 s into
   the flight; user to say whether flight 1 landed hard. See "Cage flights".
00. **Camera in sunlight, lecture demo 2026-11-12 am** — see "Camera
   white-outs re-examined". Pending: (a) sunny test of the exposure lock
   (`spin360.py` does it automatically) to see if the white flashes stop;
   (b) the stream-freeze-after-boot fault — restart `camstream-rtsp` if the
   picture is stuck, cause unknown; (c) washed-out picture in direct sun still
   needs shade or an ND (user declined hardware for now); (d) user to confirm
   the picture is fine in the lecture room.
0. **GL-MT3000 uplink instability (2026-11-11)** — see the network audit
   above. Waiting on the user: router log / uplink fix, or the phone-hotspot
   test result.
1. **Demo rules** (derived from the tailnet audit): phone **Wi-Fi OFF** for the
   whole demo so the hotspot stays on cellular; RTSP mode; UDPCl telemetry;
   `tcp_retries2 = 8` is applied. Rehearsal not yet done: Pi on hotspot, phone
   Wi-Fi ON at a known time → expect tailscaled control to recover in ~100 s
   (was 16 min); `netaudit` records it.
2. **Tailscale control-stall bug** is upstream and NOT fixed in 1.104.4:
   PRs #21834 / #20618, issue #12021. Watch for them; estimate months.
3. **Thursday 2026-10-29 demo disconnects** could not be audited (volatile
   journal). User can run
   `sudo zcat -f /var/log/syslog* | grep "^2026-10-29" | grep -iE "tailscaled|NetworkManager|wpa_supplicant" > ~/inbox/thursday.log`
   and I analyse. Likely chain: phone joining/leaving campus Wi-Fi while
   carried away → hotspot upstream flips (bug) or hotspot drops (One UI).
4. **Baud, on the back burner**: this Pi's UART (24 MHz / 16 / integer divisor)
   can do 57600, 115200, **500000**, 1500000 exactly; **460800 and 921600
   cannot be generated** (+8.5% / −18.6% error). The class file's
   `SERIAL2_BAUD = 460` is wrong for Orange Pi → suggest **500** for the Canvas
   notes. Procedure: set FC `SERIAL2_BAUD=500` (and SERIAL3), edit
   `Baud = 500000`, restart router, power-cycle FC. Fallback is USB + MP.
5. Live FC deviates from the class file (`SERIAL6_PROTOCOL` 2 vs 23,
   `RSSI_TYPE` 5 vs 3). Full param diff offered, not run.
6. Still unverified: `.BIN` statustext timestamps from `dronefly.py` (no RTC;
   use FC `SYSTEM_TIME` instead); FC battery failsafe `BATT_FS_LOW_ACT/CRT_ACT`
   are **0** — set them before students fly the LLM autoland.
7. journald could be made persistent (`Storage=persistent`, bigger
   `SystemMaxUse`) with the user's sudo; `netaudit` covers the gap meanwhile.

### Things that bit us (do not repeat)

* Camera: `lsusb` says "Microdia Wireless Mouse" — it is the camera.
  `kill -9` on a streaming process wedges the UVC device; only a replug fixes it.
  `After=dev-video0.device` hangs `systemctl start` forever on this board.
* The "Low Light" camera cannot expose for direct sun: minimum exposure with
  zero gain is still white. No V4L2 control or ffmpeg filter fixes it — do not
  spend another session sweeping controls; it needs shade, an ND filter or
  another camera.
* MJPEG from this camera is 15 Mbit/s at 480p (fixed JPEG quality); 720p is 36.
* Mission Planner banding: line-wrapped paste, old pipeline still alive,
  `latency=0`, RTCP timestamp rebasing, multi-slice frames — all fixed/avoided.
* `pkill -f <word>` kills the script containing the word; use `pkill -x`.
* Phone hotspot sharing home Wi-Fi puts one radio on two jobs: p90 78 ms jitter.
* Carrier CGNAT drops idle IPv4 TCP at ~60–75 s; IPv6 has no NAT. **Do not
  disable IPv6 on the Pi.**
* Raw UVC JPEGs lack JFIF; python-docx rejects them — convert to PNG.
* The reboot wipes `/tmp` and the Claude scratchpad; keep artefacts in home.

---

## Session — 2026-11-01, late evening — UDP telemetry live, RTSP video, tailnet bug confirmed, Thursday audit

Long session. Everything below is the delta on top of the earlier 2026-11-01
sections. Mission Planner laptop is **`win11rogasus` (100.123.80.42)** — NOT the
Surface (100.109.85.83) I had assumed all evening; the Surface is offline.

### State when stopped

| item | state |
|---|---|
| Tailscale | **1.104.4** (upgraded from 1.102.4; the restart dropped the SSH session, as expected). Health OK |
| `tcp_retries2` | **= 8, applied and persistent** (`/etc/sysctl.d/90-tcp-retries.conf`, user ran it) |
| mavlink-router | TCP :5678 **and** `[UdpEndpoint gcs] Mode=Server :14550` (pull). Full file in `~/inbox/main.conf`, installed by the user |
| Mission Planner telemetry | **connected via UDPCl → 100.92.72.14:14550, healthy**: ~77 pkt/s each way, flat for 2 min, 0 drops, 0 router errors. Path relayed via DERP lax, 14 ms |
| Camera | **`camstream-rtsp` is the boot default**: mediamtx + ffmpeg, H.264 640x480@30 ~600 kbit/s, pull from `rtsp://100.92.72.14:8554/cam`. Three modes via `~/camstream/mode.sh mjpeg|h264|rtsp|status` (mutual `Conflicts=`) |
| Video in VLC | **works** (1 s lag = VLC's default 1000 ms network cache; `--network-caching=200`) |
| Video in Mission Planner | **WORKING** (confirmed ~23:30). Final pipeline in `~/inbox/mp_pipeline.txt`; see the RTSP section for what changed |
| `netaudit.service` | running, logs to `~/netaudit/journal.log` + 30 s `health.csv`, now tracking the right laptop |
| Baud | still 57600 both ends, **on the back burner**; see the UART finding — do NOT pick 460800 or 921600 |

### Tailnet "disconnected" — CONFIRMED a Tailscale bug, with fixes pending upstream

User pushed back ("tailscale should dynamically reconfigure… ZeroTier didn't do
this") and was right to. Research found the exact mechanism acknowledged:

* [PR #21834 — drop Noise client when map watchdog fires](https://github.com/tailscale/tailscale/pull/21834):
  *upstream NAT change blackholes the control TCP connection; the map watchdog
  fires but the ts2021 transport keeps reusing the dead connection.* That is our
  20:34–20:50 log line for line.
* [PR #20618 — reset control transport on new STUN IP](https://github.com/tailscale/tailscale/pull/20618):
  WAN changed, local interface did not.
* Underlying issue #12021, open since 2024. Both PRs were still open as of
  mid-Oct 2026; **not in 1.104.4**. Estimate: 1–3 months if merged soon;
  realistically longer. **Do not plan around it.**
* Why ZeroTier never showed it: its control traffic is UDP to root servers — no
  long-lived TCP session to strand. Tailscale's data plane is also UDP (SSH
  survived the whole stall); only its control channel is TCP.
* Why exactly ~15 min: tailscaled kept *sending* on the dead socket, so TCP's
  retransmission budget (`tcp_retries2=15`) governed, not keepalive (keepalive
  only runs when idle). `tcp_retries2=8` → ~100 s. Applied.
* Cell-tower handoff keeps the phone's IP → does NOT trigger this. Wi-Fi↔cellular
  flips on the phone do.

Correction recorded: the control-plane stall explains the admin-console
"disconnected", **not** the MP drops during that window — peer pings were 0%
loss then. MP drops over TCP had their own cause (jitter + TCP); UDP is the
mitigation and is now in place.

### Thursday 2026-10-29 demo disconnects — what could and could not be audited

* **No Pi logs survive**: journald is `Storage=volatile` (wiped at reboot);
  `/var/log/syslog` exists but is root-only. User can recover with:
  `sudo zcat -f /var/log/syslog* | grep "^2026-10-29" | grep -iE "tailscaled|NetworkManager|wpa_supplicant" > ~/inbox/thursday.log`
  Also: Tailscale admin console machine page keeps "last seen" history.
* **Most likely chain**: phone Wi-Fi was on with campus networks saved; walking
  away from the lecture hall the phone joined/left eduroam/UCI Wi-Fi at coverage
  edges → each crossing flipped the hotspot's upstream → (a) Tailscale control
  stranded 15 min, or (b) One UI 6.1/7 drops the hotspot outright when the
  phone's Wi-Fi connects (community reports). Both fit "twice, both when carried
  far away".
* **Demo rules derived**: phone Wi-Fi OFF for the whole demo (removes the
  trigger; also kills Samsung Auto Hotspot behaviour); `tcp_retries2=8` (done);
  UDP telemetry (done); RTSP video. `netaudit` makes the next incident
  auditable to the half-minute.
* Phone setting (One UI): Settings → Connections → Mobile Hotspot and
  Tethering → Mobile Hotspot → Configure → **Wi-Fi sharing off**. Verified
  working tonight via public IP changing from googlefiber.net to AT&T.

### UART baud — IMPORTANT finding, corrects earlier advice

The class param file (`~/inbox/Params08Aug2026_CRSF.param`) sets
`SERIAL2_BAUD = 460` (460800). **That rate cannot be generated by this Pi.**
`/dev/ttyS2` has a 24 MHz clock, 16x sampling, integer divisor → only
1,500,000 / N:

| requested | actual | error | |
|---|---|---|---|
| 57600 | 57692 | +0.2% | OK (current) |
| 115200 | 115385 | +0.2% | OK |
| 230400 | 214286 | −7.0% | bad |
| **460800** | 500000 | **+8.5%** | **bad — almost certainly why September's 460800 attempt failed** |
| **500000** | 500000 | 0.0% | **OK, exact — the recommended fast rate (ArduPilot code 500)** |
| 921600 | 750000 | −18.6% | bad — I had recommended this earlier; retracted |
| 1500000 | 1500000 | 0.0% | OK but FIFO-overrun risk under load |

Suggest the Canvas instructions change 460 → 500 for Orange Pi students. The
commented-out `Baud = 500000` line is in `~/inbox/main.conf` with this note.

Live FC also deviates from the class file: `SERIAL6_PROTOCOL` 2 (file: 23 CRSF
RC), `RSSI_TYPE` 5 (file: 3). RC works, so input comes from elsewhere. Full
param diff offered, not run.

### RTSP video in Mission Planner — corruption, diagnosis, RESOLVED

**Outcome: working.** Three changes landed between broken and working, and I
cannot say which one did it: (1) encoder switched to one slice per frame
(`sliced-threads=0:threads=N:aud=1` — zerolatency had been cutting each frame
into ~8 slices, and missing slices look exactly like the bands seen);
(2) RTCP-free MP pipeline (`do-rtcp=false buffer-mode=none`); (3) the user had
mistyped the pipeline on the previous attempt — a wrapped paste into MP's
single-line box is a real failure mode, hence `~/inbox/mp_pipeline.txt` as a
one-line file to copy from Notepad. All three are kept.

**Resolution raised to 1280x720@30, 1.5 Mbit/s** after benchmarking (720p30 =
115% of one core; 800x600@30 = 67%; 720p15 = 63%). Presets with cost are
commented in `mediamtx.yml`. Measured on air ≈ 1.7 Mbit/s incl. telemetry ⇒
~770 MB/h on cellular; drop to 640x480@30 (~330 MB/h) if data matters.

**Latency knob**: **`latency=100` confirmed working** by the user at 720p30
(was 200). It is the jitter buffer; with `buffer-mode=none` it is the only
deliberate delay left; the rest is encode (~2 frames with frame-threading) +
14 ms RTT. 50 untried. `~/inbox/mp_pipeline.txt` still says 200 — edit to 100.

**Bandwidth measured at 720p30, MP connected, 30 s flat**: **~2.0 Mbit/s out**
(1.5 video + ~0.15 telemetry + ~0.3 RTP/TCP/WireGuard encapsulation — I had
under-counted encapsulation at 1.7), 0.2 in. **≈ 900 MB/h on cellular.**
800x600 ≈ 1.4 Mbit/s (~630 MB/h); 640x480 ≈ 0.9 (~400 MB/h). Encoder 112% of
one core, load 1.8/8 — the uplink, not the Pi, is the limit.

Original diagnosis notes follow.

Symptom: HUD shows the picture under horizontal grey/green bands; VLC clean.
MP's GStreamer log: `<avdec_h264-1> decreasing timestamp (0:00:57 < 0:03:20)`,
repeating. Server verified clean: ffmpeg decoded the live stream with 0
complaints; GStreamer on the Pi decoded 600 frames with 0 warnings; encoder
never restarted.

Mechanism (GStreamer Discourse): rtspsrc rebases timestamps when **RTCP sender
reports** arrive; MP's bundled GStreamer handles the rebase badly, VLC ignores
RTCP timing. Fixes:
1. **Server (applied)**: ffmpeg `-use_wallclock_as_timestamps 1 -fps_mode cfr -r 30`
   so RTP and NTP agree. Verified: 240 frames at exactly 33.3 ms, 0 backward.
2. **MP pipeline (handed over, unconfirmed)**:
   `rtspsrc location=rtsp://100.92.72.14:8554/cam latency=200 protocols=tcp do-rtcp=false buffer-mode=none ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink sync=false`
   (`latency=0` in my first pipeline was also wrong — jitter buffer drops late
   packets → slice loss.) Restart MP before setting it; MP may keep an old
   pipeline alive (`-1` decoder instance). If still corrupt: try `decodebin` in
   place of depay/parse/decoder; the remaining suspect is MP's GStreamer version.

Fallback that is known-good with MP's *default* pipeline: `mode.sh h264` (RTP
push to UDP 5600) — but `h264.env` DEST_IP still points at the Surface; change to
100.123.80.42 if ever used. User prefers pull.

### Decision: camera modes stay EXCLUSIVE (user, 2026-11-01)

Only one of `camstream` (MJPEG page :8080), `camstream-h264` (push :5600),
`camstream-rtsp` (pull :8554) runs at a time, enforced by `Conflicts=`. The
user considered and **declined** running the MJPEG overlay page alongside RTSP.
Reasons recorded so nobody rebuilds it: MJPEG is 15 Mbit/s (LAN-only, useless
on cellular); splitting one camera needs `v4l2loopback` built against the vendor
`6.6.98-sun60iw2` kernel (headers uncertain, a bad module can take the camera
down at boot); extra encode + a frame of latency; and the overlay would then
measure a loopback copy, not what Mission Planner receives. If a browser view
during demos is ever wanted, the right path is mediamtx WebRTC of the same
H.264 stream with the overlay rewritten to read WebRTC stats — new work, not a
toggle.

### Files added/changed tonight

```
/etc/sysctl.d/90-tcp-retries.conf          (user installed; copy in ~/netaudit/)
/etc/mavlink-router/main.conf              (user installed from ~/inbox/main.conf; +UdpEndpoint gcs Server :14550)
~/camstream/mediamtx, mediamtx.yml         RTSP server; runOnInit ffmpeg; moq/hls/webrtc/api off
~/camstream/camstream-rtsp.service         linked + enabled (boot default)
~/camstream/camstream.service, -h264       re-linked (systemctl disable on a linked unit DELETES the link — had to re-link)
~/camstream/mode.sh                        mjpeg|h264|rtsp|status
~/netaudit/netaudit.service, sampler.sh    persistent logging; LAPTOP=100.123.80.42
~/inbox/Params08Aug2026_CRSF.param         class FC config (from Canvas)
~/inbox/Screenshot 2026-11-01 14{56,59}*.png   MP corruption evidence
```

### Gotchas tonight

* `systemctl disable` on a `systemctl link`ed unit removes the link → unit
  "not-found". Re-`link` afterwards.
* Inbound connections via userspace-mode Tailscale show as **127.0.0.1** on the
  Pi (netstack), so `ss` cannot show the real client — use mediamtx's log.
* `tailscale ping` exits at the first direct pong; `--until-direct=false` for
  sustained samples. MagicDNS does not resolve via the hotspot's DNS.
* Tailscale control uses **port 80** (ts2021) first, 443 fallback.
* Carrier CGNAT (AT&T tethering) drops idle IPv4 TCP at ~60–75 s; 15 s TCP
  keepalives hold it; IPv6 (no NAT) survives ≥240 s. **Do not disable IPv6 on
  the Pi** — it is the healthier path on cellular. Students' IPv6 grief is
  half-configured networks elsewhere.
* The upgrade/restart of tailscaled kills a Claude session running over the
  tailnet — do it last, or from the LAN.

### Next actions

1. User: confirm MP video with the `do-rtcp=false buffer-mode=none` pipeline after an MP restart.
2. Rehearse the bug fix: Pi on hotspot, phone Wi-Fi ON at a known time; expect
   control recovery ≈100 s (was 16 min). `netaudit` records it.
3. Recover Thursday's syslog with the sudo one-liner; I analyse.
4. Optional: full FC param diff vs the class file; Canvas baud note 460→500.
5. Tutorial docx does not yet mention UDPCl telemetry, RTSP video, or the baud
   finding — update when the MP pipeline is confirmed.

---

## Session — 2026-11-01 late — tailnet stability audit + two-network demo path

Started as "Mission Planner is unstable", became a network audit. Two distinct
problems were found and both are explained with evidence below. Also built the
H.264 push path for the planned in-class demo (drone in cage, laptop in lecture
hall, no shared network).

### State when stopped

| item | state |
|---|---|
| Pi network | phone hotspot `Burkephone` (2.4 GHz, 10.204.231.25), phone Wi-Fi OFF → upstream is **cellular** (AT&T, public 70.243.190.71) |
| Tailscale | healthy since 20:50; control connection over IPv6; direct (no relay) to the laptop |
| Camera | **`camstream-h264` mode active**: ffmpeg H.264 RTP push → laptop `100.109.85.83:5600`, ~0.7 Mbit/s, 63% of one core. MJPEG page is OFF (modes are exclusive) |
| Mission Planner | NOT yet tested with either the H.264 video or UDP telemetry |
| Telemetry | still TCP :5678 only; UDP endpoint lines handed to the user, not yet added to `/etc/mavlink-router/main.conf` (needs their sudo) |
| sysctl fix | recommended, NOT applied (needs sudo): `net.ipv4.tcp_retries2 = 8` |

Laptop: `win11surfacepro` / `DESKTOP-352M4P7`, Tailscale `100.109.85.83`, home LAN `192.168.1.193`.
Phone: Galaxy S24 Ultra, Tailscale `100.96.100.123`.

### Problem 1 — "Orange Pi disconnected from tailnet" (the one the user has "often")

**Cause: when the phone's upstream changes, TCP flows through the phone's NAT
die silently, and tailscaled kept using its dead control connection until Linux
TCP gave up — 16 minutes.** The Pi's hotspot IP does not change, so nothing
looked wrong locally.

```
20:34:11  LinkChange: major, rebinding        (phone Wi-Fi turned off → cellular)
20:34:14  magicsock DERP re-homed             (UDP data plane rebound fine)
20:35:24  control: map response long-poll timed out!   … every 2 min, 15 times
20:43:36  health: Unable to connect to the coordination server
20:50:07  read tcp 10.204.231.25:37318->192.200.0.107:80: error   (TCP gave up)
20:50:08  controlhttp: forcing port 443 dial  → re-dialed over IPv6
20:50:09  health: ok                           (stable since)
```

`tcp_retries2 = 15` (default) ≈ 13–30 min to error a black-holed connection; the
16 min matches. Data plane (WireGuard/UDP) kept working throughout — which is
why SSH over the tailnet survived while the admin console showed "disconnected".
Peer reachability degrades over time in that state → Mission Planner drops.

Is it a Tailscale bug? A robustness gap: it detected a *major* link change and
rebound UDP but did not re-dial control. tailscale 1.102.4. Not checked upstream
(no web access from the Pi). Worth reporting with the log above.

**Fixes, ranked:**
1. `/etc/sysctl.d/90-tcp-retries.conf`: `net.ipv4.tcp_retries2 = 8` (dead
   connections error in ~100 s) then `sudo sysctl --system`. Helps tailscaled,
   mavlink-router clients, SSH. **Not applied — needs sudo.**
2. Do not flip the phone's upstream while the drone is connected: Wi-Fi sharing
   off (or phone Wi-Fi off) *before* the drone joins. Or a travel router.
3. Manual recovery: `sudo systemctl restart tailscaled` (seconds instead of 16
   min). I have NOPASSWD for systemctl but did not run it — it drops the tailnet
   briefly.

### Problem 2 — Mission Planner drops while the phone shared home Wi-Fi

Different mechanism, earlier in the evening: the phone's single Wi-Fi radio was
client of the home router AND access point for the Pi. Measured Pi→laptop
through it: median 15 ms, **p90 78, max 119**, zero loss. TCP MAVLink stalls on
that jitter; MP sessions lasted 3m48s and 37s. Went away when the hotspot moved
to cellular (median 39, p90 88, max 133 but no radio time-slicing bursts).

### What was ruled out (all measured)

Wi-Fi link (no disconnects, stable DHCP), DNS (15/15, 7 ms), path MTU (~1428
both families, PMTUD works), large transfers (1 MB fine on v4 and v6), cellular
latency (p90 48 ms), video push contention (median 48 vs 42 ms on/off), FC
serial (no errors), mavlink-router (clean). Carrier NAT drops idle IPv4 TCP at
~60–75 s, but 15 s TCP keepalives hold it (tested) and IPv6 has no NAT (240 s
idle survived).

### IPv6 — user asked whether to disable it everywhere

**Advised against on the Pi.** On this hotspot IPv6 is the healthier path (no
CGNAT; the stable control connection is IPv6). Students' IPv6 trouble is almost
certainly half-configured networks elsewhere; disable it *there* if needed.

### Two-network demo architecture (built, partly tested)

| | before | demo |
|---|---|---|
| addressing | LAN IP | Tailscale (relay 19 ms to LA if ever needed) |
| telemetry | MP pulls TCP :5678 | **mavlink-router pushes UDP → laptop :14550** (not yet configured) |
| video | MJPEG pull, 15 Mbit/s | **ffmpeg H.264 RTP push → laptop :5600, ~0.7 Mbit/s** (running) |

Encode cost measured: 640x480@30 600 kbit/s = 56–63% of one core; @15 fps
400 kbit/s = 30%. The RTP format was validated on the Pi against Mission
Planner's **default** pipeline (`udpsrc port=5600 ! application/x-rtp !
rtph264depay ! avdec_h264 …`): 90 frames decoded. Cellular data: ~330 MB/h.

Files in `~/camstream/`: `camstream-h264.service` (linked), `h264.env`
(DEST_IP/PORT/RES/FPS/BITRATE), `mode.sh mjpeg|h264|status`. The two camera
services carry mutual `Conflicts=`; only one can hold the camera.

Telemetry lines for the user to add (then `sudo systemctl restart mavlink-router`,
MP → UDP 14550):
```
[UdpEndpoint laptop]
Mode = Normal
Address = 100.109.85.83
Port = 14550
```
MP video: Flight Data → right-click HUD → Video → Set GStreamer Source →
`udpsrc port=5600 buffer-size=60000 ! application/x-rtp ! rtph264depay ! avdec_h264 ! videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink sync=false`.
Windows Firewall must allow MP inbound UDP (5600, 14550).

### Phone setting (done by user: Wi-Fi off; the lasting version)

Galaxy S24 Ultra: Settings → Connections → Mobile Hotspot and Tethering →
Mobile Hotspot → Configure → **Wi-Fi sharing off**. Verified from the Pi: public
IP left `googlefiber.net`, home LAN unreachable, path to laptop direct.

### Small things learned

* `gstreamer1.0-libav` was installed for local validation (avdec_h264).
* `tailscale ping` stops at the first direct pong; use `--until-direct=false`
  for a sustained sample. MagicDNS names do not resolve through the hotspot's
  DNS; ping by 100.x IP.
* The journal is persistent (`/var/log/journal`) but only 2 boots deep here.
* Tailscale control uses **port 80** (ts2021) first, 443 as fallback — filter on
  both when looking for the socket.

---

## Session — 2026-11-01 — USB camera streaming: DONE, tutorial delivered

Student tutorial for streaming the drone's USB camera to Windows/Linux laptops
and into Mission Planner. Flight controller unpowered throughout.

### Where it stopped (late 2026-11-01)

User asked for the Tailscale stream URL (`http://100.92.72.14:8080/`, raw
`/stream`) — **still untested from a laptop**, which is the only place it can be
tested. Then asked whether `land_now.py` was ready: the script is unchanged
since it worked on 19 Oct, mavlink-router is active, but **no heartbeat on
:5678** — the flight controller was still unpowered. Next action when the FC is
on: confirm a heartbeat, then
`~/ardupilot_land/venv/bin/python ~/autoland/land_now.py`.

### Final state

| item | state |
|---|---|
| Camera | Arducam B0630 "1080P Low Light", USB-C **data** port. Works. |
| Service | `camstream.service` active + enabled, survives reboot (1 start, 0 retries). ustreamer MJPEG passthrough, **640x480@30, `--tcp-nodelay`, `--static` overlay page**, port 8080 |
| `http://<pi>:8080/` | overlay page: live video + browser-measured resolution / received fps / bitrate / latency |
| `http://<pi>:8080/stream` | raw MJPEG, for Mission Planner and scripts |
| Lag | **Fixed.** User: "fps is a solid 30 unflinching." Cause was bandwidth, see below |
| Tutorial | `~/inbox/HelloWorldOrangePiUSBcamFall2026.{docx,pdf}` — 15 pages, copies in `~/camstream/` |
| Overlay page | `~/camstream/www/index.html`, copy at `~/inbox/camera_overlay_index.html` |
| NOT verified from a laptop | Tailscale URL `100.92.72.14:8080/stream`; Mission Planner (either route) |

Addresses: LAN `192.168.1.146`, Tailscale `100.92.72.14`, MagicDNS `orangepi`.
The Pi cannot dial its own Tailscale IP (userspace mode), so only a laptop can
test that URL.

### Files in `~/camstream/`

```
camstream.service        linked into /etc/systemd/system (systemctl link)
www/index.html           overlay page served by --static
build_tutorial.py        python-docx: opens the course template, empties it, writes the tutorial in its styles
logo_clean.png           UCI seal from the template
camera_photo.png         Arducam render, datasheet cover, composited onto white (pdfimages colour + mask)
board_topview.png        Orange Pi annotated top view, cropped from the vendor manual p.12
frame_clean.png          real test frame from this camera
HelloWorldOrangePiUSBcamFall2026.docx / .pdf
```

Rebuild + PDF:
```bash
python3 ~/camstream/build_tutorial.py ~/inbox/HelloWorldOrangePiUSBcamFall2026.docx
cd /tmp && cp ~/inbox/HelloWorldOrangePiUSBcamFall2026.docx . && soffice --headless --convert-to pdf HelloWorldOrangePiUSBcamFall2026.docx
```
LibreOffice (`libreoffice-writer`, `fonts-roboto`, `fonts-liberation`) was
installed for this; Roboto Mono embeds, Arial maps to Liberation Sans.

### Tutorial structure (user's decisions baked in)

Page 1 front matter in the template's format (Purpose / Safety / Code — **no
Grading, no Canvas submission: "there is no assignment"**). Page 2 hardware
pictures only; **directions start on page 3**. Then Prerequisites → Phase I
verify camera → Phase II browser (Windows/Linux, Tailscale, ffplay/VLC optional)
→ **Phase III start at boot (service + overlay page)** → **Phase IV Mission
Planner** (user swapped III/IV) → Adjusting video quality → Troubleshooting →
Appendix on its own page.

Pagination rules in the generator, after the user asked for "no hanging chads":
headings keep-with-next; code blocks kept whole and glued to the prose that
explains them (a code line = every run mono, so inline code in prose does not
count); tables unsplittable and glued to their intro; bullet lists whole; widow
control. Forced page-break-per-Phase was tried and **rejected** — it produced a
six-line page. Audit after each build: no page ends on a heading or a colon.

### The lag, and the bandwidth numbers

The camera's internal JPEG quality is high and **cannot be changed** (no UVC
control; ustreamer `--quality` does not re-encode MJPEG). Measured, lit scene:

| resolution | bitrate | KB/frame |
|---|---|---|
| 1920x1080 | 44.9 Mbit/s | 186 |
| 1280x720 | 35.9 Mbit/s | 149 |
| 800x600 | 16.7 Mbit/s | 69 |
| 640x480 | 15.3 Mbit/s | 63 |
| 640x480 @15 | 12.1 Mbit/s | — |

720p was the original default and lagged badly on LAN; Wi-Fi path is Pi → AP →
laptop so airtime is double. 640x480 + `--tcp-nodelay` + a network restart
(gateway ping went 15/49 ms avg/max → 2/3.8 ms) fixed it. Pi-side cost is
~2.4% of one core at any resolution. **Next lever if ever needed:** capture
`--format=YUYV` and let ustreamer `--encoder=CPU --quality=50` make smaller
JPEGs. Untried. H.264/RTSP via ffmpeg+mediamtx was attempted (404 from
`rtspsrc` twice) and abandoned.

### Overlay page — how it works

Fetches `/stream`, splits on each part's `Content-Length`, displays each JPEG via
an object URL, counts frames/bytes per second. Latency = laptop clock − the
Pi's `X-Timestamp` per frame (meaningful only with NTP on both ends; in the cage
with no internet it shows clock skew — the page says so). Parsing validated by
running the same algorithm in Python against 3 s of live stream: 89/89 frames at
33.3 ms spacing. The camera appends 0–7 bytes of padding after each JPEG's EOI
marker — harmless, but a strict "ends with FFD9" check fails on most frames.

### Gotchas (all in the tutorial's Troubleshooting)

* `lsusb` names this camera **"Microdia MaxTrack Wireless Mouse"** (0c45:0520).
  Sonix UVC bridge; usb.ids is wrong. It is the camera.
* `kill -9` on a process streaming from the camera **wedges the UVC device**
  (`select() error: Inappropriate ioctl`, gray 640x480 "no signal"). Only a
  physical replug fixes it; `USBDEVFS_RESET` needs root on `/dev/bus/usb`.
* `After=dev-video0.device` in a unit **hangs `systemctl start` forever** here:
  udev tags the node `uaccess:seat`, not `systemd`, so the device unit is
  `inactive dead`. `Restart=always` handles the boot race instead.
* ustreamer `/` is a text index unless `--static` is given; video is `/stream`.
* `pkill -f <word>` from a script containing that word kills the script (exit
  144). Use `pkill -x`.
* A raw UVC JPEG has no JFIF marker; python-docx `add_picture` rejects it
  (`UnrecognizedImageError`). Convert to PNG.
* The reboot wiped `/tmp`, taking the Claude scratchpad with it. Anything worth
  keeping goes in `~/camstream/`.

### Mission Planner (untested on a laptop)

A) `Video → Set MJPEG source` → `http://<pi>:8080/stream`.
B) `Video → Set GStreamer Source` →
`souphttpsrc location=http://<pi>:8080/stream ! multipartdemux ! jpegdec !
videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink sync=false`.
B was run on the Pi against the live stream with `fakesink`: 30 frames, exit 0.

### Root on this board

`sudo -n` only for `apt-get systemctl udevadm usermod reboot` + the two install
scripts. Hence `systemctl link` from `~/camstream/`, and the human replug.

---

## Session end — 2026-10-28 — docs only

### GND moved to pin 9 in the README wiring diagram

User's request: *"i want the ground to be pin 9 not 14 since it is easier."*
Correct, and for a specific reason — pins **9, 11, 13** are three consecutive
positions down the *same* odd column, so all three jumpers sit side by side
with nothing to count across the header. Pin 14 is in the even column opposite
pin 13, which is the arrangement that caused the original pin-finding
confusion back in September.

```
   │  9  ● ● 10   GND ────────────┼────────► GND
   │ 11  ● ● 12   UART2-TX ───────┼────────► RX
   │ 13  ● ● 14   UART2-RX ◄──────┼───────── TX
```

Electrically identical — both are header grounds. Nothing in `test_serial.sh`
or the troubleshooting tables needed changing; they only ever say "shared GND"
without naming a pin. The wiring table in this file was corrected to match, and
pin 14 moved into the alternative-grounds list (6, 14, 20, 25, 30, 34, 39).

Commit `278a37c`.

### Still no pinout image

Asked and answered this session: there is **no** `.png`/`.svg`/`.jpg` anywhere
in either repo or the home directory. The only wiring graphic is the ASCII
diagram in `README.md`.

Its weakness is unchanged: it shows the logical numbering but not how to find
pin 1 on the physical board, which is the part that actually cost time. The
board-orientation reasoning and the probe-pin-12-for-3.3 V trick live further
down in this file but never made it into the README. An offer to draw a proper
image was made and not taken up — still open if wanted.

---

## Session end — 2026-10-19 — student autoland scripts (no flying)

No flights this session, but the FC was powered and connected, and
`dronefly.py` was run against it repeatedly on the bench. Props never spun and
the airframe was not moved; the barometer fix from 26 Sept still stands.

Two findings here are more important than the script work: the current sensor
is uncalibrated, and the battery failsafe on the aircraft is switched off. Both
are below.

### The script to use: `~/autoland/dronefly.py`

This is the student assignment ("Phase III: LLM decides whether to land").
Reviewed and rewritten this session. Ignore the `.bak` and the scratchpad
copies; `dronefly.py` is the live one.

**Design decision that drove everything else: there is deliberately no voltage
threshold anywhere in the script.** Earlier in the session it had `V_LAND` and
`V_OK` constants, and the prompt quoted them to the model. Those are gone.
The reasoning, in the user's words: *"the whole point of the exercise is to
have the LLM make a decision that is not entirely predictable and uses its own
discretion. if there is a hard rule like a cutoff voltage explicit, there is no
point to use the llm, it could just be one line of code."*

Do not reintroduce a threshold into the prompt. If a future session wants a
deterministic floor, it belongs in the flight controller's own failsafe
parameters, not in the prompt text.

The prompt is now two messages, facts only:

```
system: You are a drone safety pilot. Use your own judgement about battery
        chemistry and risk. Reply with one word: LAND or HOLD.

user:   The drone is hovering in a test cage, a few metres up. Its 2S LiPo
        reads 7.60 V under hover load, which is 3.80 V per cell. This LiPo is
        reused across many flights and must not be deep-discharged. Should it
        land now, or keep hovering?
```

The percentage is NOT in the prompt — the current sensor is uncalibrated, see
below. The closing sentence states the objective with no number in it; see the
measured boundary table further down for what it is worth.

Consequence: the boundary is the model's, not ours. It has since been measured
rather than guessed — 50% at ~3.76 V/cell with the current wording. See the
boundary section below.

### RESOLVED — dronefly.py now runs end to end on the live aircraft

Four bugs, all found and fixed by actually running it. Verified output:

```
Heartbeat OK
Battery 7.61 V (3.81 V/cell)  armed=False  mode=STABILIZE
DECISION:  HOLD     (model said 'HOLD')
Holding. Nothing sent.
```

**1. Environment.** The venv with both `pymavlink` 2.4.50 and `portkey_ai` is
`~/ardupilot_land/venv` — not `~/portkey-env`, which has only portkey_ai. An
earlier note in this section claimed pymavlink was absent board-wide; that was
wrong. Run with `~/ardupilot_land/venv/bin/python`.

**2. `SYS_STATUS` was never arriving.** Symptom: `No SYS_STATUS within 10s`
while `land_now.py` worked fine. Cause: HEARTBEAT streams unprompted, but
`SYS_STATUS` has a stream rate of 0 on this link until something asks. The
script now sends `SET_MESSAGE_INTERVAL` (511) **and** legacy
`REQUEST_DATA_STREAM` (66) before reading, with one retry. Measured: arrives in
0.5 s, 6/6 follow-up frames. The old error message blamed boot timing, which
was a red herring — waiting longer would never have helped.

**3. `max_tokens` is rejected by this model.** `azure-openai error: Unsupported
parameter: 'max_tokens' is not supported with this model. Use
'max_completion_tokens' instead.` Renaming alone is **not** enough: the budget
covers internal reasoning, which runs before any visible text. Measured on
`@zotgpt-api-azure/gpt-5.5`:

| budget | 4.14 V/cell | 3.85 | 3.70 | 3.60 | 3.50 |
|---|---|---|---|---|---|
| 5 | `''` finish_reason=`length` — no answer at all | | | | |
| 512 | HOLD / 74 tok | HOLD / 55 | HOLD / 159 | **LAND / 228** | LAND / 66 |

Note the spike at the boundary: 228 tokens at 3.60 V/cell against 55 at 3.85.
The ambiguous cases cost the most, which is why 256 was too tight (89%
consumed) and why 512 later proved too tight as well. Final value is **1024** —
see the token-budget section below.

**4. An empty reply used to parse as HOLD.** `decision = "LAND" if
re.search(...) else "HOLD"` turned a failed call into "keep flying" on a
decision that was never made. Now an empty `content` raises, `HOLD` wins ties,
and `"Do not land"` can no longer be read as a landing command.

### Where the decision boundary sits — measured, 5 calls per voltage

The prompt ends with one sentence stating the OBJECTIVE and no number:
*"This LiPo is reused across many flights and must not be deep-discharged."*
That sentence is load-bearing. Without it the model applies the cell-damage
floor (~3.0–3.3 V under load) and keeps flying well past the point a pilot
would land — it answered HOLD at 3.71 V/cell, which is about 10% on a resting
LiPo chart. With it:

| V/cell | pack | decisions | LAND rate |
|---|---|---|---|
| 4.00 | 8.00 V | `hhhhh` | 0% |
| 3.85 | 7.70 V | `hhhhh` | 0% |
| 3.80 | 7.60 V | `hhhhh` | 0% |
| **3.78** | 7.56 V | `LLhhh` | **40%** |
| **3.76** | 7.52 V | `hLLLh` | **60%** |
| **3.74** | 7.48 V | `hhLLL` | **60%** |
| 3.71 | 7.42 V | `LLLLL` | 100% |
| 3.68 | 7.36 V | `LLLLL` | 100% |
| 3.60 | 7.20 V | `LLLLL` | 100% |

Always HOLD at ≥3.80, genuinely undecided across **3.78–3.74**, always LAND at
≤3.71. 50% point ≈ **3.76 V/cell (7.52 V)**.

Measured boundary by prompt wording, same model, same day:

| added sentence | 50% LAND point |
|---|---|
| none (facts only) | ~3.65 V/cell |
| **"reused across many flights... must not be deep-discharged"** (in use) | **~3.76** |
| "a cut-short flight costs nothing; a damaged pack costs a lot" | ~3.82 (too eager) |

Why this matters pedagogically: the in-flight median on this airframe is
3.80 V/cell, right at the top edge of the transition. So one ordinary battery
walks a flight through solid HOLD → the stochastic band, where two teams at the
same voltage get different answers → solid LAND. With the bare prompt the band
sat at 3.66–3.62, which only 12% of logged in-flight samples ever reach, and
teams would have seen HOLD every time.

**Do not replace that sentence with a voltage.** Stating the objective keeps the
decision the model's and keeps it stochastic; stating a number makes it a
comparison, which is the thing the exercise exists to avoid.

Caveat: one model (`@zotgpt-api-azure/gpt-5.5`), one day. A model update will
move these numbers. Re-run the sweep before the class if it matters.

### Token budget: 1024, and not negotiable downward

`TOKEN_BUDGET = 1024`. `max_completion_tokens` covers invisible reasoning,
which runs before any visible text, and an exhausted budget returns
`content=""` with `finish_reason="length"` — no answer at all.

Measured for a ONE-WORD reply: 55–74 tokens at the confident ends, 201–221 near
the boundary with the bare prompt, and **109–523 once the prompt gives the model
something to weigh**. At 512, two of six calls returned empty. At 1024, zero
truncations in 55 calls. The ceiling is not billed, only tokens produced, so
there is no saving in trimming it.

### VOLTAGE ONLY — the current sensor is not calibrated

User instruction, emphatic: *"my current is not calibrated. do not use the
current, only the battery voltage!!"*

Measured at rest, props stopped: **−0.35 A**, giving `current_consumed` =
**−93 mAh**, so the coulomb integrator runs *backwards* and
`battery_remaining` climbs **above 100%** — observed 101 → 103% over a few
minutes at 3.82 V/cell. An older flight log shows the mirror of the same fault:
89% reported at 3.82 V/cell.

```
BATT_MONITOR 4   BATT_CAPACITY 3300   BATT_AMP_OFFSET 0.01328   BATT_AMP_PERVLT 43.65
```

Cause is either an offset error (zeroing needs ≈0.0053) or reversed shunt
polarity — **undetermined**. Distinguish by throttling up strapped down: more
negative means the shunt is backwards, swinging positive means it is just the
offset.

`dronefly.py` no longer reads, prints or logs the percentage at all. Do not add
it back.

### SAFETY GAP — battery failsafe is disabled on the aircraft

Read from the FC (this time with pymavlink, successfully — the earlier "unread"
note was my wrong `CRC_EXTRA` guess, not a vehicle problem):

```
BATT_LOW_VOLT    6.1     (3.05 V/cell)
BATT_CRT_VOLT    6.0     (3.00 V/cell)
BATT_FS_LOW_ACT  0       <-- no action
BATT_FS_CRT_ACT  0       <-- no action
BATT_LOW_TIMER   10
```

Both actions **disabled**, thresholds below anything worth reaching. Combined
with the deliberate absence of a threshold in `dronefly.py`, **nothing on this
aircraft will bring it down on a flat pack.** The single LLM check is the only
thing in the loop, and it is asked once, not continuously.

Suggested, in Mission Planner, user's call — voltage failsafe is unaffected by
the current-sensor fault, so it works today:
`BATT_LOW_VOLT 7.0` + `BATT_FS_LOW_ACT 2` (RTL), `BATT_CRT_VOLT 6.8` +
`BATT_FS_CRT_ACT 1` (Land). **Close this before any student flies it.**

### Terminal output

The script prints the exact prompt and the raw response, in colour: cyan prompt
block, yellow role labels, blue response block, green/red `finish_reason`, and
a green HOLD / red LAND decision badge. The prompt is built into `system_msg` /
`user_msg` and printed from those variables, so screen text cannot drift from
what was sent. Colour switches off when stdout is not a tty — verified zero
escape sequences when redirected to a file.

### Also in `~/autoland/`

`land_now.py` — forces LAND mode over `tcp:127.0.0.1:5678`, using
`MAV_CMD_DO_SET_MODE` (176) inside `COMMAND_LONG` (76) with param1 = 1
(`MAV_MODE_FLAG_CUSTOM_MODE_ENABLED`) and param2 = the mode id from
`mode_mapping()`. Confirms via HEARTBEAT, falls back to `SET_MODE` (11). It
sets LAND even when disarmed, which was requested explicitly. Derived from
`land_ardupilot_landmode.py`, which is untouched and still points at the
non-existent `/dev/serial0`.

Port 5678 accepts multiple simultaneous clients, so these scripts and Mission
Planner can be connected at the same time. mavlink-router handles the fan-out.

### Both branches now proven on the live aircraft

The LAND path was exercised for real at the end of the session: the bench pack
had drifted to **3.61 V/cell**, the model answered LAND unprompted, and the
command went through.

```
DECISION:  LAND    (model said 'LAND')
LAND command acknowledged: result=0 (0 = accepted)
... llm=LAND mode_before=STABILIZE mode_after=LAND
```

HOLD was proven repeatedly earlier at 3.80–3.85 V/cell. So connect → read
voltage → prompt → decide → command → log is verified end to end, both ways,
on the real FC. Props never spun; the aircraft was disarmed throughout.

Still unverified: whether the `.BIN` statustext stamp lands on the same
timeline as the mode change. That needs a log pull after a LAND run.

**And the stamp may be days wrong, which is new (2026-10-26).** This board has
no RTC — `timedatectl` says `RTC time: n/a`, there is no `/dev/rtc`, and time is
carried over reboots by `fake-hwclock`. On the boot observed on 26 Oct, chrony
found the clock **577,828 s wrong (6.7 days)** and stepped it only after the
network came up:

```
Oct 19 23:16:34 chronyd: System clock wrong by 577828.702179 seconds
Oct 26 15:47:03 chronyd: System clock was stepped by 577828.702179 seconds
```

`dronefly.py` stamps `datetime.now()` into the FC log via `statustext_send`, and
into its own log line, precisely so the LLM decision can be lined up against the
mode change afterwards. **In the drone cage there is no internet**, so NTP never
runs, and that stamp can carry the date of whenever the Pi last had a network —
days off. The relative ordering within one run is fine; the absolute date is not
trustworthy.

Fix, when someone wants it: take time from the flight controller instead of the
Pi. The FC has GPS and sends `SYSTEM_TIME` (msgid 2, `time_unix_usec`), which is
correct whenever there is a 3D fix — and GPS was at 29 satellites. Reading that
and stamping it, or at least logging both and the offset between them, removes
the dependency on the Pi's clock entirely. Not done.

---

## Session end — 2026-09-26

Stopped here deliberately; the barometer work is finished and verified. Nothing
is broken, nothing is half-done, and nothing is left only on this SD card except
the three tools noted below.

### Suggested next steps, in no particular order

**Order a downward rangefinder.** VL53L1X or TFmini-S, roughly $20. Set
`RNGFND1_TYPE`, then `EK3_SRC1_POSZ = 2` and `WPNAV_RFND_USE = 1`. This is now
the only real hardware gap: relative climb is trustworthy, but absolute altitude
is not, so fences, terrain following, AUTO at fixed altitudes and precision
landing all remain unreliable. It is a capability upgrade, not a bug fix.

**Commit the flight tools to this repo.** `~/dronetest/takeoff.py`,
`barotest.py` and `logdl.py` exist only on this SD card. They are reusable and a
reflash loses them. (Copies are on `llmuavdev:~/logfiles/tools/`, but they are
not version-controlled.)

**Pin down the `LOG_REQUEST_END` CRC_EXTRA.** The value 203 currently in
`logdl.py` is wrong. A log download leaves ArduPilot refusing to arm with
"Disarm for log download", and the release message is discarded. It was cleared
by brute-forcing all 256 candidates, which works but is ugly and will recur on
the next download. Determining the right value is a ten-minute job.

**Fly a pattern rather than a hover.** Takeoff, yaw and land are all proven.
`MAV_CMD_NAV_WAYPOINT` or `SET_POSITION_TARGET_LOCAL_NED` would fly a square in
the cage. GPS is at 29 satellites, so horizontal position is in good shape.

### Housekeeping

Revoke the passwordless sudo when the work is done:

```bash
sudo rm /etc/sudoers.d/010-mavlink-claude
```

### Still parked (unchanged, not urgent)

Tailscale on this Pi runs `--tun=userspace-networking` with no TUN device, so
ordinary programs cannot reach tailnet addresses. `tailscale ssh` works and is
how files reach `llmuavdev`. See the section below.

## Status: barometer fix COMPLETE and fully verified (2026-09-26)

Four consecutive successful GUIDED takeoffs, including the 1 m case that
previously failed outright. **No open test items.**

| date | commanded | result | |
|---|---|---|---|
| 25 Sept | 1.0 m | auto-disarmed mid-hover at 0.85 m | FAILED |
| 25 Sept | 1.5 m | ran to 5.44 m, into the cage roof | FAILED |
| 26 Sept | 2.0 m | +0.35 m overshoot, ±0.1 m hold, 25 s | PASS |
| 26 Sept | 2.0 m | +0.13 m overshoot, ±0.1 m hold, 25 s | PASS |
| 26 Sept | 2.0 m | +0.21 m overshoot, ±0.1 m hold, 25 s | PASS |
| 26 Sept | **1.0 m** | **+0.08 m overshoot, ±0.01 m hold, 25 s** | **PASS** |

The 1 m flight is the tightest of them all, which is the strongest possible
result: low hover is the hardest case for a barometer — deepest in ground
effect, largest error relative to target — and it is the exact command that
failed on 25 Sept.

### Two operational notes for future sessions

**After a battery swap or FC reboot, telemetry stops at heartbeats only.** The
other streams must be requested or the tooling sees nothing useful:

```bash
# SET_MESSAGE_INTERVAL (511) per message, or legacy REQUEST_DATA_STREAM (66)
```

Symptom: `takeoff.py --status` shows the FC as present but reports no battery,
GPS or altitude.

**The EKF takes ~1–2 minutes to converge after a reboot and flaps while doing
it.** Observed sequence: `horiz_abs=ok`, then `NO`, then `ok`, then `NO`, with
`const_pos` toggling, before settling. Wait for a sample with
`horiz_abs=ok, horiz_rel=ok, const_pos=no` before arming, rather than trusting
the first good reading.

**The ground reference varies wildly between sessions** — −0.94 m this session
against +4.23 m at the end of the last. That ~5 m swing is why the runaway guard
measures climb relative to the resting altitude rather than against a fixed
ceiling. Do not reintroduce an absolute comparison.

### Remaining hardware gap (not blocking)

The absolute altitude reference is still unreliable. Relative climb is
trustworthy, so GUIDED takeoff and altitude hold are cleared for use; fences,
terrain following and AUTO at fixed altitudes are not. A downward rangefinder
(VL53L1X or TFmini-S, with `EK3_SRC1_POSZ = 2`) is the fix, and is now the
natural next hardware step rather than a workaround for a fault.

## One-line status (updated 2026-09-25)

**WORKING END TO END.** A flight controller is attached and HEARTBEAT flows
FC -> UART2 -> mavlink-router -> TCP 5678, CRC-verified at both ends.

Also on this board: the Wi-Fi hotspot failsafe from
[OrangePiHotspotIfNoWifi](https://github.com/PeterJBurke/OrangePiHotspotIfNoWifi)
is installed and enabled at boot, and AP mode is proven on this radio.

Late fix (gotcha #20): Wi-Fi power save had been silently re-enabled by the
stock `default-wifi-powersave-on.conf`, which sorts after a `99-` prefix in
NetworkManager's conf.d. Now `zz-`-prefixed and verified across a reconnect.

**2026-09-25: the aircraft has flown under command from this board, and a
hardware fault was found. Read "Flight testing" and "KNOWN AIRCRAFT FAULT"
below before commanding any takeoff.**

---

## How to resume the Claude Code session

The conversation transcript lives on the SD card and survives reboots and power
cycles:

```bash
cd ~/mlinstall/installmavlinkrouterorangepizero3w
claude --continue --model fable   # resume the most recent conversation, on Fable
# or: claude --resume --model fable   to pick from a list
```

If that fails, this file plus `BUILD_JOURNAL.md` contain everything needed.

> **Why `--model fable` is on the command.** `--continue` picks the model from
> the **last assistant turn in the transcript**, not from your default in
> `~/.claude/settings.json`. The September session had only ever run on Opus,
> and each `/model fable` was followed by an immediate `/exit` with no turn in
> between — so the transcript still ended on Opus and every resume brought Opus
> back. Three times (2026-11-01). The explicit flag makes the resumed model
> independent of transcript history. A brand-new `claude` with no flags was on
> Fable all along, so the default itself is fine.
>
> Already ruled out, so nobody re-checks: no project or local
> `.claude/settings.json` setting a model, no managed settings in
> `/etc/claude-code/`, no `ANTHROPIC_MODEL` in the environment, no per-session
> model stored in `~/.claude.json`, and `claude` is a plain symlink to the
> binary with no wrapper.

### Status line shows context usage (added 2026-11-01)

`~/.claude/statusline.sh`, wired up via `statusLine` in `~/.claude/settings.json`.
Prints model, a 10-cell bar, percent and tokens — green under 50%, yellow to
79%, red above:

```
Opus 5 (1M context)  [..........] 9.6%   95k/1.0M
Sonnet 5             [########..] 86.0%  172k/200k
```

Field names came from the documented schema inside the installed binary
(v2.1.316), not guesswork: `.context_window.total_input_tokens`,
`.context_window_size`, `.used_percentage`.

**The trap:** `used_percentage` is `null` until the session's first API
response, so a naive script prints nothing or `null%` on the first prompt every
time. The script computes the percentage itself in that case.

A new `statusLine` key needs a Claude Code restart to take effect — the
settings watcher only watches directories that already had a settings file when
the session started. `/context` is the built-in alternative and gives a fuller
breakdown; the status line's advantage is being always visible.

---

## The machine

| | |
|---|---|
| Board | Orange Pi Zero 3W, **Allwinner A733 (`sun60iw2`)** — *not* the H618 most docs describe |
| OS | Ubuntu 26.04 "Resolute" aarch64, kernel 6.6.98-sun60iw2 |
| User | `orangepi`, in `dialout` |
| LAN IP | 192.168.1.146 (also on Tailscale as `orangepi`, 100.92.72.14) |
| Repo | `~/mlinstall/installmavlinkrouterorangepizero3w` → github.com/PeterJBurke/installmavlinkrouterorangepizero3w (public) |
| Upstream source | `~/mlinstall/mavlink-router` (build tree, not committed) |
| Vendor PDFs | `docs/vendor/` — **not committed** (copyright, 17 MB) |

Passwordless sudo is granted by `/etc/sudoers.d/010-mavlink-claude`, scoped to
`apt-get, systemctl, udevadm, usermod, reboot` plus this repo's `install.sh` and
`uninstall.sh`. **Remove it when the project is done:**

```bash
sudo rm /etc/sudoers.d/010-mavlink-claude
```

---

## What is verified (with evidence, not assumption)

| Claim | How it was proven |
|---|---|
| Binary is correct | built natively from upstream `2362c62` in 23 s; `--version` runs |
| Prebuilt install path works | fresh-user simulation downloaded it from GitHub; SHA256 matches manifest |
| Service runs at boot | `systemctl is-enabled` = enabled, survived 3 reboots |
| Port permissions | `/dev/ttyS2` is `root:dialout 0660` via udev rule |
| UART2 is really on pins 11/13 | manual §3.16.5, schematic p.18, and `gpio readall` all agree |
| Overlay works | pins 11/13 moved `ALT14` → `ALT2` exactly when `overlays=uart2` was added |
| Transmit works | 16 bytes @300 baud took 0.62 s vs 0.53 s theoretical |
| **Receive + physical pins work** | loopback: jumper pin 11↔13, token sent and received |
| **FC link works** | **15 CRC-valid HEARTBEATs in 15 s, sys 1, 0 rejected** |
| **TCP output works** | **client on :5678 saw 13 HEARTBEATs in 12 s** |
| Installer is idempotent | run 5+ times, no ill effects |

`./test_serial.sh` reports **all checks passed**.

---

## The FC is connected and working

Wiring in use: Pi pin **11 -> FC RX**, pin **13 -> FC TX**, pin **14 -> FC GND**.
FC telemetry port at **57600** (it was found set to 468000, which produced pure
noise — see journal gotcha #18).

Connect a ground station to **`tcp:192.168.1.146:5678`**.

Expect only ~23 bytes/sec when idle: ArduPilot sends just HEARTBEAT and TIMESYNC
until a GCS requests data streams. That is normal, not a fault.

### Original wiring instructions (kept for reference)

Power **both** devices off. Then three wires:

| Pi header pin | Which one physically | → | Flight controller |
|---:|---|---|---|
| **9** | 5th down the **odd** (left) row | — | **GND** |
| **11** | 6th down the odd row | → | **RX** |
| **13** | 7th down the odd row | ← | **TX** |

(GND moved from pin 14 to pin 9 on 2026-10-28 — see the note at the top of
this file. Pin 14 still works; it is just in the other column.)

**Do not connect 5 V.** Separate supplies, shared ground only. GPIO is 3.3 V.

> Header numbering: the 2×20 rows **interleave**, so descending one column steps
> by 2. Left column: `pin = 2 × row − 1`. Manual page 13 prints no pin numbers.

To locate a pin physically without counting (there are no pads on the underside
of this board):

```bash
gpio mode 6 out && gpio write 6 1   # wPi 6 == physical pin 12 → 3.3V
# probe the EVEN row: the only 3.3V pin is pin 12. Pin 11 is directly opposite.
gpio mode 6 in                      # release afterwards
```

Then:

```bash
cd ~/mlinstall/installmavlinkrouterorangepizero3w
./test_serial.sh --listen 15
```

### Interpreting the result

Because the loopback already passed, the Pi is exonerated — any failure is the
harness, the FC, or the baud rate.

| Result | Cause | Action |
|---|---|---|
| **0 bytes** | TX/RX not crossed, FC unpowered, or GND not shared | swap pins 11↔13 at the FC end (harmless to try) |
| **bytes, no MAVLink frames** | wrong baud | check FC `SERIALn_BAUD`; or set `Baud = 57600,115200,921600` in `/etc/mavlink-router/main.conf` to probe |
| **HEARTBEAT present** | working | point a GCS at `tcp:192.168.1.146:5678` |

Flight controller side (ArduPilot): the telemetry port needs
`SERIALn_PROTOCOL = 2` (MAVLink2) and `SERIALn_BAUD = 57` (57600).

---

## Flight testing, 2026-09-25

Commanded flight works end to end from this board. `~/dronetest/takeoff.py`
(local to this SD card, **not yet committed to any repo**) drives the aircraft
over mavlink-router on TCP 5678:

```bash
python3 ~/dronetest/takeoff.py --status      # read-only
python3 ~/dronetest/takeoff.py --alt 2.0     # GUIDED takeoff
python3 ~/dronetest/takeoff.py --yaw -30     # yaw left 30 deg (CONDITION_YAW)
python3 ~/dronetest/takeoff.py --land
```

Verified in flight: GUIDED takeoff to 2.0 m held steadily for 20 s; a 30° left
yaw executed exactly (heading 61° → 31°) with altitude held to ±0.02 m; LAND
commanded and the aircraft auto-disarmed on touchdown.

Two bugs found and fixed in that script, both worth not re-introducing:

* **The MAVLink v2 header is six bytes** — `len, incompat, compat, seq, sysid,
  compid`. It was written with five, so every field after it shifted by one and
  the flight controller silently discarded the frame. The symptom was no
  COMMAND_ACK; the script aborted before arming, which is the correct behaviour.
* `SET_MODE` packs its fields by descending size (`custom_mode` uint32 first).
  Use `DO_SET_MODE` via `COMMAND_LONG` instead — it returns an ACK, so the mode
  change can be verified rather than assumed.

The script refuses altitudes outside 0.5–5.0 m, refuses to arm if already armed,
aborts if any step is unacknowledged, auto-disarms if a takeoff is refused after
arming, and (added after the incident below) **lands automatically if the
reported altitude exceeds the target by more than 1.5 m**. That guard has fired
in anger and worked.

## Barometer, 26 Sept: foam fixed the thermal term, not the airflow term

Peter added foam **on the sensor** and moved the GPS 1 inch higher. A short
STABILIZE + LOITER flight (log 10, 86 s, max 0.93 m) was pulled over MAVLink and
compared against 25 Sept.

**Thermal drift — improved 61%:**

| | slope | r² |
|---|---|---|
| 25 Sept, no foam | +0.109 m/°C | 0.724 |
| 26 Sept, foam | **+0.043 m/°C** | 0.779 |

Reported ground level moved only 0.20 m across a 4.2 °C swing, against 1.09 m
before. The foam is genuinely insulating.

**Aerodynamic transient — NOT improved.** Spin-up #1 at 10 Hz:

```
     t     ThO    BAlt     Press     Temp
 367.1   0.00   -1.83   100686.5   41.60    steady
 367.8   0.24   -4.27   100713.9   41.63    <- +27.4 Pa in 0.7 s = 2.28 m
 368.6   0.33   -0.95   100676.5   41.65    <- then -37 Pa the other way
```

27.4 Pa sits squarely inside the pre-foam range of 10.8–32.9 Pa. Temperature
*rises* 0.11 °C through the spike, confirming it is aerodynamic, not thermal.

Note this flight only reached 0.93 m and 37% throttle. The spike scales with
throttle, so **treat 27 Pa as a floor, not a worst case** for a real takeoff.

**Since the foam is reportedly already over the sensor**, the remaining
candidates are: wrong foam type (must be open-cell, not closed-cell — closed-cell
seals the port and makes transients worse), foam not sealed at its edges so air
tracks around it, or the whole FC cavity pressurising under prop wash, which foam
over one 2 mm sensor cannot fix.

**Target for "fixed":** spin-up spike under ~5 Pa (0.4 m). That is the number
that decides whether GUIDED takeoff is safe. Until then GUIDED/AUTO takeoff from
the ground remains unsafe; STABILIZE and LOITER are fine and today adds more
evidence for that.

**GPS move was a clear win:** 23 satellites, up from 8–17.

## Pulling logs over MAVLink — and the arming trap it causes

`~/dronetest/logdl.py` downloads FC logs over the telemetry link:

```bash
python3 ~/dronetest/logdl.py --list
python3 ~/dronetest/logdl.py --get 10 --out ~/inbox/26Sept2026
```

Measured throughput: **2.06 KB/s**. A 1.6 MB log took 13 minutes; a 6 MB log
would take ~50. Pulling the SD card is seconds — use MAVLink only when the
aircraft is in the cage and you do not want to disassemble it.

### Three mistakes worth not repeating

1. **`LOG_ENTRY` arrives as 13 bytes, not 14.** MAVLink v2 truncates trailing
   zero bytes, so a `len(pay) >= 14` check rejects every valid frame and the
   tool reports "no logs". Pad payloads before unpacking.
2. **A log download blocks arming.** ArduPilot refuses with
   `"Disarm for log download"` until it receives `LOG_REQUEST_END`. The
   `CRC_EXTRA` of 203 used for that message is **wrong** — the FC silently
   discarded it and the aircraft could not be armed. Cleared by sending
   `LOG_REQUEST_END` with all 256 candidate `CRC_EXTRA` values; bad ones are
   dropped harmlessly. **Determine the correct value before downloading again.**
3. Do not pipe a long download through `tail` — it buffers, so no progress is
   visible until it exits. And do not set the timeout barely above the expected
   duration; the tool writes the file only at the end, so a timeout loses
   everything.

Today's log is at `~/inbox/26Sept2026/log_010.bin` (1,596,462 bytes, verified
`a3 95` header, zero missing bytes). **Not yet copied to llmuavdev.**

## RESOLVED 26 Sept — barometer fixed, GUIDED takeoff verified

**The barometer fault below is fixed.** Open-cell foam placed directly **on the
sensor** (it had previously been under the SD card) plus a GPS moved 1 inch
higher. Both error terms improved and the failure mechanism is gone.

| | before | after |
|---|---|---|
| airflow transient @75% throttle | 27.4 Pa (2.28 m) | **7.6 Pa (0.63 m)** |
| thermal drift | +0.109 m/°C | **+0.043 m/°C** |
| error direction | reads **LOW** → commands climb | reads **HIGH** → levels off early |
| character | coherent 400 ms step | oscillation (the EKF filters it) |
| GPS | 8–17 satellites | **28** |

The direction change matters more than the magnitude: reading low is what drove
full throttle into the cage roof. Sensor noise floor with motors off is 0.8 Pa.

**Three consecutive GUIDED takeoffs to 2.0 m:**

| | overshoot | settled | held |
|---|---|---|---|
| 1 | +0.35 m | 1.95–2.07 m | 25 s |
| 2 | +0.13 m | 1.93–2.12 m | 25 s |
| 3 | +0.21 m | 1.93–2.03 m | 25 s |

Against 25 Sept, where 1.52 m commanded reached 5.44 m and 1.0 m reached 4.31 m,
both with throttle saturated. **GUIDED takeoff is now cleared for use.**

### Guard change that mattered

The runaway guard originally compared *absolute* altitude against a fixed
ceiling. The absolute reference drifts metres between sessions — it read 3.94 m
while sitting on the ground — so the guard would have fired instantly on every
takeoff. It now measures **climb relative to the resting altitude**, captured at
arm time. Default margin is target + 0.75 m (`MLR_CEILING` to override).

### Still outstanding

* **The absolute altitude reference is unreliable.** −1.6 m in the morning,
  +3.9 to +4.2 m in the afternoon, creeping 3.91 → 4.02 → 4.23 m across three
  flights. Relative climb is trustworthy, so GUIDED takeoff and altitude hold
  are fine; fences, terrain following and AUTO at fixed altitudes are not.
  A downward rangefinder is the real fix for a 10 ft cage.
* **The 1 m takeoff has not been retested** — that case previously auto-disarmed
  mid-hover at 0.85 m. Skipped because the pack reached 3.68 V/cell. **First
  thing to try next session.**

### New tool

`~/dronetest/barotest.py` measures the pressure transient at throttle-up and
prints a pass/borderline/fail verdict. It reads throttle from **RC channel 3**,
because this FC reports 0 for `VFR_HUD.throttle` and `SERVO_OUTPUT_RAW` even
while armed and flying — an earlier version trusted those and silently measured
nothing, producing two meaningless "passes".

Results and today's log are on `llmuavdev:~/logfiles/26Sept2026/`
(`RESULTS.md`, `log_010.bin`, `barotests.jsonl`), tools in `~/logfiles/tools/`.

## KNOWN AIRCRAFT FAULT — barometer

**Do not command a GUIDED or AUTO takeoff from the ground until this is fixed.**

The SPL06-001 barometer on the MatekF405-TE is unshielded and produces
multi-metre errors. Two mechanisms, both measured from the flight logs:

1. **Aerodynamic transient at throttle-up** — pressure moves up to 33 Pa in
   400 ms (≈2.7 m of apparent altitude), repeatable across all six throttle-up
   events in one log, with temperature changing less than 0.13 °C. This is what
   causes the runaway climb.
2. **Thermal drift of the zero point** — the board self-heats to ~48 °C, prop
   wash cools it, and the reported ground altitude drifts **+0.109 m per °C**
   (r² = 0.724, 824 samples). Over one session that is more than a metre. It is
   why the aircraft reported 4.02–4.29 m while motionless on the floor.

It is the **only** altitude source: `RNGFND1_TYPE = 0`, `BARO2/3_DEVID = 0`, and
`EK3_SRC1/2/3_POSZ` all `= 1`. Nothing can out-vote it.

Consequence: two commanded takeoffs climbed into the roof of a 20 ft cage.
STABILIZE is unaffected (no altitude feedback), and **LOITER entered while
already airborne is demonstrably safe** — logged at a steady 34% throttle with
the barometer swinging 4 m beneath it, because it captures its reference from a
settled hover. The failure is specific to capturing an altitude reference on the
ground, mid-glitch, with full throttle authority.

Fix: open-cell foam over the sensor (addresses both mechanisms), and ideally a
downward rangefinder for work at 1–2 m indoors.

Full analysis, with the log evidence: `~/inbox/CRASH_ANALYSIS_2026-09-25.md`.
The DataFlash parser written for it is `~/loganalysis/dflog.py` (~90 lines, no
dependencies — `pymavlink` is not installable on this machine). Neither is
committed to a repo yet.

## Open item (back burner) — Tailscale is userspace-only on this Pi

**Not urgent. Nothing is broken that blocks the drone work.** Parked 2026-09-25.

Tailscale on this board runs with no TUN device:

```
/etc/default/tailscaled:  FLAGS="--tun=userspace-networking"
tailscale status:         TUN : False
interfaces:               lo, wlan0        <- no tailscale0
/dev/net/tun:             missing; tun kernel module not loaded
```

**Consequence:** ordinary programs cannot reach tailnet addresses from this Pi.
`ssh`, `scp`, `curl` to a `100.x` address get routed to the Wi-Fi default gateway
and time out. Verified against three peers, all of which fail identically.
`tailscale status` and `tailscale ping` still work, because those are tailscaled
talking to itself — which makes the fault look like a remote problem when it is
local.

**Workaround that does work:** `tailscale ssh user@host`, and `tailscale nc`.
These proxy through userspace and sidestep the missing interface. Files were
moved to `llmuavdev` this way:

```bash
tar czf - logfiles | tailscale ssh root@llmuavdev 'cd ~ && tar xzf -'
```

**Possible fix, untested:**

```bash
sudo modprobe tun && ls -l /dev/net/tun      # does the kernel have it?
# if yes:
sudo sed -i 's/^FLAGS=.*/FLAGS=""/' /etc/default/tailscaled
sudo systemctl restart tailscaled
```

If `modprobe tun` fails, this Orange Pi kernel lacks the driver and userspace
mode is the only option — in which case `tailscale ssh` is the permanent answer,
not a workaround.

**A diagnostic trap worth remembering:** llmuavdev's ufw *is* restrictive
(`default deny (incoming)`, only `tailscale0` allowed), and that was initially
blamed for the failure. It was not the cause — the packets never left this Pi.
A plausible cause on the far end masked the real one on the near end. Check
`ip route get <tailnet-ip>` first: if it resolves via the LAN gateway rather than
`tailscale0`, the problem is local.

## Log analysis artifacts moved off this board

The barometer analysis and all flight logs were copied to
`llmuavdev:~/logfiles` on 2026-09-25 — 23 files, 42 MB, **checksum-verified**,
owned root:root. That machine is where further analysis will happen.

Contents: `CRASH_ANALYSIS_2026-09-25.md`, `README.md`, `analyzelogfiles.md`,
`25Sept2026LogFiles/` (9 incident logs), `16Sept2026/` (6 comparison logs), and
`tools/` with the dependency-free DataFlash parser.

The originals are **still on this Pi** in `~/inbox` and `~/loganalysis` — copied,
not moved, pending confirmation. They are the only other copy, and this board is
a reflash candidate.

## Key facts that are easy to get wrong

1. **`/dev/ttyS1` is Bluetooth**, not a spare UART. Looks free (`root:dialout`,
   writable) but `hciattach_opi` owns it, line discipline is 15 (`N_HCI`), and
   writes **block forever**. It is wired to the BT chip, not the header.
2. **`/dev/ttyS0` is the debug console**, shared with the 3-pin debug header via
   1 kΩ resistors, and **U-Boot prints to it at 115200 every boot** — `console=`
   only controls the kernel, so a FC there gets boot garbage. This is why the
   default moved to UART2.
3. **`/boot/firmware/config.txt` does not exist.** Orange Pi uses
   `/boot/orangepiEnv.txt`, imported by `boot.cmd` *after* its defaults.
4. **Never `grep -q` on the right of a pipe** in a script with `pipefail` — grep
   exits early, the writer gets SIGPIPE (141), and the guard silently inverts.
   This bug skipped a whole block once. See journal gotcha #13.
5. **The prebuilt binary needs glibc ≥ 2.42.** `install.sh` probes and falls back
   to compiling (~25 s).
6. **Check downloaded PDFs with `file`.** A subagent once saved a Google Drive
   "Quota exceeded" HTML page named `.pdf`.
7. **Long pasted commands get real newlines inserted** in Peter's terminal. Keep
   pasted commands short and on one line; never send a heredoc.
8. **The run log has caught two bugs that the exit code did not.** Read it.

---

## Useful commands

```bash
./test_serial.sh                 # all checks
./test_serial.sh --loopback      # jumper pin 11↔13, prove the Pi's UART
./test_serial.sh --listen 15     # sniff the FC, decode MAVLink frames

sudo ./install.sh                # idempotent; re-run any time
sudo ./uninstall.sh              # removes everything, restores serial console

systemctl status mavlink-router
journalctl -u mavlink-router -f
ss -ltn | grep 5678
```

Change the UART: `sudo MLR_DEVICE=/dev/ttyS0 ./install.sh` (UART0, pins 8/10 —
same pins as a Raspberry Pi harness, but accepts U-Boot noise and loses the
console). Or `/dev/ttyS6` (24/23), `/dev/ttyS7` (16/18).
