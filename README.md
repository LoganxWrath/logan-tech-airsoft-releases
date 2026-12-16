<p align="center"><img src="docs/banner.png" alt="Logan Tech Airsoft - tactical squad tracker" width="100%"></p>

<p align="center">
<a href="https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest/download/LoganTechAirsoft-Telemovel.apk"><img src="https://img.shields.io/badge/ANDROID_1.10.0-download_APK-84cc16?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK"></a>
<a href="https://github.com/LoganxWrath/logan-tech-airsoft-releases/issues/new?template=iphone-testflight.yml"><img src="https://img.shields.io/badge/APPLE_iPHONE_1.10.0-JOIN_TESTFLIGHT_(ENTER_EMAIL)-c8844a?style=for-the-badge&logo=apple&logoColor=white" alt="Join iPhone TestFlight"></a>
<a href="https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest/download/LoganTechAirsoft-RelogioWearOS.apk"><img src="https://img.shields.io/badge/WEAR_OS_1.5.0-download_WATCH_APK-38bdf8?style=for-the-badge&logo=smartwatch&logoColor=white" alt="Download Wear OS APK"></a>
</p>

<p align="center">
<img src="https://img.shields.io/badge/architecture-100%25_Native_iOS_%26_Android-283320?style=for-the-badge" alt="Native iOS & Android">
<img src="https://img.shields.io/badge/price-free-283320?style=for-the-badge" alt="Free">
<img src="https://img.shields.io/badge/languages-EN_·_PT_·_NL_·_FR-283320?style=for-the-badge" alt="Languages">
<img src="https://img.shields.io/badge/license-closed_source-8b1a1a?style=for-the-badge" alt="Closed source">
</p>

**Logan Tech Airsoft** is a **100% native tactical EUD (End-User Device) system** for airsoft squads on **Android**, **Apple iPhone (TestFlight)**, and **Wear OS smartwatches**, with direct Bluetooth Low Energy support for **DIY ESP32-S3 LoRa (`AIRSOFT-W`)** and **Meshtastic** 868 MHz radios.

Every operator sees teammates live on satellite/topographic/dark maps with real-time compass sight cones, marks enemies with bearing and triangulation, sends push-to-talk voice (online and offline peer-to-peer), acknowledges squad orders with tactical haptic rhythms, tracks career K/D history, and triggers emergency SOS / Man-Down alerts — even with the phone screen off inside a chest-rig pouch.

> This repository holds the **official native downloads, automated iPhone TestFlight registration, and complete button-by-button operator manual**. All screenshots use an invented demo squad.

---

## 🍎 Join the iPhone Beta (Apple TestFlight)

Because Apple does not allow installing `.ipa` files directly from a browser, the **native iPhone app (`v1.10.0`)** is distributed officially through **Apple TestFlight** and installs directly onto your iPhone Home Screen with automatic over-the-air updates.

### 👉 [**CLICK HERE TO ENTER YOUR APPLE ID / iCLOUD EMAIL & JOIN TESTFLIGHT**](https://github.com/LoganxWrath/logan-tech-airsoft-releases/issues/new?template=iphone-testflight.yml)

1. Click the button above, type your **Callsign / Name** and your **iPhone Apple ID email** (`@icloud.com` or the email logged into your iPhone App Store), and press **Create**. *(Our automated bot immediately scrubs your email from public view for privacy and dispatches your official Apple invitation).*
2. Install the free official **TestFlight** app from the iPhone App Store.
3. Open your email inbox (check Spam/Junk if needed) and tap **Accept Invitation** on the **App Store Connect** email.
4. Within a few minutes our server automatically activates your TestFlight slot — open **TestFlight** (or tap **View in TestFlight** in the 2nd email from Apple) and tap **INSTALL**!
*(Teammates already inside the app can also invite iPhone players directly from **⚙ → 🍎 IPHONE**).*

---

## New in 1.10.0

- **Shared field map:** MAP > FIELD MAP > SHARE WITH ROOM sends the organiser's map to everybody; the watch draws its outlines and points.
- **This game:** distance, time alive and top heart rate, with a share card (no location on it).
- **Game replay:** the whole game played back on the satellite map (GAME > STATS).
- **Organiser mode:** GAME > ORGANISER starts and ends the game, sends CEASE FIRE and lists the players; reduced version on the watch.
- **Earbud button to talk** (Android, off by default).
- **Battery:** screen off in the pocket and when idle, slower GPS when standing still, offline voice searches in turns, BT radar turns off after 5 minutes.

