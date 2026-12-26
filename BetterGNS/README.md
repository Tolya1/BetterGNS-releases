# BetterGNS

X-Plane 12's own GNS 430/530, improved (0.11.0: user waypoints, NRST USER / ARTCC / AIRSPACE with airspace alarms, airspace and borders on the map with declutter; 0.10.0: flight plan catalog, crossfill, WPT procedure pages, fuel / air data planning, checklists).

BetterGNS draws the whole GNS screen through X-Plane's avionics API, in the 3D cockpit and in the
pop-up, with no changes to the aircraft, laid out and coloured after the GNS 530 Pilot's Guide. It
does not fly the plane: Laminar's GNS keeps navigating, sequencing and tuning underneath, and
waypoints go into the unit's flight plan through X-Plane's FMS API, so the CDI, the HSI and the
autopilot follow. `screen = stock` in BetterGNS.ini gives Laminar's screen back (with only our
D→ and FPL pages, as in 0.5.0).

![GNS 530, NAV page](docs/nav_530_0.7.0.png)

## Use

### The screen

Like the real unit: the **COM / VLOC window** on the left (active frequencies white, standby cyan,
the one the tuning knobs change highlighted; on the 530 also the VOR received, its radial and DME),
the **status bar** at the bottom (CDI source GPS/VLOC, MSG, OBS/SUSP, the page group and its
pages) and the CDI scale (ENR/TERM/APR) under the window.

- **Large right knob**: page group, NAV → WPT → AUX → NRST. **Small right knob**: page in the group.
- **NAV**: default NAV page (530: map with track-up compass, DTK/TRK/DIS, the leg, GS, CDI, ETE;
  430: leg, CDI and six fields), map (north up), NAV/COM (departure, arrival or nearest airport
  frequencies), position (present position, altitude, track, GS, time, bearing and distance from
  the nearest VOR and airport), satellite status.
- **WPT**: airport location (name, city, position, elevation, longest runway, approach, tower,
  surface), runway (diagram, length × width, surface, lights; small knob with the cursor on picks the
  runway), airport frequencies, approaches / arrivals / departures (procedure, transition, runway and
  a map of its fixes; MENU loads it into the active plan), intersection, NDB, VOR (frequency, variation).
- **AUX**: trip statistics (trip odometer, average GS, odometer, maximum GS), flight timers (a
  count up / down timer, departure time, total trip time, each from power-on or GS > 30 kt), sunrise /
  sunset (present position and destination, today), fuel planning (fuel on board and flow from the
  sim, required / left / reserve along the plan, efficiency, range, endurance), density altitude /
  TAS / winds, checklists per aircraft type (built-in sets for the GA types that carry a GNS 430/530, keyed by
  the ICAO type; your own edits are saved in
  `Output/preferences/BetterGNS_checklists/TYPE.txt`; create / edit on the unit with MENU and the
  knobs, or in the maintenance tablet (CHECKLISTS); 9 lists x 30 items x 16 characters;
  ENT checks off), setup (distance / speed in nm-kt, km-kh or
  mi-mh, altitude in feet or metres, UTC or local 24 / 12 hr with an offset, nearest-airport runway
  length and surface, arrival alarm), status. Units change only BetterGNS's drawing (data fields,
  NRST, Position, AUX); Laminar's GNS underneath stays in nautical miles.
- **Data fields** (Change Fields?): BRG, DIS, DTK, ESA, ETA, ETE, GS, MSA, TKE, TRK, XTK. ESA and
  MSA come from X-Plane's grid MORA (`earth_mora.dat`); ETA follows the setup's time format.
