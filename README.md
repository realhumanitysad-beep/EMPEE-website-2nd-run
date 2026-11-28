# EMPEE Educational Services — Website

The official single-page website for **EMPEE Educational Services**, an educational organisation focused on educational consulting, student support, educational resources, digital projects and community development.

The site is built with **plain HTML5, CSS3 and vanilla JavaScript**. It has no frameworks, no build step and no paid dependencies, so it runs directly on GitHub Pages (or any static host).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | All page content and sections, plus an inline SVG icon set |
| `style.css` | Design tokens, layout, components, animations and responsive rules |
| `script.js` | Navigation, scroll animations, counters, particles, FAQ, resource filter and contact form |
| `favicon.svg` | Browser tab icon (EMPEE monogram) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Sections

Navigation · Hero with animated statistics · About (who we are, what we do, mission, vision, values) · Our Services · Projects · Student Resources (searchable, filterable) · Volunteer with EMPEE · News & Updates · FAQ accordion · Contact · Footer.

## Run locally

Open `index.html` in a browser. To test it the way it will be served, run a simple local server from the project folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Push these files to the root of a GitHub repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.
3. Save. The site is published at `https://<username>.github.io/<repository>/`.

All asset paths are relative, so the site works from a repository sub-path.

## Adding official details (placeholders)

To avoid publishing made-up information, everything not yet confirmed is shown as a clearly marked placeholder in square brackets, such as `[Official email address]`.

### Contact details, WhatsApp and social links

Edit the `EMPEE_CONFIG` object at the top of `script.js`:

```js
const EMPEE_CONFIG = {
  email: 'info@your-domain.org',
  whatsapp: '447700900123',        // digits only, with country code
  phoneDisplay: '+44 7700 900123',
  address: 'City, Country',
  hours: 'Mon–Fri, 9:00–17:00',
  volunteerFormUrl: '',            // optional external registration form
  social: { facebook: '', instagram: '', x: '', linkedin: '', youtube: '' }
};
```

When a value is filled in, the placeholder text across the page is replaced automatically and the related buttons start working. When a value is empty, the button explains that the detail is still to be added.

### How the contact form works

GitHub Pages has no server, so the form **does not pretend to submit data**. After validation it:

- **Send via email** opens the visitor's email app with the message pre-filled, addressed to `EMPEE_CONFIG.email`.
- **Send via WhatsApp** opens WhatsApp with the message pre-filled, sent to `EMPEE_CONFIG.whatsapp`.

If neither is configured, the visitor sees a clear notice that nothing has been sent or stored. Buttons across the site (such as "Book a consultation" or "Request" on a resource) scroll to the form and pre-fill the subject and enquiry type.

### Statistics

The statistics band in the hero uses `data-count` attributes. Two figures come from the site itself: 6 service areas and 5 volunteer pathways. The others show **TBC** until real figures are supplied. To add a real number:

```html
<!-- before -->
<dd class="stat-num" data-count="0" data-placeholder="TBC">TBC</dd>
<!-- after -->
<dd class="stat-num" data-count="320" data-suffix="+">320+</dd>
```

Then remove `is-placeholder` from the parent `.stat` and delete the "Figure to be confirmed" label.

### Project screenshots and links

In the Projects section, replace the `.thumb-placeholder` block with an image:

```html
<div class="project-thumb">
  <img src="images/project-name.webp" alt="Screenshot of [project name]" width="1600" height="1000" loading="lazy">
</div>
```

Use compressed WebP images at about 1600 × 1000 px. Replace each `<button ... data-placeholder-link>` with a real link: `<a class="text-link" href="https://...">View project</a>`.

### News posts and resources

News cards and resource items are plain HTML in `index.html`. Copy an existing card, update its text, and remove the "Placeholder post" label. Resource items use `data-category` (`materials`, `guides`, `timetables`, `announcements`, `learning`) for filtering.

### Draft copy to review

The mission, vision, values and service descriptions are draft wording written for this site. Please review and adjust them to match EMPEE's official statements.

## Accessibility & performance

- Semantic landmarks, a skip link, labelled controls, keyboard-friendly menu and FAQ, and visible focus states.
- Respects `prefers-reduced-motion`: animations, particles and counters are switched off or shown in their final state.
- Content stays fully visible when JavaScript is disabled.
- No image downloads in the core design: the illustrations are CSS and inline SVG. Only the fonts (Fraunces and Manrope from Google Fonts) are loaded from outside.

## Roadmap

- Replace the placeholders with official contact details, statistics, project screenshots and news posts.
- Optionally connect the contact and volunteer forms to a form service once one is chosen.
- Add an Open Graph share image once brand artwork is available.