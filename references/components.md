# Component Library & Templates

## ⛔ Mandatory Font Stack

Every carousel MUST use these fonts:

```html
<!-- Add to <head> -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,800;1,400&display=swap" rel="stylesheet">
```

```css
body { font-family: "Avenir Next", "Segoe UI", sans-serif; }
.serif { font-family: "Playfair Display", Georgia, serif; }
```

- `.serif` class → headings, stat values, entity names, titles
- Default sans-serif → body copy, kickers, chips, eyebrows, notes

---

## ✅ Reference CSS — Copy This Into Every Carousel

This is the complete set of CSS classes that every carousel must use. Copy it as-is into the `<style>` block. Replace CSS variable values with the derived color system from Step 1b.

```css
/* === BASE === */
:root {
  --bg-cream: {LIGHT_BG};         /* e.g. #f0ebe3 */
  --bg-warm: {darker LIGHT_BG};   /* e.g. #e4dac8 */
  --bg-deep: {DARK_BG};           /* e.g. #141210 */
  --bg-ink: {lighter DARK_BG};    /* e.g. #1e1a16 */
  --accent: {BRAND_PRIMARY};      /* e.g. #c17a3a */
  --accent-soft: {BRAND_LIGHT};   /* e.g. #f0d8b8 */
  --text-dark: {from DARK_BG};    /* e.g. #1c1714 */
  --text-light: {from LIGHT_BG};  /* e.g. #f5efe7 */
  --muted-dark: rgba(28, 23, 20, 0.68);
  --muted-light: rgba(245, 239, 231, 0.72);
  --card-light: rgba(255, 255, 255, 0.76);
  --card-dark: rgba(255, 255, 255, 0.08);
  --stroke-light: rgba(28, 23, 20, 0.1);
  --stroke-dark: rgba(255, 255, 255, 0.1);
}

* { box-sizing: border-box; }
body {
  margin: 0; min-height: 100vh;
  display: flex; align-items: center; justify-content: center; padding: 24px;
  font-family: "Avenir Next", "Segoe UI", sans-serif;
  color: var(--text-dark);
}

.serif { font-family: "Playfair Display", Georgia, serif; }
h1, h2, h3, p { margin: 0; }

/* === LAYOUT === */
.app { width: min(100%, 1500px); display: grid; grid-template-columns: minmax(0,1fr) 300px; gap: 24px; align-items: center; }
.stage { display: flex; justify-content: center; min-width: 0; }
.frame {
  position: relative; width: min(100%, 920px); aspect-ratio: 1080/1350;
  border-radius: 34px; overflow: hidden;
  background: rgba(255,255,255,0.28); box-shadow: 0 24px 80px rgba(18,12,10,0.18); backdrop-filter: blur(18px);
}
.slides { position: relative; width: 100%; height: 100%; }
.slide {
  position: absolute; inset: 0; opacity: 0; pointer-events: none;
  transform: translateX(34px); transition: opacity 260ms ease, transform 260ms ease; overflow: hidden;
}
.slide.active { opacity: 1; pointer-events: auto; transform: translateX(0); }

/* === SHELL — the only layouts allowed === */
.shell {
  position: absolute; top: 36px; left: 44px; right: 44px; bottom: 72px;
  min-height: 0; display: flex; flex-direction: column; overflow: hidden;
}
.shell.cover { left: 80px; right: 80px; } /* wider padding — Instagram profile grid crops edges */
.shell.grouped { justify-content: center; gap: 36px; }
.shell.centered { align-items: center; justify-content: center; text-align: center; }
/* ❌ .shell.spread is BANNED — never create it */

.top-band, .low-band { display: flex; flex-direction: column; gap: 22px; }
.top-band { flex-shrink: 0; }
.low-band { min-height: 0; }

/* === TYPOGRAPHY === */
.eyebrow {
  display: inline-flex; align-items: center; width: fit-content;
  padding: 14px 26px; border-radius: 999px;
  font-size: 22px; text-transform: uppercase; letter-spacing: 0.08em; font-weight: 700;
}
.eyebrow.light { background: rgba(255,255,255,0.16); color: rgba(255,255,255,0.9); border: 1px solid rgba(255,255,255,0.12); }
.eyebrow.dark { background: rgba(28,23,20,0.08); color: rgba(28,23,20,0.72); border: 1px solid rgba(28,23,20,0.08); }

.hero-title { font-size: clamp(72px, 8vw, 92px); line-height: 0.94; letter-spacing: -0.055em; max-width: 680px; text-wrap: balance; }
.title { font-size: clamp(48px, 5.6vw, 66px); line-height: 0.96; letter-spacing: -0.045em; max-width: 16ch; text-wrap: balance; }
.intro { font-size: 34px; line-height: 1.26; max-width: 880px; }
.hero-subtitle { font-size: 48px; line-height: 1.12; max-width: 18ch; text-wrap: balance; font-weight: 600; }

.light-text { color: var(--text-light); }
.light-muted { color: var(--muted-light); }
.dark-text { color: var(--text-dark); }
.dark-muted { color: var(--muted-dark); }

/* === CHIPS === */
.chip-row { display: flex; flex-wrap: wrap; gap: 12px; }
.chip { padding: 14px 22px; border-radius: 999px; font-size: 22px; font-weight: 700; letter-spacing: 0.04em; }
.chip.light { background: rgba(255,255,255,0.15); color: rgba(255,255,255,0.88); border: 1px solid rgba(255,255,255,0.12); }
.chip.dark { background: rgba(28,23,20,0.08); color: rgba(28,23,20,0.82); border: 1px solid rgba(28,23,20,0.08); }

/* === CARDS === */
.stats-grid { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 16px; }
.stat-card, .note-card, .wide-card { border-radius: 28px; padding: 30px 28px 28px; backdrop-filter: blur(10px); }
.stat-card.light, .note-card.light, .wide-card.light { background: var(--card-light); border: 1px solid var(--stroke-light); }
.stat-card.dark, .note-card.dark, .wide-card.dark { background: var(--card-dark); border: 1px solid var(--stroke-dark); }

/* CONTRAST: kicker color follows card background */
.stat-card.light .stat-kicker, .note-card.light .stat-kicker { color: var(--muted-dark); }
.stat-card.dark .stat-kicker, .note-card.dark .stat-kicker { color: var(--muted-light); }

.stat-kicker { font-size: 22px; text-transform: uppercase; letter-spacing: 0.08em; font-weight: 700; }
.stat-value { margin-top: 12px; font-size: 96px; line-height: 0.90; letter-spacing: -0.05em; }
.stat-copy { margin-top: 12px; font-size: 28px; line-height: 1.24; }

.note-card { display: flex; flex-direction: column; gap: 12px; }
.note-title { font-size: 42px; line-height: 1.02; letter-spacing: -0.03em; }
.note-copy { font-size: 28px; line-height: 1.30; }

.wide-card { display: flex; align-items: center; gap: 20px; }
.wide-copy { font-size: 30px; line-height: 1.26; max-width: 760px; }

.quote-pill {
  padding: 18px 24px; border-radius: 20px;
  background: rgba(var(--accent-rgb, 193,122,58), 0.12);
  border: 1px solid rgba(var(--accent-rgb, 193,122,58), 0.18);
  color: var(--accent); font-size: 24px; font-weight: 700; line-height: 1.3; max-width: 300px;
}

/* === ENTITY === */
.entity-header { display: flex; align-items: center; gap: 16px; }
.entity-icon { width: 64px; height: 64px; border-radius: 18px; display: flex; align-items: center; justify-content: center; font-size: 32px; flex-shrink: 0; }
.entity-icon.light { background: rgba(var(--accent-rgb, 193,122,58), 0.1); }
.entity-icon.dark { background: rgba(var(--accent-rgb, 193,122,58), 0.18); }
.entity-badge { display: inline-flex; align-items: center; gap: 8px; border-radius: 22px; padding: 6px 18px; width: fit-content; font-size: 20px; font-weight: 700; color: var(--accent); }
.entity-name { font-size: 38px; font-weight: 700; line-height: 1.1; margin-top: 4px; }

/* === CTA === */
.cta-card {
  width: min(820px, 100%); padding: 42px 44px; border-radius: 34px;
  background: linear-gradient(135deg, rgba(var(--accent-rgb, 193,122,58), 0.14), rgba(255,255,255,0.72)), rgba(255,255,255,0.72);
  border: 1px solid var(--stroke-light); box-shadow: 0 18px 48px rgba(30,22,18,0.12);
  display: flex; flex-direction: column; gap: 22px; align-items: center;
}
.cta-word {
  display: inline-flex; align-items: center; justify-content: center;
  padding: 20px 36px; border-radius: 999px;
  background: var(--bg-deep); color: var(--text-light);
  font-size: 32px; font-weight: 800; letter-spacing: 0.14em; text-transform: uppercase;
}

/* === PROGRESS BAR === */
.progress { position: absolute; left: 0; right: 0; bottom: 0; padding: 18px 44px 22px; z-index: 10; display: flex; align-items: center; gap: 14px; }
.progress-track { flex: 1; height: 6px; border-radius: 3px; overflow: hidden; }
.progress-fill { height: 100%; border-radius: 3px; }
.progress-label { font-size: 20px; font-weight: 600; }

/* === ARROW === */
.arrow { position: absolute; right: 0; top: 0; bottom: 0; width: 56px; z-index: 9; display: flex; align-items: center; justify-content: center; cursor: pointer; }
.arrow svg { width: 32px; height: 32px; }
```

