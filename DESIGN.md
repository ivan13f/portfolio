# I-AB portfolio: design system

The rules behind www.ivan-alfonsoburgos.com. `css/style.css` holds the actual values; this file explains what they're for and how to use them.

**Read this before every visual or content change.** If a change adds or alters a token, component or pattern, update this file in the same change.

**Visual reference:** `design-system.html` (open it locally) shows every token and component live, using the real stylesheet and project data. Items have codes (T = tokens, L = layout, C = components, P = pages, A = accessibility) that match the sections below, and it has a dated changelog. When the design changes, update its demos and add a changelog entry too.

---

## 1. Character

- **Quiet, editorial, warm.** A warm off-white canvas, white cards with hairline borders, and near-black text. The interface stays neutral: color comes from each project's accent and from the work itself (maps, charts, dashboards).
- **One typeface, six sizes.** ABC Areal does everything, on a six-step scale, and weight sets the rest of the hierarchy: 400 for reading, 500 for interface labels, 600 for headings, 700 only for the logo. Georgia appears only in persona names, as an editorial accent.
- **Generous space.** Large vertical gaps (80–120px), left-aligned layouts, and text columns of at most 628px.
- **Soft, sparing motion.** Elements slide in once, on page load or when scrolled into view. Hover states lift with a small spring. Only two things loop: the green "available" pulse and the hero tagline.

---

## 2. Tokens

All tokens are CSS custom properties on `:root` in `css/style.css`. Use a token rather than a raw hex value. If a new value is needed, add a token and list it here.

### 2.1 Color

| Token | Value | Use |
|---|---|---|
| `--bg` | `#FAF9F5` | Page background, nav background, dropdown trigger |
| `--surface` | `#FFFFFF` | Cards, dropdown panels, accordions |
| `--ink` | `#212121` | All primary text, dark button, footer background (utility `.c-ink`) |
| `--muted` | `#6B6A66` | The one secondary grey, used everywhere grey text appears: descriptions, card summaries, fact values, accordion answers, Impressum body, the hero tagline, the second half of two-tone leads (utility `.c-muted`). At least 4.7:1 on every background it sits on. |
| `--line` | `#E7E5DC` | Every border and divider |
| `--hover` | `#F1EFE9` | Hover background: section index links, closed accordion, carousel arrows |
| `--active` | `#F2F0EA` | Current item: active section index link, current dropdown item |
| `--fact` | `#F4F4F4` | Quick-facts bar, default tile background, image placeholders |
| `--trigger-hover` | `#F5F5F5` | Nav dropdown trigger on hover or open |
| `--footer` / `--footer-ink` | `#212121` / `#F5F5F5` | Footer background and text (headings and big links are `#FFF`) |
| `--green` | `#058F13` | "Available for work" dot only |

Two fixed values sit outside the tokens: the dark button text is `#F4F4F4`, and the lightbox backdrop is `rgba(33,33,33,.7)`.

### 2.2 Project accents

Each project has one accent color, set in `js/projects.js` (`accent`). It's applied as `--accent`: inline on each project card, and on `<body>` for case-study pages (set by `site.js`). Everything accent-colored derives from it:

- **Chip and live-button background:** `color-mix(in srgb, var(--accent) 25%, transparent)`; the live button goes to 35% on hover
- **Chip and live-button border and text:** `var(--accent)`
- **Numbered badges:** filled with `var(--accent)`, with white text

| Project | Accent |
|---|---|
| Housing Observatory | `#9F693C` |
| Affordable for Whom? | `#D4583B` |
| On Site | `#C94A14` (Framer brand `#FB5C1F`, darkened for contrast) |
| Aside | `#6E62B8` (Framer brand `#8B80CC`, darkened) |
| Spotlight | `#80701F` (Framer brand `#8C7822`, darkened) |

Content colors that only apply inside one case study are set inline in that page's HTML, not as tokens:

- **Housing Observatory persona cards:** Newcomer `#C8440A`, Resident `#2952CC`, Researcher `#1A6B5C`
- **Aside icon headings** (Painpoints, Priority, Recommendation): `#F45336`, set inline as `--icon`
- **Spotlight wireframe notes:** badges in `#0004CC`, matching the badges drawn in the wireframes (inline `--accent`)
- **Housing Observatory dbt layer tiles** (background / border):
  - Staging: `#D6EAF8` / `#1D4E89`
  - Intermediate: `#D1F2EB` / `#0E6655`
  - Mart: `#DCCCFF` / `#874FFF`

When choosing a new accent, see §7: darker accents keep text readable.

### 2.3 Typography

Font stack: `"ABC Areal", "Inter", system-ui, -apple-system, "Segoe UI", sans-serif` (the `--font` token). **ABC Areal** (Dinamo, free fonts licence) is the typeface: a variable upright (400 to 700) plus real italics at 400, 500 and 700, in `assets/fonts/areal/`. **Its files are not in git:** Dinamo's licence forbids putting them in public repositories, and this repo is public, so `.gitignore` keeps that folder out. They exist only on machines where they were copied in from the Dinamo download, and they are not preloaded. **Inter** (`assets/fonts/inter-latin.woff2`, hosted with the site, not loaded from Google) is the fallback: the live site, built from git, shows Inter until Areal can be hosted legally (a private repo or host, or Dinamo's permission). Antialiased. Body text is 16px with a line height of 1.5.

