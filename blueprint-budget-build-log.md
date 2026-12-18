# BuildScope — Build Log (MVP)

**Working name:** BuildScope (placeholder — rename before selling; check trademark/domain first)
**File:** `blueprint-budget-app.html` — one self-contained HTML file, 75,386 bytes (~74 KB), zero external references (no CDN, no fonts, no images, no network calls). Open it in any browser, including from a phone or straight off a USB stick.
**Built:** Dec 17, 2026 session, as a sellable-product MVP demo for a future paywall.

> One-liner for build-in-public: "Built a blueprint-to-budget tool for contractors: drop in a plan, measure it, get a line-by-line material takeoff and budget, a 3D preview, and a permit checklist — all in one HTML file, no server."

---

## What shipped

### 1. Blueprint upload + measure
- Drag-and-drop or file picker for PNG/JPG (WebP also accepted by the picker).
- Canvas viewer: zoom buttons, mouse-wheel zoom (zooms toward cursor), drag to pan, Fit button.
- Three modes: **Pan / Set scale / Measure**.
  - Set scale: click both ends of a known dimension, type its real length in feet, hit Apply → computes ft-per-pixel.
  - Measure: click pairs of points; each measurement is drawn on the plan, labeled in ft + ft/in, and listed below. Clear button wipes measurements (keeps scale).
  - Measuring before calibrating reports pixels and says so — no fake precision.
- **PDF:** accepted, with an honest in-app note: PDF rendering is roadmap (no external libraries in this build), export/screenshot the sheet as PNG/JPG for now. Nothing silently fails.

### 2. Project inputs
Building type (house / pole barn-shop / garage / addition), length × width, wall height, stories, foundation (slab / crawlspace / basement / footings+stem wall), slab thickness, framing (stick / pole / steel), roof type (gable / hip / shed-mono / flat-ish) + pitch (rise/12), siding (steel / vinyl / fiber cement / wood), interior finish (shell / basic / mid / high), state + county, labor mode (DIY / hire GC / self-perform concrete + hire rest), window / exterior-door / overhead-door counts, contingency %, low-high range ±%.

### 3. Material takeoff + budget (live recalculation)
Every input and every unit price recalculates instantly. Line items, each with quantity, unit, effective unit price, line total, and a plain-English detail note showing the geometry behind it:

- **Site & concrete:** excavation (cu yd, by foundation type), gravel base (tons, 6 in compacted), footing concrete, foundation-wall concrete (when applicable), floor-slab concrete with 7% waste, rebar (lin ft + approx. tons).
- **Structure & envelope:** framing lumber (board ft; steel framing as $/sq ft package), trusses (count by spacing, priced scaled to span), roofing (squares incl. pitch factor, overhang, 10% waste), siding (sq ft net of openings, incl. gable triangles), windows, exterior doors, overhead doors, insulation.
- **Interior & systems allowances:** drywall (sheets), flooring, electrical / plumbing / HVAC per-sq-ft allowances by finish level, kitchen-bath-trim allowance.
- **Fees & equipment:** permits flat, equipment rental/delivery flat.
- **Labor by mode:** DIY = $0 with a rough own-hours estimate; hire GC = editable % of direct costs (default 45%); self-perform concrete = concrete-group labor $0 (own time, called out as real cost), rest hired at editable % of non-concrete direct (default 30%).
- **Contingency %**, **total**, **low/high range (±%)**, **$/sq ft**, summary stat cards.
- **Editable unit-price panel** (23 prices). Defaults are labeled estimates — rough Midwest small-town planning numbers circa 2026 (concrete $165/cu yd delivered, gravel $18/ton delivered, rebar $0.95/lin ft, lumber $0.95/board ft, truss $285 at 32 ft reference span, roofing $285/square, etc.). The UI tells the user to localize them; finish level and siding type apply visible multipliers and the table shows the effective price actually used.
- **Export:** print stylesheet (clean estimate + summary + checklist, controls hidden — doubles as save-as-PDF) and copy-summary-to-clipboard (full line-by-line text, with fallback for older browsers).

### 4. Regulations checklist
Generated from building type + state/county: building permit, zoning/setbacks, frost depth, energy code, 811 locates, driveway/culvert, stormwater, plus conditional items (septic/well + egress/alarms for houses/additions, use classification for pole barns/garages, basement specifics, inspection sequence footing→foundation→framing→rough-in→insulation→final, licensed trades, final/occupancy). Checkboxes with strike-through. Minnesota gets the ~42–60 in frost-depth note; other northern states ~36–60 in, southern states a shallower/wind-flood note. Big red disclaimer: general guidance only, not legal advice, verify with the local building official. **No invented code citations anywhere.**