## ✅ Reference Slide — Copy This Pattern For Every Content Slide

This is the exact HTML structure that every content slide must follow:

```html
<!-- LIGHT content slide -->
<section class="slide" style="background: linear-gradient(180deg, var(--bg-cream) 0%, var(--bg-warm) 100%);">
  <div class="shell grouped">
    <div class="top-band">
      <div class="eyebrow dark">{LABEL}</div>
      <h2 class="title serif dark-text">{Title text}</h2>
      <p class="intro dark-muted">{Intro, max 2 lines}</p>
    </div>
    <div class="low-band">
      <div class="stats-grid">
        <div class="stat-card light">
          <div class="stat-kicker">{Label}</div>
          <div class="stat-value serif dark-text">{Value}</div>
          <div class="stat-copy dark-muted">{Context, 6-8 words}</div>
        </div>
        <div class="stat-card light">
          <div class="stat-kicker">{Label}</div>
          <div class="stat-value serif" style="color:var(--accent);">{Value}</div>
          <div class="stat-copy dark-muted">{Context, 6-8 words}</div>
        </div>
      </div>
      <div class="wide-card light">
        <div class="wide-copy dark-muted">{Summary line}</div>
        <div class="quote-pill">{short label}</div>
      </div>
    </div>
  </div>
  <!-- Progress bar: LIGHT variant -->
  <div class="progress">
    <div class="progress-track" style="background:rgba(0,0,0,0.08);">
      <div class="progress-fill" style="width:{pct}%;background:var(--accent);"></div>
    </div>
    <span class="progress-label" style="color:rgba(0,0,0,0.3);">{N}/{total}</span>
  </div>
  <div class="arrow" style="background:linear-gradient(to right,transparent,rgba(0,0,0,0.06));">
    <svg viewBox="0 0 24 24" fill="none"><path d="M9 6l6 6-6 6" stroke="rgba(0,0,0,0.25)" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
  </div>
</section>
```

