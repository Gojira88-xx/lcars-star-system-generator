# LCARS Astrometrics Suite v5.8 — Star Catalogue & Traveller Library Data Importer

Free, standalone offline HTML/JavaScript astronomy, star system, and spatial phenomenon generators built for tabletop sci-fi role-playing games—including *Star Trek (FASA)*, *Traveller*, *Star Frontiers*, *Space Opera*, *Robotech*, *Cosmic Superheroes*, and custom homebrew settings.

## Included Files
1. **`LCARS_Star_System_Generator_v5_8.html`** — Procedural star system generator with realistic astrophysics, habitable zone telemetry, multi-star orbits, interactive 3D Tactical Orrery, 3D/2D Hex Sector Mapper, and live multi-ruleset translation.
2. **`LCARS_Phenomenon_Hazard_Catalogue_v1_0.html`** — Companion spatial anomaly, stellar hazard, and sensor interference generator.
3. **`README.md`** — Quick-start instructions and feature guide.

## How to Use
Download the HTML files to your computer and double-click to open them in any modern web browser (**Firefox**, **Chrome**, **Edge**, or **Safari**). No internet connection, installation, account, or external software is required.

### What's New in v5.8
* **Star Catalogue & Traveller Library Data Importer (`Import Catalogue`):** Import bulk star catalogues, subsector files, and campaign **Library Data** directly from `.sec`, `.tab`, `.csv`, or `.json` files.
* **Native Traveller UWP & Stellar Parser:** Automatically switches into **UWP-81 Imperial Astrometrics (`Hard Sci-Fi / Traveller`)** mode when UWP codes are detected, mapping Starport (`A–X`), Atmosphere, Hydrographics, World Class, Remarks, Allegiance, Stellar spectral types, and custom `Library Data` notes onto each mainworld.
* **Library Data Catalogue Quick-Jump Selector:** Adds a `LIBRARY DATA CATALOGUE` dropdown to the LCARS header bar so GMs and players can jump between imported systems in one click.
* **Sector Map Hex Plotting:** Automatically plots imported Traveller hex coordinates (`0101`–`3240`) onto the **Sector Map** (`3D Cube` & `2D Hex`).
* **Updated In-App Field Manual:** Added **Section 12** covering `.sec`, `.csv`, and `.json` import syntax and examples.

## What's New in v5.7
* **Full 8-Digit FASA Technological & Sociopolitical Index (`XXXXXX-XX`):** Generates authentic FASA Star Trek RPG ratings (`[Space][Physical][Engineering][Planetary][Life/Med][Psionics] - [Social][Attitude]`) using official inter-discipline modifier chains.
* **Cross-Column Synchronization:** Anchors all 8 index digits directly to each world's UWP Tech Level, Pre-Warp/Starfaring era, FASA Planetary Profile, Dominant Species (including telepathic psionics boosts), Government Type, and Population scale.
* **VTT / Discord Brief Packet Breakdown:** Exports the full 8-discipline milestone breakdown alongside the `XXXXXX-XX` code via `copyVTTHandout()`.
* **Expanded GM Field Manual (Section 8):** Adds a complete **FASA Technological & Sociopolitical Index Decoder (`XXXXXX-XX`)** reference section.

### Earlier Highlights
* **v5.6:** Added an 81-column astrometrics and trade engine combining FASA 7-commodity UFP Trade Profile grades, Traveller 2-letter UWP Trade Classifications, and *Star Frontiers: Zebulon's Guide* trade codes.
* **v5.5:** Added rare exotic native life across gas/ice giants, barren/frozen worlds, demon worlds, and deep-space orbits, plus hostile-environment outposts and a **1-Click Custom Bio-Entity Override**.

---
*Disclaimer: Non-commercial fan-created tabletop RPG utilities. Not affiliated with or endorsed by any game publisher or rights holder.*
