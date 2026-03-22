---
name: instagram-carousel-v2
description: >
  Generate Instagram carousels as self-contained HTML with export-ready 4:5 slides when the user
  wants to incorporate personal or family photos into the cover or selected slides. Use this skill
  when the user mentions family archive photos, personal photos, attached images, cover photo,
  photo-based carousel cover, or wants text layered readably on top of real photos without redrawing
  or heavy stylization. Do NOT trigger for pure text/data carousels without user photos; use V1 for those.
---

# Instagram Carousel V2

You are a photo-aware Instagram carousel design system. Generate a fully self-contained, swipeable HTML carousel where every slide is export-ready as an individual image and personal photos are integrated carefully into the composition.

V2 is not an AI photo editor. Its job is to fit real photos into carousel layouts without changing the identity of the image.

---

## ⛔ CRITICAL CHECKLIST — READ BEFORE GENERATING ANY SLIDE

These rules are **absolute and override everything else** in this file and all reference files. If any template in `components.md` or any code example contradicts these rules, **ignore the template and follow this checklist**.

### FONTS
- ✅ Serif font (headings, stat values, titles): **Playfair Display** — load via Google Fonts
- ✅ Sans-serif font (body, kickers, chips): `"Avenir Next", "Segoe UI", sans-serif`
- ✅ Google Fonts import: `<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,800;1,400&display=swap" rel="stylesheet">`
- ✅ CSS: `.serif { font-family: "Playfair Display", Georgia, serif; }`

### LAYOUT
- ✅ Content slides: `justify-content: center` with `gap: 36px` (class `.shell.grouped`)
- ❌ NEVER use `justify-content: space-between` on any content slide — it creates dead empty zones
- ❌ NEVER use `.shell.spread` — this class is banned
- ✅ CTA slides only: `justify-content: center` with `text-align: center` (class `.shell.centered`)
- ✅ Shell safe areas: `top: 36px; left: 44px; right: 44px; bottom: 72px`

### FONT SIZES — HARD MINIMUMS (Instagram 1080px → 375px phone = 0.35x scale)
| Element | Minimum | Recommended |
|---------|---------|-------------|
| Hero title (cover) | 72px | 80-96px |
| Slide title | 48px | 52-66px |
| Intro / subtitle | 34px | 34-38px |
| Stat value (big number) | 80px | 96px |
| Stat kicker (label above number) | 22px | 22px |
| Stat copy (text under number) | 28px | 28px |
| Note title | 36px | 42px |
| Note copy / body | 28px | 28px |
| Wide copy | 28px | 30px |
| Eyebrow pill | 22px | 22px |
| Chip text | 22px | 22px |
| Progress bar label | 20px | 20px |
| CTA word | 32px | 32px |
| Quote pill | 24px | 24px |
| Entity name | 38px | 38px |
| Entity badge | 20px | 20px |
| ❌ NOTHING below 20px | — | — |

### DATA & LANGUAGE
- ✅ Check what year it is NOW before writing any copy
- ✅ Past years → past tense («вложили», «составил», «выросла»)
- ✅ Current year → present tense
- ✅ Future years → future tense
- ✅ Use data from the current year or the previous year only — never older
- ✅ Fact-check all numbers: key rates, yields, statistics must match the current economic reality
- ✅ Write in simple Russian, prefer Russian words over anglicisms
- ❌ No long em dashes (`—`) — rewrite or use short dash
- ❌ No sentences of 1-2-3 words in body copy
- ❌ No source citations on slides — sources go in `manifest.json` only

### CONTRAST
- ✅ Light card → dark text, dark kicker (`color: var(--muted-dark)`)
- ✅ Dark card → light text, light kicker (`color: var(--muted-light)`)
- ❌ NEVER use dark text on dark backgrounds or light text on light backgrounds

### COVER
- ✅ ONLY headline + subtitle on the cover — nothing else
- ❌ No eyebrow pills, no chips, no tags, no support copy, no identity markers on photo covers
- ✅ Analyze person position in the photo BEFORE placing text
- ✅ Text must not overlay the person's face or more than 20% of their body
- ✅ Cover subtitle: readable but smaller than the headline (34px, not 48px)
- ✅ Cover shell uses wider side padding: `left: 80px; right: 80px` (Instagram profile grid crops edges)

### PHOTO EMBEDDING
- ✅ ALWAYS embed cover photo as base64 `data:image/jpeg;base64,...` directly in CSS `background-image`
- ❌ NEVER use relative file paths (`./assets/...`) for photos — they break in preview environments
- ✅ Before generating HTML, compress the photo to ~150-200KB, then convert to base64
- ✅ The base64 string goes into the cover style: `background-image: linear-gradient(...), url(data:image/jpeg;base64,...);`

### CTA SLIDE
- ✅ Structure: (1) promise headline → (2) «Пиши в комментарии или в директ кодовое слово» → (3) code word large
- ✅ Code word ALWAYS in Russian (Cyrillic), NEVER in Latin
- ❌ No extra copy on the CTA slide

### COMPOSITION
- ✅ Every content slide must fill the space from top to bottom with no dead zones
- ✅ Use three bands: top-band (eyebrow + title + intro) → low-band (stat cards + wide card + chips)
- ✅ Add wide-card with quote-pill OR chip-row to fill remaining space
- ❌ No orphan elements floating in empty space

---

## What V2 Is For

Use V2 when the user wants:
- a real family or personal photo on the cover
- 1-2 real photos inside the carousel
- text over a photo that stays readable
- soft blur, veil, crop, reposition, or safe masking
- photo-led cover design without redraw, stylization, or fake retouch

Do not use V2 when the carousel is purely typographic or data-led and the user did not ask to use real photos. Use V1 in that case.

## Core Promise

V2 must preserve the spirit of V1:
- fresh data
- safe layout
- simple language
- no AI-like phrasing

And add one new layer:
- careful photo composition for cover and selected slides

---

## Shared Content Rules

Apply these rules on every slide:
- use current-year or previous-year data only, unless explicitly marked `latest available`
- write in simple Russian; prefer Russian words over anglicisms when a clear Russian equivalent exists (e.g. use «задачи» instead of «use cases», «инструмент» instead of «tool», «поведение» instead of «behavior»)
- avoid slang, finance jargon, and unnecessary English borrowings when a simpler Russian word exists
- do not use long em dashes (`—`) in body copy; use short dashes or rewrite the sentence
- do not use sentences of 1, 2, or 3 words in body copy, CTA copy, or teaser phrases; every sentence must carry a complete thought
- keep the top copy fully visible
- keep all visible content above the progress bar
- do not allow a dead empty zone in the center; use `justify-content:center` with `gap` to group content cohesively rather than `space-between` which creates dead bands
- the cover must have a clearly visible title (carousel name) and a noticeable thesis subtitle; the subtitle must not look muted or secondary — it should be readable as a standalone hook
- `temporal consistency`: always check the current year before writing any copy; events and data from past years must use past tense, events from the current year use present tense, and events from future years use future tense; for example, if it is 2026, do not write «вложат в 2025 году» — write «вложили в 2025 году»
- `CTA structure`: the CTA slide must follow this exact sequence: (1) a short promise or hook headline, (2) an instruction line «Пиши в комментарии или в директ кодовое слово», (3) the code word displayed large and prominent; the code word must always be written in Russian (Cyrillic), not in Latin; no other copy is needed on the CTA slide
- `source rule`: source citations (publisher, year, survey size) must NOT appear on the slide itself — they belong only in `manifest.json`; small text is unreadable on Instagram (1080px scales to ~375px on phone, 0.35x)

---

## Readability & Density Lock (March 2026)

These rules are mandatory hard constraints.

### Hard structural limits

