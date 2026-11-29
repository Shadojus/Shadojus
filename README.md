<div align="center">

<img src="./assets/hero-terminal.svg" width="100%" alt="Shadojus Terminal Banner" />

<br/>

<a href="https://shadojus.com"><img src="https://img.shields.io/badge/PORTAL-shadojus.com-00F0FF?style=for-the-badge&labelColor=0B1018" alt="shadojus.com"/></a>
<img src="https://img.shields.io/badge/PARADIGM-MORPHOLOGICAL_SYSTEMS-10B981?style=for-the-badge&labelColor=0B1018" alt="Morphological Systems"/>
<a href="https://shadojus.com/open"><img src="https://img.shields.io/badge/OPEN_TELEMETRY-12_LIVE_INTERFACES-F59E0B?style=for-the-badge&labelColor=0B1018" alt="12 Zero-Dependency Open Telemetry Interfaces on shadojus.com/open"/></a>

</div>

<br/>

<table>
<tr>
<td width="50%" valign="top">

### `0x01 // THE_PREMISE`

Books freeze thought into dead ink.<br/>
Linear lectures trap curiosity inside a timeline.

I engineer **living mediums** — shape-shifting graph topologies that reorganize themselves around the observer's question, tactile worlds of refracted light &amp; sound where complex laws are *experienced* before they are named, and sovereign open-data instruments built to outlive the noise of the current cycle.

</td>
<td width="50%" valign="top">

### `0x02 // KERNEL_AXIOMS`

- `▸` **Zero-Lecture Design** — *If an idea needs a manual, the medium failed.*
- `▸` **Form Follows Question** — *One underlying truth, N morphological lenses.*
- `▸` **Zero-Dependency Core** — *Native SQLite, pure protocols, zero supply-chain rot.*
- `▸` **Cryptographic Continuity** — *Hash-pinned provenance. Leave instruments, not footnotes.*

</td>
</tr>
</table>

<div align="center">

<img src="./assets/signal-topology.svg" width="100%" alt="Signal Compilation Pipeline" />

</div>

<br/>

### `0x03 // OPEN_WORLD_INTERFACES` <sub>`12 ZERO-DEPENDENCY PUBLIC TELEMETRY INSTRUMENTS`</sub>

<div align="center">
<img src="./assets/telemetry-bus.svg" width="100%" alt="Open World Telemetry Bus" />
</div>