- **Status bar** (500W guide p206): "Right to 230° in 8 sec" / "... now" (flashing) from about 15 s before the
  turn starts (X-Plane's own turn), "Next DTK 230° in 8 sec" where the route goes straight on, "Arriving at
  waypoint" at the end of the plan and at the missed approach point.
- **CDI annunciation**: OCN/ENR/TERM/DPRT/MAPR/APR and, with WAAS, LNAV, LNAV+V, L/VNAV, LP, LP+V, LPV;
  a WAAS approach whose DIFF NAV is lost reads LNAV.
- **MSG** adds the unit's own advisories while they hold, worded as Section 12: "Arrival at waypoint"
  (AUX setup arrival alarm, off by default), "Timer has expired", "Loss of GPS Navigation - Use other NAV
  if available" ("ABORT APPROACH -- Loss of Navigation" in approach mode), "Loss of integrity --
  cross-check NAV" ("RAIM position warning" in approach mode), "Approach downgraded -- Use LNAV
  minima", "Steep turn ahead".
- Page-menu choices, map settings, AUX setup and the odometers are saved per unit in
  `BetterGNS_units.ini` in the plugin folder (written by the plugin; delete it for defaults).
- **NRST**: nearest airports (with tower/CTAF frequency, longest runway, ILS/VFR), intersections,
  NDBs, VORs: up to 9 within 200 nm, nearest first.
- **CRSR** (push the small right knob) puts the flashing cursor on the page; the large knob moves
  it, the small knob changes the field (spells the ident on WPT pages). **ENT** on a frequency puts
  it in COM or NAV **standby**, on a NRST ident opens its WPT page. **CLR** leaves the cursor; held
  1 s it goes to the default NAV page.
- **RNG** zooms the maps (0.2 to 500 nm): the up arrow gives a larger range, the down arrow a smaller one. **MSG** shows our messages.
- **MENU** opens the page's PAGE MENU, as on the real unit: NAV page 1 (auto zoom, Change Fields,
  Restore Defaults), map (Setup Map: North/Track/DTK up and auto zoom; Measure Dist; Data Fields
  On/Off; Change Fields; Restore Defaults), WPT airport pages (Select Next FPL / Destination Apt), AUX
  (Reset Trip, Max Speed, Odometer, All), D-> (Cancel Direct-To NAV) and FPL (Activate Leg, Crossfill,
  Copy, Invert, Delete Flight Plan, Select and Remove Approach / Arrival / Departure, Change Fields,
  Restore Defaults). The full list is in the Pilot's Guide (BetterGNS_Pilots_Guide.pdf). The large knob picks, ENT
  takes it, CLR or MENU closes. Change Fields: large knob picks the field, small knob its data.
- **D→** offers the waypoint under the cursor (else the active one); **FPL** opens our flight plan.
  CRSR there and the small knob open the **flight plan catalog**: X-Plane's `Output/FMS plans` files
  (review, activate, invert & activate, copy, delete, crossfill). **Crossfill?** (NAV and FPL menus)
  copies the plan to the other GNS.
- **PROC** opens BetterGNS's Procedures page (see below). **VNAV** opens BetterGNS's VNAV page; pressed again
  it closes it and returns to the page you were on.
- NAV pages 3 and 4 are **TRAFFIC** (X-Plane's TCAS targets) and **TERRAIN** (probed ground
  heights, terrain-ahead alerts); AUX has **RAIM PREDICTION**.
- **CDI**, **OBS**, the **left knobs** and the **flip-flops** are X-Plane's as always.
- On power-up the unit shows the BetterGNS start screen for a moment.
- On a WPT page, in typing mode, **letters** type the ident (Enter accepts, Esc cancels).

### The D→ key

Press **D→** on the 530 or the 430 (click it, or a joystick binding). BetterGNS's Direct-To page
opens (Figure 4-1 of the Pilot's Guide). It works like the real unit
(GNS 530 Pilot's Guide, "Direct-To Navigation"):

- The ident field opens with the active waypoint, with the cursor blinking on its first character.
- **Small right knob**: changes the character under the cursor. The field fills itself in with the
  first waypoint that starts with what you have spelled (spell'n'find).
- **Large right knob**: moves the cursor (right past the end goes to ACTIVATE?).
- **ENT**: accepts the ident. If several waypoints share it, `DUP 1 OF n` is highlighted first: the
  small knob picks one (nearest first), ENT confirms. Then **ACTIVATE?** is highlighted: ENT flies direct.
- **CLR**: back to the ident field, and from there closes the page. **D→** again also closes it.
- MSG closes our page; FPL switches to our flight plan page; PROC opens the Procedures page.

The page shows the waypoint type, its name, position, and bearing and distance from the aircraft.

### The FPL key

Press **FPL**: BetterGNS's active flight plan page opens (Figure 5-18): each waypoint with its
desired track (magnetic), leg distance and cumulative distance, the active leg marked by the
magenta bracket. The cursor starts on the active waypoint.

- **Large right knob** (or Up/Down arrows): moves the cursor; past the last waypoint is an empty
  slot `_____` for adding at the end.
- **Small right knob** (or just type): starts a new waypoint, spelled like on the Direct-To page; it
  goes in **before** the cursor with ENT (Enter). The cursor then sits after it, so you can insert
  several in a row. With duplicates, the one nearest the waypoint before it is taken.
- **CLR** (or Delete) on a waypoint: `DEL KOSKI? ENT/CLR`: ENT removes it, CLR keeps it.
- **D→** with the cursor on a waypoint: the Direct-To page opens with it; after activating (or CLR)
  you are back on the flight plan.
- **MENU**: Activate Leg? (fly the leg to the cursor), Invert Flight Plan?, Delete Flight Plan?;
  small knob picks, ENT does it, MENU or CLR closes the menu.
- **FPL** again closes the page (Esc too).

### The PROC key

Press **PROC**: BetterGNS's Procedures page opens (Pilot's Guide Section 6, Figure 6-1), with the
procedures already in the flight plan under LOADED PROCEDURES.

- **Select Approach?** / **Select Arrival?**: for the flight plan's destination (its last airport, or
  the Direct-To airport). **Select Departure?**: for its first airport (or the nearest one).