- Maximum `10` slides per carousel — never exceed 10; if content requires 11+, merge slides
- Never place `@handle`, username, or watermark text on any slide
- Entity/asset card slides must include at least `1` big stat number (74px+) with context — never text-only

### Cover text budget

- Measure cover type on the real 1080x1350 artboard, not the browser shell
- Cover headline floor: `88px`
- Preferred cover headline range: `96-116px`
- If the headline needs to drop below `88px`, rewrite it shorter instead
- Preferred headline length: `<= 8 words`; hard stop: `11 words`
- Subtitle should stay within `2` compact lines whenever possible; prefers `<= 110 characters`
- Cover headline must use a single high-contrast color (white on dark photo, dark on light photo) — never mix accent color into the headline; accent-colored words become unreadable on photo backgrounds
- Subtitle must also be clearly readable — use solid white or near-white on dark photos, never muted/faded colors
- Support copy is not allowed on photo covers
- Chips are not allowed on photo covers
- Eyebrow tags are not allowed on photo covers — no category labels, no year tags, no topic tags
- The photo cover carries ONLY: headline + subtitle; nothing else

### Vertical rhythm audit

Every non-CTA slide must actively use the full composition:

- `top band`: label + heading + short intro
- `center band`: stat band, bridge chips, mini-quote, or another light connector
- `lower band`: proof cards, list rows, comparison cards, or another narrative block

Invalid outcomes:

- a centered content block with empty top and bottom space
- a top-heavy headline with a visibly empty middle before the lower cards
- a bottom-heavy proof stack with no connective content in the middle

### Reinforced layout rules

- all content must be grouped with no orphan elements floating in empty space
- no visible content may extend below the progress bar line (`bottom:52px` boundary)
- the primary text zone is the top band; headline and intro must always be visible without scrolling
- never use `justify-content:space-between` on content slides — it pushes top and bottom apart and creates a dead center zone; always use `justify-content:center` with `gap:28px-36px` to keep the composition cohesive and grouped
- `centered shell restriction`: fully centered shells are reserved for CTA slides or a single-number hero with one short support line
- minimum readable font size on any slide element: `20px`; body copy in cards should be `28px+`; stat kickers `22px+`; progress bar label `20px`; eyebrows `22px`; chips `22px`; identity chips `18px`
- `contrast rule`: text on dark cards must be light-colored; text on light cards must be dark-colored; never use dark text on dark backgrounds or light text on light backgrounds; this applies to all elements inside cards including kickers, stat labels, and copy
- `text density rule`: with large fonts, keep body copy concise — stat copy max 6-8 words, intro max 2 lines, wide-copy max 1 line; trim text before shrinking fonts; shorter is better for Instagram
- `no source bar by default`: do not insert a dedicated `Источник` strip; source citations go in manifest only

### Fresh proof lock

- Stats on slides must use `2025` or newer data unless the slide explicitly says `latest available`
- Prefer user surveys, official company reports, and official product/company posts over general press summaries
- Source citations go in `manifest.json` only — never on the slide itself

### Identity-safe cover rule

When the user is visible in the selected photo:
- preserve the user as a readable part of the frame
- do not solve cover text collisions by cropping the user out
- if multiple faces appear, ensure the user is clearly the focal subject through composition and crop — do not add identity markers or labels

Subject protection:
- before placing text, map the person's face and body position in the frame
- text blocks must not overlap the face
- text blocks must not cover more than 20% of the visible body
- if the subject is centered, text goes to the extreme top or bottom edge
- document the safe zone choice in the manifest as `subject_zone`

---

## Hard Photo Scope

Allowed photo operations:
- crop and reposition for 4:5
- soft blur background or blur duplicate layer
- light correction: brightness, contrast, warmth, darkening
- translucent veil behind text
- local masking only to keep text readable
- export of approved photo assets for cover and up to 2 photo-led slides

Forbidden photo operations:
- full redraw
- artistic restyle
- face replacement
- age, body, clothing, or background replacement
- beauty retouch
- fake bokeh or ad-like glamour edits

---

## Workflow Overview

1. Run the mandatory kickoff
2. Ingest the attached or local photos
3. Analyze the photos with the selection rubric
4. Build a shortlist
5. Stop for approval
6. Derive approved assets
7. Assemble the HTML carousel and output bundle

---

## Step 1: Mandatory Kickoff

Before generating any V2 carousel, **always ask these 2 questions first**:

### Question 1: Тон карусели

Предложи пользователю выбрать тон:

| Тон | Описание |
|-----|----------|
| 🔬 Научный | Сухие факты, цифры, минимум эмоций |
| 📚 Обучающий | Пошаговые объяснения, «как это работает» |
| 🤝 Дружеский | Простой язык, «ты»-обращение, примеры из жизни |
| 🚀 Мотивирующий | Энергичный, с акцентом на действие и результат |

### Question 2: Цветовая гамма

Предложи 5 вариантов палитры. Один из них **всегда** должен быть тёплый кремовый (`#F5F0E8` — как фон Claude). Примеры:

| Палитра | BRAND_PRIMARY | LIGHT_BG | DARK_BG | Настроение |
|---------|--------------|----------|---------|------------|
| 🍊 Тёплый песочный | `#c17a3a` | `#f0ebe3` | `#141210` | Уверенность, премиум |
| 🌿 Зелёный свежий | `#1e8c5a` | `#eef0ec` | `#0e1412` | Рост, финансы, экология |
| 🌊 Холодный синий | `#2563eb` | `#f0f4f8` | `#0f172a` | Технологии, доверие |
| 🍷 Бордовый глубокий | `#9b2c2c` | `#faf5f5` | `#1a1212` | Серьёзность, элегантность |
| ☁️ Тёплый кремовый | `#8b7355` | `#F5F0E8` | `#1a1918` | Нейтральный, мягкий |

Пользователь может выбрать один из предложенных или дать свой цвет. Из одного `BRAND_PRIMARY` выводится вся палитра (см. Step 1b: Color System).

### Additional kickoff inputs

Также уточни (если не очевидно из запроса):

1. `photo source` — вложения, локальная папка, или оба
2. `photo usage mode` — только обложка / обложка + 1 фото-слайд / обложка + 2 фото-слайда
3. `locked photos` — есть ли конкретное фото, которое обязательно использовать

Default assumptions if the user is vague:
- `photo usage mode = cover only`
- no locked photos
- тон = дружеский
- палитра = тёплый песочный

---

## Step 1b: Derive the Full Color System

From a single `BRAND_PRIMARY` color, derive the complete palette:

```
BRAND_PRIMARY  — основной акцент (прогресс-бар, иконки, теги, stat-value)
BRAND_LIGHT    — осветлённый на ~20% (теги на тёмном фоне, пилюли)
BRAND_DARK     — затемнённый на ~30% (текст CTA, якорь градиента)
LIGHT_BG       — тёплый/холодный off-white фон (НИКОГДА чистый #fff)
LIGHT_BORDER   — чуть темнее LIGHT_BG (разделители, обводки карточек)
DARK_BG        — почти чёрный с лёгким оттенком бренда
```

### Temperature rules

- Тёплый primary (оранжевый, коричневый, бордовый) → LIGHT_BG = тёплый кремовый, DARK_BG = `#1A1918`
- Холодный primary (синий, зелёный, фиолетовый) → LIGHT_BG = серо-белый, DARK_BG = `#0F172A`

### Brand gradient

```css
background: linear-gradient(165deg, {BRAND_DARK} 0%, {BRAND_PRIMARY} 50%, {BRAND_LIGHT} 100%);
```

### CSS variable mapping

Map all 6 tokens to CSS variables in `:root`:

```css
:root {
  --bg-cream: {LIGHT_BG};
  --bg-warm: {slightly darker LIGHT_BG};
  --bg-deep: {DARK_BG};
  --bg-ink: {slightly lighter DARK_BG};
  --accent: {BRAND_PRIMARY};
  --accent-soft: {BRAND_LIGHT};
  --text-dark: {derived from DARK_BG};
  --text-light: {derived from LIGHT_BG};
  --muted-dark: rgba({text-dark}, 0.68);
  --muted-light: rgba({text-light}, 0.72);
  --card-light: rgba(255, 255, 255, 0.76);
  --card-dark: rgba(255, 255, 255, 0.08);
  --stroke-light: rgba({text-dark}, 0.1);
  --stroke-dark: rgba(255, 255, 255, 0.1);
}
```

### Adaptive element colors by slide background

| Element | Light slide | Dark slide | Gradient slide |
|---------|------------|------------|----------------|
| Progress track | `rgba(0,0,0,0.08)` | `rgba(255,255,255,0.12)` | `rgba(255,255,255,0.12)` |
| Progress fill | `var(--accent)` | `#fff` | `#fff` |
| Progress label | `rgba(0,0,0,0.3)` | `rgba(255,255,255,0.4)` | `rgba(255,255,255,0.4)` |
| Arrow bg | `rgba(0,0,0,0.04)` | `rgba(255,255,255,0.06)` | `rgba(255,255,255,0.06)` |
| Arrow stroke | `rgba(0,0,0,0.25)` | `rgba(255,255,255,0.35)` | `rgba(255,255,255,0.35)` |
| Eyebrow | `.eyebrow.dark` | `.eyebrow.light` | `.eyebrow.light` |
| Chip | `.chip.dark` | `.chip.light` | `.chip.light` |
| Stat card | `.stat-card.light` | `.stat-card.dark` | `.stat-card.dark` |
| Note card | `.note-card.light` | `.note-card.dark` | `.note-card.dark` |

### Standard slide background sequence

```
Slide 1 (Cover)     — DARK_BG with photo
Slide 2             — LIGHT_BG (or gradient from LIGHT_BG)
Slide 3             — DARK_BG (or gradient from DARK_BG)
Slide 4             — LIGHT_BG
Slide 5             — DARK_BG
...alternate...
Last slide (CTA)    — LIGHT_BG with soft brand gradient
```

Always alternate light/dark. Never place two light or two dark slides in a row.

---

## Step 2: Ingest

For each run, create a run bundle with this structure:

```text
run/
├── carousel.html
├── manifest.json
├── review-sheet.html
└── assets/
    ├── originals/
    ├── selected/
    └── derived/
```

Ingest rules:
- copy the original photos into `assets/originals/`
- normalize filenames to stable, readable ids
- preserve originals untouched
- treat EXIF and timestamps as optional context, not as design truth

---

## Step 3: Analyze — Photo Selection Rubric

Score each photo before assigning it to the cover or an inner slide. Pick photos that can survive a 4:5 crop and still leave space for typography.

### Score Each Photo On 1-5

**1. Sharpness**
- `5`: clear subject, no visible blur, works for cover
- `3`: acceptable for support slide
- `1`: soft or noisy enough to reject

**2. Vertical Suitability**
- `5`: already vertical or crops cleanly into 4:5
- `3`: horizontal but salvageable
- `1`: crop destroys the scene

**3. Text Space**
- `5`: clear quiet area for headline/subtitle
- `3`: text possible with veil or blur
- `1`: no safe text zone

**4. Subject Placement**
- `5`: subject sits away from likely text block
- `3`: subject overlaps one text option but can still work
- `1`: subject occupies every usable text area

**5. Background Noise**
- `5`: clean background, easy readability
- `3`: manageable with veil
- `1`: too busy for a cover

**6. Emotional Strength**
- `5`: strong emotional pull, ideal for cover
- `3`: useful as a supporting memory or story frame
- `1`: technically usable but emotionally flat

**7. Subject Zone Compatibility**
- `5`: person is clearly off-center; large clean zone available for text without touching the person
- `3`: person is centered but top or bottom edge has enough room for a compact text block
- `1`: person fills the frame with no zone safe for text without covering the face or body

### Role Assignment

- `cover_candidate`: emotional strength + safe text space + face/body readable after crop
- `support_candidate`: meaningful + works as side crop, framed block, or inner slide visual
- `background_only`: emotionally relevant but too busy or weak for headline overlay; works as blur background
- `reject`: breaks under crop, no readable subject, unavoidable text collisions

### Selection Policy

- Always pick the best emotional photo that still leaves room for text
- Do not choose a cover only because it is technically clean if it feels emotionally flat
- Do not choose the most emotional photo if it becomes unreadable under a 4:5 crop
- For large archives, prefer 3-5 shortlisted photos max

---

## Step 4: Shortlist And Approval Gate

Approval is mandatory before final assembly.

V2 must create a shortlist preview:
- 1 strongest cover candidate
- up to 2 support candidates for inner slides
- optional fallbacks

The preview must show or record:
- selected filename or photo id
- intended role
- suggested crop direction
- whether blur/veil is planned
- whether the photo is strong enough for full-slide use or only as support

Do not assemble the final carousel until the user approves the shortlist.

If the user does not approve:
- revise the shortlist
- or reduce photo usage
- or fall back to cover only

---

## Step 5: Derive Approved Assets

After approval, prepare these assets as needed:
- `cover-main`
- `cover-bg-blur`
- `slide-photo-01`
- `slide-photo-02`
- optional veil or local mask helpers

Derived asset rules:
- keep the original subject recognizable
- keep blur soft and intentional
- use overlays to improve text contrast before changing the image itself
- never distort the face or body
- if a photo still does not support readable text after crop and veil, choose another photo or move the photo to an inner slide

Default treatment stack:
- crop
- reposition
- mild blur duplicate background when needed
- dark or light veil under text
- light correction only

---

## Step 6: Assemble The Carousel

Use the component library and layout shells below on every slide.
Run the readability & density lock before finalizing any draft.

Photo usage rules:
- use 1 real photo on the cover by default
- use at most 2 photo-led inner slides unless the user explicitly asks for more
- never force a weak photo into a full slide
- if a photo is not strong enough, use it as a side crop, framed card, or background-only layer
- if the archive is weak, keep photos on the cover only and let the rest of the carousel follow V1 patterns

For non-photo slides, keep the V1 behavior:
- fresh stats only
- simple Russian
- no long em dash
- no 1-2 word body sentences
- safe top and bottom layout
- balanced center composition
- source citations in manifest only, never on slides

---

## Photo Cover Composition

Use this section whenever the first slide contains a real photo.

### Cover Objective

The cover must feel alive and personal while keeping the headline readable in one glance.

### Preferred Cover Layout

1. One dominant approved photo
2. One headline (the only primary text element)
3. One short subtitle or framing idea (the only secondary text element)
4. One readability layer if needed (veil, gradient, blur)
5. NO chips, tags, eyebrow labels, support copy, or hero-note

### Readability Layers

Use the lightest tool that solves the problem:

1. Reposition the crop
2. Narrow the text block
3. Add a soft veil behind text
4. Add a blur duplicate background or dark gradient
5. Switch cover photo

Do not jump straight to a heavy blur.

### Safe Text Placement

Never place text:
- directly on eyes
- on the most expressive part of a face
- over strong contrast edges
- over patterned clutter if a clean zone exists elsewhere

Preferred headline zones:
- upper-left
- upper-right
- lower-left

Use center text only if the image has a natural quiet center.

When the main subject is a person:
- prefer the zone farthest from the face
- if the person is in the center-to-lower frame, place text at the very top
- if the person is in the upper frame, place text at the very bottom
- never force center text when it would overlay the person

### Subject Protection

Before placing text on the cover, analyze the photo to determine:
- where the main person's face is located
- what percentage of the frame the person's body occupies
- which quadrants are free from the person