For **DARK** slides: swap `dark-text` → `light-text`, `dark-muted` → `light-muted`, `.light` cards → `.dark` cards, `.eyebrow.dark` → `.eyebrow.light`, and use dark progress bar colors.

---

This file remains the shared V1/V2 layout system.

For V2 photo work, also read:
- `photo-selection-rubric.md`
- `photo-cover-composition.md`
- `photo-slide-patterns.md`

Use this file for layout safety, progress bars, arrows, and shared slide shells.
Use the V2 photo references for cover-photo logic, image treatment, and text-over-photo decisions.

This file contains all HTML/CSS component templates for the Instagram Carousel Generator. Use these exact templates when building slides — they ensure visual consistency, correct spacing, and proper adaptation to light/dark backgrounds.

## CRITICAL: Slide Container Template

Every content slide MUST use this wrapper with `.shell.grouped`. This is the ONLY layout for content slides.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div class="shell grouped">
    <div class="top-band">
      <!-- eyebrow + title + intro -->
    </div>
    <div class="low-band">
      <!-- stat cards, note cards, wide cards, chips -->
    </div>
  </div>
  <!-- Progress bar (position:absolute, outside content) -->
  <!-- Swipe arrow (position:absolute, outside content) -->
</div>
```

### Required CSS classes

```css
.shell {
  position: absolute; top: 36px; left: 44px; right: 44px; bottom: 72px;
  min-height: 0; display: flex; flex-direction: column; overflow: hidden;
}
.shell.cover { left: 80px; right: 80px; } /* wider padding — Instagram profile grid crops edges */
.shell.grouped { justify-content: center; gap: 36px; }
.shell.centered { align-items: center; justify-content: center; text-align: center; }

