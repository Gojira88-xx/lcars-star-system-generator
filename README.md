LCARS 47.9 // Star System & Multi-Sector Astrometrics Suite — v6.4

Standalone single-file HTML tabletop RPG star system, exomoon, and multi-sector astrometrics generator.

What's New in v6.4

• In-Browser Designer Sandbox:
	• Added Design action on empty orbital slots (1–25) and a full Designer Sandbox bar inside every Briefing modal.
	• Dynamically switch any orbit across 31+ planetary classes, Class C comets, exotic megastructures (Dyson Sphere, Genesis Matrix, Shore Leave Matrix, Class X, Class Q), and all 4 asteroid belt compositions (Carbonaceous, Silicate, Metallic, Icy/Kuiper), or clear an orbit (Remove Planet).
	• Add or remove satellites on the fly (+ Add Moon across all 21 moon classes, - Remove Last Moon, Remove Moon).
• Unified 3D Tactical Orrery & Satellite Sub-Orrery Controls:
	• Standardized both 3D viewports with identical camera toolbars: Zoom + / -, Tilt + / -, Rotate + / -, Reset View, Labels: ON/OFF, and Animate: ON/OFF.
• Astrophysics & Orbital Realism Upgrades:
	• Blackbody Stellar Colors: Class G (#ffffff) and Class F (#f2f7ff) stars render in true unfiltered space-white rather than atmospheric yellow.
	• Albedo-Accurate Ring Systems: Bright multi-band water-ice rings on Saturnian giants vs. whisper-faint silicate dust rings on Jovian/ice giants.
	• 3D Moon Inclinations & Retrograde Mechanics: Inner regular moons (M1–M4) orbit in a flat coplanar equatorial disk while outer irregular captured moons (M5+) follow steeply inclined 3D orbits with retrograde motion; added data-driven retrograde orbital detection for retrograde comets and captured rogue worlds.
• Field Manual Codebase Encyclopedia & Diagnostic Suite:
	• Added a live searchable feature/class/control encyclopedia inside the Field Manual, plus the Audit & Dry-Run 4-category codebase scanner and zero-mutation stress test.

- **Included Sol System Sample (`Sol_System_Dec2026AD-v2.json`):** Load via **Load JSON** to explore a complete 82-column Solar System survey featuring space-white G2V Sol, albedo-accurate planetary rings, 3D multi-moon systems, and retrograde 1P/Halley.


Credits

• UI inspiration for 3D camera controls and floating target callout pills credited to David Lee's Star Trek Adventures 2E LCARS VTT.

What's New in v6.2

Included a Print button feature the prints a single orbit on a sheet.  Also fixed save and load json buttons

What's New in v6.1

1. Physics-Driven Multi-Class Weather & Dynamic Daily Temperature Engine

• Live [°C / °F] Daily Temperature Fluctuations: Every atmospheric world calculates real-time daily surface temperatures driven by its mean temperature, axial tilt, and seasonal cycle, including unseasonable winter thaws (50s °F cold rain and snowmelt) and spring/fall cold snaps.
• Class-Tailored Weather Systems: Replaced generic forecasts with dedicated weather engines across Class M (Terrestrial), Class O (Pelagic Hyper-Canes), Class H (Planetary Haboobs & Flash Floods), Class L (Katabatic Tundra Blizzards), Class K (CO2 Dust Storms), Class P/C (Cryo-Geysers), Class N/Y (Sulfuric Acid Gales), Class A/B/E (Pyroclastic Ash), and Class J/I/S/T (Ammonia/Methane Jetstreams).
• Telemetry-Gated Geological Alerts: Sea quakes and tsunamis only trigger on worlds with oceans (≥ 20% hydrosphere), while volcanic surges, sand sinkholes, and glacial ice-quakes match each planet's actual physical profile.
• Direct Mission Calendar Controls: Enter any mission day (1–365) directly or step forward with +1d and +30d while preserving tidal-lock, eccentricity-season, and sunless rogue overrides.

2. Hill Sphere Physics (Column 82) & Deep Astrophysics Scaling

• Hill Sphere Radius & Stable Moon Envelope (Column 82): Added real-time Hill Sphere calculations (r_H in km, AU, and planetary radii) plus the Stable Prograde Moon Envelope (≤ 0.40 r_H) under Tab 1: Orbital & Physical (expanding the survey table to All 82 Columns).
• Realistic Close-In Moon Retention: Automatically enforces gravitational moon-stripping limits for tight inner-zone orbits whose compressed Hill Spheres cannot retain natural satellites over geological timescales.
• Host-Star Mass & Age Coupling: Hill Sphere radii, stable moon envelopes, and planetary system ages scale directly to the active star's spectral class and mass (Class O young giants through ancient Class M red dwarfs).
• Elliptical 3D Orrery Orbits & Sunless Rogue Moons: High-eccentricity worlds in binary and trinary systems render true elliptical orbital rings on the 3D Tactical Orrery, and natural satellites orbiting Class R sunless rogue worlds maintain perpetual interstellar night and zero solar eclipses.
• Updated In-App Field Manual: Added Section 13 explaining Hill Sphere physics, stable moon boundaries, and close-in tidal stripping for GMs and players.

3. Exotic Biospheres & First-Contact Xeno-Biology Hooks

• Accurate Sapient vs. Non-Sapient Filtering: Non-sapient extremophiles (Silicoid / Living Crystal Colonies, Chemosynthetic Microbes, Gasbag Floaters) no longer trigger false pre-warp humanoid settlements on airless or hostile worlds.
• Dedicated Discovery Hooks: Hostile worlds harboring unexpected non-sapient life generate bespoke first-contact xeno-biology survey hooks, while rare sapient crystalline or cloud entities retain authentic indigenous habitats.

4. Sector Persistence, Custom Briefing Overrides & Multi-Star Exports

• Custom Briefing Contacts & Anomalies: Type custom derelicts or spatial anomalies directly inside any planet's LCARS Briefing modal to spawn live cyan (SOS) or violet (ANOMALY) tactical rings on the 3D Orrery.
• Persistent Sector Factions & Derelict Filtering: Sector-wide faction assignments save and reload cleanly inside Quadrant JSON archives, and the Derelicts & Beacons Sector Map filter highlights active salvage targets.
• Full 82-Column Tab 4 & Multi-Star CSV Export: Restored all final tactical columns in 4. Civilization, Cargo & Tactical and upgraded Export CSV to include all companion stars in multi-star systems.
Free, standalone offline HTML/JavaScript astronomy, star system, and spatial phenomenon generators built for tabletop sci-fi role-playing games—including *Star Trek (FASA)*, *Traveller*, *Star Frontiers*, *Space Opera*, *Robotech*, *Cosmic Superheroes*, and custom homebrew settings.

## Included Files
1. **`LCARS_Star_System_Generator_v6.0.html`** — Procedural star system generator with realistic astrophysics, habitable zone telemetry, multi-star orbits, interactive 3D Tactical Orrery, 3D/2D Hex Sector Mapper, and live multi-ruleset translation.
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