### 5. 3D preview (hand-written renderer, no Three.js)
- Custom canvas massing renderer: builds boxes/prisms for foundation, walls, gable triangles, and gable/hip/shed/flat roofs; painter's-algorithm depth sort; simple diffuse shading by face normal; ground plane with 10 ft grid.
- Drag to rotate (yaw free, pitch clamped), auto-rotate toggle, layer toggles (foundation / walls / roof / openings), dimension labels (length, width, overall height), material colors (concrete-gray foundation, siding-color walls, dark roof), openings as dark insets (overhead doors, entry doors, window rows front + side).
- Rebuilds live from inputs; `requestAnimationFrame` loop; `devicePixelRatio`-aware so it stays crisp on phones/retina; touch drag works via pointer events.

### 6. Paywall-ready structure (demo)
- Free vs Pro matrix table. Free: estimate + takeoff, 3D, blueprint measure, checklist, single-project autosave. Pro (badged, locked): full takeoff CSV export, multi-project saved projects, regulation-pack PDF, blueprint AI takeoff.
- Clicking any Pro item opens an upgrade modal: **$19/mo or $149/yr, labeled demo pricing, no real payment.** "Upgrade (demo)" just toasts that checkout would go there.

### 7. Samples + autosave
- **40×60 pole barn/shop** (14 ft walls, 5 in slab, steel, 2 overhead doors, self-perform concrete) loads by default on first open — page is never empty.
- **3-bed house 32×48** (1 story + basement, stick, mid finish, hire GC) one tap away.
- Current project + prices autosave to `localStorage` (single project, free tier); multi-project saves are the Pro upsell. A toast says when an autosave was restored.

**Sample totals at default prices (demo numbers, not market claims):**
- Pole barn: **$84,692** (range $74,529–$94,855, ~$35/sq ft, 58.2 cu yd concrete)
- House: **$188,235** (range ~$165,600–$210,800, ~$123/sq ft, 67.7 cu yd concrete)

---

## Key decisions and why

1. **Single file, zero dependencies.** No CDN means it works offline, loads instantly, can be emailed/texted, and can't break when a library changes. The cost: PDF rendering and AI takeoff wait for a real backend/library decision instead of being faked.
2. **Real geometry, shown work.** Every line carries its formula inputs in the detail column (perimeter, pitch factor, waste %, openings deducted). Contractors trust numbers they can audit; a black-box $/sq ft wouldn't sell to this audience.
3. **Brandon's footing rule is baked in:** footing width = wall thickness + 2 ft (1 ft wider each side than the wall), 12 in thick. It's stated in the UI and in each footing line.
4. **Allowances are labeled allowances.** Electrical/plumbing/HVAC/kitchen are per-sq-ft planning figures by finish level, not sub bids — the copy says so. Same for every default unit price ("est. — localize").
5. **Labor is honest in all three modes.** DIY shows hours, self-perform concrete calls out that own crew time is real cost even when it isn't cash. No treating the remainder as profit.
6. **Checklist without fake law.** Guidance + "verify locally," no section numbers invented. This is the legally safe and actually-useful version.
7. **Hand-rolled 3D instead of Three.js.** Massing only needs boxes and prisms; ~200 lines of canvas beats a 600 KB dependency and keeps the single-file promise. It's a preview, labeled "not structural drawings."
8. **Paywall is structure, not a charge.** The matrix/modal prove the product shape for demos and build-in-public posts without pretending payments exist.

## Geometry conventions (so the numbers can be checked)
- Footings: perimeter × (wall thickness + 2 ft) × 1 ft ÷ 27. Wall thickness 6 in for slab edge, 8 in otherwise. Corner overlap ignored (small, conservative).
- Slab: L×W×thickness ÷ 27, +7% waste. Foundation walls: perimeter × height (8 ft basement / 3 ft crawl/stem) × 8 in ÷ 27.
- Gravel: 6 in under slab, ~1.4 tons/cu yd compacted.
- Rebar: slab grid 2 ft o.c. both ways + 2 footing runs + foundation-wall allowance; #4 bar at 0.668 lb/ft for the tonnage note.
- Roofing: (L+2)×(W+2) plan (1 ft overhang) × pitch factor √(1+(pitch/12)²) (hip ×1.05, flat 1.02) ÷ 100 × 1.10 waste.
- Siding: perimeter×wall height×stories + gable triangles − openings (15 sf/window, 21 sf/ext door, 100 sf/overhead door).
- Trusses: every 2 ft (stick) / 4 ft (pole) / 20 ft frames (steel) along length, +1 end truss; unit price scaled from a 32 ft reference span.
- Excavation: basement (L+4)×(W+4)×8 ft; crawlspace 2.5 ft deep over footprint; stem-wall trench perimeter×2.5 ft×4 ft; slab 9 in over footprint+2 ft.