.top-band, .low-band { display: flex; flex-direction: column; gap: 22px; }
.top-band { flex-shrink: 0; }
.low-band { min-height: 0; }
```

Key points:
- `bottom: 72px` — creates a no-content zone above the progress bar (NOT 52px — that is deprecated)
- `.shell.cover` uses `left: 80px; right: 80px` — wider side padding so cover text stays readable on Instagram profile grid
- `.shell.grouped` uses `justify-content: center; gap: 36px` — content is grouped in the center with consistent gaps, NO dead zones
- `overflow: hidden` — clips anything that tries to overflow
- Progress bar and swipe arrow use `position: absolute` and live OUTSIDE the shell

### ⛔ BANNED PATTERNS

```
❌ justify-content: space-between  — creates dead empty center zones
❌ .shell.spread                   — this class must not exist
❌ bottom: 52px on shell           — too small, use 72px
❌ Any font-size below 20px        — unreadable on Instagram mobile
```

## Palette Continuity Rules

Use these rules before choosing backgrounds:

- Keep one anchor hue family across the whole carousel
- Reuse one `LIGHT_BG`, one `DARK_BG`, and one softened gradient instead of inventing new backgrounds per slide
- Solve repetition with layout variation and contrast, not with unrelated colors
- Use gradients sparingly: usually one content slide plus the CTA
- If two adjacent slides feel too far apart, soften saturation before changing hue

## March 2026 Readability And Density Lock

Use these rules as hard constraints, not as taste preferences.

### Cover text budget

- Measure cover type on the real 1080x1350 artboard, not the browser shell
- Cover headline floor: `88px`
- Preferred cover headline range: `96-116px`
- If the headline needs to drop below `88px`, rewrite it shorter instead
- Preferred headline length: `<= 8 words`; hard stop: `11 words`
- Subtitle should stay within `2` compact lines whenever possible
- Support copy is not allowed on photo covers
- Chips are not allowed on photo covers
- The photo cover carries only: headline + subtitle — no other elements

### Vertical rhythm audit

Every non-CTA slide must actively use the full composition:

- `top band`: label + heading + short intro
- `center band`: stat band, source strip, bridge chips, mini-quote, or another light connector
- `lower band`: proof cards, list rows, comparison cards, or another narrative block

Invalid outcomes:

- a centered content block with empty top and bottom space
- a top-heavy headline with a visibly empty middle before the lower cards
- a bottom-heavy proof stack with no connective content in the middle

Reinforced layout rules:

- all content must be grouped with no orphan elements floating in empty space
- no visible content may extend below the progress bar line (`bottom:72px` boundary)
- the primary text zone is the top band; headline and intro must always be visible without scrolling
- never use `justify-content:space-between` on content slides — it pushes top and bottom apart and creates a dead center zone; always use `justify-content:center` with `gap:28px-36px` to keep the composition cohesive and grouped
- source citations (publisher, year, survey size) must NOT appear on the slide itself — they belong only in the manifest; small text is unreadable on Instagram
- minimum readable font size on any slide element: `20px`; body copy in cards should be `28px+`; stat kickers `22px+`; progress bar label `20px`; eyebrows `22px`; chips `22px`; identity chips `20px`
- Instagram scales 1080px to ~375px on phone (0.35x); a 20px element appears as ~7px on screen — this is the absolute floor for readability
- `contrast rule`: text on dark cards must be light-colored; text on light cards must be dark-colored; never use dark text on dark backgrounds or light text on light backgrounds; this applies to all elements inside cards including kickers, stat labels, and copy
- `temporal consistency`: always check the current year before writing slide copy; past years use past tense («вложили», «составил»), current year uses present tense, future years use future tense («составит», «будут использовать»); never write about a past year as if it has not happened yet
- `CTA structure`: the CTA slide must follow this exact three-part sequence: (1) a short promise or hook headline, (2) the instruction «Пиши в комментарии или в директ кодовое слово», (3) the code word displayed large and prominent; the code word is always written in Cyrillic (Russian), never in Latin; no additional body copy is needed
- `progress bar sizing`: progress bar track must be `6px` height, label `20px` font-size; the shell bottom must be `72px` to accommodate the larger progress bar; progress bar padding `18px 44px 22px`
- `text density rule`: with large fonts, keep body copy concise — stat copy max 6-8 words, intro max 2 lines, wide-copy max 1 line; trim text before shrinking fonts; shorter is better for Instagram

### Fresh proof lock

- Any market, adoption, workflow, or productivity claim requires visible on-slide sourcing
- Use `2025` or newer data unless the slide explicitly says `latest available`
- Prefer surveys and official company reports over general press summaries
- If a stat is important enough to say out loud, it is important enough to show its source on the slide
- Prefer quiet source notes and card footers over a standalone `Источник` bar when the bar opens a dead horizontal band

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

## Table of Contents
0. [Slide Container Template](#critical-slide-container-template)
1. [Progress Bar & Swipe Arrow](#progress-bar--swipe-arrow)
2. [Stat Highlight Block](#stat-highlight-block)
3. [Case Study Block](#case-study-block)
4. [Entity / Company Card](#entity--company-card)
5. [Icon Bullet Point](#icon-bullet-point)
6. [Comparison Cards](#comparison-cards)
7. [Grid Layout 2x2](#grid-layout-2x2)
8. [Strikethrough Pills](#strikethrough-pills)
9. [Tag Pills](#tag-pills)
10. [Quote / Prompt Box](#quote--prompt-box)
11. [Feature List](#feature-list)
12. [Numbered Steps](#numbered-steps)
13. [Mini Data Visualizations](#mini-data-visualizations)
14. [Decorative Elements](#decorative-elements)
15. [Logo Lockup](#logo-lockup)
16. [CTA Button](#cta-button)
17. [Tag / Category Labels](#tag--category-labels)
18. [Recommended Sequences](#recommended-sequences)

---

## Progress Bar & Swipe Arrow

### Progress Bar (every slide, bottom)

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
    <span style="font-size:20px;color:${labelColor};font-weight:600;">${index + 1}/${total}</span>
  </div>`;
}
```

### Swipe Arrow (every slide except last)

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

## Safe Layout Shells

### Standard content shell

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:36px;left:44px;right:44px;bottom:72px;min-height:0;display:flex;flex-direction:column;overflow:hidden;">
    <!-- regular content -->
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

### Centered hero / CTA shell

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:36px;left:44px;right:44px;bottom:72px;min-height:0;display:flex;flex-direction:column;align-items:center;justify-content:center;overflow:hidden;text-align:center;">
    <!-- centered content -->
  </div>
  {progressBar}
</div>
```

