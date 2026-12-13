# Wedding Invitation Website — Product Requirements Document (PRD)

> **Note:** All editable couple details, dates, venue, functions, local event photos, and music settings live inside a single top-level `INVITE_DATA` JavaScript configuration object in [index.html](file:///Users/gauravmalik/Documents/Wedding_Invitition/index.html) so any future updates (such as adding custom photo captions or attaching an MP3) can be made in one place.

---

## 1. Goal & Deliverable

Create a **single-file interactive mobile-first wedding invitation website** (`index.html`) tailored for mobile phones (primary viewport `360px–430px`, gracefully framed on desktop screens). All CSS, JavaScript, and vector illustrations are self-contained inside `index.html`, loading Google Fonts and the attached local event `.jpeg` files in the same directory.

---

## 2. Wedding Details & Assets

### Couple & Families
- **Groom:** Gaurav Malik, son of Anandveer Singh & Suman Malik
- **Bride:** Prachi Tomar, daughter of Anil Chaudhary *(Mother's name omitted)*
- **Book Monogram:** `G & P`
- **Invite Line:** Request the honour of your presence at their wedding celebrations
- **Closing Line:** With love, the Malik & Tomar families

### Main Wedding Overview
- **Date:** Saturday, 20 February 2027, Pheras at 11:00 PM
- **Countdown Target (ISO):** `2027-02-20T23:00:00+05:30`
- **Venue:** J P Hotel and Wedding Square, Ghanshyam Colony, Pilibhit, Uttar Pradesh 262001
- **Google Maps Link:** `https://www.google.com/maps/dir//Ghanshyam+Colony,+Pilibhit,+Uttar+Pradesh+262001/data=!4m6!4m5!1m1!4e2!1m2!1m1!1s0x39a03f4e23ea5015:0x1d4ef4757c0183d8?entry=s&ved=1t:269504&ictx=111`

### Functions *(name | day & date | time | place | dress code | colour)*
1. **Haldi** | Thursday, 18 February 2027 | 1:00 PM onwards | J P Hotel and Wedding Square | Wear Yellow (`#eab308`) *(event backdrop: `Haldi.jpeg`)*
2. **Mehendi** | Thursday, 18 February 2027 | 4:00 PM onwards | J P Hotel and Wedding Square | Wear Green (`#2e7d32`) *(event backdrop: `Mehandi.jpeg`)*
3. **Baraat Arrival** | Saturday, 20 February 2027 | 8:00 PM | J P Hotel and Wedding Square | Festive · Royal & Gold (`#b91c1c`, `#d4af37`) *(event backdrop: `Baarat_Aagman.jpeg`)*
4. **Engagement** | Saturday, 20 February 2027 | 10:00 PM | J P Hotel and Wedding Square | Cocktail · Champagne & Rose (`#e8cf8a`, `#c84d65`) *(event backdrop: `Engagement.jpeg`)*
5. **Pheras** | Saturday, 20 February 2027 | 11:00 PM | J P Hotel and Wedding Square | Festive · Red & Gold (`#b91c1c`, `#d4af37`) *(event backdrop: `Phere.jpeg`)*

### Uploaded Event Photos *(Local `960×1280` JPEG Files)*
- **Hero Arch Background (`./Home.jpeg`):** Soft, pre-blurred, slowly zooming background behind the names on Page 1 inside a thin champagne-gold arch frame.
- **Haldi Card (`./Haldi.jpeg`):** Event backdrop for the *Haldi* card in Wedding Festivities.
- **Mehendi Card (`./Mehandi.jpeg`):** Event backdrop for the *Mehendi* card in Wedding Festivities.
- **Baraat Arrival Card (`./Baarat_Aagman.jpeg`):** Event backdrop for the *Baraat Arrival* card in Wedding Festivities.
- **Engagement Card (`./Engagement.jpeg`):** Event backdrop for the *Engagement* card in Wedding Festivities.
- **Pheras Card (`./Phere.jpeg`):** Event backdrop for the *Pheras* card in Wedding Festivities.

> **Resilience Requirement:** Include graceful image fallback handling (`onerror`) to cached vector scene artwork if an image fails to load.

### Music *(Active Mode: Attached MP3 Click-to-Play)*
- **Active Configuration:** Preloads `./Mangal_Rang.mp3` without autoplay; plays softly inside the page with a volume fade-in (`0 → 0.45`) only when the guest clicks the floating **Play / Pause** pill button in the bottom-right corner, loops continuously, and pauses automatically when the tab is hidden.

### Language
- **Selected:** `English` (warm, dignified English retaining traditional Indian ceremony names).

---

## 3. Design & Flow (In Exact Order)

### 1. Opening — 3D Wine-Velvet Book Cover
- Full-screen scene on a soft blush background (`#fdf5f3`) with pre-rendered, softly blurred 3D roses layered in foreground and background.
- Centered 3D wine-velvet book (`#6e1f2f`), ornate champagne-gold border, monogram **`G & P`**, and embossed gold **Ganesh ji** emblem.
- Compact **loader** while Google Fonts, all 8 local `.jpeg` photos, and cached offscreen floral/scene bitmaps preload (with a 6s safety timeout).
- Once ready, reveal **"Tap the book to open"**.
- **On tap:** 3D cover swings open (`rotateY`), camera smoothly zooms into Page 1, rose petals fall, and optional audio fades in.

### 2. First Page — Full-Screen Hero (`100dvh`, Centred, Never Cut)
- Sized strictly to `100dvh` (`min-height: 100svh; height: 100dvh`) with responsive `clamp()` sizing so nothing clips on compact phones (`360×667`) or taller phones (`430×932`).
- Behind the text: **`./Home.jpeg`** inside a thin champagne-gold arch frame, pre-blurred onto an offscreen canvas with a slow Ken Burns scale animation.
- Vertical hierarchy (centred):
  1. Gold **Ganesh ji** medallion.
  2. `"Together with their families"`
  3. Groom's name (**Gaurav Malik**) typed letter-by-letter with a soft reveal.
  4. `"Son of Anandveer Singh & Suman Malik"`
  5. `"&"`
  6. Bride's name (**Prachi Tomar**) typed letter-by-letter with a soft reveal.
  7. `"Daughter of Anil Chaudhary"`
  8. Invite line (`"Request the honour of your presence at their wedding celebrations"`).
  9. Animated scroll-down arrow at the bottom.

### 3. Save the Date — Pull-to-Reveal Scroll
- Interactive golden rod with a rolled parchment scroll, hanging wine-and-gold tassel, and animated pull hint (`"Pull or tap tassel"`).
- Dragging or tapping the tassel smoothly unrolls the scroll to reveal **Saturday, 20 February 2027 · Pheras at 11:00 PM · J P Hotel & Wedding Square, Pilibhit**, with Ganesh ji, rose corners, and gold border, followed by a celebratory **petal & gold confetti burst**.
- Below the scroll: one-line live countdown (`DD days · HH hrs · MM min · SS sec` to `2027-02-20T23:00:00+05:30`) and an **"Add to calendar"** `.ics` download button.

### 4. Wedding Festivities — Swipeable 3D Card Carousel
- Infinite-loop, one-card-per-swipe 3D perspective carousel showcasing all 5 ceremonies (*Haldi*, *Mehendi*, *Baraat Arrival*, *Engagement*, *Pheras*).
- Active centre card sharp; adjacent cards scaled down, angled, and dimmed.
- Each card displays its uploaded event-wise background photo (`Haldi.jpeg`, `Mehandi.jpeg`, `Baarat_Aagman.jpeg`, `Engagement.jpeg`, `Phere.jpeg`) behind a soft wine-tinted vignette scrim for crisp readability, animated small icon, day & date, time, venue, and dress-code pill with colour swatch(es).

### 5. A Few Loving Words *(Couple Note & Blessings Card)*
- Ornate ivory-and-gold editorial card framed with inner champagne-gold hairlines, corner roses, and a gold lotus motif.
- Displays a warm welcome message from **Gaurav & Prachi**, a gentle *"Your love and blessings are the greatest gift we could ever ask for"* note, and an italic gold sign-off (`— Gaurav & Prachi`), all editable in `INVITE_DATA.coupleNote`.

### 6. Location
- Illustrated map card with animated dashed travel route and pulsing location pin.
- Tapping the map card or **"Get directions"** opens the Google Maps URL in a new tab.
- **"Copy address"** copies `J P Hotel and Wedding Square, Ghanshyam Colony, Pilibhit, Uttar Pradesh 262001` to the clipboard with confirmation toast.

### 7. Closing
- Gold **Ganesh ji** emblem, `"We can't wait to celebrate with you"`, and `"With love, the Malik & Tomar families"`.

---

## 4. Visual Style & Performance Requirements

- **Palette:** Ivory (`#fbf7f2`), blush (`#f8ece8`), wine (`#6e1f2f`), champagne gold (`#d4af37` / `#e8cf8a`), deep wine ink (`#3b1820`).
- **Typography:** `Playfair Display` for names/headings; `Montserrat` for body/metadata.
- **Continuous Flow & Ambient Chrome:** No hard section lines; corner/edge 3D parallax roses and top hanging marigold garlands framed cleanly behind text (`z-index: 6`).
- **Mobile Performance:** Pre-render all vector florals, emblems, and blurred scene backdrops once behind the loader; use GPU-composited `transform`/`opacity` only; pause off-screen animations via `IntersectionObserver` and `visibilitychange`; keep animations enabled even when `prefers-reduced-motion: reduce` is active.