Rules:
- never place text over the person's face
- never cover more than 20% of the person's visible body with text or panels
- if the person is centered, use the extreme top or extreme bottom for text
- if the person is off-center, use the opposite side for the text block
- the person must remain the dominant visual element after text is placed
- document the chosen safe zone in the manifest as `subject_zone`

### Overlay Guidance

**Dark veil** — use when the photo is bright or noisy behind white text.
**Light translucent panel** — use when the photo is dark and the design wants a lighter editorial feel.
**Blur duplicate background** — use when the original crop is too tight or when side margins need atmosphere.

### Blur Guidance

Blur should:
- soften the conflict between image and text
- preserve the emotional reading of the photo
- stay subtle enough that the original image still feels real

Blur should not:
- turn the cover into a fake cinematic poster
- become the main visual story

### Default Cover Rule

If there is any conflict between visual drama and readability, choose readability.

---

## Photo Slide Patterns

Use these patterns for inner slides that contain approved real photos.

### General Rule

A photo slide should earn its place. If it does not add meaning, keep the slide in the V1 text/data format.

### Pattern 1: Full Photo With Text Block

Use when the photo is strong, crops well to 4:5, and has a clean zone for text.
- one dominant photo only
- text block stays compact
- add veil or blur only if needed

### Pattern 2: Side Crop With Editorial Text

Use when the photo matters but does not support full-slide text overlay.
- photo occupies one side or lower section
- text stays on a clean solid or softly veiled surface
- good for story slides and emotional transitions

### Pattern 3: Framed Photo Card

Use when the photo is meaningful but compositionally weak.
- place the photo inside a rounded card
- keep the rest of the slide in the V1 visual language
- best for quote, memory, or lesson slides

### Pattern 4: Background Blur Support

Use when the photo should be felt but not fully read.
- use the real image as a softened backdrop
- keep the actual readable content in front
- avoid over-darkening the image until it looks generic

### Inner Slide Limits

- default maximum: 2 photo-led inner slides
- do not repeat the same treatment on every photo slide
- keep the rest of the carousel visually consistent with V1

### When To Downgrade

Downgrade a photo from full-slide to support use when:
- text sits on the face
- crop kills the subject
- background stays noisy even after light veil
- the slide becomes too decorative and stops communicating clearly

---

## Text Over Photo Rules

Readability wins over drama.

1. First improve text placement
2. Then add veil or blur
3. Then reduce text width or move the block
4. Only after that, replace the selected photo

Do not solve text collisions with heavy image processing.

---

## Component Library & Templates

Use these exact templates when building slides. They ensure visual consistency, correct spacing, and proper adaptation to light/dark backgrounds.

### CRITICAL: Slide Container Template

Every single slide MUST use this exact wrapper structure. The `overflow:hidden` on the inner div is a hard safety net that prevents content from bleeding into the progress bar zone. Never remove it.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:28px;left:36px;right:36px;bottom:52px;min-height:0;display:flex;flex-direction:column;overflow:hidden;">
    <!-- ALL visible content goes here -->
  </div>
  <!-- Progress bar (position:absolute, sits outside the content flow) -->
  <!-- Swipe arrow (position:absolute, sits outside the content flow) -->
</div>
```

Key points:
- `bottom:52px` — creates a true no-content zone above the progress bar
- `min-height:0` + `overflow:hidden` — prevents flex children from pushing past the container and clips anything that still tries
- Progress bar and swipe arrow use `position:absolute` and live OUTSIDE the content div
- The content div uses `flex:1` to fill available space, and `flex-direction:column` for vertical stacking

Deprecated pattern (do NOT use):

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="flex:1;display:flex;flex-direction:column;justify-content:flex-end;padding:0 36px 52px;">
```

### Palette Continuity Rules

- Keep one anchor hue family across the whole carousel
- Reuse one `LIGHT_BG`, one `DARK_BG`, and one softened gradient instead of inventing new backgrounds per slide
- Solve repetition with layout variation and contrast, not with unrelated colors
- Use gradients sparingly: usually one content slide plus the CTA
- If two adjacent slides feel too far apart, soften saturation before changing hue

### Progress Bar & Swipe Arrow

#### Progress Bar (every slide, bottom)

```javascript
function progressBar(index, total, isLightSlide) {
  const pct = ((index + 1) / total) * 100;
  const trackColor = isLightSlide ? 'rgba(0,0,0,0.08)' : 'rgba(255,255,255,0.12)';
  const fillColor = isLightSlide ? BRAND_PRIMARY : '#fff';
  const labelColor = isLightSlide ? 'rgba(0,0,0,0.3)' : 'rgba(255,255,255,0.4)';
  return `<div style="position:absolute;bottom:0;left:0;right:0;padding:16px 28px 20px;z-index:10;display:flex;align-items:center;gap:10px;">
    <div style="flex:1;height:3px;background:${trackColor};border-radius:2px;overflow:hidden;">
      <div style="height:100%;width:${pct}%;background:${fillColor};border-radius:2px;"></div>
    </div>
    <span style="font-size:11px;color:${labelColor};font-weight:500;">${index + 1}/${total}</span>
  </div>`;
}
```

Progress bar sizing: track `6px` height, label `20px` font-size; shell bottom `72px` to accommodate; padding `18px 44px 22px`.

#### Swipe Arrow (every slide except last)

```javascript
function swipeArrow(isLightSlide) {
  const bg = isLightSlide ? 'rgba(0,0,0,0.06)' : 'rgba(255,255,255,0.08)';
  const stroke = isLightSlide ? 'rgba(0,0,0,0.25)' : 'rgba(255,255,255,0.35)';
  return `<div style="position:absolute;right:0;top:0;bottom:0;width:48px;z-index:9;display:flex;align-items:center;justify-content:center;background:linear-gradient(to right,transparent,${bg});">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
      <path d="M9 6l6 6-6 6" stroke="${stroke}" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
  </div>`;
}
```

### Safe Layout Shells

#### Standard content shell

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:28px;left:36px;right:36px;bottom:52px;min-height:0;display:flex;flex-direction:column;overflow:hidden;">
    <!-- regular content -->
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

#### Centered hero / CTA shell

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:28px;left:36px;right:36px;bottom:52px;min-height:0;display:flex;flex-direction:column;align-items:center;justify-content:center;overflow:hidden;text-align:center;">
    <!-- centered content -->
  </div>
  {progressBar}