### Bottom-aligned dense shell (for covers)

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:36px;left:80px;right:80px;bottom:72px;min-height:0;display:flex;flex-direction:column;justify-content:flex-end;overflow:hidden;">
    <!-- cover headline + subtitle only -->
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

⚠️ Cover slides use `left:80px; right:80px` (not 44px) — wider side padding so text stays readable on Instagram profile grid.

If content still feels tight, shorten copy or remove one secondary component. Never reduce the bottom safe area.

### Headline-safe dense shell

Use this pattern on slides where the heading must stay visible while proof blocks fill the bottom half.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:36px;left:44px;right:44px;bottom:72px;min-height:0;display:flex;flex-direction:column;overflow:hidden;">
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

### Balanced headline shell

Use this pattern when the slide has one main proof block or when the center starts looking empty after overflow cleanup.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div style="position:absolute;top:36px;left:44px;right:44px;bottom:72px;min-height:0;display:flex;flex-direction:column;justify-content:center;gap:36px;overflow:hidden;">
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

### ⛔ Spread evidence shell — DEPRECATED AND BANNED

Do NOT use any shell with `justify-content: space-between`. This layout creates dead empty zones in the center of the slide and was removed in March 2026.

**Use `.shell.grouped` instead** — see the Slide Container Template at the top of this file.

If you need a three-section layout (top + middle connector + bottom), use `.shell.grouped` with three child divs:

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div class="shell grouped">
    <div class="top-band">
      <!-- eyebrow + heading + intro -->
    </div>
    <div class="low-band">
      <!-- stat cards or note cards -->
      <!-- wide-card with quote-pill fills remaining space -->
      <!-- optional chip-row at the bottom -->
    </div>
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

The `gap: 36px` between top-band and low-band keeps everything grouped. The wide-card + quote-pill pattern fills any remaining space without creating dead zones.

### Source note — ⛔ BANNED ON SLIDES

Source citations must NEVER appear on slides. They are unreadable on Instagram mobile (13px = 4.5px on phone).

All source data goes in `manifest.json` only. If a stat needs context on the slide, use the `stat-copy` element (28px) to provide a short description like «по данным ЦБ, 2025 год».

### Bridge filler strip (chip row)

Use this to connect the top copy and the proof block without making the slide too heavy.

```html
<div class="chip-row">
  <span class="chip dark">акции</span>
  <span class="chip dark">облигации</span>
  <span class="chip dark">фонды</span>
</div>
```

