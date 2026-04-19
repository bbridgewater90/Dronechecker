# DroneCheck — Design Brainstorm

## Response 1
<response>
<text>
**Design Movement:** Dark Tactical / Aviation HUD
**Core Principles:**
- Dark navy/charcoal base with electric cyan and amber accent colours — the palette of cockpit instruments
- Dense, data-rich layout inspired by aviation MFD (multi-function displays) — no wasted space
- Monospace + geometric sans typography to evoke instrument readouts
- Glowing status indicators and animated data pulses

**Color Philosophy:** Deep space-navy (#0B1120) background, electric cyan (#00D4FF) for safe/active states, amber (#F59E0B) for warnings, red (#EF4444) for restrictions. Feels authoritative and professional.

**Layout Paradigm:** Full-width map dominates the left 60%, with a right-panel "instrument cluster" showing weather gauges, KP index, and restriction status. No centred hero — immediately functional.

**Signature Elements:**
- Circular gauge dials for wind speed and KP index
- Scanline/grid overlay on map
- Blinking dot indicators for restriction zones

**Interaction Philosophy:** Everything responds instantly. Hover states glow. Clicking a zone shows a modal with precise restriction data.

**Animation:** Subtle pulse on live data points, gauge needle sweep on load, fade-in for data cards.

**Typography System:** `Space Grotesk` (headings) + `JetBrains Mono` (data values) — technical and precise.
</text>
<probability>0.08</probability>
</response>

## Response 2
<response>
<text>
**Design Movement:** Clean Scandinavian Utility / Weather-App Minimalism
**Core Principles:**
- Off-white background with slate-grey structure and single vivid accent
- Generous whitespace, clear typographic hierarchy
- Card-based layout with soft shadows — calm and trustworthy
- Iconography-led communication

**Color Philosophy:** Background #F8F9FA, cards white, primary accent #2563EB (sky blue), status colours: green/amber/red. Feels approachable and modern.

**Layout Paradigm:** Top search bar, then a responsive grid of weather cards and a restriction status panel below the map.

**Signature Elements:**
- Weather condition icons with animated states
- Progress bars for wind/visibility thresholds
- Colour-coded restriction badge

**Interaction Philosophy:** Simple, guided. One search, immediate results. Mobile-first.

**Animation:** Gentle card slide-in, weather icon transitions.

**Typography System:** `DM Sans` (UI) + `DM Mono` (data) — clean and readable.
</text>
<probability>0.06</probability>
</response>

## Response 3
<response>
<text>
**Design Movement:** Aerospace Instrument Panel — Dark with Amber/Teal accents
**Core Principles:**
- Very dark background (#0D1117) with warm amber (#F59E0B) and teal (#14B8A6) as dual accents
- Asymmetric split layout: interactive map left, instrument panel right
- Bold numerical readouts for all key metrics — pilots scan, not read
- Status system: green/amber/red with clear iconography

**Color Philosophy:** Dark cockpit feel. Amber = caution/data. Teal = safe/weather. Red = restricted. High contrast for outdoor readability.

**Layout Paradigm:** Persistent top nav with location search. Below: 60/40 split — map (with restriction overlays) left, scrollable data panel right. KP index gets its own prominent card with colour scale.

**Signature Elements:**
- Compass rose wind direction indicator
- KP index colour scale bar (0–9)
- Restriction zone severity badge with pulsing animation

**Interaction Philosophy:** Pilot-grade clarity. Every metric has a threshold indicator. Colour alone communicates go/no-go.

**Animation:** Gauge needle sweep on data load, pulsing restriction badges, smooth map marker drop.

**Typography System:** `Barlow Condensed` (headings/values) + `Inter` (body/labels) — compact and readable under pressure.
</text>
<probability>0.09</probability>
</response>

## Selected Design
**Response 3 — Aerospace Instrument Panel** is selected.

Dark cockpit aesthetic with amber/teal dual accents, asymmetric map+panel layout, bold numerical readouts, and a pilot-grade go/no-go colour system. This design is immediately functional, visually distinctive, and perfectly suited to the professional drone pilot use case.
