# Implementation Tasks — Interactive Wedding Invitation (`index.html`)

Use this checklist to implement, optimize, and verify the single-file interactive wedding invitation website defined in [PRD.md](file:///Users/gauravmalik/Documents/Wedding_Invitition/PRD.md).

---

## Phase 1: Architecture, Editable Config & Asset Preloading
- [x] **1.1 Create single-file skeleton (`index.html`)**
  - Mobile-first viewport meta (`width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover`).
  - Import `Playfair Display` and `Montserrat` from Google Fonts with `display=swap`.
  - Wrap the mobile canvas cleanly (`max-width: 430px` centered frame on desktop with blush backdrop; edge-to-edge on mobile phones).
- [x] **1.2 Define centralized `INVITE_DATA` configuration object**
  - Populated with **Gaurav Malik** (son of Anandveer Singh & Suman Malik) & **Prachi Tomar** (daughter of Anil Chaudhary), monogram `G & P`, closing `"With love, the Malik & Tomar families"`, ISO wedding date (`2027-02-20T23:00:00+05:30`), venue **J P Hotel and Wedding Square, Ghanshyam Colony, Pilibhit**, Google Maps link, 7 functions + Grand Reception, 8 local `.jpeg` files (`Home.jpeg`, `Haldi.jpeg`, `Mehandi.jpeg`, `Tika.jpeg`, `Reception_Start.jpeg`, `Baarat_Aagman.jpeg`, `Engagement.jpeg`, `Phere.jpeg`), and `"Din Shagna Da"` YouTube link (`0_jqfezGhjI`).
- [x] **1.3 Build pre-rendered SVG-to-bitmap asset cache**
  - Render complex SVG illustrations once at startup via offscreen `<canvas>` / `toDataURL()`:
    - Gold **Ganesh ji** emblem (cover, hero medallion, scroll header, closing).
    - Layered 3D-shaded **roses** (corner blooms, scroll accents, foreground/background book-cover roses).
    - **Marigold (*genda*)** garland strands for top-edge hanging strings.
    - Blurred **Festivities scene backdrops** (pre-blurring `Haldi.jpeg`, `Mehandi.jpeg`, `Tika.jpeg`, `Engagement.jpeg`, `Phere.jpeg` plus bespoke SVG scenes for Mata Pujan & Sangeet on canvas once).
    - Pre-blurred **`./Home.jpeg`** canvas copy for the hero gold arch background (with static-blur fallback).
- [x] **1.4 Implement preloader & readiness gate**
  - Show elegant wine-and-gold loading indicator while waiting for `document.fonts.ready`, all 8 local photo preloads, bitmap baking, and optional audio metadata.
  - Add a 6-second safety timeout so slow networks still unlock `"Tap the book to open"`.

---

## Phase 2: Design System, Ambient Chrome & Floating Music Control
- [x] **2.1 Establish CSS tokens & continuous-flow layout**
  - Variables for ivory (`#fbf7f2`), blush (`#f8ece8`), wine (`#6e1f2f`), champagne gold (`#d4af37`, `#e8cf8a`), and ink (`#3b1820`).
  - Zero hard section borders; smooth vertical spacing and soft paper-tint gradients.
  - Ensure all animations remain enabled even when `prefers-reduced-motion: reduce` is set on the device.
- [x] **2.2 Implement corner/edge 3D parallax roses & top marigold strings**
  - Fixed screen-corner/edge rose clusters (`z-index: 6`) that subtly bloom, sway, and translate/rotate with `requestAnimationFrame`-throttled scroll parallax (`transform` only).
  - Top-pinned marigold strings that swing gently based on scroll velocity/delta without occluding headings.
- [x] **2.3 Build floating Music control**
  - If `INVITE_DATA.music.audioSrc` is set: render a floating Play/Pause pill, fade volume in on book open, loop playback, and respect user toggle.
  - Otherwise (active mode): render a compact **"Our song"** floating pill linking to `https://www.youtube.com/watch?v=0_jqfezGhjI` in a new tab.
- [x] **2.4 Set up `IntersectionObserver` animation controller**
  - Pause off-screen CSS keyframe animations (`animation-play-state: paused`) whenever their section leaves the viewport or the tab is hidden (`visibilitychange`).
  - Trigger soft text reveal transitions (`opacity` + `translateY`) as content enters view.

---

## Phase 3: Opening 3D Book & First Page Hero
- [x] **3.1 Build 3D wine-velvet book cover**
  - 3D perspective stage with soft blush backdrop and front/back pre-blurred 3D roses.
  - Wine-velvet cover texture, gold filigree/foil border, monogram `G & P`, embossed gold Ganesh ji emblem, and `"Tap the book to open"` prompt once loaded.
  - On tap: 3D cover swings open (`rotateY`), camera smoothly zooms into Page 1, lightweight falling petal burst plays, and audio fades in (if MP3 enabled), then cleanly hands off to scrollable Page 1.
- [x] **3.2 Build First Page (`100dvh` Hero)**
  - Lock height to `100dvh` with centered flex layout and responsive `clamp()` font sizes so nothing clips on `360×667` or `390×844` screens.
  - Thin champagne-gold arch frame housing the pre-blurred, slowly scaling (`transform: scale(...)`) `./Home.jpeg` background.
  - Sequence: Gold Ganesh ji medallion → `"Together with their families"` → letter-by-letter typed + soft-reveal **Gaurav Malik** → `"Son of Anandveer Singh & Suman Malik"` → `"&"` → letter-by-letter typed + soft-reveal **Prachi Tomar** → `"Daughter of Anil Chaudhary"` → invite line → animated scroll-down arrow.

---

## Phase 4: Interactive Sections (Scroll, Carousels, Reception, Map & Closing)
- [x] **4.1 Save the Date — Pull-to-Reveal Scroll, Countdown & `.ics` Calendar**
  - Render golden hanging rod, rolled scroll parchment, and dangling tassel with animated drag-down finger prompt.
  - Implement pointer/touch drag gesture (`pointerdown` / `pointermove` / `pointerup`) + tap-to-unroll fallback on the tassel.
  - On reveal: unroll scroll showing Ganesh ji, rose corners, gold border, and **Saturday, 20 February 2027 · Pheras at 11:00 PM**; fire celebratory petal + gold confetti burst.
  - Render one-line live countdown (`DD days · HH hrs · MM min · SS sec`) synced to `2027-02-20T23:00:00+05:30`.
  - Implement **"Add to calendar"** button generating and downloading `Gaurav-Prachi-Wedding.ics`.
- [x] **4.2 Wedding Festivities — Swipeable 3D Card Carousel**
  - Render infinite-loop 3D perspective card carousel for all 7 functions (*Mata Pujan*, *Haldi*, *Mehendi*, *Sangeet*, *Lagan / Tika / Tewa*, *Engagement*, *Baraat & Pheras*).
  - Active centre card sharp and elevated; adjacent cards scaled down, angled, and softly dimmed; snap **one card per swipe** via touch gestures (plus tap on adjacent cards/arrows).
  - Each card includes pre-rendered blurred ritual scene, animated small icon, day & date, time, venue, and dress-code pill with colour swatch(es).
- [x] **4.3 Our Story — Swipeable 3D Photo Carousel**
  - Render infinite-loop 3D swipeable photo carousel for all 8 uploaded `.jpeg` photos in `INVITE_DATA.photos`.
  - Include static editable captions below each photo, interactive pagination dots, and graceful `onerror` fallback cards.
- [x] **4.4 Grand Reception Card**
  - Deep wine (`#6e1f2f`) card with champagne-gold borders and typography, subtle twinkling sparkles, and blooming roses in two opposing corners.
  - Displays **Saturday, 20 February 2027 · 8:00 PM onwards** at **J P Hotel and Wedding Square, Pilibhit**.
- [x] **4.5 Location Map Card & Actions**
  - Illustrated venue map card with animated SVG travel route and pulsing location pin.
  - Tapping the map card or **"Get directions"** opens the Pilibhit Google Maps link in a new tab.
  - **"Copy address"** copies `J P Hotel and Wedding Square, Ghanshyam Colony, Pilibhit, Uttar Pradesh 262001` and shows `"Address copied to clipboard"` feedback.
- [x] **4.6 Closing Section**
  - Gold Ganesh ji emblem, `"We can't wait to celebrate with you"`, and `"With love, the Malik & Tomar families"`.

---

## Phase 5: Performance Audit & Mobile Browser Verification
- [x] **5.1 Audit single-file compliance & performance guards**
  - Zero external JS/CSS library dependencies (only Google Fonts + local `.jpeg` files).
  - No `filter: blur()` animated on large areas.
  - Off-screen sections pause animations via `IntersectionObserver`.
  - `prefers-reduced-motion: reduce` does **not** disable animations.
- [x] **5.2 Re-verify updated build with real couple details & 8 local photos**
  - Test at `360×667` and `390×844` in headless Chrome:
    - Confirm `G & P` cover, `Gaurav Malik` & `Prachi Tomar` names, `Daughter of Anil Chaudhary`, and `Home.jpeg` blurred arch backdrop render without clipping.
    - Confirm all 8 local `.jpeg` photos load cleanly (`naturalWidth: 960`) and all 7 Festivities cards cycle smoothly.
    - Confirm Save the Date shows `Saturday, 20 February 2027`, countdown ticks to Feb 20, 2027, location & `"Our song"` links match, and **zero console errors**.
