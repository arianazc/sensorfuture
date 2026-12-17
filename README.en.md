[繁體中文](README.md) | [English](README.en.md)

# SensorFuture — www.sensorfuture.hk

<p align="center">
  <img src="logo.png" alt="SensorFuture" width="420">
</p>

## Company Introduction

SensorFuture is a Hong Kong industrial AI company. Using historical calibration data together with a representative fully calibrated sample from each new batch, we use AI to predict calibration parameters for the remaining sensors — reducing the number of sensors that need full calibration, shortening mass-production lead time, and building a reusable sensor data platform. We start with pressure sensors and extend into six-axis force sensing and Physical AI.

Nature of business: sensors, embodied intelligence, artificial intelligence, computer technology, website programming, and science popularization education.

---

## Business Introduction

| id | Chapter | Slide |
|----|---------|-------|
| `hero` | Prologue · Vision | S1 |
| `problem` | 01 · Calibration is the production bottleneck | S3 |
| `workflow` | 02 · Today's five-step workflow | S4 |
| `solution` | 03 · AI calibration with QA as the gate | S5 |
| `product` | 04 · Engine, platform & deployment | S6 |
| `impact` | 05 · Impact & the data flywheel | S8–S9 |
| `enable` | Business model & market | S11–S13 |
| `contact` | Team & contact (with founder profiles) | S15 |

### Content Summary

**Prologue · Vision (S1)**
From calibration data to sensor intelligence — we use AI to cut the number of sensors that need full calibration.

**01 · Problem: calibration bottleneck (S3)**
Manufacturing can be fast, but calibration dominates lead time and equipment occupancy. Batch production takes 1–2 days, full calibration ~6 hours per cycle, temperature step ~5°C, and across trays it adds up to weeks. The gap is not a lack of automation — the automated program still performs large amounts of physical sampling. Machine occupancy is high, energy cost is high, and historical data is underused.

**02 · Today's five-step workflow (S4)**
Production → Tray loading (50–100 sensors per tray) → Full calibration (temperature × pressure sweep) → Curve fitting (calibration parameters) → QA acceptance (independent checks). Step 3 is the bottleneck: the batch cannot move forward until it is complete.

**03 · Solution: AI calibration, QA as the gate (S5)**
Historical calibration data plus a batch sample feed the calibration model, which outputs parameters and a confidence score. Passing sensors skip full calibration; failing ones fall back to the traditional full cycle. The goal is not to replace quality control but to reduce how many sensors require full calibration, with the factory's existing acceptance logic deciding what ships. R&D runs on two tracks: the primary track is AI calibration substitution; the optional secondary track optimises the traditional cycle — adaptive sampling, optimal test points, early stopping, and per-batch schedules.

**04 · Product: engine, platform & deployment (S6)**
AI calibration engine (batch / sensor-family learning, parameters + confidence), production data platform (ID, batch, curves, QA acceptance), and deployment integration with existing software and QA. The design principle is to work with the factory's existing equipment first — improving throughput without replacing the whole production line.

**05 · Impact & the data flywheel (S8–S9)**
Production data improves the model; the model lets more sensors skip full calibration; the line then produces more data. Illustrative batch of 10,000 sensors with a 500-sensor reference sample: −47.5% calibration workload at 50% QA pass, −85.5% at 90% QA pass (illustrative only; real pass rates must be measured in production). Sensor manufacturing is turning into a data problem — AI can create value here long before we reach the robot.

**Business model & market (S11–S13)**
Four revenue lines: pilot & integration (one-time project fee), calibration software (annual / site licence), data platform (subscription / enterprise licence), and expansion modules (six-axis force/torque calibration and force-intelligence data tools). First market: sensor manufacturers with long calibration cycles and repeatable high-volume production; next, pressure and force sensor makers; then contact-rich robotics. TAM: sensor calibration, test & manufacturing intelligence; SAM: pressure & force sensor manufacturers; SOM: GBA / Mainland early-adopter factories. Roadmap: Y1 pressure sensor intelligence → Y2–3 force sensor intelligence → long-term Physical AI data infrastructure.

**Team (S15)**
Three founders spanning AI application development, computer vision and big data, and the sensor industry — matching the problem's three facets: algorithms, data and domain. See "Co-Founders" below.

---

## Company Information

| Item | Details |
|------|---------|
| Name of Business / Corporation | HONG KONG SENSOR FUTURE TECHNOLOGY LIMITED<br>香港智感未來科技有限公司 |
| Address | Room 702, Kowloon Building, 555 Nathan Road, Yau Ma Tei, Hong Kong |
| Nature of Business | Sensors · Embodied Intelligence · Artificial Intelligence · Computer Technology · Website Programming · Science Popularization Education |

---

## Co-Founders

Three founders spanning AI application development, computer vision and big data, and the sensor industry — matching the problem's three facets: algorithms, data and domain.

### Founder 1 — Arena

- **Role**: AI Application Development Engineer
- **Education**: Double Master's Degrees · MSc Data Science & Artificial Intelligence
- **Focus**: Smart City Technology · Big Data Application Technology · Full-Stack Development · LLM and Computer Vision Applications

### Founder 2 — Max

- **Role**: Computer Vision & Big Data Engineer
- **Education**: BSc Preventive Medicine · MSc Data Science & Artificial Intelligence
- **Focus**: Computer Vision & AI · Segmentation / Pose Estimation / 3D Perception · Applied AI R&D

