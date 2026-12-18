# caio.center design system

Extracted from `src/styles.css`, `src/motion.js` and the three pages, as of commit `c81b6ad`.

- `tokens.css`: custom properties, ready to import in another project.
- `tokens.json`: the same values in Design Tokens (DTCG) format, for Figma or Style Dictionary.

The site does not import these files yet: `src/styles.css` stays the source of truth. Update both when a value changes.

## Character

Dark ink, white, one warm orange. Flat surfaces, no shadows, no gradients, no photos. Structure comes from 2px rules, big numbers and generous space. Poppins for titles and numbers, Inter for reading.

## Color

### Neutrals

| Token | Hex | Use |
| --- | --- | --- |
| `--c-ink` | `#111827` | Text, dark sections, footer, dark buttons |
| `--c-navy` | `#263042` | Cards on dark sections, dark button hover |
| `--c-body` | `#3d4553` | Body copy on light |
| `--c-muted` | `#5b6474` | Secondary copy, eyebrows |
| `--c-subtle` | `#8a93a3` | Step numbers, input border |
| `--c-faint` | `#aeb6c4` | Small text on dark |
| `--c-silver` | `#c9d0db` | Eyebrows on navy |
| `--c-soft` | `#d5dae3` | Body copy on dark |
| `--c-surface` | `#f4f5f7` | Alternate section and card background |
| `--c-white` | `#ffffff` | Page background, text on dark |

### Lines

| Token | Hex | Use |
| --- | --- | --- |
| `--c-line` | `#d5dae3` | Borders on light (same value as `--c-soft`) |
| `--c-line-dark` | `#2f3848` | Borders on ink |
| `--c-line-navy` | `#465164` | Borders on navy |

### Accent

| Token | Hex | Use |
| --- | --- | --- |
| `--c-accent` | `#ff6a3d` | Primary button fill, accent text on dark, brand dot |
| `--c-accent-hover` | `#ff7f57` | Primary button hover |
| `--c-accent-strong` | `#f2552c` | Accent section fill, big numbers on light |
| `--c-accent-dark` | `#b93a16` | Accent text and focus ring on light |

### Contrast (WCAG 2.2, text needs 4.5:1, large text 3:1)

| Foreground | Background | Ratio | Verdict |
| --- | --- | --- | --- |
| ink | white | 17.74 | pass |
| body | white / surface | 9.66 / 8.85 | pass |
| muted | white / surface | 5.97 / 5.47 | pass |
| subtle | white | 3.10 | large text only |
| subtle | surface | 2.84 | fail, also for large text |
| faint | ink | 8.69 | pass |
| soft | ink / navy | 12.64 / 9.45 | pass |
| accent | ink / navy | 6.24 / 4.66 | pass |
| ink | accent / accent-strong | 6.24 / 5.16 | pass |
| accent-dark | white / surface | 5.71 / 5.23 | pass |
| accent-strong | white / surface | 3.44 / 3.15 | large text only |
| accent | white | 2.85 | fail: never orange text on white |
| white | accent-strong | 3.44 | large text only: use ink on orange |

Rules that follow:

- Text on orange is always ink, never white.
- Orange text on white uses `--c-accent-dark`. `--c-accent` is for dark backgrounds.
- `--c-subtle` is not a text color.

## Surfaces

Four contexts. Each one fixes background, text and accent.

| Context | Class | Background | Text | Secondary | Accent |
| --- | --- | --- | --- | --- | --- |
| Light | none | white | ink | body, muted | accent-dark, accent-strong for numbers |
| Surface | `bg-surface` | surface | ink | body, muted | accent-dark |
| Dark | `on-dark` | ink | white | soft, faint | accent |
| Accent | `on-accent` | accent-strong | ink | ink | none |

## Typography

Fonts are self-hosted with Fontsource, Latin subset: Inter 400, 500, 600 and Poppins 500, 600, 700.

| Role | Class | Font | Size | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Hero title | `title-hero` | Poppins 600 | clamp(40px, 6vw, 68px) | 1.05 | -0.02em |
| Closing CTA title | `title-cta` | Poppins 600 | clamp(32px, 4.4vw, 52px) | 1.1 | -0.01em |
| Section title | `title-section` | Poppins 600 | clamp(30px, 4vw, 44px) | 1.15 | -0.01em |
| Section title, small | `title-section-s` | Poppins 600 | clamp(28px, 3.6vw, 40px) | 1.15 | 0 |
| Subsection | `title-sub` | Poppins 600 | clamp(26px, 3.2vw, 36px) | 1.2 | 0 |
| Block title | `title-m` | Poppins 600 | clamp(24px, 3vw, 32px) | 1.2 | 0 |
| Stat caption title | `title-stat` | Poppins 600 | clamp(22px, 2.4vw, 28px) | 1.2 | 0 |
| Statement | `title-statement`, `-l` | Poppins 600 | clamp(26px, 3.6vw, 42px), clamp(28px, 4vw, 46px) | 1.2, 1.15 | -0.01em |
| Card title | `fs-20` to `fs-32` | Poppins 600 | 20 to 32px | 1.2 to 1.3 | 0 |
| Eyebrow | `eyebrow` | Poppins 500 | 14px | 1.6 | 0 |
| Kicker | `kicker` | Poppins 600 | 16px | 1.6 | 0 |
| Lead | `lead` | Inter 400 | 20px | 1.55 | 0 |
| Body | none | Inter 400 | 16px | 1.6 | 0 |
| Small | `fs-14` | Inter 400 | 14px | 1.5 | 0 |
| Big number | `stat-xl`, `stat-l`, `stat-m` | Poppins 600, tabular | clamp(64px, 9vw, 104px), 72px, 64px | 1 | -0.03em, -0.02em |
| Step number | `step-num` | Poppins 600 | 40px | 1 | 0 |
| Logo | `logo` | Poppins 700 | 36px (24px in footer) | 1.6 | -0.01em |

