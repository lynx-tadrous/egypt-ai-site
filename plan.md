# plan.md — Egypt Country Website (AI-first rebuild)

> Draft 1 · planner model: Claude Opus 5.5 · status: FOR REVIEW
> Source of truth: `Gen-AI-Planning-Activity-Requirements.pdf`
> Anything marked **[DECIDE]** needs Lynx's input before implementation.

## 1. Concept

**Working title:** "Egypt, Up Close" **[DECIDE: title]**
A four-page site about Egypt. It's a fresh build and doesn't copy any earlier site.
The tone is personal and observational, like a returning traveller's notebook. The
site uses Lynx's own photographs, and the writing is factual and clear.

**Audience:** curious general readers and classmates/instructor; mobile-first.

## 2. Site map

| File | Page | Purpose | Required elements placed here |
|---|---|---|---|
| `index.html` | Home / Cairo | Intro to Egypt, Cairo as entry point | hero image, blockquote |
| `nile.html` | The Nile & the Land | Geography, the river, regions | table (regions or quick facts), video |
| `daily-life.html` | Food, Language & Daily Life | Culture, food, Arabic phrases | image(s), contact form ("Send a travel question") |
| `credits.html` | Credits | Every asset + AI tools used, per page | credits grouped by page |

Every page has the same header, nav, footer, skip link, favicon set and meta description.
Two-plus images, table, video, blockquote and form are all covered at least once.

## 3. Content plan

Text is original and written for this site; AI drafts get fact-checked against
the sources listed in the credits. No copied text.

- **Home:** 2–3 short sections (Where Egypt is, Cairo today, Why visit).
  Blockquote: a short, properly attributed quote from a public-domain source
  (e.g. Herodotus, *Histories* Book II, "Egypt is the gift of the Nile",
  in a public-domain translation) with `<cite>`.
- **Nile:** the river's role, Upper vs Lower Egypt, the desert.
  Table: Egypt quick facts (capital, population, language, currency, area, time zone),
  with `<caption>`, `<thead>`, `scope` on headers. Figures must be cited.
- **Daily life:** food (koshary, ful, bread), everyday Arabic phrases
  (could be a second table or a `<dl>`), street life. Contact form at the bottom.
- **Credits:** see §6.

## 4. Media plan

