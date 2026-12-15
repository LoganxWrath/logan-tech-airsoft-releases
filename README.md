<p align="center"><img src="docs/banner.png" alt="Logan Tech Airsoft - tactical squad tracker" width="100%"></p>

<p align="center">
<a href="https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest"><img src="https://img.shields.io/badge/ANDROID-download_APK-84cc16?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
<a href="https://logan-tech-airsoft.web.app/"><img src="https://img.shields.io/badge/IPHONE_/_WEB-open_the_map-c8844a?style=for-the-badge&logo=safari&logoColor=white" alt="Open web app"></a>
<img src="https://img.shields.io/badge/price-free-283320?style=for-the-badge" alt="Free">
<img src="https://img.shields.io/badge/license-closed_source-8b1a1a?style=for-the-badge" alt="Closed source">
<img src="https://img.shields.io/badge/languages-EN_·_PT_·_NL_·_FR-283320?style=for-the-badge" alt="Languages">
</p>

**Logan Tech Airsoft** is a tactical map for airsoft squads. Everyone sees their teammates live on satellite imagery, marks enemies, draws routes and keeps score, from an Android phone, an iPhone browser or a smartwatch. A do-it-yourself LoRa watch with a radar cartridge is in development.

> This repository holds the **downloads and documentation**. The screenshots use an invented demo team.