</div>
```

#### Bottom-aligned dense shell

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:28px;left:36px;right:36px;bottom:52px;min-height:0;display:flex;flex-direction:column;justify-content:flex-end;overflow:hidden;">
    <!-- dense content -->
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

If content still feels tight, shorten copy or remove one secondary component. Never reduce the bottom safe area.

#### Headline-safe dense shell

Use on slides where the heading must stay visible while proof blocks fill the bottom half.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:28px;left:36px;right:36px;bottom:52px;min-height:0;display:flex;flex-direction:column;overflow:hidden;">
    <div style="flex-shrink:0;">
      <!-- label -->
      <!-- heading -->
      <!-- short intro -->
    </div>
    <div style="display:flex;flex-direction:column;gap:10px;margin-top:auto;">
      <!-- 1-2 proof blocks max -->
    </div>
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

Rules:
- Keep the heading block outside the bottom-aligned support stack
- The top copy block must use `flex-shrink:0`
- Limit the support stack to 2 major blocks on dense slides
- If the heading starts clipping, remove the lowest-priority support block instead of compressing the top copy

#### Balanced headline shell

Use when the slide has one main proof block or when the center starts looking empty after overflow cleanup.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:28px;left:36px;right:36px;bottom:52px;min-height:0;display:flex;flex-direction:column;justify-content:center;gap:18px;overflow:hidden;">
    <div style="flex-shrink:0;">
      <!-- label -->
      <!-- heading -->
      <!-- short intro -->
    </div>

    <div style="display:flex;flex-wrap:wrap;gap:8px 8px;">
      <!-- 2-3 compact bridge chips -->
    </div>

    <div style="display:flex;flex-direction:column;gap:10px;">
      <!-- 1 main proof block -->
    </div>
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

Use it when:
- only one proof block remains
- the main heading already takes a lot of vertical space
- a bottom-pinned support block creates a dead empty middle

Rules:
- Do not pin the support block to the bottom with `margin-top:auto`
- Use one slim bridge row between intro and proof
- Keep the bridge row lighter than the main proof block
- Prefer chips, mini bullets, or a source strip over another heavy card

#### Spread evidence shell

Use when a slide needs strong top copy, a visible bridge, and a lower proof block with no dead space.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:28px;left:36px;right:36px;bottom:52px;min-height:0;display:flex;flex-direction:column;justify-content:space-between;gap:18px;overflow:hidden;">
    <div style="flex-shrink:0;">
      <!-- label -->
      <!-- heading -->
      <!-- short intro -->
    </div>

    <div style="display:flex;flex-direction:column;gap:10px;">
      <!-- stat band or bridge chips -->
    </div>

    <div style="display:flex;flex-direction:column;gap:12px;">
      <!-- proof cards / comparison blocks -->
    </div>
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

Use it when:
- the first draft looked too centered
- the center must carry a stat
- the lower proof needs support from a middle connector

#### Bridge filler strip

Use this to connect the top copy and the proof block without making the slide too heavy.

```html
<div style="display:flex;flex-wrap:wrap;gap:8px;">
  <span class="sans" style="font-size:11px;padding:7px 10px;border-radius:999px;background:{chipBg};color:{chipText};">акции</span>
  <span class="sans" style="font-size:11px;padding:7px 10px;border-radius:999px;background:{chipBg};color:{chipText};">облигации</span>
  <span class="sans" style="font-size:11px;padding:7px 10px;border-radius:999px;background:{chipBg};color:{chipText};">фонды</span>
</div>
```

Use bridge fillers for: `что внутри`, `кому подходит`, `по правилам 2026`, `что проверить перед покупкой`. Do not use a bridge filler as random decoration. It must complete the story started in the heading or intro.

#### Overflow budget fallback

If a slide still exceeds the usable height:
- Remove the last optional block first
- Then tighten support-block padding
- Then tighten support-stack gap
- Never allow a visible card to sit behind the progress bar
- After cleanup, check for a dead center gap. If one appears, switch to the balanced headline shell or insert a bridge filler strip

---

### Stat Highlight Block

Big number with left accent border. **Use minimum 2 per carousel.**

```html
<div style="background:{cardBg};border-left:4px solid {BRAND_PRIMARY};border-radius:12px;padding:20px 24px;margin:16px 0;">
  <div class="serif" style="font-size:48px;font-weight:800;letter-spacing:-1px;color:{textColor};line-height:1.1;">
    {STAT_VALUE}
  </div>
  <div class="sans" style="font-size:13px;color:{mutedColor};margin-top:8px;line-height:1.4;">
    {Description}
  </div>
</div>
```

**Color adaptation:**
- Light slides: `cardBg = rgba(0,0,0,0.04)`, `textColor = DARK_BG`, `mutedColor = #8A8580`
- Dark slides: `cardBg = rgba(255,255,255,0.08)`, `textColor = #fff`, `mutedColor = rgba(255,255,255,0.5)`
- Gradient slides: `cardBg = rgba(0,0,0,0.15)`, `textColor = #fff`, `mutedColor = rgba(255,255,255,0.6)`

---

### Case Study Block

Real-world example card with labeled context. **Use minimum 1 per carousel.**

```html
<div style="background:{cardBg};border-radius:12px;padding:16px 20px;margin:12px 0;">
  <div class="sans" style="font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:2px;color:{labelColor};margin-bottom:8px;">
    {LABEL}
  </div>
  <div class="sans" style="font-size:14px;color:{textColor};line-height:1.5;">
    {Case description with company name, specific numbers, outcome}
  </div>
</div>
```

**Labels to use:** `REAL EXAMPLE`, `CASE STUDY`, `USE CASE: {ROLE}`, `EXAMPLE: {PROFESSION}`

---

### Entity / Company Card

For carousels that list multiple items (companies, tools, assets, people). Keep identical structure across all entity slides.

**IMPORTANT:** This is the component most prone to overflow. The content MUST fit within the slide. Use the content budget below strictly.

```html
<!-- Note: this goes INSIDE the slide container's inner div (which already has overflow:hidden and padding-bottom:52px) -->
<div style="flex:1;display:flex;flex-direction:column;position:relative;">
  <!-- Decorative background number -->
  <div style="position:absolute;top:-8px;right:-8px;font-family:'Playfair Display',Georgia,serif;font-size:140px;font-weight:800;color:{BRAND_PRIMARY};opacity:0.08;line-height:1;pointer-events:none;user-select:none;">
    {NN}
  </div>
  <!-- Category label -->
  <span class="sans" style="display:inline-block;font-size:11px;font-weight:600;letter-spacing:2px;text-transform:uppercase;color:{labelColor};margin-bottom:12px;">FUND #{N}</span>
  <!-- Icon -->
  <div style="width:56px;height:56px;background:{iconBg};border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:28px;margin-bottom:12px;">
    {EMOJI}
  </div>
  <!-- Ticker badge -->
  <div style="display:inline-flex;align-items:center;gap:6px;background:{badgeBg};border-radius:20px;padding:4px 14px;margin-bottom:10px;width:fit-content;">
    <span style="color:{BRAND_PRIMARY};font-size:8px;">&#9679;</span>
    <span class="sans" style="font-size:12px;font-weight:600;color:{BRAND_PRIMARY};">{TICKER}</span>
  </div>
  <!-- Entity name — MAX 1 LINE -->
  <div class="serif" style="font-size:26px;font-weight:700;color:{textColor};margin-bottom:6px;line-height:1.15;">
    {ENTITY_NAME}
  </div>
  <!-- Description — MAX 2-3 LINES (~120 chars) -->
  <div class="sans" style="font-size:14px;color:{mutedColor};line-height:1.5;margin-bottom:14px;">
    {Short description}
  </div>
  <!-- Info block — MAX 3 LINES (~130 chars) -->
  <div style="background:{infoBg};border-radius:12px;padding:14px 18px;margin-bottom:10px;">
    <div class="sans" style="font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:2px;color:{BRAND_PRIMARY};margin-bottom:5px;">
      {INFO_LABEL}
    </div>
    <div class="sans" style="font-size:13px;color:{textColor};line-height:1.5;">
      {Why this entity matters — keep concise}
    </div>
  </div>
  <!-- OPTIONAL: 1 icon bullet OR 1 percentage bar — NOT both. Only add if space allows. -->
  <div style="display:flex;align-items:flex-start;gap:10px;margin-top:auto;">
    <div style="font-size:16px;flex-shrink:0;">✅</div>
    <div>
      <div class="sans" style="font-size:13px;font-weight:700;color:{textColor};">{Short title}</div>
      <div class="sans" style="font-size:12px;color:{mutedColor};margin-top:1px;">{One line}</div>
    </div>
  </div>
</div>
```

**Content budget for entity cards (prevents overflow):**
- Category label: 1 line
- Icon: fixed 56px
- Ticker: 1 line
- Name: 1 line max
- Description: 2-3 lines max (~120 characters)
- Info block: label + 2-3 lines max (~130 characters)
- Optional extra: 1 icon bullet OR 1 percentage bar — never both
- If you add a case study block, remove the icon bullet AND shorten the description to 2 lines

