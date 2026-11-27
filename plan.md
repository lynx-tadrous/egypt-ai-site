# plan.md — Egypt Country Website (AI-first rebuild)

> Final plan (draft 4) · planner model: Claude Opus 5.5 · status: BUILT and live
> **Source of truth:** `Gen-AI-Planning-Activity-Requirements.pdf`. This plan turns those requirements
> into decisions but must never override or leave out a requirement from the PDF. If anything is
> unclear or conflicts, flag it before going ahead rather than making assumptions.
> **Which decisions count:** §13 (Swiss design) replaces §5. §12 replaces earlier content and media
> choices. §2 and §4 below have been updated to the final decisions.

## 1. Concept

**Title:** "Egypt, Up Close"
A four-page site about Egypt. It's a fresh build and doesn't copy any earlier site.
The tone is personal and observational, like a returning traveller's notebook. The
site uses Lynx's own photographs, and the writing is factual and clear.

**Audience:** curious general readers and classmates/instructor; mobile-first.

## 2. Site map

| File | Page | Purpose | Required elements placed here |
|---|---|---|---|
| `index.html` | Cairo Streets | Intro to Egypt, Cairo as entry point | hero image, blockquote, photo gallery (Grid) |
| `nile.html` | The Nile & Aswan | Geography, the river, Aswan | quick-facts table, Aswan photos |
| `daily-life.html` | Daily Life | Food, markets, street life | photos, video, contact form ("Send a travel question") |
| `credits.html` | Credits | Every asset, source, licence and AI tool, per page | credits grouped by page |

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

**Licensing (Creative Commons requirement):**
- Lynx is the creator and copyright holder of all photos, the video and the site text, and releases
  them under **CC BY 4.0**. The credits page and footer state this.
- Any third-party content must have a verified Creative Commons or public-domain licence
  (here: the Herodotus quote, G. C. Macaulay translation, 1890, public domain).
- Facts are rewritten in Lynx's own words and cited to their sources (CIA World Factbook, UNFPA).
  Citing a source does not mean the source licenses the rewritten text.
- Every credit lists creator, source, licence and the page where the content is used, and keeps
  original work separate from outside sources.

- **Images:** 13 of Lynx's own Egypt photos in `/images/`, already exported for the web
  (JPG, 1600px wide, under ~260 KB each). `width`/`height` set, `loading="lazy"` below the fold,
  meaningful `alt` text on every image.
- **Video:** Lynx's own Cairo street clip on Daily Life.
  `<video controls preload="metadata" poster="...">`, MP4 (H.264), 4.6 MB, no autoplay.
  If the clip has speech, add `<track kind="captions">` and a short transcript.
- **Favicon:** Lynx's existing favicon set in `/icons/`: `favicon.ico`, `favicon.svg`,
  `favicon-96x96.png`, `apple-touch-icon.png`, 192 and 512 PNGs and `site.webmanifest`.

## 5. Design direction (draft 1, replaced by §13)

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
  (built as: mobile-first base styles, then min-width media queries at 40em and 64em at the end).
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

- Public GitHub repo: `egypt-ai-site` (https://github.com/lynx-tadrous/egypt-ai-site)
- Hostinger: upload to a NEW folder `public_html/egypt-ai-site/` → `notfromhere.dev/egypt-ai-site/`.
  Do NOT touch `/country-website/`. Use relative paths so it works in a subfolder.

## 11. Open questions for Lynx (all resolved)

1. Place: Egypt.
2. Title: "Egypt, Up Close". Design: changed to Swiss style (§13).
3. Photos and video: Lynx's own (§4, §12).
4. Content focus: Cairo streets, the Nile and Aswan, daily life.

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
- **Flexbox is still required:** Flexbox for the header, navigation and footer; CSS Grid for the
  12-column section layout, the photo gallery and image pairs. Both stay in.

## 14. Changes after the second-model review (draft 4)

A second AI model reviewed this plan against the PDF. Changes made:
- Combined the drafts: §2 and §4 now show the final decisions, §5 is marked as replaced, and the
  PDF is stated as the source of truth.
- Added the licensing statement in §4 (own work under CC BY 4.0; third-party content verified).
- Stated that Flexbox and Grid are both required in the Swiss design (§13).
- Credits page now says who did what: AI for planning and code, Lynx for direction, content,
  design decisions and review.
- Not adopted: wireframes (recommended, not required, and the site was already built) and
  removing `action="#"` from the form (valid as it is).
