# Footscray Dental Studio — Website

A complete, production-ready static website for Footscray Dental Studio (289 Barkly St, Footscray VIC 3011), built from the approved sitemap, the approved page copy (used verbatim), and the approved logo/brand identity.

## What's in this package

```
site/                     ← the deployable website (31 pages)
├── index.html            ← Home
├── 404.html              ← branded error page
├── favicon.svg
├── assets/
│   ├── css/styles.css    ← single shared stylesheet (all design tokens)
│   └── js/main.js        ← vanilla JS (nav, accordions, reveals, form validation)
├── about/ · patient-info/ · special-offers/ · contact/
├── services/             ← hub + 3 categories + 17 service pages
├── privacy-policy/ · terms/ · sitemap/
build/                    ← Python build scripts used to generate the pages
                            (not needed to view or deploy the site)
PAGE-CHECKLIST.md         ← sitemap URL → copy file → built page mapping
```

Folder structure mirrors the sitemap URLs exactly (e.g. `/services/cosmetic/teeth-whitening/` → `site/services/cosmetic/teeth-whitening/index.html`).

## Viewing locally

Just open `site/index.html` in a browser — all links and assets are relative, so the whole site works directly from disk (no server needed). A local server works too, if preferred:

```bash
cd site
python3 -m http.server 8000
# → open http://localhost:8000
```

## Deploying

Upload the **contents of `site/`** to the web root of any static host (Netlify, Vercel, Cloudflare Pages, S3 + CloudFront, cPanel, etc.). No build step, database, or server-side code is required.

- Internal links point at explicit `…/index.html` paths so the site is fully portable; on a live host, clean URLs like `/services/cosmetic/teeth-whitening/` also resolve to the same pages, so both link styles work.
- Point the 404 handling at `/404.html` (Netlify: automatic; Apache: `ErrorDocument 404 /404.html`; nginx: `error_page 404 /404.html;`). One production note: because hosts serve the 404 page *at* the missing URL, the 404 page's relative links should be switched to root-absolute (`/assets/…`, `/index.html`) when wiring this up — a one-minute find-and-replace in `site/404.html`, or ask us to regenerate it that way once the hosting choice is confirmed.
- Canonical URLs assume `https://www.footscraydentalstudio.com.au` — adjust the `<link rel="canonical">` / OG tags if the final domain differs.
- Fonts load from Google Fonts (Marcellus + Poppins) with serif/sans-serif fallback stacks.

## Design system

All tokens live at the top of `assets/css/styles.css` as CSS custom properties:

- **Navy** `#2d4459` (primary — headers, footers, hero backgrounds), with derived tints/shades (`--navy-600…900`)
- **Gold** `#bd995e` (accent — CTAs, icons, dividers, hovers), with `--gold-light` for text on navy and `--gold-text` (`#7d6130`) for gold text on light backgrounds — all combinations verified WCAG AA (≥ 4.5:1 for body text)
- **Cream neutrals** `#faf7f1 / #f4eee2 / #fffdf9`
- **Marcellus** for headings/display/logo wordmark, **Poppins** for body/nav/buttons
- Shared type scale, spacing scale, radii and shadows

Interactive behaviour (all vanilla JS, no dependencies): sticky header, Services mega-menu (hover + click + keyboard, Escape closes), mobile drawer nav, accessible FAQ accordions (aria-expanded/aria-hidden), scroll-reveal animations (IntersectionObserver, disabled for `prefers-reduced-motion`), and front-end form validation.

## Placeholders to swap before launch

| Item | Where | Note |
|---|---|---|
| Photography | All `.img-ph` placeholder panels | Each carries a descriptive label/aria-label saying what photo goes there |
| Google rating badge | Home page | Links to `#`; swap for live badge — note the supplied Business Profile is still named "EZY Dental Group" and should be rebranded first |
| Map embed | Contact + Home | Styled placeholder with a working "Get Directions" link; replace with a Google Maps iframe |
| Booking system | Book an Appointment + all "Book Online" CTAs | Form is styled + front-end validated only; embed the practice's online booking widget (not named on-site per client instruction) |
| Contact form backend | Contact page | Hook to practice inbox / form handler |
| Opening hours | Footer, Home, Contact, Emergency | Marked "to be confirmed at launch" |
| Team bios | About → Meet the Team | All five practitioner profiles are TBC pending AHPRA numbers, qualifications and bios (flagged on-page for client review) |
| Privacy Policy / Terms | `/privacy-policy/`, `/terms/` | Professional placeholder content, clearly flagged for legal review |

## Assumptions made during the build

1. **"Notes for review" blocks** in the copy files are agency↔client notes, not page copy — they are excluded from the built pages (their action items are summarised above).
2. **Book an Appointment URL** stays at `/patient-info/` exactly as the sitemap specifies. The copy file suggests renaming the slug to `/book-an-appointment/`; if adopted, rename the folder and update nav/footer links (all generated from `build/common.py`).
3. **No patient testimonials/reviews** are displayed. The home copy notes that per AHPRA guidance the site shows only an overall rating badge, not review content — so the "testimonials" slot in the design is filled by the Google rating badge instead of invented quotes.
4. **IV Sedation** is excluded per the sitemap instruction. **All-on-X** has its own page. **Meet the Team** is an anchor (`/about/#meet-the-team`) in the main nav. **Call Now** appears persistently in the header, mobile menu and footer.
5. Home-page stats strip figures (20+ years, 5 practitioners, 6 days) are drawn from facts already in the approved copy.

## Regenerating pages (optional)

Pages were generated from the approved markdown copy by the scripts in `build/` (requires only Python 3, no packages): `python3 build/build.py`. You can also edit the HTML in `site/` directly — it is clean, semantic, hand-editable output.