**Six sizes, on a major-third scale** (each 1.25× the one below, from 16px). Never add a size outside this scale. The one exception is `--text-cta` (14px), used only for the dark "Get in touch" button.

| Token | Size | Line height | Used for |
|---|---|---|---|
| `--text-2xl` | 39 | 1.1 | Hero headline (`.t-display`) and the grey hero tagline under it (`.ticker`), at the same size; logo (`.logo`, 700, −0.06em) |
| `--text-xl` | 31 | 1.2 | Page title and footer "Say hello" (`.t-page`) |
| `--text-lg` | 25 | 1.3 (leads 1.4) | Section and project card titles (`.t-h2`), case-study section headings (`.cs-head h2`), sidebar title (`.case-card h1`), carousel card titles, leads (`.t-lead`), persona names (Georgia) |
| `--text-md` | 20 | 1.4 | Sub-headings (`.cs-subhead`), question tiles (`.tile__q`), accordion questions, Other project card titles, persona questions, tile leads, quotes, icon headings, card-table heads |
| `--text-base` | 16 | 1.5 | Body (`body`, `.t-body`, `.prose`), card summaries, fact values, tile titles (`.tile__title`, 600), ring numbers, Impressum text |
| `--text-sm` | 13 | 1.5 | Labels and UI: eyebrows, nav, buttons, chips, the "Available" pill, fact labels, captions, footer meta, small notes (`.tile--sm`). `.t-small` and `.t-xs` are the same size. |

Headings are 600 with slight negative tracking on the big sizes (−0.02em at 31 and 39, −0.015em at 25, −0.01em at 20). On phones (<810) the hero headline and tagline step down to 31, the page title to 25, and leads and case-study headings to 20.

Rules:
- **Sentence case everywhere:** headings, eyebrows, section index labels, buttons, link labels, tags, facts and the footer. Only the first word and proper names are capitalised (Berlin, Python, iOS, LOR, project names like Housing Observatory). The one exception is three small labels set in capitals through CSS (`text-transform`), while the HTML keeps sentence case: outline buttons, link-card labels and "Scroll for more".
- **Two-tone lead:** a lead paragraph opens with its key sentence in ink and continues in the secondary gray, at one size: `<p class="t-lead c-muted"><span class="c-ink">Key sentence.</span> The rest…</p>`. This is used for the Home "About me" teaser. The About intro splits the two: the ink statement is the page's `<h1 class="t-lead">`, and the grey part follows as its own `<p class="t-lead c-muted">`, 24px below.
- Use bold (`<strong>`, 600) inside body text to highlight key terms, the way the case studies name data sources and concepts. Italic (`<em>`) is for foreign terms and caveats.
- Each page has exactly one `<h1>`: the hero headline on Home, the page title on About, Works and Imprint, and the sidebar title on case studies (rendered by `site.js`).
- No dashes (– or —) in copy; use a comma or rephrase. Number ranges read "2021 to 2024".

### 2.4 Spacing

The scale in use is 4 · 8 · 10 · 12 · 16 · 20 · 24 · 30 · 40 · 60 · 80 · 120 px. Stick to it.

| Context | Value |
|---|---|
| Page gutter (`--gutter`) | 60 desktop · 30 tablet · 16 phone |
| Between paragraphs (`.prose > * + *`) | 12 |
| Card padding | 24 (case card, index, tiles, accordion, note). Cards with a picture sit it in a mat: 20px on project, link and carousel cards (`padding: 19px` inside the border), 16px on the smaller Other project cards. |
| Grid and column gaps | 40 (`.cols-2`, `.cols-3`, case layout, hero row); 20 for tight variants and on phones |
| Inside a case-study section (`.cs-section`) | 40 by default · `--tight` 20 · `--mid` 60 · `--loose` 80 |
| Between case-study blocks (`.case-content`) | 80 |
| Between case-study sections (`.cs-sections`) | 120 (80 on phones) |
| Home sections | 80 above and below each divider; project cards in a 2-column grid, 24 apart across and 40 down |
| Top padding, simple pages (`.page`) | nav height + 109 = 193 |
| Top padding, case studies (`.case`) | 122 |

### 2.5 Radius

Three radii, as tokens. Use only these.

| Token | Value | Used on |
|---|---|---|
| `--radius-sm` | 8 | Buttons, chips, nav triggers, dropdown items, section index links, the live button, pictures inside cards, focus ring |
| `--radius-md` | 16 | Cards (project, other, link, carousel, case card, index), panels (dropdown), tiles, persona cards, accordion, callout, note, facts bar, hero, `.cs-media`, about photo, lightbox image |
| `--radius-full` | 999 | The "Available" pill, badges, rings, "+" buttons, carousel and slideshow arrows, dots |

**Nested corners:** when a rounded element sits inside another, its radius is the outer radius minus the gap between them, so the two curves stay parallel. Don't give a nested picture the same radius as its card. When the gap is as large as the outer radius or larger, the curves can't run parallel and the inner radius is free: use 8. That's the case for every card with a picture, whose 16 or 20px mat is at least as wide as its 16 corner, and for tiles with 24px padding.

