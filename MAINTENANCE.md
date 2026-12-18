# CIRAS-AI website maintenance

The site is deliberately static and has no build step.

## Main content

- `index.html`: Spanish page content
- `en/index.html`: English page content
- `legacy/`: previous Programa Centro CIRAS website

The two HTML files now contain only page structure, text, links and image references.
They contain no embedded CSS or page-specific JavaScript.

## Styling

- `assets/css/main.css`: original HTML5 UP Stellar stylesheet
- `assets/css/ciras-ai.css`: all CIRAS-AI-specific styling and visual overrides
- `assets/css/noscript.css`: fallback when JavaScript is disabled

For most visual changes, edit only `assets/css/ciras-ai.css`.

## JavaScript

- `assets/js/main.js`: original HTML5 UP behavior
- `assets/js/ciras-ai.js`: CIRAS-AI-specific menu scrolling behavior

## Images and logos

- `images/backgrounds/`
- `images/branding/`
- `images/pillars/`
- `images/meta/`

## Bilingual updates

When changing wording or adding a section, update both:

1. `index.html`
2. `en/index.html`

The pages share the same CSS and JavaScript.


## HTML paragraph formatting

Long `<p>` elements are intentionally kept on a single source line. This avoids
accidental spaces around inline elements such as `<strong>` and `<em>`, and
makes the prose easier to read and edit directly.

## Colour palette

The current palette is defined at the top of `assets/css/ciras-ai.css`:

- near-black neutrals;
- Inferno-inspired purple, magenta, orange and amber accents;
- the official USACH green/orange pair retained only in the thin institutional line.


## Partner and organization links

The associated-organization links are stored directly in the Network section of
both `index.html` and `en/index.html`. When adding a new partner, update both
language pages.

## Image credits

Image credits are listed in the footer of each language page. When replacing a
pillar image, update both the image files in `images/pillars/` and the credit text.


## Image credits near images

The hero credit is stored in the `<header id="header">` element of each language
page. Each pillar image is wrapped in `<figure class="pillar-media">` with an
`<figcaption class="image-credit">`.

The display styling is in `assets/css/ciras-ai.css`.


## Chile section background

The “Chile como laboratorio natural / Chile as a natural laboratory” background
files are:

- `images/backgrounds/chile-alma-panorama.jpg`
- `images/backgrounds/chile-alma-panorama.webp`

The background and overlay are controlled in `assets/css/ciras-ai.css`.
The image credit link is stored in the Chile section of both language pages.


## Hero background options

The active hero files are:

- `images/backgrounds/hero-alma-night.jpg`
- `images/backgrounds/hero-alma-night.webp`

An optional alternative is retained as:

- `images/backgrounds/hero-la-silla-optional.jpg`
- `images/backgrounds/hero-la-silla-optional.webp`

The active and commented alternative CSS blocks are at the end of
`assets/css/ciras-ai.css`.

Active credit:
ALMA (ESO/NAOJ/NRAO)/B. Tafreshi (twanight.org)

Optional-image credit:
ESO/B. Tafreshi


## Continuous hero and logo band

The active hero is `potw1723a`, stored as:

- `images/backgrounds/hero-la-silla-optional.jpg`
- `images/backgrounds/hero-la-silla-optional.webp`

The hero and the VRIIC/FIU band are wrapped in `.hero-stage`, allowing one
continuous background image and overlay. The logo band uses a translucent dark
panel so the image remains visible behind it.

The ALMA image remains available as the commented alternative in
`assets/css/ciras-ai.css`.


## Cropped potw1723a hero

The active hero is now a left-weighted crop of `potw1723a`, stored as:

- `images/backgrounds/hero-la-silla-cropped.jpg`
- `images/backgrounds/hero-la-silla-cropped.webp`

The crop removes the bright object at the upper-right while retaining the
night sky, observatory and foreground territory.

## Chile-section antenna visibility

The Chile-section overlay is intentionally strongest near the upper text and
fades toward the bottom, leaving the ALMA antenna field unobscured. These rules
are in the dedicated Chile photographic-background block in
`assets/css/ciras-ai.css`.

## Lighter hero overlay

The final CSS block in `assets/css/ciras-ai.css` reduces the full-image dark
overlay and adds a local gradient behind the hero text. This keeps the
petroglyphs and observatory more visible without sacrificing readability.


## Institutional logo band

The logo order is:

1. CIRAS
2. VRIIC
3. FIU USACH

The HTML markup is shared conceptually between `index.html` and `en/index.html`.
Sizing and mobile layout are controlled in the final
“THREE-LOGO INSTITUTIONAL BAND” block of `assets/css/ciras-ai.css`.

On standard mobile screens, CIRAS occupies the first row and VRIIC/FIU share the
second. On very narrow screens, all three stack vertically.


## Institutional logo balance

The VRIIC logo is intentionally smaller than in the previous version so it no
longer dominates the row. Final logo widths are controlled in the
“REBALANCED INSTITUTIONAL LOGO ROW” block at the end of
`assets/css/ciras-ai.css`.


## Mobile institutional logos

On mobile, CIRAS occupies the first row and VRIIC/FIU share the second row.
The latter two are sized by equal visual height rather than width, preventing
FIU from appearing disproportionately large and VRIIC from appearing too small.

The final rules are in the “MOBILE INSTITUTIONAL LOGO BALANCE” block at the
end of `assets/css/ciras-ai.css`.


## Three-pillar framing

The first pillar is titled “Exploración del universo / Exploring the universe”.
Artificial intelligence is described in the introductory paragraph as a
transversal thread connecting all three pillars and the centre's research,
training and engagement.

## FIU acknowledgement

The complete FIU funding acknowledgement is stored in the footer of both
language pages. The project code is `FIUF137139-USACH`.


## News articles (September 2026)

- Spanish example: `news/ciras-ai.html`; English: `en/news/ciras-ai.html`.
- Duplicate these plain HTML files for each new article. They reuse the shared CSS; no article-specific CSS is needed.
- Update the title, description, canonical URL, alternate language links, Open Graph metadata, image, credit and article text. Add a publication date when publishing dated news.
- In both homepages, duplicate the `<li>` inside `#news .features`, update its thumbnail, title, summary and article links, and place the newest item first.
- Add each article URL to `sitemap.xml`.
- The initial article is a generic introduction based on existing site content, with no invented event or publication date.

### Article layout and design conventions

The shared `news-page`, `news-masthead`, `news-header`, and `news-article` classes provide the article layout. Change the `.news-cover` image source and the credit for each story. Keep headings and paragraphs in plain HTML; do not add per-article styles. The cover is decorative behind the title; describe any scientifically meaningful image in the article body. Use spacing and typography for hierarchy; avoid ornamental rules, dashes and arrows. Keep image credits and navigation visible.