### Founder 3 — Roy

- **Role**: Sensor Industry
- **Education & Credentials**: MBA · MSc Data Science & Artificial Intelligence · Six Sigma Black Belt · Lean Manufacturing Continuous Improvement Champion · National Registered Senior Quality Engineer · National Registered Production Management Professional
- **Industry Experience**:
  - International sensor company — Operations Director, MEMS, Micfuse, force and torque sensors
  - Pressure sensor manufacturer — Deputy General Manager, led the Pressure Sensor Business Unit covering MEMS, Micfuse, torque and six-axis force/torque sensors
  - Power technology company — Founder & Deputy General Manager

---

## Website Tech Stack

**Tech Overview**

- Pure HTML + CSS + vanilla JavaScript in a single `index.html` — zero dependencies, zero build.
- 3D backdrop: Three.js r149 (WebGL), one continuous world with eight scene anchors; the camera flies along the scroll path.
- Custom post-processing chain: bright extraction, two-level separable Gaussian blur, hand-written ACES tone mapping, sRGB encoding, vignette and grain — rendered in linear HDR throughout.
- Chinese / English switching via `data-en` / `data-en-aria` attributes; Traditional Chinese by default, `<html lang>` switches too.
- Responsive layout, `prefers-reduced-motion` support, no-WebGL fallback, automatic `high` / `mid` / `low` performance tiers.
- Branding: `logo.svg` (text converted to vector paths) and `logo.png`; system fonts only, no remote font requests.
- Open source under MIT. The project serves both as an introduction to the company and website, and as an open-source showcase of the site's tech stack.

### Project Structure

```
sensorfuture.hk/
├── index.html          ← all content + styles + 3D scenes (~2600 lines)
├── logo.svg            ← brand wordmark (zh/en stacked, text as vector paths)
├── logo.png            ← same mark, 1170×280 transparent PNG for docs & slides
├── assets/three.min.js ← Three.js r149 (MIT, header retained)
├── LICENSE             ← MIT, © 2026 arenafuture
└── README.md
```

### Local Preview

Open over HTTP (`file://` blocks some browser behaviour):

```bash
npx serve .          # or python3 -m http.server 4173
```

### Language Switching

Traditional Chinese by default; the `EN` button on the right of the top bar switches to English (and updates `<html lang>`).

- Chinese lives in element content, English in `data-en="..."`; use `data-en-aria` for `aria-label`.
- For copy with inline tags (`<strong>`, `<em>`), `data-en` may contain HTML directly.
- On switch, JS restores the original then re-tokenises — **the reveal effect is unaffected**. The original is stored in `data-zh` automatically; no manual work.
- Purely English elements (e.g. `Physical AI`, navigation) don't need `data-en`.

### Color Palette

Everything is centralised in the `PALETTE` constant at the top of `<script>` and the CSS variables at the top of `<style>`:

```css
--bg:#0A0908;   /* near-black background */
--ink:#F2ECE2;  /* bone white */
--gold:#E8B464; /* warm gold */
--ember:#C4622D;/* ember */
```

3D scenes read `PALETTE`; the UI reads CSS variables — change both to stay consistent.

### Changing the Logo

The header's `<a class="brand">` uses `<img src="logo.svg">` directly; size is controlled by `.brand img{ height:27px }` in `index.html` (23px at `≤640px`).

The **text in `logo.svg` is vector paths, not `<text>`** — the outlines of the English (Segoe UI) and Chinese (Microsoft JhengHei) text are baked into the file, so it renders identically on machines without those fonts. The trade-off: **the text can't be edited directly**; changing it means regenerating the outlines.

Colours are hard-coded in the SVG (bone white `#F2ECE2` + warm gold `#E8B464`), so there is **only a dark-background version** — it disappears on light backgrounds. A light or monochrome variant needs to be produced separately.

`logo.png` is the same composition as a 1170×280 transparent PNG (~7% margin on all sides), for slides, documents and other contexts that don't accept SVG.

### Adjusting the 3D Composition

The eight scenes are driven by the `SHOTS` array (camera position, look-at point, horizontal FOV, horizontal pan):

```js
{ pos:[2.29, 1.55, -21.5], look:[7, 0.90, -32.0], hfov:44, pan:1.6 }
```

- `pan` positive = subject shifts left, negative = right. Text on the left means pushing the subject to the right, and vice versa.
- Scene **size needs no manual tuning**: `defineScene()` scales to `SCENE_R` based on the actual bounding box and centres it. Draw the scene at any size; the composition is unaffected.

### Performance

Three tiers are chosen automatically (`high` / `mid` / `low`); `low` (software rendering, no WebGL acceleration) disables bloom. Rendering stops completely when the page is scrolled away or backgrounded, and drops to 30fps after 2 seconds idle.

`?debug` shows live diagnostics in the bottom-left corner (draw calls, triangle count, camera, scroll progress, per-scene culling state). **It can stay in production** (only appears with `?debug`) for future troubleshooting.

---

## License

Released under the **MIT** licence — see `LICENSE` in the root (© 2026 arenafuture). Free to use, modify and use commercially. Code and artwork are original.

- `assets/three.min.js` — Three.js r149, MIT, © Three.js Authors.
- This project **does not use** any Kage code or image assets (Kage grants no reuse licence).