## Hand-checks (verified against the app's own math in Node)

1. **Slab concrete, 40×60×4 in, 7% waste**
   40 × 60 × (4/12) = 800 cu ft ÷ 27 = 29.63 cu yd; × 1.07 = **31.70 cu yd**. App: 31.7037 ✓
2. **Footing concrete, Brandon's 1-ft-each-way rule (40×60 pole barn, slab)**
   Perimeter = 2×(40+60) = 200 ft. Wall 6 in → footing width = 0.5 + 2 = 2.5 ft, 1 ft thick.
   200 × 2.5 × 1 = 500 cu ft ÷ 27 = **18.52 cu yd**. App: 18.5185 ✓
   (House check: 32×48 basement, perimeter 160 ft, 8 in wall → footing 2.67 ft wide → 160 × 2.67 ÷ 27 = 15.80 cu yd. App: 15.80 ✓)
3. **Roofing squares, 40×60, 4/12 pitch, 10% waste**
   Plan with overhang: 62 × 42 = 2,604 sq ft. Pitch factor √(1+(4/12)²) = √1.111 = 1.054.
   2,604 × 1.054 = 2,745 sq ft ÷ 100 = 27.45 squares; × 1.10 = **30.19 squares**. App: 30.1934 ✓

## Verification performed
- Extracted the inline JS and ran `node --check` — **passes**.
- Ran the takeoff engine headlessly in Node for both samples + the 3 hand-checks above — all match hand arithmetic; DIY labor = $0, GC labor = 45% of direct as configured.
- Grepped the file for external references: **0** `http(s)://`, **0** `<link>`, **0** `href=`, **0** `@import`, **0** `fetch(`. The only `.src` assignment is the blueprint image from a local `FileReader` data URL.
- Checked every element ID referenced in JS exists in the HTML; no duplicate IDs; tag balance clean.
- File size: **75,386 bytes**.
- Not done: no live-browser visual pass was available in the build environment — open it once on desktop + phone and eyeball the 3D/blueprint canvases before posting screenshots.

## What's stubbed / roadmap
| Item | Status | Next step |
|---|---|---|
| PDF blueprint rendering | Accepted + honest note, not rendered | Bundle a PDF renderer or server-side first-page render; keep image path as fallback |
| Blueprint AI takeoff | Pro badge + modal only | Vision model reads dimensions/openings → pre-fill inputs; needs backend + per-use cost math |
| Payments | Demo modal, $19/mo placeholder | Stripe Checkout + license check; decide free-tier limits before charging |
| Accounts / saved projects | Single autosave free; multi-project locked | Auth + database; project list, duplicate, compare |
| CSV export | Pro-locked button | Trivial once paywall is real (data already structured) |
| Regulation pack PDF | Pro-locked button | Print stylesheet already exists; package checklist + permit worksheet |
| Regional pricing | Editable defaults only | Supplier/local price presets by ZIP; user-saved price books |
| Structural accuracy | Massing + planning quantities | Engineer-reviewed tables before any "build from this" claim — keep the planning-estimate label until then |

## Suggested pricing tiers (to test, not validated)
- **Free:** estimator, 3D, blueprint measure, checklist, 1 autosaved project — the demo/share engine.
- **Pro $19/mo or $149/yr** (demo price in app): CSV export, unlimited saved projects, regulation pack, price books. Priced under one hour of crew time per month — easy yes if it saves one bad bid.
- **Team/Crew $49/mo** (future): shared projects, multiple seats, branded estimate PDFs with the contractor's logo.
- Validate before building payments: post the demo, count upgrade-modal clicks / waitlist emails. If nobody clicks Pro, the feature split is wrong, not the price.

## How to demo it (60 seconds)
1. Open the file — pole barn sample is already priced ($84.7k) with 3D spinning on drag.
2. Tap **3-bed house** sample → budget, 3D, and checklist all rebuild (~$188k, basement concrete, septic/egress items appear).
3. Change wall height or pitch → watch roofing squares, siding, and total move live.
4. Open **Unit prices**, bump concrete to your local yard price → whole bid updates.
5. Drop in a blueprint photo → Set scale on a known wall → measure anything.
6. Hit **Print estimate** for the clean sheet; hit a **Pro** button to show the paywall shape.

## Build-in-public post angles
- "I pour concrete for a living. I built the estimating tool I wished existed — footings figured the way we actually dig them: 1 ft wider each side than the wall."
- Screenshot the 3D + takeoff side by side; ask contractors what line item is missing.
- Post the hand-checks. Showing your math is the credibility play in this niche.
- Ask the pricing question publicly: "$19/mo for CSV + saved projects — too much, too little, wrong features?"