- A window lists the procedures (`ILS 04`, `RNAV 18` with its GPS mark, `BQS8`), then the transitions
  (`VECTORS` first for approaches; `IA` marks an initial approach fix), then the runway when a
  departure or arrival has runway transitions. Either right knob (or the arrows) moves, ENT picks, CLR
  (Esc) steps back.
- The select page shows the choice: **Load?** puts it in the flight plan; **Activate?** (approaches)
  loads it and flies it from its start.
- **Activate Approach?** flies the loaded approach from its first fix; **Activate Vectors-To-Final?**
  (confirm with Yes?) flies straight to the final approach fix.
- The procedures come from X-Plane's CIFP files (Custom Data, e.g. Navigraph, else X-Plane's own);
  BetterGNS hands the choice to Laminar's GNS through X-Plane's flight plan loading, and Laminar's
  GNS builds and flies the legs. Log.txt shows the plan that was loaded and what X-Plane made of it.

### The maintenance tablet

**Plugins > BetterGNS > Maintenance tablet** (or **Ctrl+Shift+G**, `tablet_key` in BetterGNS.ini, or
the command `bettergns/bindings`) opens the Right Base Studios Maintenance Tablet: a home screen of apps.
Flight (flight plan import, checklists, the Pilot's Guide), Avionics (unit setup, display, screen windows),
Setup (controls and bindings, realism, GPS & failures) and Maintenance (nav data, updates with a one-step roll
back, support). Settings are saved to BetterGNS.ini and BetterGNS_units.ini at once.

### The desktop app (in development, not in the release)

`RightBaseTablet.exe` is the same tablet outside X-Plane: a rail with the products (BetterGNS 530 / 430),
the hub (Overview, Simulators) and the tablet-wide Nav data, Updates and Support; a product's page has
tabs (Status, Flight, Avionics, Setup). It edits the settings and checklists in the chosen X-Plane's
files and installs, updates, repairs, rolls back (to the release before the newest, no further) or
removes BetterGNS while X-Plane is closed. While X-Plane runs BetterGNS, the app links to it
(on this computer only) and shows the plugin's own pages, where changes apply at once. Build it with `scripts\build.ps1 desktop`, which also runs
its self-test on a made-up X-Plane in `build\desktop-test`.

### Hardware bezels (RealSimGear GNS 530 / 430)

The bezels' software sends X-Plane's GNS commands (`sim/GPS/g430n1_...`, `g430n2_...`), which
BetterGNS takes, so keys and knobs work as they are. For the bezels' monitors: tablet, UNIT,
**Screen window**: each unit's screen alone (no bezel drawn) either **Full screen** on a chosen
monitor (borderless) or in a **Window** (an X-Plane pop-out window you drag over the bezel; its place
is kept in BetterGNS.ini). Commands `bettergns/screen_window_gps1` / `_gps2` toggle them.

### Stored flight plans

Tablet, **Manage flight plans**: the units' 19 stored plans (FPL 01..19, on the unit's Flight Plan
Catalog). Each slot takes your latest SimBrief plan (set your pilot ID or username on the list page;
`simbrief =` in BetterGNS.ini) or a typed route (`EPWA SOXER LOGDA EPKK`, no procedures or airways),
and can be cleared. The unit itself has no import page any more.

