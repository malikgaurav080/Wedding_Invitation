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
1. **Mata Pujan** | Thursday, 18 February 2027 | 10:00 AM *(adjustable)* | J P Hotel and Wedding Square | Traditional · Beige (`#e8dcc8`)
2. **Haldi** | Thursday, 18 February 2027 | 1:00 PM *(adjustable)* | J P Hotel and Wedding Square | Wear Yellow (`#eab308`) *(uses pre-blurred `Haldi.jpeg` backdrop)*
3. **Mehendi** | Thursday, 18 February 2027 | 4:00 PM *(adjustable)* | J P Hotel and Wedding Square | Wear Green (`#2e7d32`) *(uses pre-blurred `Mehandi.jpeg` backdrop)*
4. **Sangeet** | Thursday, 18 February 2027 | 7:30 PM *(adjustable)* | J P Hotel and Wedding Square | Indo-Western · Purple & Pink (`#7e22ce`, `#ec4899`)
5. **Lagan / Tika / Tewa** | Friday, 19 February 2027 | 4:00 PM *(adjustable)* | J P Hotel and Wedding Square | Traditional · Saffron & Gold (`#d97706`, `#d4af37`) *(uses pre-blurred `Tika.jpeg` backdrop)*
6. **Engagement** | Saturday, 20 February 2027 | 10:00 PM | J P Hotel and Wedding Square | Cocktail / Indo-Western · Champagne & Rose (`#e8cf8a`, `#c84d65`) *(uses pre-blurred `Engagement.jpeg` backdrop)*
7. **Baraat & Pheras** | Saturday, 20 February 2027 | 8:00 PM Baraat · 11:00 PM Pheras | J P Hotel and Wedding Square | Festive · Red & Gold (`#b91c1c`, `#d4af37`) *(uses pre-blurred `Phere.jpeg` backdrop)*
8. **Grand Reception** *(featured in Section 6)* | Saturday, 20 February 2027 | 8:00 PM onwards | J P Hotel and Wedding Square | Festive Formal · Wine & Gold (`#6e1f2f`, `#d4af37`)

### Uploaded Event Photos *(8 Local `960×1280` JPEG Files — Static Captions Editable Later)*
- **Photo #1 (`./Home.jpeg`):**
  - Usage: Soft, pre-blurred, slowly zooming background behind the names on the first page inside a thin champagne-gold arch frame; also slide 1 in "Our Story".
  - Caption: *"Two hearts, one timeless promise"*
- **Photo #2 (`./Haldi.jpeg`):**
  - Caption: *"Sunlit turmeric blessings & joyful laughter"*
- **Photo #3 (`./Mehandi.jpeg`):**
  - Caption: *"Intricate henna hues & timeless traditions"*
- **Photo #4 (`./Tika.jpeg`):**
  - Caption: *"Sacred blessings of Lagan & Tika"*
- **Photo #5 (`./Reception_Start.jpeg`):**
  - Caption: *"An evening of warm welcomes & celebration"*
- **Photo #6 (`./Baarat_Aagman.jpeg`):**
  - Caption: *"Music, dhol & the grand Baraat arrival"*
- **Photo #7 (`./Engagement.jpeg`):**
  - Caption: *"Rings exchanged, forever sealed"*
- **Photo #8 (`./Phere.jpeg`):**
  - Caption: *"Seven sacred vows around the holy fire"*

> **Resilience Requirement:** Include graceful image fallback handling (`onerror`) with a wine-and-gold monogrammed placeholder card if an image fails to load.

### Music *(Active Mode: YouTube Link; Optional MP3 Mode Supported)*
- **Active Configuration:** Compact floating **"Our song"** pill button in the bottom-right corner opening the official T-Series *"Din Shagna Da"* YouTube link in a new tab (`target="_blank" rel="noopener noreferrer"`):
  - **YouTube Link:** `https://www.youtube.com/watch?v=0_jqfezGhjI`
- **Optional Local MP3 Mode:** `INVITE_DATA.music.audioSrc` is ready to accept an `.mp3` path/data-URI if attached later; when present, it auto-fades in on book open, loops, and switches the floating pill to a **Play / Pause** toggle.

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
- Infinite-loop, one-card-per-swipe 3D perspective carousel showcasing all 7 ceremonies (*Mata Pujan*, *Haldi*, *Mehendi*, *Sangeet*, *Lagan / Tika / Tewa*, *Engagement*, *Baraat & Pheras*).
- Active centre card sharp; adjacent cards scaled down, angled, and dimmed.
- Each card displays a pre-blurred event scene (using the uploaded event artwork where available, or bespoke pre-blurred ritual illustrations), animated small icon, day & date, time, venue, and dress-code pill with colour swatch(es).

### 5. Our Story — Swipeable 3D Photo Carousel
- Infinite-loop, one-slide-per-swipe 3D photo carousel showcasing all 8 uploaded local photos (`Home.jpeg`, `Haldi.jpeg`, `Mehandi.jpeg`, `Tika.jpeg`, `Reception_Start.jpeg`, `Baarat_Aagman.jpeg`, `Engagement.jpeg`, `Phere.jpeg`) with static editable captions and pagination dots.

### 6. Grand Reception
- Deep wine-velvet card (`#6e1f2f`) with champagne-gold typography, animated gold sparkles, and blooming corner roses in two opposing corners.
- Displays **Grand Reception**, **Saturday, 20 February 2027 · 8:00 PM onwards**, **J P Hotel and Wedding Square, Pilibhit**, and dress code (**Festive Formal · Wine & Gold**).

### 7. Location
- Illustrated map card with animated dashed travel route and pulsing location pin.
- Tapping the map card or **"Get directions"** opens the Google Maps URL in a new tab.
- **"Copy address"** copies `J P Hotel and Wedding Square, Ghanshyam Colony, Pilibhit, Uttar Pradesh 262001` to the clipboard with confirmation toast.

### 8. Closing
- Gold **Ganesh ji** emblem, `"We can't wait to celebrate with you"`, and `"With love, the Malik & Tomar families"`.

---

## 4. Visual Style & Performance Requirements

- **Palette:** Ivory (`#fbf7f2`), blush (`#f8ece8`), wine (`#6e1f2f`), champagne gold (`#d4af37` / `#e8cf8a`), deep wine ink (`#3b1820`).
- **Typography:** `Playfair Display` for names/headings; `Montserrat` for body/metadata.
- **Continuous Flow & Ambient Chrome:** No hard section lines; corner/edge 3D parallax roses and top hanging marigold garlands framed cleanly behind text (`z-index: 6`).
- **Mobile Performance:** Pre-render all vector florals, emblems, and blurred scene backdrops once behind the loader; use GPU-composited `transform`/`opacity` only; pause off-screen animations via `IntersectionObserver` and `visibilitychange`; keep animations enabled even when `prefers-reduced-motion: reduce` is active.