## Contents
- [🍎 Join iPhone TestFlight](#-join-the-iphone-beta-apple-testflight)
- [Quick Start (Android, iPhone & Watch)](#quick-start)
- [Screenshots & 11 Military Skins](#screenshots)
- [BASE vs ADVANCED Modes (Complete Matrix)](#two-operating-modes-base-vs-advanced)
- [Complete Button & Key Reference Manual](#complete-button--key-reference-manual)
  - [Top Command Bar (`CONNECT` · `MAP` · `GAME` · `⚙` · `HUD`)](#1-top-command-bar--expandable-menus)
  - [Right / Bottom Tactical Action Panel (Every Key)](#2-tactical-action-panel-right-in-landscape--bottom-in-portrait)
  - [Map Toolbar, Long-Press Menu & Combat Lock](#3-map-toolbar-long-press-gestures--4-quadrant-combat-lock)
  - [Squad Orders & Haptic Vibration Rhythms](#4-squad-orders--haptic-vibration-rhythms)
  - [Settings Modal (`⚙` — `OPERATOR` · `SQUAD` · `STATS` · `🍎 IPHONE`)](#5-settings--command-modal-)
- [Offline Communications (Mesh Voice, LoRa BLE & Offline Map Cache)](#offline-communications-zero-internet-play)
- [Wear OS Smartwatch (`v1.5.0` — Standalone & Phone Link)](#wear-os-smartwatch-v150)
- [DIY LoRa Watch & Radar Cartridge](#diy-lora-watch-and-radar-prototype)
- [Privacy, Security & Project Status](#privacy-and-security)

---

## Quick Start

1. **Android (`v1.10.0`):** Download [`LoganTechAirsoft-Telemovel.apk`](https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest/download/LoganTechAirsoft-Telemovel.apk) and allow installation. Future updates are delivered automatically inside the app (OTA) and permissions are preserved permanently (`🔓 KEEP PERMISSIONS`).
2. **Apple iPhone (`v1.10.0`):** Register your email via the [**🍎 TestFlight Invite Tab**](https://github.com/LoganxWrath/logan-tech-airsoft-releases/issues/new?template=iphone-testflight.yml), install via **TestFlight**, and allow Location, Microphone, Bluetooth, and Notifications **once** — the native app never asks again and keeps updating your GPS in the background with the screen locked.
3. **Entry Screen:** Enter your **CALLSIGN** (e.g. `GHOST`), your **ROOM / SQUAD CODE** (e.g. `ALFA-42`), choose your **TEAM** (`ALPHA` green, `BRAVO` blue/cyan, `CHARLIE` amber), and select your language (`EN` · `PT` · `NL` · `FR`).
4. **Team Access Code (`🔒`):** On first launch, enter the private **Team Access Code** provided by your squad leader (`WOLF-XXXX-XXXX`). It is saved permanently in native device storage.

---

## Screenshots

### In the field: phone sideways (Chest Rig EUD layout)
Mounted horizontally on a plate-carrier chest rig or forearm board, the live map takes centre stage while all combat buttons sit directly under your right thumb.

<p align="center"><img src="docs/land-map.jpg" width="900" alt="Landscape squad map"></p>

| Tactical grid `A1–D4` | Night mode (`🌙 NVG`) |
|:-:|:-:|
| <img src="docs/land-grid.jpg" width="440"> | <img src="docs/land-night.jpg" width="440"> |

**Combat Lock (`🔒`):** Four giant glove-friendly quadrants so your pouch or wet gloves never trigger accidental map taps.

<p align="center"><img src="docs/land-lock.jpg" width="900" alt="Combat lock"></p>

### Native iPhone (`v1.10.0` — `BASE` Mode vs `ADVANCED` Mode)
The new 3-menu top bar (`CONNECT ▾` · `MAP ▾` · `GAME ▾` · `⚙`) sits cleanly below the iPhone Dynamic Island with full-bleed satellite imagery and zero element overlap.

| iPhone `BASE` Mode (Default — Essentials) | iPhone `ADVANCED` Mode (Full Command & Map Tools) |
|:-:|:-:|
| <img src="docs/iphone-base.jpg" width="380" alt="iPhone BASE mode"> | <img src="docs/iphone-advanced.jpg" width="380" alt="iPhone ADVANCED mode"> |

### Phone upright (Portrait layout)

| Live squad map | Organiser field map | Squad list |
|:-:|:-:|:-:|
| <img src="docs/map.jpg" width="260"> | <img src="docs/fieldmap.jpg" width="260"> | <img src="docs/squad.jpg" width="260"> |

| Join a team | Align a field map | Field map menu | Scoreboard & Career |
|:-:|:-:|:-:|:-:|
| <img src="docs/join.jpg" width="200"> | <img src="docs/fieldmap-align.jpg" width="200"> | <img src="docs/fieldmap-menu.jpg" width="200"> | <img src="docs/stats.jpg" width="200"> |

### 11 Military Skins (`⚙ → SKIN`)
Choose between **11 tactical themes** (**Ammo Crate** default, **Classic**, **Multicam**, ** Ranger Green**, **Desert Tan**, **Night Ops**, **Urban Grey**, **Woodland**, **AOR1**, **Flecktarn**, **High-Contrast**) plus **Map Darkness** (`OFF / LOW / MED / HIGH`) and **Panel Opacity** (`100% / 85% / 70%`). Map tactical markers always remain high-visibility neon colours so teammates and threats are unmistakable in bright sunlight.

<p align="center"><img src="docs/skins-all.jpg" width="900" alt="The 11 skins upright"></p>
<p align="center"><img src="docs/skins-land.jpg" width="900" alt="The 11 skins sideways"></p>

---

## Two Operating Modes: `BASE` vs `ADVANCED`

Switch anytime in **`⚙ → OPERATOR → APP MODE`**. Both Android and iPhone share the exact same mode rules (the Wear OS watch always runs in full tactical mode).

| Capability / Control | `BASE` Mode (Default — Fast & Clean) | `ADVANCED` Mode ( Squad Leader / MilSim) |
|---|:-:|:-:|
| Top menus `CONNECT` · `MAP` · `GAME` · `⚙` · `HUD` | ✅ | ✅ |
| Live Squad Counter `👥 Alive/Total` + `K/D` Score + `－ / ＋` Zoom | ✅ | ✅ |
| `＋ KILL` & `✕ HIT` | ✅ *(In BASE, `✕ HIT` turns into `● REVIVE`)* | ✅ *(Separate `● ALIVE` / `✚ MEDIC` bar + 5-min Respawn timer)* |
| Tactical Pings: `▲ ENEMY`, `◆ OBJECTIVE`, `◎ REGROUP` | ✅ | ✅ |
| Long-press on Map + Point Enemy Bearing + Friendly-in-Line-of-Fire Warning | ✅ | ✅ |
| `🎙 HOLD TO TALK` (Squad PTT Voice — Online & Offline Mesh) | ✅ | ✅ |
| Receive Squad Orders + Tap `OK` (with Haptic Rhythm) | ✅ | ✅ |
| **Send** Squad Orders (`📣 ORDERS` button & `⚙` Orders grid) | — | ✅ |
| `⚡ SQUAD ALERT` button on Main Panel | *(Inside `🔒` Combat Lock only)* | ✅ *(Main Panel + Combat Lock)* |
| `🔒` 4-Quadrant Combat Lock & `🆘 HOLD 3s • REAL SOS` | ✅ | ✅ |
| Track SOS & Track Medic (`✚ MEDIC` badge) | ✅ | ✅ |
| Track Any Individual Teammate (`🎯 TRACK` in `SQUAD` / tap player) | — | ✅ |
| Map Tools: `📏` Ruler, `✏️` Draw Route, `📐` Grid `A1–D4`, `🍞` Trails | — | ✅ |
| `🌙` NVG Red Night-Vision Filter | — | ✅ |
| Global Match Countdown Timer (`15m / 30m / 45m / 60m`) & Quick Radio | — | ✅ |
| `📡 LORA` BLE Radio, `CACHE` Offline Maps, `📶 BT` Proximity Radar | ✅ | ✅ *(+ `<10m` BT Squad Calibration in `⚙`)* |
| Delete Field Zones on Map | — | ✅ |
| `📊 MATCH SUMMARY` (Kills/Deaths plotted on map when saving match) | ✅ | ✅ |
| Power Saver (8s GPS), Fall Alert & Standing-Still Man-Down (`ARE YOU OK?`) | ✅ | ✅ |

---

## Complete Button & Key Reference Manual

### 1. Top Command Bar & Expandable Menus
Opening any top menu pushes sub-buttons cleanly below the bar — **it never overlaps the map controls**.

| Button / Menu | Sub-Button | Exact Action |
|---|---|---|
| **Identity Header**<br>`CALLSIGN • [ROOM] • TEAM` | *(Tap header)* | Opens `⚙` Settings (`OPERATOR` tab). Second line shows live link status (`● ONLINE FIREBASE`, `⚠ WEAK SIGNAL`, `⚠ NO NETWORK`). |
| **`CONNECT ▾`** | **`⌖ GPS`** | Re-centres the map on your live GPS coordinates at tactical zoom (`z18`). Pulses warning colour if GPS fix is waiting. |
| **`CONNECT ▾`** | **`📡 LORA`** | Opens the **Bluetooth LoRa Radio** modal to connect/disconnect `AIRSOFT-W` (ESP32-S3 868 MHz) or **Meshtastic** (`Heltec`, `T-Beam`, `T1000-E`, `RAK`) over BLE without pairing in OS settings. Shows `📡 LORA ✓` when linked. |
| **`CONNECT ▾`** | **`CACHE`** | Downloads **Satellite + Topographic** map tiles (`z15–z18`) around the current field directly into native offline flash storage so the map works with **zero mobile signal**. |
| **`CONNECT ▾`** | **`📶 BT`** | Toggles the **Bluetooth Low Energy Proximity Radar**. Displays live count `📶 BT n` and a live readout badge below the bar (`● BT: CLEAR` in green or `⚠ BT: 2 (~4m)` in amber showing estimated distance in metres). |
| **`MAP ▾`** | **`SATELLITE` / `TERRAIN` / `STREETS` / `DARK`** | Cycles through the 4 tactical map layers: Esri World Imagery Satellite, OpenTopoMap Elevation/Contours, OpenStreetMap Streets, and **Dark Night Map** (inverted low-glare tactical streets). |
| **`MAP ▾`** | **`🗺 FIELD MAP`** | Opens the **Organiser Field Map** manager: import `KMZ`, `KML`, `GPX`, `PNG/JPG` (plus `PDF` on Android), align an image over satellite with 2 reference pins (or your live GPS spot), adjust opacity slider, toggle visibility, or remove. |
| **`GAME ▾`** | **`SQUAD [n]`** | Opens the live roster of all `[n]` operators in the room showing status (`ALIVE` / `HIT` / `MEDIC`), distance in metres, phone battery `🔋%`, watch battery `⌚%`, live heart rate `❤ BPM`, signal age, and `🎯 TRACK` (`ADVANCED`). |
| **`GAME ▾`** | **`STATS`** | Opens your **Career Profile** (`GAMES`, `KILLS`, `DEATHS`, `K/D`, `💾 SAVE MATCH TO HISTORY`, `RECENT MATCHES`), the live **Room K/D Ranking**, and **`📊 MATCH SUMMARY`** (which plots all match kills & deaths onto the map). |
| **`⚙`** | — | Opens the full Configuration, Mode, Safety, Saved Fields, Timers, Orders, Skins, and `🍎 IPHONE` Invite modal. |
| **`◀ HUD` / `▲ HUD`** | — | Restores the command panel after you collapse it (`▶`) for a 100% full-screen map view. |

#### Live Status Badges (Auto-appear directly below Top Bar)
- **`⏱ MM:SS`** — Active global match countdown clock.
- **`⚠ BT: n (~Xm)` / `● BT: CLEAR`** — Live BLE proximity radar readout (tap to open `⚙`).
- **`📡 AIRSOFT-W` / `📡 MESHTASTIC`** — Confirms active BLE link to your external LoRa transceiver.
- **`💀 KIA • RESPAWN MM:SS [REVIVE]`** (`ADVANCED`) — 5-minute bleed-out / respawn countdown; tap badge when ready to revive.
- **`✚ MEDIC NEARBY (Xm)`** — Appears when hit or when a teammate calls `✚ MEDIC`; tap to lock a blue guidance line onto them.
- **`🎯 TARGET • Xm NE 45° ✕`** — Active Bloodhound tracking bearing & distance readout; tap `✕` to stop tracking.
- **`📏 Xm • Y° ✕`** — Active tactical ruler distance and compass azimuth; tap to clear.
- **`DRAW [n] | SEND | UNDO | 🗑 CLR | ✕`** — Route planner toolbar while sketching waypoints on the map.

---

### 2. Tactical Action Panel (Right in Landscape / Bottom in Portrait)

| Key / Button | Tap / Hold | Exact Behaviour |
|---|---|---|
| **`－` / `＋`** | Tap | Instant thumb zoom out / zoom in without needing two-finger pinch with gloves. |
| **`K:00 // D:00 👥 n/m`** | Readout | Your current match **Kills**, **Deaths**, and **Teammates Alive / Total Squad Size**. *(Kills & deaths stay hidden off the map during active play and appear only when opening `📊 MATCH SUMMARY`).* |
| **`▶`** | Tap | Collapses the Tactical Action Panel to reveal the entire map (`◀ HUD` / `▲ HUD` brings it back). |
| **`＋ KILL`** | Tap | Logs `+1 KILL` at your current GPS coordinates with timestamp. |
| **`✕ HIT`** *(turns into **`● REVIVE`** in `BASE`)* | Tap | Marks you `HIT` (red `✕` on everyone's map, records `+1 DEATH` at your GPS spot). In `BASE` mode the button turns green **`● REVIVE`** — tap once back at spawn to return `ALIVE`. In `ADVANCED` mode it starts the 5-minute respawn timer. |
| **`● ALIVE`** / **`✚ MEDIC`** *(`ADVANCED`)* | Tap | Segmented status bar: **`● ALIVE`** clears hit/medic state; **`✚ MEDIC`** broadcasts an amber Medic ping at your location and alerts nearby squadmates with distance & tracking. |
| **`▲ ENEMY`** | Tap | Drops a high-visibility red Enemy ping (with 3:00 countdown timer). When compass heading is available or placed via direction picker, projects a red directional arrow/cone and checks **Friendly Fire Line-of-Sight** (warns `⚠ FRIENDLY IN LINE OF FIRE` + vibrates if a teammate lies within ±15° and 100 m of your bearing!). Two crossing enemy bearing reports within 25 s automatically **triangulate** (`⊕ PROBABLE ENEMY`). |
| **`◆ OBJECTIVE`** | Tap | Drops a cyan Objective marker at your position (5-minute TTL). |
| **`◎ REGROUP`** | Tap | Drops a yellow Regroup / Rally point at your position (2-minute TTL). |
| **`🎙 HOLD TO TALK`** | **Press & Hold** (0.7 s – 10 s), release to send | **Push-To-Talk Squad Radio:** records low-bitrate tactical audio (`24 kbps`) while held (`● REC — RELEASE TO SEND`) and transmits to **your team only** (`ALPHA`, `BRAVO`, or `CHARLIE` — enemy teams in the same room never hear your radio). Plays automatically on teammates' phones & watches even if the iPhone hardware silent switch is ON. Simultaneously relays over **Offline P2P Mesh** when internet is unavailable! |
| **`📣 ORDERS`** *(`ADVANCED`)* | Tap | Opens the 6-command **Squad Orders** pad (`ADVANCE`, `HOLD`, `ATTACK`, `DEFEND`, `REGROUP`, `RETREAT`). Every teammate receives a top banner + distinct haptic vibration rhythm and taps **`OK`**; the leader sees live `📣 YOUR ORDER: ATTACK • OK 3/4` confirmation counts. |
| **`⚡ SQUAD ALERT`** *(`ADVANCED`)* | **Hold 0.65 s** | Silent tactical attention buzz — vibrates every squadmate's phone and watch (`[150, 80, 150, 80, 250] ms`) and flashes `⚡ SQUAD ATTENTION — <CALLSIGN>!`. *(Hold prevents accidental pocket taps).* |
| **`🆘 HOLD 3s • REAL SOS`** | **Hold 3 seconds** | **Real-world medical/safety emergency alarm:** overrides everything on all players' screens in the room with loud siren + continuous SOS vibration, exact GPS coordinates, **`📞 CALL 112`** direct dial button, **`🎯 TRACK`** guidance line, **`SILENCE`**, and **`HOLD 3s TO CANCEL`** (for the sender). Continues retrying upload automatically if signal is weak and triggers lock-screen notifications on backgrounded phones. |

---

### 3. Map Toolbar, Long-Press Gestures & 4-Quadrant Combat Lock

#### Bottom Map Toolbar
| Icon | Mode | Function |
|---|:-:|---|
| **`📏`** | `ADVANCED` | **Tactical Ruler:** tap any two points on the map to measure exact distance in metres and magnetic bearing (`0°–359°`). |
| **`✏️`** | `ADVANCED` | **Draw Tactical Route:** tap sequential waypoints on the map, `UNDO` last point, `SEND` to broadcast the dashed assault route to the entire squad, or `🗑 CLR` to wipe routes. |
| **`📐`** | `ADVANCED` | **Tactical Grid (`A1–D4`):** overlays a 4×4 100 m sector grid centred on your current position for fast voice callouts (*"Contact B3!"*). Tap again to remove. |
| **`🍞`** | `ADVANCED` | **Breadcrumb Trails:** toggles movement history tails behind operators so you see which buildings/paths were already cleared. |
| **`－` / `＋`** | Both | Secondary map zoom buttons on the bottom bar. |
| **`🌙`** | `ADVANCED` | **NVG Stealth Filter:** applies a deep red night-vision overlay across the entire screen to preserve dark adaptation and eliminate white facial glare at night games. |
| **`🔒`** | Both | **4-Quadrant Combat Lock:** locks the touch map and fills the screen with 4 oversized glove buttons: **`▲ CONTACT`** (sends enemy bearing along your phone's compass!), **`✕ HIT / KIA`** (toggles hit/alive), **`◎ REGROUP`**, **`⚡ ALERT`** (hold 0.65 s), plus **`🆘 HOLD 3s • REAL SOS`** and **`🔓 HOLD TO UNLOCK MAP`**. |

#### Map Long-Press Menu (Hold finger 0.6 s anywhere on the map)
Opens **`MARK / DELETE ON MAP`** at the exact tapped coordinates (not your own GPS position):
- **Pings at tapped spot:** `▲ ENEMY` (opens 8-way compass direction picker `N / NE / E / SE / S / SW / W / NW` so you mark which way the distant enemy is looking!), `◆ OBJECTIVE`, `◎ REGROUP`, `✚ MEDIC`.
- **Tactical Field Zones:** `SAFE ZONE` (25 m green circle — automatically displays `⚠ SAFE ZONE — REMOVE MAG • WEAPON ON SAFE` banner whenever an operator enters it!), `RESPAWN ALPHA` (15 m blue), `RESPAWN BRAVO` (15 m amber), `OBJECTIVE ZONE` (20 m red), plus `🗑 DELETE NEAREST` / `CLEAR ZONES` (`ADVANCED`).

---

### 4. Squad Orders & Haptic Vibration Rhythms
Every squad order vibrates the phone (Core Haptics on iPhone / Vibrator on Android) and Wear OS watch with a **unique morse-like tactile signature**, so operators recognise the order in their pouch without even looking at the screen:

| Order | Meaning | Tactile Vibration Pattern (`ms ON` / `ms pause`) |
|---|---|---|
| **`ADVANCE`** | Push forward | `420 ms` — pause 160 — `420 ms` *(Two firm long pulses)* |
| **`HOLD`** | Freeze / hold position | `1000 ms` *(One solid 1-second continuous pulse)* |
| **`ATTACK`** | Immediate assault / engage | `90` · 70 · `90` · 70 · `90` · 70 · `90 ms` *(Four rapid staccato bursts)* |
| **`DEFEND`** | Fortify current sector | `420` · 140 · `130` · 140 · `420 ms` *(Long – Short – Long)* |
| **`REGROUP`** | Rally on leader | `130` · 130 · `130` · 130 · `520 ms` *(Two quick taps into one long pulse)* |
| **`RETREAT`** | Disengage / fall back | `420` · 160 · `420` · 160 · `420 ms` *(Three long pulses)* |

---

### 5. Settings & Command Modal (`⚙`)

- **`OPERATOR` Tab:**
  - **`APP MODE`:** Switch between `BASE` and `ADVANCED`.
  - **`BATTERY & SAFETY`:**
    - `POWER SAVER: ON/OFF` — Switches GPS polling to once every `8 seconds` (greatly extending battery life on all-day MilSims; automatically active in background on iPhone).
    - `FALL ALERT: ON/OFF` — Uses accelerometer impact + post-impact stillness detection (off by default so going prone does not false-trigger). Triggers **`ARE YOU OK?`** 30-second countdown; if unconfirmed, automatically fires **`🆘 REAL SOS`**!
    - `STILL ALERT: OFF / 5 MIN / 10 MIN / 20 MIN` — Triggers **`ARE YOU OK?`** → **`SOS`** if an operator shows zero motion for the chosen duration.
    - `📶 OFFLINE VOICE: n phones near · always on` — Live readout of nearby peer-to-peer voice repeater phones (no switch needed; always active).
  - **`BT PROXIMITY SENSOR`** (`ADVANCED`):
    - `IGNORE SQUAD (<10M)` — Gather your squad within 10 m before game start and tap once: whitelists all teammates' phones/watches/earbuds so `📶 BT` radar only warns you when **unknown/enemy** Bluetooth signatures approach within ~45 m!
    - `RESET` — Clears the BT ignore whitelist.
  - **`CALLSIGN` & `TEAM / COLOR`:** Change operator name and `ALPHA` / `BRAVO` / `CHARLIE` side.
  - **`SAVED FIELDS (ZONES + ROUTES + GRID)`:** Save the entire field layout (`CAMPO SINTRA`, etc.) locally to reload on future game days with 1 tap.
  - **`GAME ROOM` & `FIREBASE URL`:** Switch tactical room code or point to a private Firebase database.
  - **`GLOBAL TIMER` · `QUICK RADIO` (`ADVANCE / FLANK L / FLANK R / COVER`) · `ORDERS`** (`ADVANCED`) + **`11 SKINS` Picker**.
- **`SQUAD` Tab:** Full live operator telemetry list (`🔋%`, `⌚%`, `❤ BPM`, `K/D`, distance in metres, `🎯 TRACK`).
- **`STATS` Tab:** Lifetime **Career Profile** (`GAMES`, `KILLS`, `DEATHS`, `K/D`, `💾 SAVE MATCH TO HISTORY`, `RECENT MATCHES`), live **Room K/D Ranking**, and `📊 MATCH SUMMARY`.
- **`🍎 IPHONE` Tab:** Register any teammate's Apple ID / iCloud email straight from the field to send them a TestFlight invitation.
- **`📖 GUIDE / LANGUAGE`:** Quick interactive manual and language switcher (`English`, `Português`, `Nederlands`, `Français`).

---

## Offline Communications (Zero-Internet Play)

```mermaid
flowchart LR
    subgraph Android_iPhone["Native Phones (Android 1.10.0 & iPhone 1.10.0)"]
        A[Android App]
        I[iPhone App]
    end
    subgraph Watch["Smartwatch"]
        W[Wear OS 1.5.0<br/>Standalone LTE/Wi-Fi or Phone Link]
    end
    subgraph Offline_Mesh["Offline P2P Voice (6 Hops, No Internet)"]
        A <-->|Google Nearby P2P| A2[Other Androids]
        I <-->|Apple Multipeer P2P| I2[Other iPhones]
    end
    subgraph Offline_LoRa["Long-Range 868 MHz LoRa Radio (Cross-Platform iOS ↔ Android)"]
        L1[AIRSOFT-W DIY ESP32-S3<br/>or Meshtastic Radio]
        L2[Teammate LoRa Radio]
        A <-. Bluetooth BLE .-> L1
        I <-. Bluetooth BLE .-> L1
        L1 <== LoRa 868 MHz ==> L2
    end
    DB[(Firebase Cloud<br/>Access-Code Protected)]
    A <--> DB
    I <--> DB
    W <--> DB
```

1. **Offline Peer-to-Peer Voice Mesh (Always On, Up to 6 Hops):**
   - **Android ↔ Android:** Google Nearby (`P2P_CLUSTER`).
   - **iPhone ↔ iPhone:** Apple MultipeerConnectivity (Peer-to-Peer Wi-Fi + Bluetooth).
   - Every phone on the field with the app open acts as an automatic **encrypted relay repeater** up to **6 hops** (~300–600 m chain), regardless of which room or team they are in! Audio only plays on devices matching your **`SHA-256(ROOM|ACCESS_CODE)`** tag and **Team**, and shares the same message ID as Firebase voice so nobody ever hears a transmission twice.
2. **Cross-Platform Offline LoRa Radio (`📡 LORA` over Bluetooth Low Energy — Works on BOTH Android & iPhone!):**
   - Connect either an **`AIRSOFT-W` DIY ESP32-S3 868 MHz** unit (Nordic UART BLE) or any off-the-shelf **Meshtastic** radio (**Heltec V3**, **LilyGO T-Beam**, **SenseCAP T1000-E**, **RAK WisBlock**) directly to **Android OR iPhone** over BLE!
   - **iPhones and Androids see each other live over multi-kilometre 868 MHz LoRa radio with zero cellular coverage** — syncing GPS positions, compass headings, `ALIVE/HIT/MEDIC` status, battery `%`, tactical pings, and emergency SOS!
3. **Offline Map Tile Cache (`CONNECT → CACHE`):**
   - Pre-downloads **Satellite** (`z15–z18`) and **Topographic** (`z15–z17`) tiles into permanent native flash storage on both Android and iPhone.

---

## Wear OS Smartwatch (`v1.5.0`)

<p align="center"><img src="docs/watch-splash.png" width="200" alt="Logan Tech Airsoft starting on the watch"></p>

Runs on Wear OS 3–6+ (including Galaxy Watch 4/5/6/7/Ultra). **Standalone by default (`PHONE LINK: OFF`):** the watch joins the room over its own Wi-Fi or LTE as an independent operator (`<CALLSIGN>-W`) with its own GPS, or turn **`PHONE LINK: ON`** in Screen 4 Settings to mirror your Android phone.

| Screen (Swipe Left/Right) | Controls & Display |
|:-:|---|
| <img src="docs/watch-radar.png" width="210"><br>**1. Tactical Radar & Map** | White centre arrow = You; coloured dots = Squad (`Green` alive, `Amber` medic, `Red ✕` hit); red directional cones = Enemies (3-min fade).<br>**Top keys:** `N-UP / HDG` (tap to rotate with compass; hold to fine-tune ±5°), **Range Bezel** (`5 m` to `500 m`), **`RAD / SAT / TOPO / STREET / DARK`** map switcher. Match timer & `K/D` at bottom. |
| <img src="docs/watch-satellite.png" width="210"><br>**Satellite / Topo / Dark** | Live satellite, topographic, or dark inverted street tiles right on your wrist (supports offline tile saving!). |
| <img src="docs/watch-actions.png" width="210"><br>**2. Quick Actions** | 4 glove quadrants: **`ENEMY`**, **`OBJECTIVE`**, **`MEDIC`** (toggle), **`REGROUP`**. **Hold centre:** `⚡ SQUAD ALERT`. **Hold `SOS` 3s:** Real emergency alarm. |
| **3. Wrist Radio & Orders** | **`🎙 HOLD TO TALK`** wrist PTT voice (transmits straight to your squad's Androids, iPhones, and watches!), quick translated radio callouts, and **Squad Orders** with tactile vibration + `OK` confirmation. |
| <img src="docs/watch-squad.png" width="210"><br>**4. Squad, Fox-Hunt & Settings** | Live squad roster with `❤ BPM` heart rate, distance, and **Fox-Hunt Direction Compass** (tap any teammate to get a full-screen directional arrow to them). Below: compass calibration, red NVG stealth mode, **Heart Rate sensor (`❤`)**, **Man-Down Fall/Still alerts**, **Offline SAT+TOPO Map Saver**, and **Standalone Room / Callsign / Team / Access Code** setup. |

- **Hardware Side-Button Blind Shortcuts:** `1× press` = `+1 KILL` · `2× presses` = `HIT / REVIVE` · `3× presses` = Toggle `RADAR / SATELLITE`.
- **Palm Stealth:** Cover the watch face with your palm to black out the screen instantly; tap to wake.

### Installing `LoganTechAirsoft-RelogioWearOS.apk` on Wear OS
1. On the watch: **Settings → About watch → Software info** → tap **Software version** 7 times to enable **Developer options**.
2. Open **Developer options** → enable **ADB debugging** and **Wireless debugging** (connect watch to same Wi-Fi as PC).
3. Tap **Pair new device** on the watch and run from your PC ([Android Platform Tools](https://developer.android.com/tools/releases/platform-tools)):
   ```bash
   adb pair <watch_ip:pairing_port>
   adb connect <watch_ip:connect_port>
   adb install -r LoganTechAirsoft-RelogioWearOS.apk
   ```

---

## Organiser Desktop Panel

A local mission-control console (`Painel de Jogos`) for game marshals: monitors all teams simultaneously on one large screen, logs live combat feeds, records full matches, exports replay files, and plays back after-action reviews with variable speed and combat **heat maps**. Runs 100% locally on the organiser's PC (never published online).

<p align="center"><img src="docs/organiser.jpg" width="900" alt="Organiser panel"></p>

---

## DIY LoRa Watch and Radar (Prototype)

For zero-coverage forest MilSims: custom ESP32-S3 + SX1262 868 MHz LoRa wrist unit (`AIRSOFT-W`) paired with a 24 GHz motion-radar cartridge (detecting up to 3 moving targets within 6 m). Connects wirelessly over BLE to both the **Android** and **iPhone** apps!

| Assembly | Watch case and bezel |
|:-:|:-:|
| <img src="docs/cad-assembly.png" width="420"> | <img src="docs/cad-case.png" width="420"> |

---

## Privacy and Security

- **Zero accounts or passwords:** anonymous cryptographic tokens only; nothing is transmitted before completing the entry screen.
- **Database lock + Team Access Code:** unauthenticated requests and room listing are rejected by database rules; only devices holding the organiser's current **Team Access Code** can read or write room data. Rotating the code immediately revokes old sessions.
- **Squad-isolated voice:** push-to-talk audio (both cloud and offline P2P mesh) is strictly filtered to your own team (`ALPHA`, `BRAVO`, or `CHARLIE`).
- **Automated TestFlight email scrubbing:** iPhone emails submitted through the GitHub TestFlight form are immediately scrubbed from the issue text by our bot as soon as the Apple invitation is dispatched.

## Project Status

| Platform | Version | Status |
|---|---|---|
| **Android Phone App** | **`1.10.0`** (code 19) | Released in [GitHub Releases](https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest) + automatic OTA update & `🔓 KEEP PERMISSIONS` |
| **Apple iPhone Native App** | **`1.10.0`** | Live on **Apple TestFlight** — 100% standalone native bundle with background GPS, Core Haptics, LoRa BLE (`AIRSOFT-W` + Meshtastic), BT Proximity Radar, Offline Tile Cache, Offline Multipeer Voice & Career ([Join here](https://github.com/LoganxWrath/logan-tech-airsoft-releases/issues/new?template=iphone-testflight.yml)) |
| **Wear OS Smartwatch App** | **`1.5.0`** (code 9) | Released in [GitHub Releases](https://github.com/LoganxWrath/logan-tech-airsoft-releases/releases/latest) — standalone Wi-Fi/LTE + Phone Link + Wear OS 6 `❤` Heart Rate |
| **LoRa BLE (`AIRSOFT-W` & Meshtastic)** | Active | Working natively on **both Android and iPhone** |
| **11 Military Skins & 4 Languages** | Active | `EN` · `PT` · `NL` · `FR` across Android and iPhone |

## License

**Closed source. © 2026 LoganxWrath, all rights reserved.** Free to use in your own airsoft games via the official releases. Copying, modifying, redistributing, or selling any part of this software or hardware design is prohibited. See [LICENSE](LICENSE).

---
<sub>Satellite imagery in screenshots: Esri World Imagery. Topographic & street maps © OpenTopoMap / OpenStreetMap contributors.</sub>