- **Images:** Lynx provides own Egypt photos → put in `/images/`. **[DECIDE: which photos, ~5–8]**
  - Licence them CC BY 4.0 (owner's choice) and state that on the credits page.
  - Export each as WebP (fallback JPG) at 2 sizes (~800w and ~1600w); use `srcset`/`sizes`,
    `width`/`height` attributes, `loading="lazy"` below the fold. Target < 200 KB each.
  - Every image gets meaningful `alt` text (decorative ones get `alt=""`).
- **Video:** **[DECIDE]** own short clip (preferred), OR a CC-licensed clip from
  Wikimedia Commons, with its exact licence recorded.
  - Use `<video controls preload="metadata" poster="...">` with MP4 (H.264), compressed (< 5 MB),
    no autoplay, and a `<track kind="captions">` if there is speech.
- **Favicon:** `favicon.ico` (32×32), `favicon.svg`, `apple-touch-icon.png` (180×180),
  `icon-192.png` and `icon-512.png` + `site.webmanifest`. Simple mark: **[DECIDE: e.g. sun disc / Nile line]**.

## 5. Design direction  **[DECIDE: approve or redirect]**

- **Mood:** warm, sunlit, editorial. Lots of space, big photos, calm typography.
- **Palette (draft, must pass WCAG AA contrast):**
  - sand `#F3E9D7` (background), ink `#1F1A17` (text), Nile blue `#1F4E5F` (links/nav),
    terracotta `#B5532E` (accents, used only on large text or decoration if contrast is too low).
- **Type:** one custom font via Google Fonts or self-hosted woff2, e.g. a serif display
  for headings (Fraunces / Playfair Display) + system sans for body. `font-display: swap`.
- **Layout:**
  - Mobile (320px+): single column, stacked nav (or a simple wrapped nav; no JS required).
  - **Flexbox:** header/nav bar, and footer.
  - **CSS Grid:** photo gallery on Home and a two-column text/image layout ≥ 48em.
  - Breakpoints (min-width, mobile-first): `40em`, `64em`; max content width ~75rem
    so it holds up at 1920px.
- Visible focus styles (`:focus-visible`), hover ≠ only cue.

## 6. Credits page spec

Grouped by page (Home / Nile / Daily Life / Site-wide). Each entry includes:
asset name, creator (linked to their site/profile), source link, licence (linked),
and **where it's used**. Include:
- Lynx's photos (CC BY 4.0, © Lynx Tadrous)
- video, font, any icon, normalize.css (MIT)
- factual sources for text and the quick-facts table
- **AI used:** models + tools, what each did (planning, review, implementation),
  with a link to the tool.

## 7. Technical spec

```
egypt-ai-site/
├── index.html  nile.html  daily-life.html  credits.html
├── css/  normalize.css  styles.css
├── images/   video/   icons/ (favicons)
├── site.webmanifest
├── plan.md   README.md
```
- One external stylesheet (`styles.css`) used by every page (+ normalize.css allowed).
  No frameworks, no templates.
- Each page: `<!doctype html>`, `lang="en"`, charset, viewport, unique `<title>`,
  unique `<meta name="description">`, favicon links.
- Semantic structure: `header`, `nav` (with `aria-label="Main"`), `main id="main"`,
  `section`s with headings in order (one `h1` per page), `figure`/`figcaption`, `footer`.
- Current page marked in nav with `aria-current="page"`.
- Clean, indented HTML; CSS organized: reset/base → typography → layout → components → media queries
  (or mobile-first base with min-width queries after each component **[DECIDE: style]**).
- Comments noting AI assistance in README and commit messages.

## 8. Accessibility checklist

- [ ] Skip link as first focusable element → `#main`, visible on focus
- [ ] Full keyboard navigation, logical tab order, visible focus
- [ ] Contact form: every control has a `<label for>` matching its `id`; `fieldset`/`legend`
      for a radio group (e.g. "Preferred reply: email / phone"); `type="email"`, `autocomplete`,
      `required` where sensible; `<button type="submit">`. Form needn't submit anywhere (`action="#"`).
- [ ] Alt text, table captions/scope, video captions/poster
- [ ] Colour contrast AA; text resizes to 200% without breaking
- [ ] No content lost from 320px to 1920px; no horizontal scroll

## 9. Implementation steps (for the implementing agent)

1. Scaffold folders, `normalize.css`, empty `styles.css`, favicon files, manifest.
2. Build `index.html` fully (shared header/nav/footer pattern) and base CSS mobile-first.
3. Copy the shell to the other 3 pages; add each page's content and elements.
4. Add Flexbox (header/footer), Grid (gallery, two-column), custom font.
5. Add the media-query layers at 40em and 64em.
6. Build credits page from the assets actually used.
7. Self-check against §8 and the requirements PDF; validate HTML (W3C validator) and CSS.
Commit after each step: `git commit -m "<what>" --trailer "Assisted-by: <model>"`.

## 10. Deploy

- Public GitHub repo: `egypt-ai-site` **[DECIDE: name]**
- Hostinger: upload to a NEW folder `public_html/egypt-ai-site/` → `notfromhere.dev/egypt-ai-site/`.
  Do NOT touch `/country-website/`. Use relative paths so it works in a subfolder.

## 11. Open questions for Lynx

1. Keep Egypt, or another place?
2. Title, and approve/redirect the design direction (§5)?
3. Which photos (and is there a short video of your own)?
4. Any content focus you want (e.g. a specific city, music, food)?

## 12. Decisions after review (draft 2)

- **Place:** Egypt. **Title:** "Egypt, Up Close".
- **Pages:** Home renamed "Cairo Streets" (blockquote + photo gallery); "The Nile & Aswan" (quick-facts table + Aswan photos);
  "Daily Life" (Lynx's own Cairo street video + contact form). The video moved here because it's a street scene.
- **Images:** Lynx's own photos, already exported for web (JPG, 1600px wide, under ~260 KB each), so no extra WebP/srcset step.
- **Favicon:** reuse Lynx's existing favicon set (own design), in `/icons/`.
- **Font:** Fraunces (Google Fonts) for headings, system sans for body.
- **Colours:** text clay darkened to `#9A4325` to pass AA contrast on sand (5.45:1).
- **Facts:** area from the CIA World Factbook; population 2025 estimate from UNFPA; quote from Herodotus,
  G. C. Macaulay translation (1890, public domain).
- **Deploy folder:** `public_html/egypt-ai-site/`.

## 13. Design change (draft 3, requested by Lynx)

- **New direction:** minimal Swiss / International Typographic Style layout and typography.
- **Type:** Inter (Google Fonts) for everything; big, tight bold headlines; flush-left, ragged-right text.
- **Colour:** black on white with one red accent (`#D0021B`, 5.67:1 on white) for section numbers, current page and focus.
- **Layout:** numbered sections separated by thin black rules; at 64em and up a 12-column grid puts each section
  label in columns 1–3 and the content in 4–12. Square corners, no shadows or backgrounds.
- Replaces the warm sand/Nile-blue palette and Fraunces serif from §5 and §12.
