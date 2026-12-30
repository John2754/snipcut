# snipcut Web Design Direction (`DESIGN.md`)

**Direction Name:** Midnight Studio (Hallmark `Midnight` Geometry + Interactive Three.js 3D Hardware Stage + GSAP/Emil Motion)
**Language:** English-only (`<html lang="en">`)
**Dial:** `ENERGY 2 / RHYTHM 3 / MOTION 3`
**Design Read:** Nocturnal post-production showcase website for solo creators, podcasters, and developers editing video locally with FFmpeg, fusing Hallmark `Midnight` square-cut cinema typography with a real-time interactive Three.js 3D anodized-aluminum timeline deck and silky GSAP/Emil motion engineering.

---

## 1. Visual Identity & Purpose Decisions (R-31)

- **Why pure Midnight dark ground (`#080E1E`) with stepped surfaces (R-21):** Cinema color-grading and NLE suites operate in dark environments so waveform contrast, caption previews, and physical 3D WebGL studio lighting read without glare. Dark mode here is a legitimate domain and WebGL-lighting choice, never generic dark tech styling.
- **Why strictly square-cut `0px` UI geometry (Hallmark `Midnight`):** Sharp `0px` surfaces stepped purely by lightness (`#080E1E` -> `#0F172D` -> `#17223E`) give every button, panel, and table the tactile precision of film-frame gates and broadcast hardware, avoiding generic pill-everywhere AI slop.
- **Why `Mona Sans` expanded 300 display + `IBM Plex Mono` telemetry:** Wide light `Mona Sans` (`font-weight: 300; font-stretch: 125%`) renders headings and monumental figures (`0 MB`) like quiet cinema title cards, while normal-width `Mona Sans` handles crisp body reading and `IBM Plex Mono` is restricted strictly to CLI commands (`pip install snipcut`), timecodes (`00:02.2`), and NLE extensions.
- **Why Ice-Azure (`#74C7F7`) stays under 5% of the page:** Reserved exclusively for primary actions, the 2px scroll/timeline progress meter, focus outlines, and link hover states so attention lands immediately on the single primary CTA.
- **Why Sea-Emerald (`#43C6A4`) and Signal Vermilion (`#F05A3B`) appear only in timeline & 3D semantics:** Strictly functional audio-editing signifiers (emerald for kept speech segments, vermilion for the razor splice plane, cut silence wedges, and error states), always paired with text labels and diagonal hatch patterns so state never relies on color alone.
- **Why interactive Three.js 3D hardware + GSAP choreography (`MOTION 3`):** The hero 3D deck is the page's "one moving moment": visitors tilt the anodized hardware timeline with cursor inertia and click `Cut Silence` / `Restore Gaps` / `Speed-Up 4x` to physically watch dead-air wedges lift off the track while speech blocks close cleanly. Includes a visible `Pause 3D` control (R-39), automatic `IntersectionObserver` pause off-screen, instant static fallback, and full `prefers-reduced-motion` support.

---

## 2. Design Tokens

### Color Tokens (All 12 Pairings Verified WCAG AA/AAA via `contrast-check.py`)