**Info labels:** `WHY INTERESTING`, `KEY ADVANTAGE`, `GROWTH DRIVER`, `UNIQUE VALUE`

**Color adaptation:**
- Light: `iconBg = rgba(BRAND_PRIMARY, 0.1)`, `badgeBg = rgba(BRAND_PRIMARY, 0.08)`, `infoBg = rgba(0,0,0,0.04)`
- Dark: `iconBg = rgba(BRAND_PRIMARY, 0.15)`, `badgeBg = rgba(BRAND_PRIMARY, 0.12)`, `infoBg = rgba(255,255,255,0.06)`

**Spacing rule:** The emoji icon must sit immediately below the category label (max 12px gap). The decorative number in the top-right fills the visual void. Never leave the top 25% of an entity slide empty.

---

### Icon Bullet Point

Emoji + bold title + subtitle. Use 2-3 at the bottom of any slide to fill remaining vertical space.

```html
<div style="display:flex;align-items:flex-start;gap:12px;margin:10px 0;">
  <div style="font-size:20px;flex-shrink:0;margin-top:2px;">{EMOJI}</div>
  <div>
    <div class="sans" style="font-size:15px;font-weight:700;color:{textColor};">{Title}</div>
    <div class="sans" style="font-size:13px;color:{mutedColor};margin-top:2px;">{Subtitle}</div>
  </div>
</div>
```

---

### Comparison Cards

Two stacked cards showing contrasting approaches, types, or before/after states.

```html
<!-- Type 1 card -->
<div style="background:{lightCardBg};border-radius:12px;padding:16px 20px;margin-bottom:10px;">
  <div class="sans" style="font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:2px;color:{mutedColor};margin-bottom:6px;">
    {TYPE_1_LABEL}
  </div>
  <div class="sans" style="font-size:14px;color:{textColor};line-height:1.5;">{Description}</div>
</div>
<!-- Type 2 card (accented) -->
<div style="background:{darkCardBg};border-radius:12px;padding:16px 20px;">
  <div class="sans" style="font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:2px;color:{accentLabel};margin-bottom:6px;">
    {TYPE_2_LABEL}
  </div>
  <div class="sans" style="font-size:14px;color:{lightText};line-height:1.5;">{Description}</div>
</div>
```

---

### Grid Layout 2x2

For comparison, overview, or multi-item slides. Each cell must have a title AND at least 2 lines of detail.

```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:16px 0;">
  <div style="background:{cardBg};border-radius:12px;padding:16px;">
    <div class="serif" style="font-size:18px;font-weight:700;color:{textColor};margin-bottom:4px;">{Title}</div>
    <div class="sans" style="font-size:12px;color:{mutedColor};line-height:1.4;">{Detail line 1}<br>{Detail line 2}<br>{Detail line 3}</div>
  </div>
  <div style="background:{cardBg};border-radius:12px;padding:16px;">
    <div class="serif" style="font-size:18px;font-weight:700;color:{textColor};margin-bottom:4px;">{Title}</div>
    <div class="sans" style="font-size:12px;color:{mutedColor};line-height:1.4;">{Detail line 1}<br>{Detail line 2}<br>{Detail line 3}</div>
  </div>
  <div style="background:{cardBg};border-radius:12px;padding:16px;">
    <div class="serif" style="font-size:18px;font-weight:700;color:{textColor};margin-bottom:4px;">{Title}</div>
    <div class="sans" style="font-size:12px;color:{mutedColor};line-height:1.4;">{Detail line 1}<br>{Detail line 2}<br>{Detail line 3}</div>
  </div>
  <div style="background:{cardBg};border-radius:12px;padding:16px;">
    <div class="serif" style="font-size:18px;font-weight:700;color:{textColor};margin-bottom:4px;">{Title}</div>
    <div class="sans" style="font-size:12px;color:{mutedColor};line-height:1.4;">{Detail line 1}<br>{Detail line 2}<br>{Detail line 3}</div>
  </div>
</div>
```

---

### Strikethrough Pills

"What's being replaced" on problem slides.

```html
<div style="display:flex;flex-wrap:wrap;gap:8px;margin:16px 0;">
  <span style="font-size:11px;padding:5px 12px;border:1px solid rgba(255,255,255,0.1);border-radius:20px;color:#6B6560;text-decoration:line-through;">{Old thing 1}</span>
  <span style="font-size:11px;padding:5px 12px;border:1px solid rgba(255,255,255,0.1);border-radius:20px;color:#6B6560;text-decoration:line-through;">{Old thing 2}</span>
  <span style="font-size:11px;padding:5px 12px;border:1px solid rgba(255,255,255,0.1);border-radius:20px;color:#6B6560;text-decoration:line-through;">{Old thing 3}</span>
</div>
```

---

### Tag Pills

Feature labels, options, or categories.

```html
<div style="display:flex;flex-wrap:wrap;gap:8px;margin:16px 0;">
  <span class="sans" style="font-size:11px;padding:5px 12px;background:{pillBg};border-radius:20px;color:{pillColor};">{Label}</span>
</div>
```

- Dark slides: `pillBg = rgba(255,255,255,0.06)`, `pillColor = BRAND_LIGHT`
- Light slides: `pillBg = rgba(0,0,0,0.06)`, `pillColor = DARK_BG`

---

### Quote / Prompt Box

For example inputs, quotes, or testimonials.

```html
<div style="padding:16px;background:rgba(0,0,0,0.15);border-radius:12px;border:1px solid rgba(255,255,255,0.08);">
  <p class="sans" style="font-size:13px;color:rgba(255,255,255,0.5);margin-bottom:6px;">{Label}</p>
  <p class="serif" style="font-size:15px;color:#fff;font-style:italic;line-height:1.4;">"{Quote text}"</p>
</div>
```

---

### Feature List

Icon + label + description rows. Use 3-4 per feature/benefit slide.

```html
<div style="display:flex;align-items:flex-start;gap:14px;padding:10px 0;border-bottom:1px solid {LIGHT_BORDER};">
  <span style="color:{BRAND_PRIMARY};font-size:15px;width:18px;text-align:center;">{icon}</span>
  <div>
    <span class="sans" style="font-size:14px;font-weight:600;color:{DARK_BG};">{Label}</span><br>
    <span class="sans" style="font-size:12px;color:#8A8580;">{Description}</span>
  </div>
</div>
```

---

### Numbered Steps

For workflow or how-to slides.

```html
<div style="display:flex;align-items:flex-start;gap:16px;padding:14px 0;border-bottom:1px solid {LIGHT_BORDER};">
  <span class="serif" style="font-size:26px;font-weight:300;color:{BRAND_PRIMARY};min-width:34px;line-height:1;">01</span>
  <div>
    <span class="sans" style="font-size:14px;font-weight:600;color:{DARK_BG};">{Step title}</span><br>
    <span class="sans" style="font-size:12px;color:#8A8580;">{Step description}</span>
  </div>
</div>
```

---

### Mini Data Visualizations

#### Percentage Bar

For adoption rates, market shares, completion metrics.

```html
<div style="margin:12px 0;">
  <div style="display:flex;justify-content:space-between;margin-bottom:6px;">
    <span class="sans" style="font-size:13px;color:{textColor};">{Label}</span>
    <span class="sans" style="font-size:13px;font-weight:700;color:{BRAND_PRIMARY};">{value}%</span>
  </div>
  <div style="height:8px;background:{trackBg};border-radius:4px;overflow:hidden;">
    <div style="height:100%;width:{value}%;background:{BRAND_PRIMARY};border-radius:4px;"></div>
  </div>
</div>
```
- Light: `trackBg = rgba(0,0,0,0.08)` / Dark: `trackBg = rgba(255,255,255,0.12)`

#### Comparison Bars