CSS for chips (already in the carousel CSS):
```css
.chip-row { display: flex; flex-wrap: wrap; gap: 12px; }
.chip { padding: 14px 22px; border-radius: 999px; font-size: 22px; font-weight: 700; letter-spacing: 0.04em; }
.chip.light { background: rgba(255,255,255,0.15); color: rgba(255,255,255,0.88); }
.chip.dark { background: rgba(26,28,24,0.08); color: rgba(26,28,24,0.82); }
```

Use bridge fillers for:
- `что внутри`
- `кому подходит`
- `по правилам 2026`
- `что проверить перед покупкой`

Do not use a bridge filler as random decoration. It must complete the story started in the heading or intro.

### Overflow budget fallback

If a slide still exceeds the usable height:

- Remove the last optional block first
- Then tighten support-block padding
- Then tighten support-stack gap
- Never allow a visible card to sit behind the progress bar
- After cleanup, check for a dead center gap. If one appears, switch to the balanced headline shell or insert a bridge filler strip

---

## ⛔ CRITICAL: Font Size Override for ALL Templates Below

The templates below were originally written with small font sizes (10-14px). These sizes are **UNREADABLE on Instagram mobile** (1080px → 375px = 0.35x scale).

**Before using ANY template below, apply this font size map:**

| Template font-size | Replace with |
|---------------------|-------------|
| `10px` | `22px` |
| `11px` | `22px` |
| `12px` | `22px` |
| `13px` | `24px` |
| `14px` | `26px` |
| `15px` | `26px` |
| `16px` | `28px` |
| `18px` | `30px` |

**Preferred approach:** Do not use inline-style templates below. Instead, use the CSS class-based components from the reference carousel (`examples/run-ai-infra-money/carousel.html`):
- `.stat-card` + `.stat-kicker` (22px) + `.stat-value` (96px) + `.stat-copy` (28px)
- `.note-card` + `.note-title` (42px) + `.note-copy` (28px)
- `.wide-card` + `.wide-copy` (30px) + `.quote-pill` (24px)
- `.chip` (22px)
- `.eyebrow` (22px)

---

## Stat Highlight Block

Big number with accent border. **Use minimum 2 per carousel.**

```html
<div class="stat-card light">
  <div class="stat-kicker">{LABEL}</div>
  <div class="stat-value serif dark-text">{STAT_VALUE}</div>
  <div class="stat-copy dark-muted">{Description, max 6-8 words}</div>
</div>
```

Source citations go in `manifest.json`, NOT on the slide.

**Color adaptation:**
- Light slides: `cardBg = rgba(0,0,0,0.04)`, `textColor = DARK_BG`, `mutedColor = #8A8580`
- Dark slides: `cardBg = rgba(255,255,255,0.08)`, `textColor = #fff`, `mutedColor = rgba(255,255,255,0.5)`
- Gradient slides: `cardBg = rgba(0,0,0,0.15)`, `textColor = #fff`, `mutedColor = rgba(255,255,255,0.6)`

---

## Case Study Block

Real-world example card. **Use minimum 1 per carousel.**

```html
<div class="note-card light">
  <p class="note-title serif dark-text">{LABEL}</p>
  <p class="note-copy dark-muted">{Case description, max 2 lines}</p>
</div>
```

CSS: `.note-title` = 42px, `.note-copy` = 28px. Use `dark` variant for dark slides.

---

## Entity / Company Card

For slides about specific companies, tools, or assets. Uses the grouped layout with CSS classes.

```html
<div class="slide" style="background:{SLIDE_BG};">
  <div class="shell grouped">
    <div class="top-band">
      <span class="eyebrow dark">Актив №{N}</span>
      <div class="entity-header">
        <div class="entity-icon light">{EMOJI}</div>
        <div>
          <div class="entity-badge light">
            <span style="color:var(--accent);font-size:10px;">&#9679;</span>
            <span>{TICKER}</span>
          </div>
          <div class="entity-name serif dark-text">{ENTITY_NAME}</div>
        </div>
      </div>
    </div>
    <div class="low-band">
      <div class="stat-card light" style="text-align:center;">
        <div class="stat-kicker" style="text-align:center;">{METRIC_LABEL}</div>
        <div class="stat-value serif" style="color:var(--accent);text-align:center;">{VALUE}</div>
        <div class="stat-copy dark-muted" style="text-align:center;">{context, max 6-8 words}</div>
      </div>
      <div class="note-card light">
        <p class="note-copy dark-muted">{Description, max 2 lines}</p>
      </div>
      <div class="chip-row">
        <span class="chip dark">{tag 1}</span>
        <span class="chip dark">{tag 2}</span>
        <span class="chip dark">{tag 3}</span>
      </div>
    </div>
  </div>
  {progressBar}
  {swipeArrow}
</div>
```

