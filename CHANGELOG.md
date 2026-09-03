# Redesign Changelog — Footscray Dental Studio (v2 "Glowdent" design language)

Content, sitemap structure, URLs, copy and internal linking are unchanged from v1.
This revision is a complete visual redesign of all 31 pages plus a real-imagery pass.

## Global design system (new `assets/css/styles.css`)
- Floating pill header detached from the top edge, sticky with shadow transition; centred nav; navy "Book an Appointment" pill (gold hover) + gold-outlined emergency "Call Now" pill; collapses to a rounded card menu on mobile
- Services dropdown rebuilt as an **image mega menu** — pill-framed category photos (client-supplied) over each column, hover zoom, gradient fallbacks. Fixed the "opens then disappears" bug (hover/click toggle conflict + hover dead-gap; clicks now only open on desktop, hover-close has a 260 ms grace period and a bridged gap)
- All buttons are pills ending in a **circular badge with a thick diagonal ↗ arrow** (client-approved style), colour-swapping on hover with a diagonal slide and a springy entrance pop
- White / off-white `#f5f5f3` alternating sections; navy reserved for feature sections, CTA moments and the footer; 20–24 px radii everywhere; scroll-reveal (fade/translate) with `prefers-reduced-motion` respected
- Marcellus display type scaled up dramatically; Poppins body/nav/buttons

## Page-level
- **Home** (approved at checkpoint): full-viewport photo hero with dark scrim, trust-avatar strip, glassy stat + tech-chip cards; health-funds marquee; editorial statement with floating photos; service card grid with client icon tiles (enlarged) and featured All-on-X card; splits; offers grid; Visiting Us as three info cards + **full-width Google Map embedded from the practice's actual Google listing**; FAQ; pre-footer booking section; hero copy trimmed to its opening sentence per client request
- **All 30 remaining pages** rebuilt on the same components: photo heroes with in-hero breadcrumb pills and glass CTAs; steps as numbered tile grids; benefits as tick lists; "Who It's Suitable For" as photo splits; FAQ accordions; related-services card grids; the two-column booking form section pre-footer on every service/about/offers page (Book & Contact carry their own full form sections); dark-navy sections for Emergency hours and Book payments/cancellations
- **Footer** on every page: three rounded contact cards (Address / Phone / Email), newsletter sign-up line, logo, three link columns mapped to the sitemap, legal row, gold "Call Now" pill, and the giant cropped **FOOTSCRAY** watermark bleeding off the bottom
- **Legal/Sitemap**: solid-navy gradient heroes; **404**: restyled to match

## Imagery
- Client-supplied (imgur): home hero, two editorial floats, story image, five service icons, four mega-menu pills
- Higgsfield-generated (hosted URLs, per earlier step): five trust avatars + services photo card
- All other pages use curated **Unsplash stock** (heroes, splits, category/hub cards, team placeholders) — every image has a graceful navy-gradient fallback if it fails to load
- All imagery is hot-linked per client instruction ("download and localise at the end") — see IMAGE-MANIFEST.md for the full URL map

## QA
- 31/31 pages rebuilt — zero remnants of the v1 design (verified by class-name sweep)
- 0 dead links / 0 root-relative links (filesystem-resolved check across every href/src); one `<h1>` per page; unique titles & meta descriptions
- Copy-verbatim check at the approved baseline (only layout adaptations, e.g. link rows rendered as cards)
- Browser pass at 390 px and 1440 px on 10 representative pages: no horizontal overflow, no JS errors; mega menu, drawer, accordions and both forms tested
- Contrast: token pairs unchanged from the audited AA set; hero text sits on a 45–80 % dark scrim

## Sitewide revision — hero text & card balance
- Every hero trimmed to breadcrumbs + eyebrow + heading + one short intro sentence (≤ ~40 words) + CTAs; the hero scrim lightened to match
- All remaining hero copy relocated **verbatim** into a new split "Overview" section directly below the hero (gold eyebrow + Marcellus heading left, relocated paragraphs right); merged into existing overview-style sections where one already existed (category pages → "What to Expect…", About → "Our Story", Book → "How Booking Works" intro, home → statement lead-in); Contact's 37-word hero already complied and was left as-is
- All card grids rebalanced: equal row heights (`align-items: stretch`, flex cards, bottom-pinned CTAs), count-aware column classes so no row is left with a stranded orphan — 5-item grids render 3+2 centred at desktop, 2+2+1-centred at tablet, stacked on mobile; single related-service cards centre; steps grids are count-aware (3, 4, 5→3+2, 6→3+3, 7→4+3)