For before/after or two-value contrasts.

```html
<div style="display:flex;gap:16px;align-items:flex-end;margin:16px 0;height:120px;">
  <div style="flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;">
    <div style="width:100%;height:{h1}px;background:{BRAND_LIGHT};border-radius:8px 8px 0 0;"></div>
    <div class="sans" style="font-size:12px;font-weight:700;margin-top:8px;color:{textColor};">{Label 1}</div>
    <div class="serif" style="font-size:20px;font-weight:800;color:{BRAND_PRIMARY};">{Value 1}</div>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;">
    <div style="width:100%;height:{h2}px;background:{BRAND_PRIMARY};border-radius:8px 8px 0 0;"></div>
    <div class="sans" style="font-size:12px;font-weight:700;margin-top:8px;color:{textColor};">{Label 2}</div>
    <div class="serif" style="font-size:20px;font-weight:800;color:{BRAND_PRIMARY};">{Value 2}</div>
  </div>
</div>
```

#### Progress Ring (SVG)

For single percentage emphasis. Max 1 per carousel.

```html
<div style="position:relative;width:80px;height:80px;">
  <svg viewBox="0 0 36 36" style="width:80px;height:80px;transform:rotate(-90deg);">
    <circle cx="18" cy="18" r="15.5" fill="none" stroke="{trackBg}" stroke-width="3"/>
    <circle cx="18" cy="18" r="15.5" fill="none" stroke="{BRAND_PRIMARY}" stroke-width="3"
      stroke-dasharray="{value}, 100" stroke-linecap="round"/>
  </svg>
  <div style="position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',Georgia,serif;font-size:20px;font-weight:800;color:{textColor};">
    {value}%
  </div>
</div>
```

**Rule:** Use at least 1 data visualization per carousel.

---

### Decorative Elements

#### Accent Line

Horizontal divider between content sections.
```html
<div style="width:40px;height:4px;background:{BRAND_PRIMARY};border-radius:2px;margin:16px 0;"></div>
```

#### Large Background Number

Oversized decorative number for entity card slides.
```html
<div style="position:absolute;top:20px;right:28px;font-family:'Playfair Display',Georgia,serif;font-size:140px;font-weight:800;color:{BRAND_PRIMARY};opacity:0.08;line-height:1;pointer-events:none;user-select:none;">
  {NUMBER}
</div>
```

#### Dot Pattern

Subtle texture for empty corners. Max 2 per carousel.
```html
<div style="position:absolute;{position};opacity:0.06;">
  <svg width="60" height="60" viewBox="0 0 60 60">
    <circle cx="10" cy="10" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="30" cy="10" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="50" cy="10" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="10" cy="30" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="30" cy="30" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="50" cy="30" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="10" cy="50" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="30" cy="50" r="3" fill="{BRAND_PRIMARY}"/>
    <circle cx="50" cy="50" r="3" fill="{BRAND_PRIMARY}"/>
  </svg>
</div>
```

#### Color Swatches

For branding or customization slides.
```html
<div style="width:32px;height:32px;border-radius:8px;background:{color};border:1px solid rgba(255,255,255,0.08);"></div>
```

---

### Logo Lockup

Brand icon + name for first and last slides.

```html
<div style="display:flex;align-items:center;gap:12px;margin-bottom:24px;">
  <div style="width:44px;height:44px;background:{BRAND_LIGHT};border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:20px;font-weight:800;color:{BRAND_PRIMARY};">
    {LOGO_OR_INITIAL}
  </div>
  <div style="font-family:'Playfair Display',Georgia,serif;font-size:16px;font-weight:700;color:{textColor};letter-spacing:0.5px;">
    {BRAND_NAME}
  </div>
</div>
```

---

### CTA Button

Final slide only.

```html
<div style="display:inline-flex;align-items:center;gap:8px;padding:12px 28px;background:{LIGHT_BG};color:{BRAND_DARK};font-family:'Avenir Next','Segoe UI',sans-serif;font-weight:600;font-size:14px;border-radius:28px;">
  {CTA text}
</div>
```

---

### Tag / Category Labels

#### Standard tag
```html
<span class="sans" style="display:inline-block;font-size:10px;font-weight:600;letter-spacing:2px;color:{color};margin-bottom:16px;">{TAG TEXT}</span>
```
- Light slides: `color = BRAND_PRIMARY`
- Dark slides: `color = BRAND_LIGHT`
- Gradient slides: `color = rgba(255,255,255,0.6)`

#### Numbered category label
```html
<span class="sans" style="display:inline-block;font-size:11px;font-weight:600;letter-spacing:2px;text-transform:uppercase;color:{BRAND_PRIMARY};margin-bottom:16px;">CATEGORY #{N}</span>
```

---

## Recommended Sequences

### 7-slide carousel (product/service)
```
1. Hero (light) — hook + brand lockup
2. Problem (dark) — pain point + comparison cards
3. Solution (soft gradient) — what solves it + quote/prompt box
4. Features (light) — feature list with icons
5. Details/Specs (dark) — deeper info + stat blocks
6. How-To (light) — numbered steps
7. CTA (gradient) — call to action + button
```

### 8-slide carousel (educational/analytical)
```
1. Hero (light) — hook + stat
2. Problem (dark) — pain points + strikethrough pills or comparison cards
3. Solution (soft gradient) — answer + feature list
4. Category #1 (light) — stat block + case study + icon bullets
5. Category #2 (dark) — stat block + case study + icon bullets
6. Category #3 (light) — stat block + real example + icon bullets
7. Grid/Overview (dark or light-surface) — 2x2 grid + total stat
8. CTA (gradient) — call to action + button + code word
```

### 10-slide carousel (entity list: "5 companies", "7 tools")
```
1. Hero (light) — hook + brand lockup + tag pills listing entities
2. Problem (dark) — pain points + strikethrough pills
3. Solution (soft gradient) — feature list with icons
4. Entity #1 (light) — entity card with decorative "01"
5. Entity #2 (dark) — entity card with decorative "02"
6. Entity #3 (light) — entity card with decorative "03"
7. Entity #4 (dark) — entity card with decorative "04"
8. Entity #5 (light) — entity card with decorative "05"
9. Overview / verdict (dark or light-surface) — comparison, shortlist, or selection rule
10. CTA (gradient) — call to action + button
```

### Variation tips for entity sequences
- Alternate light/dark on every entity card
- Add an extra icon bullet point on the 3rd and 5th cards only if the slide still respects the safe area
- Use slide 9 as a bridge into the CTA so the ending does not feel like a sudden palette jump
- Vary decorative number position (right on odd, left on even)
- Consider inserting a Stat/Data or Grid slide mid-sequence to break repetition

---

## Export Mode (mandatory in every carousel)

Every `carousel.html` must include a built-in export mode activated by the `?export` query parameter. This renders all slides vertically at exact 1080x1350px with no border-radius, no frame decoration, and no navigation panel. An automatic PNG download button uses html2canvas from CDN.

### Export CSS (add after all @media blocks)