CSS classes used: `.entity-header`, `.entity-icon` (64px), `.entity-badge` (20px), `.entity-name` (38px).
All stat/note/chip sizes follow the standard minimums (see font size table above).

---

## Icon Bullet Point

Emoji + bold title + subtitle. Use inside note-cards or as standalone elements.

```html
<div style="display:flex;align-items:flex-start;gap:12px;margin:10px 0;">
  <div style="font-size:28px;flex-shrink:0;margin-top:2px;">{EMOJI}</div>
  <div>
    <div style="font-size:26px;font-weight:700;color:{textColor};">{Title}</div>
    <div style="font-size:24px;color:{mutedColor};margin-top:4px;">{Subtitle}</div>
  </div>
</div>
```

---

## Comparison Cards

Two stacked cards showing contrasting approaches.

```html
<div class="note-card light">
  <p class="note-title serif dark-text">{TYPE_1_LABEL}</p>
  <p class="note-copy dark-muted">{Description, max 2 lines}</p>
</div>
<div class="note-card dark">
  <p class="note-title serif light-text">{TYPE_2_LABEL}</p>
  <p class="note-copy light-muted">{Description, max 2 lines}</p>
</div>
```

---

## Grid Layout 2x2

Use `stats-grid` for a 2x2 layout with stat cards:

```html
<div class="stats-grid">
  <div class="stat-card light">
    <div class="stat-kicker">{Label 1}</div>
    <div class="stat-value serif dark-text">{Value}</div>
    <div class="stat-copy dark-muted">{Context}</div>
  </div>
  <div class="stat-card light">
    <div class="stat-kicker">{Label 2}</div>
    <div class="stat-value serif dark-text">{Value}</div>
    <div class="stat-copy dark-muted">{Context}</div>
  </div>
</div>
```

CSS: `.stats-grid { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 16px; }`
All text sizes follow the standard minimums: kicker 22px, value 96px, copy 28px.

---

## Strikethrough Pills

"What's being replaced" on problem slides.

```html
<div class="chip-row">
  <span class="chip dark" style="text-decoration:line-through;opacity:0.6;">{Old thing 1}</span>
  <span class="chip dark" style="text-decoration:line-through;opacity:0.6;">{Old thing 2}</span>
  <span class="chip dark" style="text-decoration:line-through;opacity:0.6;">{Old thing 3}</span>
</div>
```

Uses `.chip` class (22px). Never use font-size below 20px for pills.

---

## Tag Pills

Use `.chip` class for all tag/pill elements:

```html
<div class="chip-row">
  <span class="chip dark">{Label 1}</span>
  <span class="chip light">{Label 2}</span>
</div>
```

CSS: `.chip` = 22px, padding 14px 22px. Use `dark` on light slides, `light` on dark slides.

---

## Quote / Prompt Box

Use `.quote-pill` inside a `.wide-card`:

```html
<div class="wide-card dark">
  <div class="wide-copy light-muted">"{Quote text, max one line}"</div>
  <div class="quote-pill">{short label}</div>
</div>
```

CSS: `.wide-copy` = 30px, `.quote-pill` = 24px. Both are above the 20px minimum.

---

## Feature List

Use note-cards with icon bullets for feature lists:

```html
<div class="note-card light">
  <div style="display:flex;align-items:flex-start;gap:14px;">
    <span style="font-size:28px;flex-shrink:0;">{icon}</span>
    <div>
      <div style="font-size:26px;font-weight:700;color:var(--text-dark);">{Label}</div>
      <div style="font-size:24px;color:var(--muted-dark);margin-top:4px;">{Description}</div>
    </div>
  </div>
</div>
```

---

## Numbered Steps

For workflow or how-to slides:

```html
<div style="display:flex;align-items:flex-start;gap:16px;padding:14px 0;border-bottom:1px solid var(--stroke-light);">
  <span class="serif" style="font-size:36px;font-weight:300;color:var(--accent);min-width:44px;line-height:1;">01</span>
  <div>
    <div style="font-size:26px;font-weight:700;color:var(--text-dark);">{Step title}</div>
    <div style="font-size:24px;color:var(--muted-dark);margin-top:4px;">{Step description}</div>
  </div>
</div>
```

---

## Mini Data Visualizations

