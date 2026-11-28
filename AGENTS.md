# AGENTS.md — EMPEE Educational Services website

## What this is
A single-page marketing and information site for EMPEE Educational Services. It must stay **plain static HTML/CSS/JS** that runs on GitHub Pages: no frameworks, no bundlers, no npm dependencies, no server code. The owner chose this explicitly.

## Files
- `index.html`: all content. It starts with an inline SVG `<symbol>` sprite (`#i-*` icons). Use icons with `<svg class="icon"><use href="#i-name"/></svg>`.
- `style.css`: organised into numbered sections (tokens → base → utilities → buttons → header → hero → … → motion). All colours, radii, shadows and fonts are CSS custom properties in `:root`.
- `script.js`: `EMPEE_CONFIG` at the top holds every organisational detail (email, WhatsApp, address, hours, socials, volunteer form URL). Everything else is in a single IIFE.
- `.nojekyll` is for GitHub Pages hosting only.

## Design system
- Palette: ink navy `--ink`, emerald `--brand`, saffron `--accent`, warm paper `--paper`. Don't add new hues. Avoid purple/blue gradients.
- Type: Fraunces (display, italic `<em>` accents in headings) + Manrope (body).
- Sections use the eyebrow pattern `<p class="eyebrow"><span class="eyebrow-num">NN</span> Label</p>` followed by `.section-title`.

## Conventions and non-obvious decisions
- **Content honesty is a requirement.** Do not invent statistics, achievements, addresses, testimonials, staff names or contact details. Use bracketed placeholders like `[Office address]`.
- **Forms never fake submission.** The contact form validates, then opens `mailto:` or `wa.me` using `EMPEE_CONFIG`. If those are empty, it shows a warning that nothing was sent.
- Any element with `data-subject` / `data-enquiry` pre-fills the contact form when clicked. `data-volunteer-register` opens `volunteerFormUrl` if one is set.
- `data-placeholder-link` buttons and unconfigured `data-social` links show a toast instead of linking to `#`.
- Scroll reveal: add `.reveal` (and `data-stagger` on a parent for staggered delays). Elements are hidden only under `html.js`. After revealing, JS removes the `.reveal` class so hover transforms aren't overridden. Reveal uses the `translate` property, not `transform`.
- Headings with `data-split` get a word-by-word entrance (skipped under reduced motion).
- Hero parallax uses `style.translate` on `[data-depth]` elements so it doesn't fight the CSS `transform` float keyframes.
- The header blur is on `.site-header::before` because `backdrop-filter` on the header itself would trap the fixed mobile drawer.
- The mobile drawer is used below 1100px. The desktop pill nav is used above.
- Reduced motion: CSS neutralises animations; JS skips particles, parallax, word splitting and counter animation.

## Roadmap
See the "Roadmap" section in `README.md`: swap in official details,
