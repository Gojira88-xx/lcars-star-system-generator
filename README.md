
LCARS ASTROMETRICS & SECTOR SURVEY GENERATOR (v5.4)

Standalone Tabletop RPG Star System, Sector & Campaign Telemetry Suite

1. OVERVIEW & ZERO-INSTALL LAUNCH

LCARS Astrometrics & Sector Survey Generator (LCARS_Star_System_Generator_v5_4.html) is a self-contained, single-file offline application built for sci-fi tabletop Game Masters and players.
• No Internet or Server Required: Double-click LCARS_Star_System_Generator_v5_4.html to open it directly in Firefox, Chrome, or Edge. Everything runs locally in your browser.
• Persistent Campaign Saves: Because browsers isolate local files for security, use Save JSON (for a single star system) and Save Sector (for your multi-sector map, assigned borders, trade lanes, and Captain's Log) to save your campaign directly to your computer.
• Companion Reference: Open LCARS_Phenomenon_Hazard_Catalogue_v1_0.html alongside the generator for an indexed field guide to all 100 Stellar Phenomena and 72 Orbital Spatial Hazards.

2. SUPPORTED UNIVERSES & IN-PLACE TRANSLATION

Select your active ruleset from the SETTING menu in the top control bar:
1. Star Trek / FASA (United Federation of Planets, Klingon, Romulan, Gorn, Tholian)
2. Hard Sci-Fi / Traveller (Third Imperium, Solomani, Zhodani, Aslan)
3. Space Opera / Empire (Galactic Core Empire, Hutt/Pyke Cartels, Outer Rim Alliance)
4. Cosmic Superheroes (Shi'ar, Kree, Skrull, Spartax)
5. TSR Star Frontiers (United Planetary Federation / UPF, Sathar, Star Law)
6. Palladium / Robotech / Macross (UEG / RDF, Tirolian Masters, Zentraedi, Invid)
7. Custom / Homebrew Sandbox (Enter your own comma-separated Factions and Species)
In-Place Translation & The "Mirror Universe" Bridge:
Changing SETTING does not erase your current star system. Physical astrophysics (star class, orbital distances, planet sizes, gravity, moons, and mission day) stay locked in place while factions, dominant species, strategic resources, directives, and derelict contacts translate live into the new universe. GMs can use this to merge multiple sci-fi settings into one sandbox—or simulate a sudden Mirror Universe / dimensional rift crossover around the exact planet your players are orbiting.

3. THE 5-MINUTE GM WORKFLOW


A. System Generation & Phenomenon Overrides

• Click Generate System to roll a complete 80-column planetary survey, including multi-star companions (Star A–D), moons, atmospheric composition, biosphere age, FASA resource profiles, and Traveller UWP hex strings.
• Use PHENOMENON OVERRIDE in the top bar to leave anomalies to natural rolls (Auto) or force any of the 100 Stellar Phenomena—from non-suppression nebulae (Suppress: 0) to system-killer singularities and magnetars (Suppress: 1).

B. 3D Tactical Orrery (Orbital Map) & Planetary Briefings

• Click Orbital Map to open the interactive 3D planetary display. Click and drag to tilt the ecliptic camera.
• Click any planet on the map (or click Briefing on any table row) to open its 80-Point Telemetry Dossier. Inside the Briefing Modal, you can:
	• Click Set Ship Orbit Here to place a gold [SHIP IN ORBIT] beacon around the party's current world.
	• Edit DOMINANT SPECIES / RACE, PLANETARY FACTION / ALLEGIANCE (for multi-faction worlds or secret [FACTION CAPITAL] designations), CUSTOM DERELICT, CUSTOM ORBITAL ANOMALY, and FASA / QUARANTINE STATUS.
	• Record unlimited GM CAMPAIGN NOTES or click Copy VTT / Discord Handout for instant Markdown player handouts.

C. Blank-Slate 3D / 2D Hex Sector Map & Navigation Computer

• Click Sector Map to explore or build out neighboring sectors using standard astrometric coordinates:
	• North = +Y (Up) | South = -Y (Down) | East = +X (Right) | West = -X (Left) | Coreward = +Z | Rimward = -Z
• Blank-Slate Borders: Every sector starts as Unclaimed / Independent Frontier with no hardcoded faction capitals. Assign factions sector-by-sector from the Sector Map dropdown (or custom faction box) to trace any irregular empire shape—keeping unknown capitals secret until discovered.
• Fog of War (Sensors: VEILED): Toggle Sensors: ONLINE to Sensors: VEILED in the top bar before sharing your screen with players to mask unvisited star systems behind [SENSOR VEIL // UNCHARTED].
• FTL Navigation Computer: Choose your SHIP / HULL, click any destination star, and click Engage & Advance Clock to calculate light-year distance, transit time, fuel burn, and append a timestamped entry to the Captain's Log.

4. DESIGN NOTES & GM FAQ

• Why do both FASA Planetary Profiles and Traveller UWP codes appear in every setting?
Every world generates both formats side-by-side so GMs never lose data when translating a system across universes. In a Star Trek / FASA game, the UWP string also serves as an alternate non-Federation / free-trader registry code (Orion syndicates, Klingon scouts, or Triangle border charts).
• Why does Habitable (Class M/L/O) only highlight Classes M, L, and O?
Classes M (Earth-like), L (Marginal), and O (Pelagic/Ocean) possess naturally breathable atmospheres where crews can operate without environmental suits. Ice worlds (Class P, like Hoth), desert worlds (Class H), and barren worlds (Class K) still generate domed colonies and subterranean bases, but require thermal or pressure gear outdoors.
• Why does marking one planet Quarantine (Quar) put a red ring on the Sector Map, while changing a planet's faction does not change the whole sector?
A single quarantined or forbidden world makes the entire star system a navigation hazard for incoming starships, so Quar status syncs upward to warn the sector map. By contrast, a single star system can host rival factions on neighboring planets, so planetary faction edits stay localized to that world unless you assign a faction to the entire sector.
• What do the central icons on the 3D Orbital Map mean?
	• Glowing Star (Class O–M): Standard main-sequence or giant host star.
	• Black Event Horizon + Amber Halo: Black Hole, Quantum Singularity, or Collapsar (Suppress: 1).
	• Translucent Violet-Cyan Vortex + Dashed Ring: Non-star spatial phenomenon (Chronitron Rift, Magnetar, Spatial Rift).
	• Stationary Slate-Gray World (No Sun): Drifting Rogue Planet (Class R — Sunless).
Built for Game Masters who want rich astrometric telemetry without sacrificing tabletop speed.
================================================================================
LEGAL, TRADEMARK & FAN-PROJECT DISCLAIMER
================================================================================
1. NON-COMMERCIAL FAN UTILITY:
This software ("LCARS Astrometrics & Sector Survey Generator" and its companion
"Phenomenon & Hazard Reference Catalogue") is an independent, non-commercial,
fan-made tabletop RPG utility created solely for personal entertainment and
gaming use. It is distributed completely free of charge and may not be sold,
monetized, or bundled into commercial products.

2. NO AFFILIATION OR ENDORSEMENT:
This project is not affiliated with, endorsed by, sponsored by, or officially
connected to Paramount Global / CBS Studios Inc., FASA Corporation, Far Future
Enterprises / Mongoose Publishing, Wizards of the Coast / TSR, Harmony Gold USA /
Big West, Marvel Entertainment, or any of their subsidiaries or licensors.

3. TRADEMARKS & INTELLECTUAL PROPERTY:
"Star Trek," "LCARS," and related faction, vessel, and planetary terms are
registered trademarks of Paramount Global / CBS Studios Inc. "Traveller" and
"UWP" are trademarks of Far Future Enterprises. "Star Frontiers" is a trademark
of Wizards of the Coast LLC. "Robotech" and "Macross" are trademarks of Harmony
Gold USA, Inc. and Big West Co., Ltd. All third-party trademarks, universe names,
and terminology referenced in the preset tables belong strictly to their
respective owners and are used here solely for descriptive, nominative compatibility
with existing tabletop roleplaying game systems.

4. ORIGINAL CODE & AS-IS WARRANTY:
All underlying HTML, CSS, and JavaScript generator code is original work provided
"AS IS" without warranty of any kind. If any rights holder objects to any
terminology or design element contained herein, please contact the author and
the material will be promptly modified or removed.
================================================================================