Eyebrows are sentence case, not uppercase.

## Space and layout

- Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 56, 64, 96 px.
- Container: 1160px max, 24px gutter.
- Section: 96px top and bottom, 48px between blocks.
- Hero: 72px top, 96px bottom, 56px gap.
- Cards: 28px padding by default, 32px or 40px for featured ones, 12px inner gap.
- No breakpoints. Layout is `flex-wrap` plus a `flex-basis` per column (`row` > `col basis-280`), so columns stack on their own when they no longer fit. Titles scale with `clamp()`.

## Shape

- Radius 12px on cards and boxes, 8px on buttons and inputs, 999px on chips, 4px on the focus ring.
- No shadows. Depth comes from background change (white, surface, ink, navy).
- Rules: 2px ink on top of a column (`rule-top`), 2px accent variant (`rule-accent`), 4px accent on top of the featured card, 1px lines inside lists and tables.

## Components

| Component | Class | Notes |
| --- | --- | --- |
| Top bar | `topbar`, `logo`, `nav`, `nav-link` | On ink. Current page: 2px accent underline via `aria-current="page"` |
| Primary button | `btn btn-accent` | Orange fill, ink text, Poppins 600, radius 8px. Sizes `btn-sm`, default, `btn-lg`, `btn-xl` |
| Dark button | `btn btn-navy` | Ink fill, white text, navy on hover |
| Text link | `link-light`, `link-strong`, `text-link` | Poppins 500 or 600, underlined |
| Card | `card` + `bg-surface`, `bg-white`, `bg-navy`, `on-dark`, `on-accent` | Flex column, radius 12px |
| Featured card | `card card-highlight` | White, 4px accent top border |
| Outline card | `card card-outline` | 1px line border |
| Ruled column | `rule-top` (+ `rule-accent`) | 2px top rule, used for stats and steps |
| Statement box | `statement-box` | Ink box with a large sentence |
| Callout | `callout` | Orange box, ink text |
| Chip | `chip` | Pill, 1px border, 14px |
| Check list | `check-list` | Icon rows with separators, light and dark variants |
| Bullet list | `bullet-list` | Plain list, 12px gap |
| Comparison table | `table-scroll` > `plan-table` | On dark, 2px accent header rule, scrolls sideways under 760px |
| Big stat | `stat-xl`, `stat-l`, `stat-m` + `stat-label` | Number, label, source line |
| Step | `step-num` + title + text | Numbered steps in a row |
| Input | `input` | 16px padding, 1px border, radius 8px |
| Closing CTA | `on-accent` > `cta-inner`, `cta-text`, `cta-note`, `cta-action` | Full-width orange band at page end |
| Footer | `site-footer`, `footer-inner`, `footer-link`, `footer-legal` | On ink |

Focus: 2px outline with 3px offset. `accent-dark` on light, `accent` on dark, ink on orange.

## Motion

Library: Motion. Everything runs only under `prefers-reduced-motion: no-preference`; content is visible without JS.

| Pattern | Values |
| --- | --- |
| Reveal on scroll | opacity 0 to 1, y 16 to 28px to 0, spring `visualDuration` 0.7, `bounce` 0.1, stagger 0.05 to 0.09s |
| Hero entrance | same spring, y 20px, stagger 0.09s after 0.1s |
| Hover lift | button y -2px, card y -3px and scale 1.01, text link x 3px; spring stiffness 500, damping 30 |
| Press | button scale 0.97 |
| Counters | 0 to value in 1.4s, ease out, Italian number format |
| Scroll progress | 3px accent bar on top of the page |
| CSS transitions | 0.2s, `cubic-bezier(0.22, 1, 0.36, 1)` |

Only `transform` and `opacity` are animated.

## Voice

- Italian, second person singular for companies and professionals, plural (`voi`) for recruiters.
- Short declarative titles that end with a period.
- Numbers always carry their source next to them.
- Fixed names: Chief AI Officer (CAIO), Metodo Statera, AI Act, ISO/IEC 42001, UNI 11621-8.

## Known gaps

- `--c-soft` and `--c-line` share one value.
- Spacing, font sizes and motion have no tokens in `src/styles.css`; they live as raw numbers in utilities and components.
- 14 `basis-*` and 6 `mw-*` utilities with one-off values: the layout grid is not systematic.
- `step-num` on `bg-surface` cards is 2.84:1.
- `src/motion.js` hardcodes `#FF6A3D` for the progress bar instead of reading `--c-accent`.