### Percentage Bar

```html
<div style="margin:12px 0;">
  <div style="display:flex;justify-content:space-between;margin-bottom:8px;">
    <span style="font-size:22px;color:{textColor};">{Label}</span>
    <span style="font-size:22px;font-weight:700;color:var(--accent);">{value}%</span>
  </div>
  <div style="height:10px;background:{trackBg};border-radius:5px;overflow:hidden;">
    <div style="height:100%;width:{value}%;background:var(--accent);border-radius:5px;"></div>
  </div>
</div>
```

### Comparison Bars
For before/after or two-value contrasts.

```html
<div style="display:flex;gap:16px;align-items:flex-end;margin:16px 0;height:120px;">
  <div style="flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;">
    <div style="width:100%;height:{h1}px;background:var(--accent-soft);border-radius:8px 8px 0 0;"></div>
    <div style="font-size:22px;font-weight:700;margin-top:8px;color:{textColor};">{Label 1}</div>
    <div class="serif" style="font-size:28px;font-weight:800;color:var(--accent);">{Value 1}</div>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;">
    <div style="width:100%;height:{h2}px;background:var(--accent);border-radius:8px 8px 0 0;"></div>
    <div style="font-size:22px;font-weight:700;margin-top:8px;color:{textColor};">{Label 2}</div>
    <div class="serif" style="font-size:28px;font-weight:800;color:var(--accent);">{Value 2}</div>
  </div>
</div>
```

### Progress Ring (SVG)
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

## Decorative Elements

### Accent Line
Horizontal divider between content sections.
```html
<div style="width:40px;height:4px;background:{BRAND_PRIMARY};border-radius:2px;margin:16px 0;"></div>
```

### Large Background Number
Oversized decorative number for entity card slides.
```html
<div style="position:absolute;top:20px;right:28px;font-family:'Playfair Display',Georgia,serif;font-size:140px;font-weight:800;color:{BRAND_PRIMARY};opacity:0.08;line-height:1;pointer-events:none;user-select:none;">
  {NUMBER}
</div>
```

### Dot Pattern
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

### Color Swatches
For branding or customization slides.
```html
<div style="width:32px;height:32px;border-radius:8px;background:{color};border:1px solid rgba(255,255,255,0.08);"></div>
```

---

## Logo Lockup

Brand icon + name. NOT used on photo covers.

```html
<div style="display:flex;align-items:center;gap:12px;margin-bottom:24px;">
  <div style="width:52px;height:52px;background:var(--accent-soft);border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:24px;font-weight:800;color:var(--accent);">
    {LOGO_OR_INITIAL}
  </div>
  <div style="font-size:24px;font-weight:700;color:{textColor};letter-spacing:0.5px;">
    {BRAND_NAME}
  </div>
</div>
```

---

## CTA Slide

Use `.shell.centered` + `.cta-card`:

```html
<div class="slide" style="background:linear-gradient(145deg, var(--bg-cream), {softAccentBg});">
  <div class="shell centered">
    <div class="cta-card">
      <h2 class="title serif dark-text" style="font-size:42px;max-width:16ch;line-height:1.08;">{Promise headline}</h2>
      <p class="dark-muted" style="font-size:28px;line-height:1.36;text-align:center;max-width:440px;">Пиши в комментарии или в директ кодовое слово</p>
      <div class="cta-word">{КОДОВОЕ СЛОВО}</div>
    </div>
  </div>
  {progressBar}
</div>
```

Rules:
- Code word ALWAYS in Cyrillic (Russian), NEVER in Latin
- Three parts only: promise → instruction → code word
- No extra body copy

---

## Tag / Category Labels

Use `.eyebrow` class for all labels:

```html
<span class="eyebrow dark">{TAG TEXT}</span>
<!-- or -->
<span class="eyebrow light">{TAG TEXT}</span>
```

CSS: `.eyebrow` = 22px, padding 14px 26px. Use `dark` on light slides, `light` on dark slides.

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

### Variation tips for entity sequences:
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

- Export uses `?export` URL parameter or `#export` hash (for servers with clean URLs) — no separate file needed
- All slides render vertically at exact 1080x1350px with `border-radius: 0`
- No frame shadow, backdrop-filter, or rounded corners
- Panel, arrows, and navigation are hidden
- Each slide gets a small label above it ("Slide 1 / 9")
- Download button loads html2canvas from CDN and saves each slide as `slide-01.png`, `slide-02.png`, etc.
- A "Back to preview" button returns to the normal carousel view
