# Kindred Rebrand Notes (Carevia template)

Source: Carevia Webflow charity and nonprofit template (https://carevia.webflow.io/),
Webflow marketplace price $59, built from the free live demo, same as Savor and Haven.
New brand: Kindred. Template number 9.
Date: 8 Dec 2026.
Status: rebranded, verified locally. Not yet on GitHub or Vercel. No repo yet.

## Structure

- `archive/`: the Carevia download as captured, untouched. Do not edit.
- `working-copy/`: the rebranded Kindred static site. This is what ships.
- `deploy/`: `download.py`, `build-working-copy.py`, `verify-local.py`,
  `rebrand.py`, `build-logo.py`, `prune.py`, `final-check.py`.
- `verification/`: screenshots from the download and rebrand checks.
- `kindred-home-1440x960.png`: home page screenshot at 1440x960, for the portfolio card.

## Pages and routes (25)

- `/` (home), `/who-we-are`, `/programs`, 3 program detail pages
  (child-protection, education-access, health-nutrition), `/get-involved`,
  `/blog`, 4 blog category pages (community, protection, health, education),
  8 blog posts, `/contact`, `/template/changelog`, `/template/licenses`,
  `/template/style-guide`, `/404`.

## Brand changes

- Text: "Carevia" replaced with "Kindred" 480 times plus 71 lowercase
  "carevia" (email and asset names) across all 25 HTML files. Titles, meta
  titles and descriptions, nav wordmark, footer, headings, copyright
  "© Kindred. All rights reserved."
- The template itself also carried a second brand name, "Kindora", 53 times
  (meta descriptions and body text on get-involved, blog posts and category
  pages, "Kindora Foundation"). Replaced with "Kindred" as well, so no
  other brand name is visible anywhere.
- Title suffix " - Webflow HTML website template" stripped from every page
  title and meta title. The `<meta name="generator" content="Webflow">` tag
  removed from all 25 pages.
- Logo rebuilt by `deploy/build-logo.py`: the original lockup is a teal heart
  held by two light-blue hands plus a black serif wordmark. The heart-hands
  mark carries no brand text, so it was reused as-is; only the wordmark was
  re-rendered as "Kindred" in Noto Serif Display Bold, sized to the original
  wordmark height and fitted to the same canvas. All 6 variants rebuilt at
  the original sizes (2337x477 base, 500, 800, 1080, 1600, 2000 wide),
  filenames renamed from "Carevia Logo Black Text" to "Kindred Logo Black Text".
- Favicons rebuilt: the heart-hands mark on a white background, 32x32 (x2)
  and 256x256 .ico, filenames renamed to "Kindred Logo White Bg".
- Blog author avatar: the 8 blog posts use a square heart-hands mark as the
  "Kindora Foundation" author avatar. The file was restored from archive
  (it carries no text, just the mark) and renamed to "Kindred Logo White Bg"
  (1067 base, 500 and 800 variants).
- Contact details: hello@carevia.org to hello@kindred.org. Phones
  +123 456 7890 and +123 456 9890 left as clearly placeholder numbers, no
  real number invented.
- Footer legal links: template typos fixed, "Privacy Police" to
  "Privacy Policy", "Terms ofService" to "Terms of Service". Links stay "#"
  since no legal pages exist, no pages invented.
- Shared CSS file renamed from carevia.webflow.shared.f7fd60c2c.css to
  kindred.shared.f7fd60c2c.css, references updated in all 25 pages.
- Style guide page: visible "Webflow elements" heading to "HTML elements",
  "Native Webflow elements" to "Native HTML elements", and the inline CSS
  comment "Remove default Webflow chevron" to "Remove default chevron".
- No visible Webflow or Framer text or badge anywhere. The webflow.js
  script files are a code dependency, left as-is, not visible branding.

## Pruning

- 7 unreferenced files removed (421 KB), verified by `deploy/prune.py`
  which scans every text file for each asset basename, raw and URL-encoded:
  GSAP 3.15.0 (gsap.min.js, ScrollTrigger.min.js, SplitText.min.js, script
  tags already removed in the download step, no code calls gsap),
  webfont.js (WebFont loader removed in the download step, fonts are
  self-hosted), and 3 Kindora Logo White Bg files that were then found to
  be the blog author avatar and restored (see above). After the restore,
  prune reports 0 unreferenced files.
- One fix found by pruning: the HTML referenced the shared CSS as
  kindred.webflow.shared.f7fd60c2c.css while the file was renamed to
  kindred.shared.f7fd60c2c.css (the "carevia" replace ran before the
  specific filename replace). Fixed in all 25 pages before verification.

## Verification (local, Playwright route interception, sandboxed Chromium)

- All 25 routes load, titles read Kindred (or the page name), hero
  "Helping Children Grow With Hope" renders, no horizontal overflow at
  1280 wide (scrollWidth 1280 equals clientWidth 1280).
- Home page: 0 console errors, 0 failed requests. Both hero background
  videos play (readyState 4). Lenis smooth scroll works, Webflow IX present.
- Rendered text checked on 9 sampled pages (home, who we are, programs,
  get involved, blog, contact, one blog post, style guide, 404): zero
  "Carevia", "Kindora" or "Webflow" text visible. Zero "carevia" or
  "kindora" strings in any text file in the working copy.
- Six SVGs report naturalWidth 0 in the check: 5 social icons and 1 arrow.
  Verified false positives, they are duplicates inside the closed mobile
  nav drawer (display none at desktop width) and one arrow inside a hidden
  programs CTA. Every visible copy renders at 17x17.
- Home screenshot at 1440x960: nav shows the Kindred logo, hero, stat
  cards (4,200+ children supported, 90% of donations go directly to
  programs), footer shows the Kindred logo, fixed legal links,
  hello@kindred.org and "© Kindred. All rights reserved."

## Caveats (not changed)

- Sample data is template content, not his results: 4,200+ children
  supported, 35+ community partners, 90% of donations go to programs,
  all impact numbers, stories, quotes and testimonials. Never quote them
  as real results.
- Contact details are placeholders: hello@kindred.org is a rebranded
  placeholder, phones are +123 numbers, the address (if any) is template
  content.
- Donate Now buttons (nav and CTA) link to "#" only. There is no donate
  flow. Get Involved is a real page.
- Forms are front end only: newsletter subscribe on most pages, contact
  form on the contact page, one email form. None has an action attribute,
  submissions go nowhere in the static copy.
- Footer legal links (Privacy Policy, Terms of Service, Cookies Settings)
  point to "#". No legal pages exist.
- Programs and blog were CMS-powered on Webflow. In the static copy every
  CMS item is baked in as a plain HTML page. No new post or program can be
  added without editing HTML. All CMS content is fixed at download time.
- No FAQ page. No privacy policy, terms or cookies pages exist.
- The 404 page is a real route. The template changelog, licenses and style
  guide pages are included as downloaded.
- The shared CSS file is 184 KB and the site is 30 MB total, mostly webp
  photos and two hero videos (mp4 and webm).

## Files for the GitHub push

- Text manifest (snapshot push, text files only):
  `~/workspace/carevia-template/kindred-paths.txt`, NUL delimited.
- Binary batches (browser upload, at most 18 files per batch):
  `~/workspace/carevia-template/kindred-binary-batches.txt`.
- Text files: 25 HTML, 16 JS, 3 CSS, 28 SVG, sitemap.xml, robots.txt,
  REBRAND-NOTES.md.
- Binary files: 188 webp, 10 png, 2 jpg, 3 ico, 2 webm, 2 mp4, 1 woff2.