## Contents
- [Screenshots](#screenshots) · [Skins](#skins) · [Quick start](#quick-start) · [Features](#features) · [Match records](#match-records) · [How it works](#how-it-works) · [Organiser field maps](#organiser-field-maps) · [Smartwatch](#wear-os-smartwatch) · [DIY hardware](#diy-lora-watch-and-radar-prototype) · [Privacy and security](#privacy-and-security) · [Project status](#project-status)

## Screenshots

### In the field: phone sideways
This is how you will use it most: the phone on your chest rig or arm, lying sideways. The map gets the room and the action buttons sit under your right thumb.

<p align="center"><img src="docs/land-map.jpg" width="900" alt="Landscape squad map"></p>

| Tactical grid A1-D4 | Night mode |
|:-:|:-:|
| <img src="docs/land-grid.jpg" width="440"> | <img src="docs/land-night.jpg" width="440"> |

**Combat lock:** four giant buttons you can hit with gloves on, without looking closely.

<p align="center"><img src="docs/land-lock.jpg" width="900" alt="Combat lock"></p>

### Phone upright

| Live squad map | Organiser field map | Squad list |
|:-:|:-:|:-:|
| <img src="docs/map.jpg" width="260"> | <img src="docs/fieldmap.jpg" width="260"> | <img src="docs/squad.jpg" width="260"> |

| Join a team | Align a field map | Field map menu | Scoreboard |
|:-:|:-:|:-:|:-:|
| <img src="docs/join.jpg" width="200"> | <img src="docs/fieldmap-align.jpg" width="200"> | <img src="docs/fieldmap-menu.jpg" width="200"> | <img src="docs/stats.jpg" width="200"> |

*Screenshots are from the web app. The Android app has the same tactical tools with a native layout.*

## Skins

Pick the look you like in **Settings > SKIN** (⚙). There are 11 military styles; **Ammo crate** is the default and **Classic** keeps the old look. Two extra settings: **map darkness** (off, low, medium, high) and **panel opacity** (100%, 85%, 70%). Map markings always keep their bright colours, whatever the skin.

<p align="center"><img src="docs/skins-all.jpg" width="900" alt="The 11 skins with the phone upright, and the skin picker"></p>

**Phone sideways:**

<p align="center"><img src="docs/skins-land.jpg" width="900" alt="The 11 skins with the phone sideways"></p>

## Quick start

1. **Android:** download the APK from [Releases](https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest) and allow the installation when Android asks. Later versions are offered inside the app.
2. **iPhone or computer:** open **https://logan-tech-airsoft.web.app/** (allow location and compass).
3. Type a **callsign**, a **team name** and pick a side (Alpha, Bravo, Charlie).
4. The first time, the app asks for the **team access code**. Ask your organiser for it.
5. Friends who type the **same team name** appear on your map. Use **Invite friends** to send them a link.

## Features

### Two modes
**BASE** (the default) keeps the game essentials: map, score and team alive, KILL / HIT (HIT turns into REVIVE), enemy / objective / regroup pings, push-to-talk, compass, combat lock and SOS. **ADVANCED** adds alive / medic status, orders, squad alert, map tools (ruler, routes, grid, breadcrumbs), night mode, following a teammate, respawn and match timers. Switch in **⚙ > APP MODE**, on Android and on the web.

The top bar has three menus that open and close: **CONNECT** (GPS, LoRa, offline cache, BT radar), **MAP** (map type, field map) and **GAME** (squad, stats).

### Map and navigation
| Tool | What it does |
|---|---|
| Satellite / terrain / streets | Three map layers; Android can cache the field for offline use |
| Live squad | Teammates with status, view cone from their compass, battery and GPS accuracy |
| Tactical grid | A1-D4 sectors of 100 m for voice callouts |
| Ruler | Distance and bearing between two points |
| Routes | Draw a route and share it with the team |
| Breadcrumbs | Where you have just walked |
| Tracking | Pick a teammate or mark and follow distance and direction |

### Combat
| Tool | What it does |
|---|---|
| Enemy marking | Press and drag to show position **and facing direction**; fades after 3 minutes with a countdown |
| Triangulation | Two bearing reports that cross show a probable enemy position |
| Pings | Objective, regroup, medic, squad alert |
| Field zones | Safe zone, respawns, objective zone |
| Status and score | Alive / hit / medic, kills and deaths, scoreboard, 5-minute respawn timer |
| Match tools | Match clock, respawn wave warnings, quick radio phrases translated on each device |
| Orders | Advance, hold, attack, defend, regroup, retreat: every teammate answers OK and you see how many did; each order has its own vibration |
| Voice | Hold to talk (up to 10 s); only your own team hears it. Android phones also pass voice to each other **without internet**: every phone with the app open works as a repeater |
| Match summary | Kills and deaths are not shown during the game; they appear on the map when you save the match (STATS) |

### Safety
| Tool | What it does |
|---|---|
| Real SOS | Hold 3 seconds: every teammate gets an alarm with your position, with a button to call 112 |
| Isolation warning | Nearest teammate is more than 150 m away |
| Friendly fire warning | A teammate is in your line of sight |
| Low battery | A teammate drops to 15% or less |
| Are you OK? | After a hard fall or standing still too long (you choose, off by default), the phone or watch asks; no answer in 30 seconds sends an SOS |

> The SOS is a help for your squad, **not** a replacement for emergency services. Call them directly in a real emergency.

### Comfort
11 skins with map darkness and panel opacity, night mode (red filter / low brightness), combat lock with four giant buttons for gloves, portrait and landscape, compass calibration, screen kept awake, power saver (GPS every 8 s). The Android app tells you when a new version is ready.

## How it works

```mermaid
flowchart LR
    subgraph Players
        A[Android app]
        I[iPhone / browser<br/>web app]
        W[Wear OS watch]
    end
    subgraph Cloud
        DB[(Secure cloud<br/>database)]
    end
    O[Organiser panel<br/>on a local computer]
    A <--> DB
    I <--> DB
    W <--> A
    DB --> O
    D[DIY LoRa watch] <-. Bluetooth .-> A
    R[Radar cartridge] -. LoRa 868 MHz .-> D
    D <-. LoRa 868 MHz .-> D2[Other DIY watches]
    M[External LoRa radio] <-. Bluetooth .-> A
```

### Marking an enemy

```mermaid
sequenceDiagram
    participant You
    participant Phone
    participant Cloud
    participant Squad
    You->>Phone: Press on the map and drag
    Phone->>Cloud: Enemy position and facing
    Cloud->>Squad: Red cone on everyone's map
    Note over Squad: Countdown 3:00, then it disappears
```

## Match records

| Where | What is kept | How |
|---|---|---|
| Android app | Your career: games played, total kills and deaths, K/D and a history of matches | Open **GAME > STATS** and save the match when the game ends: the match summary shows the kills and deaths on the map |
| Team scoreboard (Android and web) | Kills and deaths of everyone in the current team | Automatic |
| Organiser panel | The whole game: where everyone moved and what was marked | Press **Record** at the start, export the file, replay it later with a heat map |

```mermaid
flowchart LR
    G[Game] --> S[Live scoreboard]
    S -->|save match in STATS| C[Your career history]
    G -->|organiser presses Record| J[Replay file]
    J --> R[Replay and heat map]
```

## Organiser field maps

Load the map the organiser sent you (**MAP > FIELD MAP**) and see it **on top of the satellite view**.

```mermaid
flowchart TD
    F[File from the organiser] --> T{Type}
    T -->|KMZ with image| P[Placed automatically]
    T -->|Picture or PDF| S[Tap a spot on the picture<br/>and the same spot on the map]
    S --> S2[Repeat with a second spot<br/>or use your GPS position]
    S2 --> P
    T -->|KML or GPX| N[Points and boundaries added]
    P --> V[Visible offline<br/>adjust opacity, hide or delete]
    N --> V
```

PDF import is Android only (in the web app, import a screenshot). The map stays on your device; each player imports their own.

## Organiser panel

A desktop page for the person running the game: every team live on one map, event feed, recording, after-action replay with speed control and a heat map. It runs locally on the organiser's computer and is **not** part of the public download. Its interface is in Portuguese.

<p align="center"><img src="docs/organiser.jpg" width="900" alt="Organiser panel"></p>

## Wear OS smartwatch

<p align="center"><img src="docs/watch-splash.png" width="200" alt="Logan Tech Airsoft starting on the watch"></p>

A Wear OS app that also plays **on its own**. By default the watch is a separate player over its own Wi-Fi or LTE: choose the room, name, team and access code on the watch (screen 4, SETTINGS). Turn **PHONE LINK** on there to make the watch follow your phone as one player instead, the old way. The watch uses its own GPS. **Swipe left or right** to move between the four screens.

| Screen | What you see and what you can do |
|:-:|---|
| <img src="docs/watch-radar.png" width="210"><br>**1. Radar** | You are the **white arrow** in the centre. Teammates are dots with their name: **green** alive, **orange** needs a medic, **red ✕** hit. **Red cones** are enemies marked by the squad, pointing the way they face; they fade after 3 minutes. **Green circle** = safe zone, **red circle** = objective, **yellow ring** = regroup point, **line** = shared route.<br>Buttons on top: **N-UP / HDG** (tap: north up, or the map turns with you; hold: correct the compass by 5°), **range** (tap: 5 m up to 500 m), **RAD / SAT** (tap: black radar or satellite). Under them the match clock; at the bottom your kills and deaths. |
| <img src="docs/watch-satellite.png" width="210"><br>**Satellite view** | The same radar on top of the satellite picture of the field. |
| <img src="docs/watch-actions.png" width="210"><br>**2. Quick actions** | Tap a quarter: **ENEMY**, **OBJECTIVE**, **MEDIC** (tap again when you are healed) or **REGROUP**. The mark is placed where you stand and the whole squad sees it.<br>**Hold the centre:** ALERT, every teammate's phone and watch vibrates.<br>**Hold SOS for 3 seconds:** real emergency (see [Safety](#safety)). |
| **3. Radio** | **Hold to talk** (voice to your team), radio phrases and orders to your team. An order from a teammate vibrates with its own rhythm and you answer OK. |
| <img src="docs/watch-squad.png" width="210"><br>**4. Squad and settings** | Team name and how many are alive, the active marks and every teammate with status, score, heart rate, distance and an arrow pointing to them (tap a name to follow it). Further down: compass calibration, red night mode and SETTINGS (phone link, room / name / team / code, screen, power saver, heart rate, fall and still alerts, save the field map for offline use). |

**Side button, with gloves and without looking:** 1 press = +1 kill · 2 presses = hit (2 more = back alive) · 3 presses = radar / satellite.

**The watch tells you, even when you do not look at it:**
- It vibrates when a new enemy is marked near you and shows the side and distance (`CONTACT LEFT 25m`).
- Banners for your respawn countdown (`KIA 04:59`, `RESPAWN READY`), the safe zone (`MAG OUT • SAFE ON`), being too far from the squad (`ISOLATED`) and a teammate's SOS with distance and direction.
- **Palm over the screen:** it goes black at once (stealth). Tap to wake it.

*Watch screenshots use an invented demo squad.*

**Download:** `LoganTechAirsoft-RelogioWearOS.apk` in [Releases](https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest). It needs Wear OS 3 or newer; the phone app is only needed for PHONE LINK.

Watches cannot install an APK by themselves, so you install it once from a computer:

1. Install the phone app first.
2. On the watch: open **Settings > About watch** and tap the **software version** (or **build number**) 5 times to unlock **Developer options**.
3. In **Developer options**, turn on **ADB debugging** and **Wireless debugging**. Keep the watch on the same Wi-Fi as the computer.
4. On the computer, install [Android platform tools](https://developer.android.com/tools/releases/platform-tools). In **Wireless debugging** on the watch, tap **Pair new device**, then run:
   ```
   adb pair <ip:port shown for pairing>   (type the pairing code)
   adb connect <ip:port shown on the watch>
   adb install LoganTechAirsoft-RelogioWearOS.apk
   ```
5. Open the app on the watch. Later versions are installed the same way.

## DIY LoRa watch and radar (prototype)

For fields with no phone signal. **The LoRa radio link has been tested and works well.** Firmware compiles and the 3D cases are designed; the assembled watch and radar cartridge are still to be tested.

| Assembly | Watch case and bezel |
|:-:|:-:|
| <img src="docs/cad-assembly.png" width="420"> | <img src="docs/cad-case.png" width="420"> |

```mermaid
flowchart TB
    subgraph Watch
        MCU[Main board]
        L[LoRa radio]
        LCD[Colour display]
        G[GPS]
        C[Compass]
        B[4 buttons]
        BAT[Battery]
        BAT --> MCU
        G --> MCU
        C --> MCU
        B --> MCU
        MCU --> LCD
        MCU <--> L
    end
    subgraph Radar cartridge
        RD[Motion radar<br/>up to 3 targets, 6 m] --> M2[Board + LoRa radio]
    end
    M2 -.-> L
```

The watch shows the squad, marked enemies and which side they are on (`ENEMY LEFT`, clock hour and distance), health, score and SOS. Up to 10 watches share one LoRa channel in turns, inside the EU868 1% duty cycle:

```mermaid
gantt
    title One 4-second radio cycle
    dateFormat x
    axisFormat %L
    section Slots of 400 ms
    Player 1 :0, 400
    Player 2 :400, 800
    Player 3 :800, 1200
    Players 4 to 9 :1200, 3600
    Player 10 :3600, 4000
```

## Privacy and security

- No account, email or password: the app signs in anonymously.
- Nothing is sent before you finish the entry screen.
- The database refuses anyone who is not signed in, and nobody can list the teams.
- **Team access code:** only devices that typed the right code can read or write the teams. The organiser can change the code at any time, which logs everyone out.
- Choose a team name that is hard to guess: anyone with the access code and the team name can join that team.
- Your position is shared with your team while you use the app.
- Teams do not see each other; only the organiser panel sees every team.

## Project status

| Part | State |
|---|---|
| Android app | Released (1.8.0), with update notice inside the app |
| Web app (iPhone) | Online, same modes, menus, orders and voice as Android (voice without internet is Android only) |
| Field maps | Tested in the web app, Android screens still need field testing |
| Skins | New in 1.5.0: 11 styles on Android and web |
| Team access code | Active on Android and web |
| Wear OS app | 1.4.1: plays on its own or linked to the phone, download in Releases (installed from a computer) |
| LoRa radio | Tested and working |
| DIY watch and radar | Prototype, assembled units not tested yet |

## License

**Closed source. © 2026 LoganxWrath, all rights reserved.** You may use the official app for your own games. Copying, modifying, redistributing or selling any part of it is not allowed. See [LICENSE](LICENSE).

---
<sub>Satellite imagery in screenshots: Esri World Imagery. Maps © their respective providers. Logan Tech Airsoft is a hobby project.</sub>