Every public interface below ships with **zero runtime dependencies** (`"dependencies": {}` — no `npm install` required: `git clone` and execute directly on `node` or `python`) across **6 surfaces**: `Node ESM / TypeScript SDK`, self-hosted `OpenAPI 3.1 REST Server`, `Terminal CLI`, `MCP Server (--mcp)` for AI agents, `Python Stdlib Client`, and a self-contained **Dark-Instrument Live Explorer** hosted as an open-source suite at [**`shadojus.com/open`**](https://shadojus.com/open):

| Instrument | Scope &amp; Primary Signals | Direct Zero-Install Probe (`git clone` &amp; run) | Live Explorer |
| :--- | :--- | :--- | :---: |
| **[`open-weather-stations`](https://github.com/Shadojus/open-weather-stations)** | `8,816` physical surface &amp; aviation stations across `238` countries (`NOAA METAR`, `DWD`, `GeoSphere`, `MET Norway`, `WMO/ECMWF`) — exact coords &amp; live telemetry. | `node src/cli.mjs near 48.14,11.58 --live` | [**`[RADAR ↗]`**](https://open-weather-stations.shadojus.com) |
| **[`open-world-cams`](https://github.com/Shadojus/open-world-cams)** | `8,127` official public cameras across `63` countries &amp; all `7` continents — highway passes, ocean buoys, volcanoes &amp; observatories with viewing cones (`azimuth°`). | `node src/cli.mjs near 60.17,24.94` | [**`[RADAR ↗]`**](https://open-world-cams.shadojus.com) |
| **[`open-postcodes`](https://github.com/Shadojus/open-postcodes)** | Worldwide postal resolution across all `252` ISO countries &amp; territories (`52` no-postcode territories explicitly modeled, `4.85M` SQLite + `18.4k` world catalog). | `node src/cli.mjs lookup "SW1A 1AA" --country GB` | [**`[ATLAS ↗]`**](https://open-postcodes.shadojus.com) |
| **[`open-earth-pulse`](https://github.com/Shadojus/open-earth-pulse)** | Global 7-day earthquakes, `1,600` Smithsonian GVP volcanoes, UN/EU `GDACS` disaster alerts &amp; `NASA EONET` wildfires/cyclones + Gutenberg-Richter energy. | `node src/cli.mjs feed --min-mag 4.5 --live` | [**`[PULSE ↗]`**](https://open-earth-pulse.shadojus.com) |
| **[`open-env-sensors`](https://github.com/Shadojus/open-env-sensors)** | Planetary air quality (`PM2.5`/`NO2`/`O3`/`UV`/EU &amp; US AQI via `Copernicus CAMS` + `Sensor.Community`), `GloFAS` global rivers &amp; gamma radiation (`BfS`/`Safecast`). | `node src/cli.mjs near 50.94,6.96 --live` | [**`[RADAR ↗]`**](https://open-env-sensors.shadojus.com) |
| **[`open-elevation-terrain`](https://github.com/Shadojus/open-elevation-terrain)** | Global DEM elevation (`m`), `793` world peaks/landmarks in `234` countries, Horn 3×3 slope &amp; curvature-aware line-of-sight with a pure-zlib PNG Terrarium codec. | `node src/cli.mjs elevation 47.421,10.985 --live` | [**`[TERRAIN ↗]`**](https://open-elevation-terrain.shadojus.com) |
| **[`open-sky-telemetry`](https://github.com/Shadojus/open-sky-telemetry)** | `532` orbital satellites across `6` `CelesTrak` groups, `NOAA SWPC` solar wind + Borealis &amp; Australis aurora ovals, and deterministic sun/moon/twilight ephemeris. | `node src/cli.mjs ephemeris 48.14,11.58` | [**`[ORBIT ↗]`**](https://open-sky-telemetry.shadojus.com) |
| **[`open-energy-grid`](https://github.com/Shadojus/open-energy-grid)** | Live power mix, day-ahead spot prices (`€/MWh`) &amp; optimal EV windows across `53` European zones &amp; UK, plus national generation mix &amp; `CO2` intensity in `214` countries. | `node src/cli.mjs optimal-window DE --hours 3` | [**`[GRID ↗]`**](https://open-energy-grid.shadojus.com) |
| **[`open-transit-radar`](https://github.com/Shadojus/open-transit-radar)** | `2,844` active GTFS feeds (`997` GTFS-RT) in `82` countries, `2,139` global rail hubs &amp; `6` live departure networks (`DB/EU HAFAS`, `SBB`, `Entur`, `iRail`, `TfL`, `Amtrak/VIA`). | `node src/cli.mjs near 47.378,8.540` | [**`[BOARD ↗]`**](https://open-transit-radar.shadojus.com) |
| **[`open-air-sea`](https://github.com/Shadojus/open-air-sea)** | Global ADS-B airspace around `6,169` airports in `237` countries, `1,357` `NOAA NDBC` wave &amp; `DART` tsunami buoys, `Copernicus Marine` global waves &amp; 48h sea-level curves. | `node src/cli.mjs aircraft 50.04,8.56 --live` | [**`[RADAR ↗]`**](https://open-air-sea.shadojus.com) |
| **[`open-holidays-calendar`](https://github.com/Shadojus/open-holidays-calendar)** | Deterministic statutory holidays across `243` countries &amp; territories (`100%` of sovereign states) &amp; `402` subdivisions (`Gauss`/`Hijri`/`Hebrew`/`Lunar`), `36` school-break states &amp; workdays. | `node src/cli.mjs holidays DE 2026 --sub DE-BY` | [**`[MATRIX ↗]`**](https://open-holidays-calendar.shadojus.com) |
| **[`open-fx-macro`](https://github.com/Shadojus/open-fx-macro)** | `167` ISO-4217 world currencies (`ECB` 90-day + `Open ER` live + `US Treasury FiscalData` multi-quarter rates) &amp; `241` `World Bank` CPI purchasing-power series (`1995–2025`). | `node src/cli.mjs convert 100 USD EUR --live` | [**`[TERMINAL ↗]`**](https://open-fx-macro.shadojus.com) |

<br/>

### `0x04 // CORE_RESEARCH_SECTORS`

<details>
<summary><b><code>[▸] SECTOR_A :: MORPHOLOGICAL_WEBS &amp; LIVING_CARTOGRAPHY</code></b> <sub><code>// click to decrypt</code></sub></summary>
<br/>
<blockquote>
Replacing static document trees with <b>adaptive knowledge topologies</b> and spatial multi-tenant atlases. Information shouldn't sit in dead folders — it should project itself as a map, a timeline, a comparative matrix, or a relational graph depending on who is asking.
<br/><br/>
<code>TypeScript</code> · <code>Astro</code> · <code>Graph Topologies</code> · <code>Prisma</code> · <code>PostgreSQL</code> · <code>Spatial SQLite</code>
</blockquote>
</details>

<details>
<summary><b><code>[▸] SECTOR_B :: REFRACTIVE_ENGINES &amp; BARE-METAL_ACOUSTICS</code></b> <sub><code>// click to decrypt</code></sub></summary>
<br/>
<blockquote>
Interactive worlds forged from light, glass, and rhythm — alongside lock-free native mobile audio synthesis. Systems where mastery emerges through play, feedback, and physical resonance rather than instruction.
<br/><br/>
<code>Godot 4</code> · <code>Custom Shaders</code> · <code>WebGL</code> · <code>Kotlin</code> · <code>C++20</code> · <code>Android AAudio</code>
</blockquote>
</details>

<details>
<summary><b><code>[▸] SECTOR_C :: DETERMINISTIC_OPS &amp; HASH-PINNED_AUTONOMY</code></b> <sub><code>// click to decrypt</code></sub></summary>
<br/>
<blockquote>
Multi-agent engineering orchestration guarded by cryptographic SHA-256 task pinning, automated visual-regression sentinels, and sovereign local-first hardware nodes. Fast iteration without silent drift.
<br/><br/>
<code>Python</code> · <code>Node.js v24</code> · <code>PowerShell 7</code> · <code>Linux Edge Nodes</code> · <code>Visual Audits</code> · <code>MCP Protocols</code>
</blockquote>
</details>

<br/>

### `0x05 // TOOLCHAIN_MATRIX`

| Layer | Instruments |
| :--- | :--- |
| **`SYSTEMS & NATIVE`** | `C++20` · `Kotlin` · `Python` · `Node.js (Zero-Dep ESM)` · `PowerShell 7` · `Android NDK / AAudio` · `Linux` |
| **`ENGINES & INTERFACES`** | `TypeScript` · `Astro` · `Godot 4` · `GLSL / Godot Shaders` · `WebGL` · `SVG / Canvas` · `MCP (JSON-RPC)` |
| **`DATA & INFRASTRUCTURE`** | `SQLite` · `PostgreSQL` · `Prisma` · `OpenAPI 3.1` · `Git Worktree Swarms` · `SHA-256 Pinned CI` |

<br/>

<div align="center">
  <sub><code>EOF // 0x534841444F4A5553 — "Don't leave them footnotes. Leave them instruments."</code></sub><br/>
  <sub><kbd>↗</kbd> <a href="https://shadojus.com"><b>shadojus.com</b></a> · <a href="https://shadojus.com/open"><b>shadojus.com/open</b></a></sub>
</div>