### 2.6 Borders

- Cards: `1px solid var(--line)`. Hairlines: `0.5px` on dropdown triggers and the callout.
- **Framer draws borders inside the box.** To keep its inner spacing, take 1px off the padding of a bordered element: 20px cards use `padding: 19px`, and 24px cards use `23px`. New bordered cards follow the same rule.

### 2.7 Elevation

No shadows at rest. Elevation only appears on hover or for overlays.

| Token | Use |
|---|---|
| `--shadow-card` | The one hover shadow, on every card that responds to hover: project, Other project, carousel and link cards |
| `--shadow-menu` (`0 10px 20px rgba(0,0,0,.05)`) | Dropdown panel |

Stacking order: nav `50`, dropdown panel `2` (inside the nav), lightbox `100`.

### 2.8 Motion

| Effect | Duration | Easing token | How to apply | Where |
|---|---|---|---|---|
| Slide in on page load | 0.6s | `--ease-appear` `(.44,0,.56,1)` | `data-appear="down"` (from −150px y, fades in) · `"right"` (from −150px x, fades in) · `"up"` (from +150px y, no fade) | Home and About only: nav (`<body data-nav-appear>`), hero pieces, About intro |
| Reveal on scroll, once | 0.8s | `--ease-reveal` `(.12,.23,.5,1)` | `data-reveal` (rises 150px and fades in) · `data-reveal="left"` (from +150px x) | Project cards (added automatically), Home About teaser |
| Spring (hover, chevrons, accordion, tagline) | 0.4–0.5s | `--ease-spring` `(.34,1.4,.64,1)` ≈ spring with bounce 0.2 | transitions in CSS | Card shadows, dropdown chevron (flips 180°), "+" rotates 90°, arrow nudges 3px, accordion height |
| Color and background fades | 0.2–0.3s | `ease` | transitions in CSS | Hover backgrounds, dropdown panel fade, lightbox |
| Hero tagline | holds each line 4s, then 0.5s spring | — | `data-ticker`, with one `.ticker__line` per line | Home hero |
| Availability pulse | 1.3s loop | linear | CSS keyframes `pulse` | "Available for work" pill |

Rules:
- Appear and reveal styles only apply under `html.js`, so content is never hidden when JavaScript doesn't run.
- Don't add new looping animations, and reveal each element at most once.
- Travel distance for slide-ins is always 150px.
- `prefers-reduced-motion: reduce` turns off all slide-ins, reveals, loops and smooth scrolling, and shows video controls instead of autoplaying. Every new animation must respect this.

---

## 3. Layout and breakpoints

| Breakpoint | Width | What changes |
|---|---|---|
| Desktop | ≥ 1024px | Full layout. Case studies have the sticky sidebar. From 1024 to 1199px, `.cols-3--stack-narrow` grids stack to one column (see §4.9, Grids). |
| Tablet | 810–1023px | Gutter 30. Case-study sidebar stacks above the content. Nav unchanged. |
| Phone | < 810px | Gutter 16. Nav collapses (see §4.1). All multi-column grids become one column. Project cards stack with the image on top. Type scales down (see §2.3). |

Key widths:
- **Content:** max `1440px` (`--max`), centered
- **Project cards:** on Home and Selected Works they fill the content width in two columns (`.project-list--grid`). The single wide card (max `904px`) is no longer used on a page.
- **Other project cards:** a horizontal carousel running to the right page margin, under the project cards on Selected Works.
- **Text columns:** `628px` max
- **Home hero text:** `653px`
- **Link cards:** `432px`
- **Case study:** sidebar `299px` + `40px` gap + content. On desktop, the sidebar and hero share one height set by the window (see §4.8). Stacked, the hero's ratio is `966 / 746` (`--hero-ratio`).
- **Nav:** fixed, `84px` tall (`--nav-h`)

Horizontal overflow is clipped with `overflow-x: clip` on `html` and `body`, so slide-in start positions never widen the page and sticky positioning keeps working. Don't change this to `hidden`.

---

## 4. Components

### 4.1 Navigation (two levels)

Built by `site.js` from `SITE.pages` and `PROJECTS` in `js/projects.js`. Never hand-write nav markup.

- **Layout:** logo, 30px gap, crumbs, then the dark "Get in touch ↗︎" button on the right.
- **Edge:** the bar's `--bg` background ends in a clean, straight edge, with no border, shadow or fade, so content scrolling beneath it disappears behind that line.
- **Level 1:** a dropdown with Home · About · Selected Works. Its label shows the current section: Home and Imprint show "Home", About shows "About", Works and case studies show "Selected Works".
- **Level 2:** only on case studies. A separator chevron (rotated −90°, `--muted`) is followed by a second dropdown, labelled with the current project. On a main case study it lists only the main projects. On an Other Project (see §4.7) it lists the main projects first, then a divider (`.dd__divider`, 1px `--line`) and the Other Projects, so those pages still lead back to the data work.
- **Trigger:** 36px tall; min-width 175 (level 2: 235); padding `4px 24px`; `0.5px` border in `--line`; background `--bg`, which changes to `--trigger-hover` on hover or open. Label 13/500. The 20px chevron flips 180° with a spring when open.
- **Panel:** white, radius 16, `--shadow-menu`, 10px below the trigger. Level 1: padding `24px 16px`, gap 16. Level 2: padding `16px 8px`, gap 10. Items are 36px tall, radius 8 (16 − the 8px inset of the level-2 list), centered 13/500, with a `--bg` hover; the current item uses `--active`. It fades in over 0.25s while moving 4px.
- **Behavior:**
  - Desktop opens on hover, with a 140ms close delay and an invisible 10px hover bridge.
  - Click or tap toggles it. A mouse click on a menu already opened by hover keeps it open.
  - Keyboard: Enter opens, ↑/↓ move through items, Esc closes, and the menu closes when focus leaves it.