### Real-world GPS jamming

Tablet, GPS, **Jam where it happens**: BetterGNS downloads gpsjam.org's current daily map
(aircraft that reported degraded GPS accuracy over ADS-B, per H3 hexagon) and jams both units while
the aircraft is in a high area (over 10 % of aircraft affected) or, with Medium + high, over 2 %.
Medium areas jam partly (flickering satellites, a growing EPU). Near known spoofers (Kaliningrad,
Beirut, Crimea, Baghdad) a third of the high areas spoof instead: the unit shows a false position,
often a false time and altitude, with integrity intact; with **Spoofing steers the needle** the
CDI and autopilot follow it too, as in a real aircraft. The map is refreshed every 6 hours; the last one is kept for offline flights. H3: Uber's library
(Apache-2.0), fetched by scripts/fetch-deps.ps1. The map's roads come from X-Plane's global scenery,
read with the LZMA SDK's 7z decoder (public domain, also fetched by scripts/fetch-deps.ps1). Map packs (Europe, North America),
downloaded from the tablet into Resources/plugins/BetterGNS/basemap and versioned apart from the plugin, replace
them where they cover the map: roads from Overture Maps with their route numbers (the map's shields), the railways
still from X-Plane. tools/basemap builds them (packs.json lists them), scripts/publish-maps.ps1 checks and publishes them.
Base map data © OpenStreetMap contributors and Overture Maps Foundation, available under the Open Database
License (ODbL): https://www.openstreetmap.org/copyright, https://overturemaps.org.

### The keyboard: typing mode

The keyboard types into a GNS only in **typing mode**, so while it is off every key is X-Plane's
(camera keys such as WASD in Aura X, and all other bindings). Switch it on and off with:

- a **left click on the GNS screen**, in the 3D cockpit or the 2D pop-up, switches it on, and a
  second click off (that unit
  becomes the one you type into; a click on the other unit's screen moves typing there). 
  **Ctrl + left click** on the screen opens or closes the 2D pop-up, **Alt + left click** the screen
  alone in a window (the same on the 530 and the 430, 3D cockpit or pop-up); **Pop-up window**
  (maintenance tablet, BINDINGS, GPS 1 / GPS 2) can also go on a key or button. `typing_click = off` gives the click back to X-Plane,
- **Ctrl+Shift+K** (`typing_key` in BetterGNS.ini),
- the command **`bettergns/typing_mode`** (bind it to any key or button in X-Plane's settings),
- the maintenance tablet, TOOLS > Typing mode.

**KBD** shows on the unit while typing mode is on. **Esc** with nothing open, or 2 minutes without
a key (`typing_timeout`), switches it off.

In typing mode, plain letters and digits (Shift too) and the entry keys are BetterGNS's; anything
with Ctrl or Alt stays X-Plane's, except Ctrl+Enter.

| Key (typing mode) | Does |
|---|---|
| a letter | opens the D→ page on that unit with the letter in it (on a WPT page: spells its ident) |
| letters, digits | type the ident (page open) |
| Enter | **Direct-To** (or confirm the highlighted duplicate) |
| Ctrl+Enter | **Add** to the flight plan (before the destination airport, else at the end) |
| Tab / Backspace / Esc | next duplicate / delete a character / close (Esc again: typing mode off) |
| Up / Down / Delete | FPL page: move the cursor / remove a waypoint |

**Which GNS**: the one whose screen you clicked, or whose buttons or knobs you used last; GPS 1
until you touch one. In Laminar's C172 SP that is the GNS 530 (GPS 1, pilot side) and the GNS 430
(GPS 2).

**No screen to draw on** (unit off, or no stock GNS in the aircraft): typing falls back to a 2D
banner at the top of the screen, and the result still goes into that side's FMS flight plan.

### Settings

`Resources\plugins\BetterGNS\BetterGNS.ini` (written on first start, and rewritten with the new
settings when an older version's file is found; the maintenance tablet applies its changes at once; restart X-Plane after editing the file by hand):

```
resolution = full          # lcd: Garmin's LCD pixels and bitmap font, scaled up
colours = lcd              # manual: the paler colours printed in the Pilot's Guide
font = garmin              # barlow: the Barlow typeface (0.7.0) instead of Garmin's own glyphs
typing_key = ctrl+shift+k  # e.g. alt+t, f9, or none
typing_click = left        # or off
keyboard = on              # off: no typing mode at all (REALISM, Keyboard entry)
simbrief =                 # your SimBrief pilot ID or username (flight plan import)
screen_window_gps1 = off   # window, or monitor N: the screen alone (hardware bezels)
screen_window_gps2 = off
typing_timeout = 120       # seconds without a key before typing mode switches off (0 = never)
modifier = none            # old style: shift / alt / ctrl+alt, hold it and type without typing mode
banner = off               # on: also show the 2D banner
screen = bettergns         # stock: Laminar's screen, with only the two pages below replaced
direct = bettergns         # screen = stock only: stock opens Laminar's own Direct-To page again
fpl = bettergns            # screen = stock only: stock opens Laminar's own flight plan page again
```

**Commands**: `bettergns/typing_mode` switches typing mode; `bettergns/type_gps1` / `type_gps2`
switch it on and open the D→ page on that unit (or the banner when it can't be drawn);
`bettergns/cancel` closes it and switches typing mode off. Same in the maintenance tablet (TOOLS).

**Key and button bindings** (maintenance tablet, BINDINGS): every GNS key and
knob of both units with its keys and joystick buttons; Key / Button record one, Clear removes them.
They are stored in X-Plane's own preference files, so X-Plane's keyboard and joystick settings
show the same bindings. Joystick buttons sync both ways live; a key bound here works at once and
appears in X-Plane's keyboard settings after the next start (X-Plane reads that file only then).

**Direct-To** to a waypoint already in the flight plan flies to that entry. Otherwise it is
inserted before the active waypoint (after the departure airport, never before it), so after it
the GNS carries on with the rest of the plan.

## Install

Copy `BetterGNS` (the folder with `win_x64\BetterGNS.xpl`) into `X-Plane 12\Resources\plugins`.
Remove that folder to uninstall. Windows only for now.

## Build

Windows, Visual Studio 2022 Build Tools (C++) and [mise](https://mise.jdx.dev) for the tasks. There is
no CI: every check runs locally.

```powershell
mise run deps      # X-Plane SDK 4.1.1, stb_truetype, H3 into deps\
mise run check     # plugin, unit tests, scenarios, refcheck, previews, dist\BetterGNS: run before committing
mise run install   # copy into X-Plane (X-Plane must be closed)
mise tasks         # the rest: build, test, refcheck, preview, navcheck, package
```

X-Plane is looked for in `XPLANE_DIR` (put it in a `.env` file: `XPLANE_DIR=E:\X-Plane 12`). The tasks
call `scripts\build.ps1` and `scripts\fetch-deps.ps1`, which also run on their own.

Page logic and drawing live in `src/core` (no X-Plane, unit-tested); `src/plugin` is the glue.
`scripts\build.ps1 preview` paints every page into `build\preview\530_*.png` and `430_*.png` at the
C172's screen sizes, from your X-Plane's own nav data and apt.dat (a made-up flight near Warsaw). `build\navcheck.exe "<X-Plane>\Custom Data" 52.17 20.97 KOSKI EPWA` runs the ident
lookup against the nav data files.

`scripts\build.ps1 scenarios` runs the Pilot's Guide workflows in `tests\scenarios\*.scn` (press
buttons, type, expect pages, text, flight plan, tuning; screenshots in `build\scenarios`) against the
same key routing the plugin uses. `scripts\build.ps1 refcheck` rebuilds 14 Pilot's Guide screens and
scores them pixel by pixel against the figures in `tests\ref`:

![ours, manual, difference](docs/refcheck_p020_2_0.6.0.png)

See [docs/TESTING.md](docs/TESTING.md) for the in-sim checklist and [docs/TIERS.md](docs/TIERS.md)
for the roadmap.

## Checking the drawing

**Save screen snapshots** (maintenance tablet, TOOLS) (or `bettergns/debug_snapshot`) saves each GNS
screen as X-Plane and BetterGNS drew it to `Resources\plugins\BetterGNS\snapshot_GNS530_1.bmp`
etc.; `Log.txt` gets a `BetterGNS:` line per unit with its screen size.