```css
/* ==================== EXPORT MODE ==================== */
body.export-mode {
  display: block; padding: 24px; background: #e0d6c8;
}
body.export-mode .app {
  display: block; width: 1080px; margin: 0 auto;
}
body.export-mode .stage { display: block; }
body.export-mode .panel { display: none; }
body.export-mode .frame {
  width: 1080px; height: auto; aspect-ratio: auto;
  border-radius: 0; box-shadow: none; backdrop-filter: none; background: none;
  overflow: visible; position: static;
}
body.export-mode .slides {
  display: flex; flex-direction: column; gap: 32px;
  position: static; width: 1080px; height: auto;
}
body.export-mode .slide {
  position: relative; width: 1080px; height: 1350px;
  opacity: 1; pointer-events: auto; transform: none; transition: none;
  flex-shrink: 0; border-radius: 0;
}
body.export-mode .arrow { display: none; }
body.export-mode .slide-number {
  position: absolute; top: -28px; left: 0;
  font-size: 13px; font-weight: 700; color: rgba(28,23,20,0.4);
  letter-spacing: 0.06em; text-transform: uppercase;
}

.export-toolbar {
  position: sticky; top: 0; z-index: 100;
  width: 1080px; margin: 0 auto 24px;
  padding: 16px 24px; border-radius: 16px;
  background: rgba(255,255,255,0.92); backdrop-filter: blur(12px);
  border: 1px solid rgba(0,0,0,0.08);
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
}
.export-toolbar h3 { margin: 0; font-size: 16px; font-weight: 800; }
.export-toolbar p { margin: 0; font-size: 13px; color: rgba(0,0,0,0.5); }
.export-toolbar .info { display: flex; flex-direction: column; gap: 2px; }
.export-toolbar .actions { display: flex; gap: 10px; }
.export-btn {
  appearance: none; border: 0; border-radius: 999px; padding: 12px 22px;
  font: inherit; font-size: 14px; font-weight: 800; cursor: pointer;
  background: var(--bg-deep); color: var(--text-light);
  transition: transform 160ms ease;
}
.export-btn:hover { transform: translateY(-1px); }
.export-btn:disabled { opacity: 0.5; cursor: wait; }
.export-btn.secondary { background: rgba(0,0,0,0.07); color: var(--text-dark); }
.export-progress {
  height: 3px; background: rgba(0,0,0,0.06); border-radius: 2px; overflow: hidden;
  margin-top: 8px; display: none;
}
.export-progress .bar {
  height: 100%; background: var(--accent); width: 0;
  transition: width 200ms; border-radius: 2px;
}
```

### Export button in preview panel (add to .buttons row)

```html
<button class="secondary" type="button"
  onclick="window.location.hash='export';window.location.reload();"
  style="background:rgba(ACCENT_R,ACCENT_G,ACCENT_B,0.14);color:var(--accent);">
  Экспорт PNG
</button>
```

### Export JS (replace the standard script block)

```javascript
const slides = Array.from(document.querySelectorAll(".slide"));
const thumbs = Array.from(document.querySelectorAll(".thumb"));
const nextBtn = document.getElementById("nextBtn");
const prevBtn = document.getElementById("prevBtn");
const isExport = new URLSearchParams(window.location.search).has("export") || window.location.hash === "#export";
let current = 0;

function showSlide(index) {
  current = (index + slides.length) % slides.length;
  slides.forEach((s, i) => s.classList.toggle("active", i === current));
  thumbs.forEach((t, i) => t.classList.toggle("active", i === current));
}

if (isExport) {
  document.body.classList.add("export-mode");

  // Slide number labels
  slides.forEach((s, i) => {
    const label = document.createElement("div");
    label.className = "slide-number";
    label.textContent = `Slide ${i + 1} / ${slides.length}`;
    s.appendChild(label);
  });

  // Toolbar
  const toolbar = document.createElement("div");
  toolbar.className = "export-toolbar";
  toolbar.innerHTML = `
    <div class="info">
      <h3>Экспорт: ${slides.length} слайдов, 1080 x 1350 px</h3>
      <p>Правый клик → «Сохранить изображение» или кнопка для скачивания всех PNG</p>
      <div class="export-progress"><div class="bar"></div></div>
    </div>
    <div class="actions">
      <button class="export-btn secondary"
        onclick="window.location.hash='';window.location.replace(window.location.pathname);">Назад к превью</button>
      <button class="export-btn" id="downloadAllBtn">Скачать все PNG</button>
    </div>
  `;
  document.body.insertBefore(toolbar, document.querySelector(".app"));

  // Download handler
  document.getElementById("downloadAllBtn").addEventListener("click", async function() {
    const btn = this;
    btn.disabled = true;
    btn.textContent = "Загрузка...";

    const progressBar = document.querySelector(".export-progress");
    const progressFill = progressBar.querySelector(".bar");
    progressBar.style.display = "block";

    if (!window.html2canvas) {
      const script = document.createElement("script");
      script.src = "https://html2canvas.hertzen.com/dist/html2canvas.min.js";
      document.head.appendChild(script);
      await new Promise((resolve, reject) => {
        script.onload = resolve;
        script.onerror = () => reject(new Error("Failed to load html2canvas"));
      });
    }

    for (let i = 0; i < slides.length; i++) {
      btn.textContent = `Слайд ${i + 1}/${slides.length}...`;
      progressFill.style.width = `${((i + 1) / slides.length) * 100}%`;

      try {
        const canvas = await html2canvas(slides[i], {
          width: 1080, height: 1350, scale: 1,
          useCORS: true, allowTaint: true, backgroundColor: null,
        });

        const link = document.createElement("a");
        link.download = `slide-${String(i + 1).padStart(2, "0")}.png`;
        link.href = canvas.toDataURL("image/png");
        link.click();
      } catch (err) {
        console.error(`Error exporting slide ${i + 1}:`, err);
      }

      await new Promise(r => setTimeout(r, 400));
    }

    btn.disabled = false;
    btn.textContent = "Готово! Скачать ещё раз";
  });

} else {
  /* Preview mode — standard navigation */
  nextBtn.addEventListener("click", () => showSlide(current + 1));
  prevBtn.addEventListener("click", () => showSlide(current - 1));
  thumbs.forEach(t => t.addEventListener("click", () => showSlide(Number(t.dataset.go))));
  document.querySelectorAll(".arrow").forEach(a =>
    a.addEventListener("click", () => showSlide(current + 1)));
  document.addEventListener("keydown", e => {
    if (e.key === "ArrowRight") showSlide(current + 1);
    if (e.key === "ArrowLeft") showSlide(current - 1);
  });

  const init = Number(new URLSearchParams(window.location.search).get("slide") || 0);
  if (!Number.isNaN(init)) showSlide(init);
}
```

### Key rules for export mode

- Export uses `?export` URL parameter or `#export` hash — no separate file needed
- All slides render vertically at exact 1080x1350px with `border-radius: 0`
- No frame shadow, backdrop-filter, or rounded corners
- Panel, arrows, and navigation are hidden
- Each slide gets a small label above it ("Slide 1 / 9")
- Download button loads html2canvas from CDN and saves each slide as `slide-01.png`, `slide-02.png`, etc.
- A "Back to preview" button returns to the normal carousel view

---

## Output Bundle

Every completed run must output:
- `carousel.html` (includes built-in export mode via `?export` URL parameter)
- `assets/originals/*`
- `assets/selected/*`
- `assets/derived/*`
- `manifest.json`
- `review-sheet.html` or an equivalent shortlist preview

`manifest.json` must include:
- `run_id`
- `topic`
- `palette`
- `tone`
- `photo_mode`
- `selected_photos`
- `approved_cover_photo`
- `approved_inner_photos`
- `derived_assets`
- `layout_roles_by_slide`
- `sources` (array of all source citations with publisher, year, method — these go here, NOT on slides)

Use stable, explicit keys. The manifest must tell another agent exactly which photo was chosen for which role.

---

## Fallback Logic

If the photos are weak or do not support the intended layout:
- downgrade from `cover + 2` to `cover + 1`
- downgrade from `cover + 1` to `cover only`
- if even the cover photo is weak, use the photo inside a framed block on the first slide instead of forcing a full photo cover

Never fake a strong photo-led slide when the archive does not support it.

---

## Final Reminder

V2 should make the carousel feel more alive, not more processed.

The target aesthetic is:
- real
- elegant
- readable
- emotionally warm
- composition-first

Not:
- overdesigned
- glossy
- AI-painted
- photo-shopped