- **Phone:** the CTA, separator and level-2 dropdown are hidden. On Works and case-study pages, the level-2 project list appears as a sub-list inside the level-1 dropdown, below a divider (smaller, `--muted`, current item in ink). It follows the same rule: main projects only, plus the divider and the Other Projects on an Other Project's page. The panel aligns right and is at least 230 wide.

### 4.2 Buttons

| Variant | Class | Specs |
|---|---|---|
| Dark CTA | `.btn.btn--dark` | 36h, min-width 170, padding `0 24px`, `--ink` background, `#F4F4F4` text 14/500 (`--text-cta`, a little larger than the other buttons), radius 8. Hover: `--bg` background, `--ink` text and a `1px --line` hairline (inset, so the size doesn't shift) |
| Outline | `.btn.btn--outline` (+ `.btn--lg` for 50h) | Transparent, `1px --line`, ink 13/400 in capitals (CSS `text-transform`), radius 8, hover `--surface`. Arrow as text "→". |
| Live project | `.live-btn` | Full width, 48h, accent tint background (25%, 35% on hover), `1px` accent border, accent text 16/600, radius 8. Label "See live project ↗︎". |

External links open in a new tab with `rel="noopener"`, and email links use `mailto:`. The "↗︎" arrow marks links that leave the site or open email.

### 4.3 Chips

`.chips > .chip`: padding `4px 12px`, radius 8 (`--radius-sm`, a soft square like the buttons, not a full pill), `1px` accent border, 25% accent background, accent text 13/500, gap 12, wrapping. A project's chips come from `tags` (cards) or `pageTags` (case-study sidebar) in `projects.js`. Use them for tools and disciplines, three per project at most.

### 4.4 "Available for work" pill

`.available`: fully rounded, `1px --line`, padding `3px 12px`, 13/500 ink. An 8px `--green` dot carries a pulsing copy of itself (scale ×2, fading to 0.1). Shown in the Home hero only. Remove it if no longer available.

### 4.5 Hero tagline (ticker)

`.ticker[data-ticker]` holds one `.ticker__line` per line, in `--muted`, 4px below the headline. Each line is a short sentence of its own ("Blending design, research and analytics."), with no leading dash. The box takes the height of the tallest line (at least two lines, `2.2em`) and clips, so a two-line tagline leaves no gap below it. Each line holds for 4s, then the next springs up from below while the old one lifts out. It pauses while the tab is hidden. Without JS, only the first line shows. Keep it to 3–5 lines.

### 4.6 Link card

`.link-card`: white, radius 16, `1px --line`, padding 19 (a 20px mat), the image radius 8 (ratio `392/366`, cover), max-width 432, content aligned right. Below it a label (13/400 in capitals through CSS, + 20px arrow icon). On hover, `--shadow-card` appears and the arrow nudges 3px. Used for the Home hero (→ Works) and the Home About teaser (→ About).

The hero's image is `assets/img/hero-projects.gif`: 392×366 to fit the card exactly, with stills from each project in rotation, held 2s each with hard cuts, looping. To add a project, keep that size and speed.

### 4.7 Project card

`.pcard > .pcard__box`, rendered from `projects.js` (never hand-write one). White, radius 16, `1px --line`, padding 19 (a 20px mat around the picture, which has radius 8), 520 tall, max-width 904.
- **Left column (346 wide):** padding `24px 16px`, gap 24. Title (`.t-h2`, 25), summary (16 `--muted`), chips.
- **Right:** image (radius 8, cover) with a white 40px "+" circle in the bottom right.
- **Hover:** `--shadow-card`, and the "+" rotates 90°.
- **Scroll:** reveals once (`data-reveal`).
- **Phone:** image on top (4:3), text below.
- **Home grid (`.project-list--grid`):** two columns across the full content width, 24 apart (40 between rows). Each card uses the phone layout (image on top, 4:3, text below with padding `24px 8px 8px`), and both cards in a row stretch to the taller one. One column below 810px. Selected Works uses the same grid.
- **No case study:** a project with `external: true` links straight to `live` in a new tab, from its cards, the "More projects" carousel and the nav, where its label has no arrow. On cards, the "+" becomes a "↗" that nudges 2px on hover (`.plus--out`) instead of rotating.

**Other project card** (`.ocard`, in `.other-list`): the secondary card for earlier UX case studies, the projects with `group: "other"` in `projects.js`. Rendered into `<div data-project-list="other">` on Selected Works only (never hand-write one). It's meant to read as secondary: a third of the project card's width, a smaller radius, and title and text only, with no chips.
- White, radius 16, `1px --line`, padding 15 (a 16px mat), the picture radius 8.
- Image on top at 4:3 (cover, from `cover`), with a 32px "+" circle 8px from the corner.
- Title 20/600, then the summary at 16px in `--muted`, like the project card summary. Padding `16px 8px 8px`, gap 4.
- **Hover:** `--shadow-card`, and the "+" rotates 90° (a "↗" nudges for `external: true`, e.g. Portfolio Sara Novi, which links to its site). **Scroll:** the whole row reveals once.
- **Layout:** a horizontal carousel from the content column to the right page margin: cards 286 wide (a third of the 904 project column), 24 apart, scroll-snap, swipeable, no visible scrollbar. Arrow buttons (`.more__arrows`, `[data-other-arrows]`) sit at the right end of the section title row and appear only when the cards overflow (`site.js`). **Phone:** cards 260 wide (at most 75% of the screen), 12 apart.
- **Elsewhere:** Other Projects stay off Home, and out of the nav and the "More projects" carousel on the main case studies and Works. On their own pages the project nav lists the main projects, a divider, then the Other Projects (§4.1). Their own case studies keep the case-study sidebar, hero and facts, and their sections follow the original Framer layouts (§4.14). Their nav lists the Other Projects, and their carousel shows the other Other Projects first, then the main projects.

### 4.8 Case-study sidebar

`<aside class="case-side" data-case-side>`, built by `site.js`. It contains:
1. **Case card:** title (25/1.2/600), summary (16 `--muted`), chips from `pageTags`. It fits its content.
2. **Section index** (`.toc`): one link per `<section id data-toc="Label">` on the page. It takes all the space between the case card and the live button. Links are 32h, radius 8, padding `4px 12px 4px 22px`, with a `--hover` background on hover. As you scroll, the section reaching the top 35% of the window is highlighted (`--active` background, weight 600). Omitted if no section has `data-toc`.
3. **Live button**, if the project has `live`. It sits at the bottom of the sidebar.

**Height rule:** on desktop, the sidebar and the hero share one height (`--side-h`), so their lower edges always line up. Both start at `--case-top` (122, below the nav) and end `--case-bottom` (24) above the bottom of the window. The sidebar stays sticky at `--case-top` while the content scrolls.
- The hero fills that height and crops its image or video with `object-fit: cover`, so its shape changes with the window. To limit the cropping on very tall windows, both stop at a square hero (or 746 tall, if that's larger), short of the bottom of the window.
- If the index doesn't have room for all its links, it scrolls inside its card (min-height 116, about two links), with a visible 6px scrollbar in `--line`. Scroll-spy keeps the current link in view.
- On windows too short even for that, `site.js` sets `--case-h` and both grow to fit the content. The sticky offset shrinks so the live button stays visible.
- Below 1024px the sidebar stacks above the content, and the hero goes back to the `--hero-ratio` shape.

Keep `.cs-hero` as the first block of `.case-content`, and don't remove `min-width: 0` from `.case-side`: a long label would widen the sidebar and shrink the hero.

### 4.9 Case-study content blocks

| Block | Markup | Specs |
|---|---|---|
| Hero | `.cs-hero > img/video` | Height from the window on desktop (§4.8), ratio 966:746 when stacked; radius 16, cover. Export media at least 1932×1492, with the important content near the center, because the edges crop as the window changes. Video: `muted loop playsinline preload="metadata" data-autoplay`. For a chart that must stay whole, add `.cs-hero--fit` with an inline `--hero-bg` matching the media's background: it fits inside the hero instead of cropping. |
| Quick facts | `dl.facts` with 4 × `div > dt + dd` | Always Type · Category · Timeframe · Tools, values in sentence case ("Personal project", "2 months"). `--fact` background, `1px --line`, radius 16, padding `12px 24px`; dt 13/500 ink, dd 16 `--muted`; 2 columns on phones. |
| Section | `section.cs-section#id[data-toc]` | `scroll-margin-top: 120px`. Gap modifiers `--tight`, `--mid`, `--loose`. |
| Section heading | `header.cs-head > p.eyebrow + h2` | Eyebrow 13/500 ink (repeats the index label); h2 25/600. Max 628. |
| Sub-heading | `h3.cs-subhead` | 20/600, max 628. Splits a long section into groups (e.g. the four figures in Uneven Ground). Titles under it are `h4.tile__title`, so headings stay in order. |
| Grouped heading and text | `.stack` (gap 20) / `.stack--40` | |
| Body text | `.prose` | Max 628, paragraphs 12 apart, disc bullets indented 20. Add `.list--spaced` to a `ul` whose bullets run a few lines each, to set them 12 apart. |
| Media | `.cs-media > img/video` | Full width, radius 16. Add `data-zoom` to an image to open it in the lightbox on click (optionally `data-zoom="larger.png"`). |
| Padded media | `.cs-media.cs-media--pad` with inline `--media-bg` | For a chart exported edge to edge: 24px padding (16 on phones) on a background that matches the image, so it gets a margin without re-exporting. The lightbox keeps the margin (30px) and background. |
| Inset image | `.inset-img` | 350 wide image, indented 24px; for small UI details. |
| Phone screen | `img.cs-screen` (or `video`) | A phone screenshot or recording at most 300 wide, so a long screen stays readable without filling the page. Use it in `.cols-3` or beside text in a `.concept__row`. Grids of phone screens skip `.cols-3--stack-narrow`, because stacked they'd run about 1000px tall. |
| Callout | `aside.callout > img + .prose` | 60px icon, `0.5px --line` border, radius 16, padding `24px 20px`. For definitions ("What is a…?"). |
| Note | `p.note > em` | White card, `1px --line`, radius 16, padding 24. One caveat or key takeaway in italics. `.note--icon` adds a 24px outlined icon on the left (`.note__icon`, in the accent colour): use a circled "i", not an exclamation point, for caveats. |
| Tile | `.tile` | `--fact` background, `1px --line`, radius 16, padding 24, gap 12. Title `.tile__title` 16/600. Set `--tile-bg` / `--tile-border` inline for colored tiles. Variants: numbered (`.tile--drs` + `.ring`), question (`.badge--lg` + `.tile__q`). |
| Grids | `.cols-2`, `.cols-3` | Gap 40, single column on phones. Items align to the top; add `.cols--equal` to stretch every card in a row to the tallest (e.g. the question tiles in Affordable for Whom?). Add `.cols-3--stack-narrow` to cards that need room: they stack between 1024 and 1199px, where three columns beside the sidebar would be under 220 wide (narrower than on any tablet). |
| Persona card | `article.persona` with `style="--accent:…"` | Accent background, `#F5F5F5` text, radius 16, padding 24, gap 50, min-height 394. Number in a 33px outlined circle, Georgia name (25), 13px description, 20px quoted question. |
| Numbered step | `.step > .badge + .prose` | 30px filled accent badge (13px number), 30 gap. Pair with `.annotated` to point at parts of an image. For a short numbered list, use `ol.steps.steps--compact > li.step > .badge + span`: gap 12, one line per item. |
| Annotated image | `figure.annotated > img + .badge×n` | Badges positioned with `left`/`top` in % of the image, with a white halo. Badges shrink to 20px on phones. 564 wide by default; set `width:100%` inline for a wide screenshot. |
| Arc list | `ol.arc > li.arc__row > .arc__num + p` | The outlined ring (40px, 16/600). For a narrative of three to five steps. |
| Numbered title | `h4.tile__title.num-title > span.ring + text` | A ring before a title, 12 apart: the four figures in Uneven Ground. |
| Concept row | `.concept > .cs-head + .concept__row` | Two equal columns (text + image or text + text), gap 40 (20 inline for text + text). `.concept__row--thumb` makes it 3:2, for text with a small picture. |

### 4.10 Accordion (About)

`.acc[data-acc] > button.acc__head + .acc__body > div > p`. White, radius 16, `1px --line`. On About every card starts open: the HTML sets `.is-open` and `aria-expanded="true"`. Header padding 24, question 20/600, 24px chevron (points down when closed, up when open). A closed card shows a `--hover` background on hover. The body opens with a spring height change; answers are 16px `--muted`. Several can be open at once.

### 4.11 "More projects" carousel

`<section data-more-projects>` at the bottom of each case study, built from the other projects in the current project's group. On an Other Project's page the main projects follow (see §4.7), so the carousel always leads back to the data work. It's removed if no other projects exist.
- **Header:** outline button "More projects →" (50h) linking to Works, with prev/next arrow buttons that only appear when the cards overflow.
- **Cards** (`.mcard`): 408 wide, white, radius 16, padding 19 (a 20px mat), the picture radius 8. Image at ratio `368/459` (portrait; uses `card`, falling back to `cover`), title 25/600, summary 16 `--muted`. Hover adds `--shadow-card` and lifts the card 4px.
- **Scrolling:** horizontal with scroll-snap and no visible scrollbar.

### 4.12 Footer

Built by `site.js`. Background `--ink`, padding `100px gutter 60px`, a 4-column grid with gap 40.
- **Columns 1–2:** "Say hello" (`.t-page`, white) and a line with an underlined "Get in touch↗" mailto link.
- **Columns 3–4:** "Send me a message" with the email (`.t-lead`), then "Or connect with me on socials" with Behance, LinkedIn and GitHub links (`.t-lead`).
- **Bottom row (13px):**
  - "© {current year} Iván Alfonso Burgos"
  - "Berlin" + live Berlin time (`Europe/Berlin`, updates every 15s)
  - "Made with ♡︎︎ from scratch"
  - "Imprint↗", right-aligned
- **Links:** fade to 70% opacity on hover.
- **Phone:** one column.

### 4.13 Lightbox

Click-to-enlarge for `img[data-zoom]`. Backdrop `rgba(33,33,33,.7)`, image centred with flexbox, up to 1200px wide (and the window width minus 80px) and at most the window height minus 80px, so tall charts open whole. These limits use window units, not percentages, so every browser sizes and centres it the same, with radius 16, scaling up from 0.96 with a spring. An image from a `.cs-media--pad` frame keeps a 30px margin in its frame's background. Click or Esc closes it, and focus returns to the image. Zoomable images are keyboard-focusable and show a zoom-in cursor.

### 4.14 UX case-study blocks

Ported from the Framer layouts of the Other Projects, so On Site, Aside and Spotlight match their originals. Use them on those pages; prefer §4.9 blocks on new case studies.

| Block | Markup | Specs |
|---|---|---|
| Tile variants | `.tile--surface` · `.tile--sm` · `.tile--outline` | White tile · small tile (padding 15, radius 16, 13px) · white with an accent border (a "need" in a user-story table). |
| Tile icon | `img.tile__icon` (`--sm`) | 80px (60px with `--sm`, and on phones) black line icon at the top of a tile. Icons are shared as `ux-icon-*.png`. |
| Ring number | `span.ring` | 40px white circle, `1px --line`, 16/600 number. The one style for a number that labels an item: numbered tiles, questions, features and figure titles. Never show a bare number. Filled accent badges (`.badge`) are for a different job: steps and image annotations. |
| Lead in a tile | `.tile__lead` | 20/500, for a scenario, hypothesis or card title. |
| Icon heading | `.icon-head > svg + text` | 32px outlined icon in `--icon` (default the accent) beside a 20/500 label: Problem, Solution, Priority… |
| Quote | `blockquote.quote` | 20/500, `1px --line` rule on the left, 24 padding. Interview quotes, usually in `.cols-3`. |
| Persona with photo | `article.profile > img + .profile__body` | White card, radius 16, photo column 265 (radius 8) beside name (20/500), goals and frustrations (16px) and a 16/500 quote. One column on phones. |
| Card table | `.grid-table[style="--cols:3"]` | Grid of cards with `.grid-table__head` headers (20/600, centred) or `.icon-head` headers; `.grid-table__gap` keeps an empty cell; `.grid-table__row-start` marks the first cell of a row. On phones it's one column; headers hide and each cell shows its column through `data-label`. |
| Formats list | `ul.formats > li(.is-open) > b > img + text` | Format names with 40px icons; the open one sits on `--fact` with its description, the others at 60% opacity (like the Framer accordion). |
| Before/after | `.compare > img + .compare__before > img` + handle + `input[type=range]` | The "after" screen, with the "before" over it up to the handle. Width `--compare-w` (309 by default). `site.js` moves `--pos`; drag, tap or use the arrow keys. Pair with notes in `.compare-row`. |
| Slideshow | `.slides[data-slides] > .slides__track > img…` | One slide at a time on `--fact`, scroll-snap, arrow buttons added by `site.js` (hidden at the ends). Pair with a notes tile in `.slides-row` (2:1). |
| Sideways scroller | `.cs-scroll > img` | For a very wide image (the On Site style kit): the image keeps `--scroll-h` (624, 400 on phones) and scrolls sideways. Keyboard-focusable. Put its text in an `.sr-only` block after it. |
| Pinned notes | `.pinned > ul.pinned__side--left + img.pinned__screen + ul.pinned__side--right` | A screen (`--pinned-w`, 302) with notes beside it; each `li` sets `--y`, its top as a % of the screen height, and a ringed dot marks the screen edge. Below 1200 the notes move under the screen. |
| Screen flow | `.flow` | Phone screens three across (two on phones), notes as small `.tile`s in the gaps, `.flow__span` over two columns, `.flow__gap` for an empty cell (hidden on phones). |
| Picture pair | `.cs-media.cs-pair > img + img` | Two pictures side by side as one rounded image, each cropped to `--ratio`. |
| Prototype embed | `iframe.cs-embed` | Embedded Figma prototype, full width, `--embed-h` tall (650; 560 on phones), `1px` border, radius 16. Use `loading="lazy"` and a `title`. |
| Helpers | `.cs-figure` · `.callout--wide` · `.callout--surface` · `.cs-narrow` · `.stack--tight` · `.cols-3--pairs` · `.cols-3--keep` | Image (radius 16) with a 13px `--muted` caption · full-width callout · white callout · 650 max width · 8px stack · two blocks per column with aligned rows · three columns kept on phones. |

Captures: blocks that were layered Framer drawings (the On Site style kit, the Aside phone mockups and final composite, the Spotlight style guide and objectives phone) are 2× screenshots of the live Framer pages, taken with headless Chrome. Text inside them is repeated in an `.sr-only` block or the alt text.

---

## 5. Page templates

| Page | Structure |
|---|---|
| Home (`index.html`) | Full-height hero aligned to the bottom: "Available" pill, headline, tagline, "Scroll for more ↓" on the left; link card to Works on the right. Then a divider, "Overview / Selected Works" with project cards in a two-column grid and a "View all projects →" button, then a divider and the "About me" lead with a link card to About. Then the footer. |
| Selected Works (`works.html`) | Page title, then the project cards (main projects) in two columns, as on Home. Then a divider (120 above, 80 below; 80 and 40 on phones), a "UX/UI Design / Other Projects" section title, and the Other project cards 40 below it (§4.7). |
| About (`about.html`) | Two columns: intro (an ink statement, the `<h1>`, then the `--muted` lead as its own paragraph, both `.t-lead`) and a black-and-white portrait (ratio 633/400). Then the accordion (4 questions, as wide as the intro) beside a bordered card (as wide as the photo) saying "Currently open for new opportunities…". |
| Case study (`<slug>.html`) | Sidebar + content. Content order: hero → quick facts → sections (each with an `id`, `data-toc`, eyebrow and h2) → usually ends with "Retrospective / What I learned". Then "More projects" and the footer. Start from `project-template.html`. |
| Other Project (`onsite.html`, `aside.html`, `spotlight.html`) | The same sidebar, hero and facts. Sections, text and images follow the original Framer pages, built with §4.14 blocks; headings are in sentence case like every page, and only spelling slips were fixed. No live button: the Figma prototypes are embedded in the page. |
| Imprint (`imprint.html`) | Title + date, then an address card (300 wide) beside the legal text (16px `--muted`, headings in ink). The legal text ends with a fonts section (Schriftarten) naming ABC Areal and Inter, both served from the site itself, never from Google. |

---

## 6. Content and assets

- **Voice:** first person, plain and specific. Section headings are claims or questions ("Who is it for?", "Public Data. Private Effort."). The eyebrow names the section; the h2 says something about it.
- **Project summary** (`projects.js` → `summary`): one sentence of about 10–25 words, saying what was built and for whom.
- **Images:**
  - Case-study hero: 966:746, exported at 2× (1932×1492 or larger), with the important content near the center.
  - Project card image: landscape; it's cropped to fill.
  - Carousel `card` image: portrait (368:459).
  - Compress everything. Prefer MP4 over GIF for anything animated (one GIF on the site is 8.5 MB).
- **File names:** `assets/img/<project-prefix>-<what>.png` (e.g. `ho-dbt-dag.png`, `afw-lor.png`) and `assets/video/<prefix>-<what>.mp4`.
- **Proportions:** keep the `width` and `height` attributes on every `<img>`. The base CSS sets `height: auto`, so images scale without stretching. Only boxes that deliberately crop (hero, card images) set a fixed height with `object-fit: cover`.
- **Alt text:** describe what the image shows and why it matters. Use `alt=""` for decorative images, such as icons beside text that already says the same thing.
- **Videos:** always `muted loop playsinline preload="metadata" data-autoplay`. They play only while on screen.
- **Projects:** add, remove or reorder them only in `js/projects.js`. Cards, nav, sidebars and the carousel all follow from it. A project with `group: "other"` is an Other Project (§4.7).
- **Analytics:** every page (and `project-template.html`, so new case studies get it) loads GoatCounter before `</body>`: `<script data-goatcounter="https://ivan-alfonsoburgos.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>`. It sets no cookies and stores no IP addresses; the Imprint describes it. It doesn't count visits from localhost.
- **Prototypes:** the Other Projects embed their Figma prototypes in the page (`iframe.cs-embed`, §4.14), as the originals did, so they have no `live` link.

---

## 7. Accessibility

Contrast, measured against WCAG 2.1, where small text needs 4.5:1 and large text 3:1:

| Pair | Ratio | Status |
|---|---|---|
| `--ink` on `--bg` / white | 15.3 / 16.1 | ✅ |
| Footer text on `--footer` | 14.8 | ✅ |
| `--muted` on `--bg` / white / `--fact` / `--hover` | 5.1 / 5.4 / 4.9 / 4.7 | ✅ |
| Chip text on its tint: Housing / Affordable | 3.2 / 2.8 | ⚠️ |
| White badge text on accent: Housing / Affordable | 4.6 / 4.0 | ✅ / ⚠️ |
| White badge text on accent: On Site / Aside / Spotlight | 4.7 / 5.1 / 4.9 | ✅ |
| Chip text on its tint: On Site / Aside / Spotlight | 3.3 / 3.7 / 3.6 | ⚠️ (same pattern as above) |
| Other project card summary (`--muted` on white) | 5.4 | ✅ |
| Persona text: orange / blue / green | 4.5 / 6.1 / 5.8 | ✅ |

The ⚠️ pairs come from the original Framer design and are kept for visual fidelity. **Don't spread them further:**
- New small text should use `--ink` or `--muted`, both above 4.5:1. Don't add another grey.
- When choosing a new project accent, aim for at least 4.5:1 for white text on the accent, and check the chip contrast. Deeper, darker tones work better than bright ones.

Other rules:
- Visible focus: `outline: 2px solid var(--ink)` with a 3px offset. Don't remove it.
- Every interactive element is a real `<a>` or `<button>`. Dropdowns and accordions update `aria-expanded`, and the current page uses `aria-current`.
- One `<h1>` per page, with headings in order.
- Respect `prefers-reduced-motion` (see §2.8).

---

## 8. Rules for changes

1. Read this file first. Afterwards, update it if any token, component or pattern changed. Also update `design-system.html` (its demos and a changelog entry).
2. Plain HTML, CSS and JS only: no framework, no build step, no dependencies.
3. New colors, radii, shadows and easings become tokens in `:root`. No raw values in component rules. The exception is per-project content colors, which are set inline.
4. Projects come only from `js/projects.js`; never hand-write cards, nav entries or carousel items.
5. Anything hidden for an animation must be scoped under `html.js`.
6. Reuse the existing components in §4 before inventing new ones. If a new one is needed, follow these tokens and document it here.
7. Check every change at 1440×900, 1280×800, 1024 wide, tablet (~900), and phone (375). Also check reduced motion, keyboard use of the nav, and that the console has no errors.
