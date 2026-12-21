# John Botsford for Mayor — campaign website

Campaign site for John Botsford, candidate for Mayor of Covington, Louisiana.
Election Day is Saturday, April 17, 2027.

- Live site: https://john-botsford.netlify.app
- Hosting: Netlify. Every merge to `main` deploys automatically.
- Owner and reviewer: Timber Hjellum (built the site; reviews and merges all changes).
- Content owner: John Botsford (requests changes; his Claude makes them as pull requests).

## How changes get made

1. **Never commit or push to `main`.** Create a branch named for the change, e.g. `update-early-voting-hours`.
2. Keep each branch to one topic. Small, focused changes are easier to review.
3. Open a pull request with:
   - a plain-English summary of what changed and why,
   - the exact text that was added, removed or changed,
   - what to look at on the Netlify deploy preview (which section, desktop or phone).
4. Netlify posts a deploy preview link on the pull request. John checks it there; Timber merges.
5. If a request is unclear, or would break one of the rules below, ask John before changing anything.

## Project layout

Everything that appears on the page lives in **`index.html`**:

- the markup,
- all CSS, in the `<style>` block in `<head>` (design tokens are CSS variables in `:root`),
- all JavaScript, in the `<script>` block at the bottom of `<body>`.

Other files:

| File | Purpose |
|---|---|
| `src/script.js` | Webpack entry. Only **imports assets** so webpack copies them into `dist/`. No page logic. |
| `src/style.css` | Intentionally empty. Put CSS in `index.html`, not here. |
| `src/images/` | Images used by the site (plus original photos that are not used; see "Images"). |
| `src/video/hope-house.mp4` | Hope House video (H.264). Whitelisted in `.gitignore`. |
| `webpack.config.js` | Build config. Assets go to `dist/images/`, `dist/video/`, root files to `dist/`. |
| `manifest.webmanifest`, `robots.txt`, `sitemap.xml`, `favicon.ico` | Site metadata, copied to `dist/` root. |
| `JohnsWebsite.html` | John's original content document (Google Docs export). Reference only; not deployed. |

### Page sections (in order)

| Section | id | Notes |
|---|---|---|
| Hero | `#top` | Name, tagline, election date chip, countdown, podium photo, Navy badge |
| Who is John? | `#about` | Bio, headshot, "Beyond City Hall" community list |
| Hope House video | (no id) `section.film` | Video with poster image |
| What sets John apart | `#record` | Stats, City Council, Maritime Pilots Institute, Navy |
| Plans & platform | `#platform` | Quote, listening-event note, five priorities |
| How you can help | `#help` | Vote banner, yard sign / door-to-door / donate cards, early voting block |
| Donate | `#donate` | Contribution limit, Venmo, check by mail |
| Contact | `#contact` | Phone, mail, social links, Netlify contact form |

The top menu (desktop) and bottom tab bar (phones) link to these ids. If a section is added, removed or renamed, update both menus.

## Build and preview

```bash
npm ci            # install exactly what package-lock.json lists
npm run serve     # local dev server with live reload
npm run build     # production build into dist/
```

Netlify runs `npm run build` and publishes `dist/`.

**Image and video paths in `index.html` are output paths**, e.g. `src="images/john-navy.jpg"` and `src="video/hope-house.mp4"`. Never write `src/images/...` or `./src/...` in `index.html`: those paths do not exist on the live site.

## Images

To add or replace an image:

1. Make a web-ready copy: JPG or WebP, at most 1600px on the long side, ideally under 300 KB. HEIC files do not display in Chrome or Firefox and must be converted.
2. Name it in lowercase with hyphens, describing the content, e.g. `john-porch-fest-check.jpg`.
3. Save it in `src/images/`.
4. Add `import './images/<name>';` to `src/script.js`, or the build will not include it.
5. Reference it in `index.html` as `images/<name>` with `width`, `height`, and descriptive `alt` text. Use `loading="lazy"` for anything below the hero.