| Token | Value | Role & Verified Contrast |
| --- | --- | --- |
| `--paper` | `#080E1E` | Primary midnight-blue canvas |
| `--paper-2` | `#0F172D` | Elevated instrument deck and statement band |
| `--paper-3` | `#17223E` | Raised interactive wells, active tabs, filmstrip cells |
| `--rule` | `#233254` | 1px structural dividers |
| `--rule-2` | `#4F689C` | Interactive control borders (>= 3:1 non-text contrast) |
| `--ink` | `#EEF3FB` | Primary text (`17.26:1` on `--paper`, `15.96:1` on `--paper-2`) |
| `--ink-2` | `#CADBF4` | High-legibility technical values (`13.69:1` on `--paper`, `11.20:1` on `--paper-3`) |
| `--muted` | `#92A8C9` | Secondary copy (`7.94:1` on `--paper`, `7.34:1` on `--paper-2`) |
| `--accent` | `#74C7F7` | Primary square CTA, 2px meter, focus outline (`10.31:1` on `--paper`) |
| `--accent-ink` | `#081124` | Text on primary CTA (`10.09:1` on `--accent`) |
| `--keep` | `#43C6A4` | Functional Keep speech block (`9.02:1` w/ `#080E1E`, `8.76:1` w/ `#071512`) |
| `--razor` | `#F05A3B` | Functional razor laser plane, playhead splice line, cut indicators |
| `--error-bg` | `#2A1215` | Explicit error banner surface |
| `--error-ink` | `#F3C2B8` | Error banner text (`11.06:1` on `--error-bg`) |
| `--ok-bg` | `#0D2520` | Explicit success banner surface |
| `--ok-ink` | `#AEEAD8` | Success banner text (`11.95:1` on `--ok-bg`) |

### Typography Scale

- **Display & Body:** `"Mona Sans", ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif`
- **Telemetry Mono:** `"IBM Plex Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`
- `--text-h1`: `clamp(2.25rem, 4.4vw, 3.6rem)`, `font-weight: 300`, `font-stretch: 125%`, `line-height: 1.04`, `letter-spacing: -0.02em`
- `--text-h2`: `clamp(1.55rem, 2.7vw, 2.25rem)`, `font-weight: 300`, `font-stretch: 125%`, `line-height: 1.12`
- `--text-mega`: `clamp(4.2rem, 9.5vw, 8.2rem)`, `font-weight: 300`, `font-stretch: 125%`, `line-height: 0.9`
- `--text-body`: `1rem` (`16px`), `line-height: 1.6`, `font-weight: 400`
- `--text-sm`: `0.875rem` (`14px`), `line-height: 1.5`
- `--text-mono`: `0.8125rem` (`13px`), `font-variant-numeric: tabular-nums`

### Spacing Scale (4px / 8px Base)

- `--sp-1`: `4px`, `--sp-2`: `8px`, `--sp-3`: `12px`, `--sp-4`: `16px`, `--sp-6`: `24px`, `--sp-8`: `32px`, `--sp-12`: `48px`, `--sp-16`: `64px` (mobile section rhythm: `52px`; desktop section rhythm: `96px`)

### Border Radii & Elevation

- **UI Radii:** Strictly `0px` (`--radius: 0px`) across panels, buttons, inputs, tables, and popovers per Hallmark `Midnight`.
- **Elevation:** Stepped surface lightness by default (`box-shadow: none`); selective deep ground shadow `--shadow-deck: 0 28px 56px -26px rgba(3, 6, 16, 0.82)` applied ONLY on the stepped studio panels and mobile popover.

### Motion & 3D Engineering System

- `--dur-fast`: `150ms` (hover step, tactile press, toggle state)
- `--dur-mid`: `260ms` (banner entry, popover open, caption swap)
- `--dur-long`: `520ms` (initial hero settle, GSAP ScrollTrigger section reveals)
- `--ease-out`: `cubic-bezier(0.23, 1, 0.32, 1)` (Emil Kowalski strong ease-out for UI entrances and interactions)
- `--ease-in-out`: `cubic-bezier(0.77, 0, 0.175, 1)` (on-screen playhead / 3D clip repositioning)
- **GPU Compositor Only:** `transform` (`x`, `y`, `scaleX`, `scaleY`, `rotation`) and `opacity`; never `transition: all`, never animate layout properties.
- **3D WebGL Budget:** Pixel ratio capped at `Math.min(window.devicePixelRatio, 2)`, lazy-paused via `IntersectionObserver` + `visibilitychange`, explicit `Pause 3D` / `Play 3D` button (R-39), instant non-blocking `<img fetchpriority="high">` studio preview shown below in the workflow and crisp static fallback if WebGL is unavailable or `prefers-reduced-motion: reduce` is enabled.