Many files in `src/images/` are original phone photos (`IMG_*.HEIC`, `.JPG`, `.PNG`, and similar). They are source material, not used on the page. Do not reference them directly; make a web-ready copy instead.

## Facts that appear in more than one place

When one of these changes, update **every** location, then search `index.html` to confirm nothing was missed.

**Election Day (April 17, 2027)**
- `<meta name="description">`, `og:description`, `og:image:alt`, `twitter:description`, `twitter:image:alt` in `<head>`
- Hero election chip
- Countdown script: `new Date('2027-04-17T00:00:00-05:00')`
- "Vote for John on April 17, 2027" heading in `#help`
- Early voting block in `#help` ("Election Day is Saturday, April 17.")
- Donate intro paragraph ("before April 17")
- `src/images/og-image.jpg` has the date **in the image itself**. Tell Timber if it needs to change; do not edit the image.

**Early voting start (April 3, 2027)**: hero election chip, early voting block in `#help`.

**Phone (985-273-1030)**: JSON-LD `telephone` in `<head>`, Donate section, Contact section, contact form error message in the script.

**Mailing address (257 Knoll Pine Circle, Covington, LA 70435)**: JSON-LD `address` in `<head>`, Donate "by check" card, Contact section.

**Contribution limit ($2,000)**: Donate section.

## Rules: do not change without Timber's approval

- **"Paid for by John E. Botsford for Mayor Campaign Fund"** in the footer. It is a legal disclaimer and must stay visible on the page.
- **The contact form's Netlify wiring**: `name="contact"`, `data-netlify="true"`, `netlify-honeypot="bot-field"`, the hidden `form-name` input, the honeypot field, and the field `name` attributes. Changing these can silently break form submissions.
- **Design**: the colors (CSS variables in `:root`), fonts (Georgia for headings, Public Sans for body text), spacing and layout. Content changes should not need design changes.
- **Signal flags**: the flags are real International Code of Signals flags and spell words: COVINGTON in the hero, VOTE in `#help`, VOTE JOHN in the footer. Each section's flag is a letter symbol (`#f-A`, `#f-B`, and so on). Do not rearrange them or invent new ones.
- **Metadata**: the canonical URL, Open Graph and Twitter tags, JSON-LD, `manifest.webmanifest`, `robots.txt`, `sitemap.xml`. (Exception: keeping the date facts above in sync.)
- **Build setup**: `webpack.config.js`, `package.json`, `package-lock.json`, `.gitignore`.
- Do not add tracking scripts, analytics, third-party widgets, or new external libraries.

## Content guidelines

- **Use only facts John provides.** Never invent accomplishments, endorsements, quotes, statistics, dates or events.
- **Voting information** (dates, locations, hours) must come from official sources: the Louisiana Secretary of State or the St. Tammany Parish Registrar of Voters (https://www.stprov.org/). If John gives voting details, keep his wording and note in the pull request that Timber should confirm them against the official source.
- **Voice**: third person ("John believes...") everywhere except direct quotes, which are John's own words in first person.
- Keep the existing tone: plain, warm, local, specific. No attacks on opponents.
- Use typographic punctuation in the HTML (`&rsquo;`, `&ldquo;` `&rdquo;`, `&mdash;`, `&ndash;`) to match the existing text.

## Accessibility

- Every image needs meaningful `alt` text, or `alt=""` if it is purely decorative.
- Keep one `<h1>` (the hero). Sections use `<h2>`; cards inside them use `<h3>`.
- Keep the `aria-label`s on the flag strings and `aria-hidden="true"` on decorative flags.
- Links must say where they go ("Request a yard sign", not "Click here").

## Before opening a pull request

- `npm run build` finishes with no errors. Two size warnings about the video are expected.
- The page has no console errors.
- The changed section looks right at desktop width and at phone width (about 390px).
- Every link and anchor you touched works.
- If any of the repeated facts above changed, all their locations were updated.

## Still to be filled in

- Venmo QR code image (`#donate`, marked `PLACEHOLDER`).
- Facebook and Instagram URLs (`#contact`, marked `PLACEHOLDER`; currently `href="#"`).
