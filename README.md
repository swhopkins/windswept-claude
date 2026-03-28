# Windswept — Panama City Beach Vacation Rental Website

A single-page static marketing site for Windswept, an oceanfront beach house in Panama City Beach, Florida. No build step, no framework — just plain HTML, CSS, and a small JS file.

## Quick Start

Open `index.html` in a browser, or deploy the whole folder to any static host.

## File Structure

```
index.html      — the full single-page site
styles.css      — all styling
script.js       — mobile nav toggle, scroll shadow, smooth-scroll offset
robots.txt      — search engine directives
sitemap.xml     — sitemap for SEO
images/         — put all photos here (see below)
```

## How to Edit Content

All editable sections are marked with `<!-- EDIT: ... -->` comments in `index.html`. Here are the most common edits:

### Update Phone Number

Search for `850-234-2332` in `index.html` and replace all instances (there are 3: booking section, FAQ, and footer).

### Update Email Address

Search for `panamacitybeachhouse@gmail.com` in `index.html` and replace all instances (there are 3: booking section, FAQ, and footer).

### Update VRBO Link

Search for `https://www.vrbo.com/4244062` in `index.html` and replace all instances (there are 4: hero button, booking section, FAQ, and footer).

### Update Rates / Pricing Text

There is no pricing text currently displayed (the owner handles pricing via direct contact). If you want to add seasonal rates, the booking section (`id="book"`) is the best place.

### Update Property Description

The "About Windswept" section is near the middle of `index.html`. Look for `<section class="about" id="about">`.

### Update Sleeping Arrangements

Look for `<section class="sleeping" id="sleeping">` in `index.html`. Each bedroom is a `.sleeping-card` div.

### Update Amenities

Look for `<section class="amenities" id="amenities">` in `index.html`. Amenities are grouped into four categories. Add or remove `<li>` items as needed.

### Update FAQ

Look for `<section class="faq" id="faq">`. Each question is a `<details class="faq-item">` element. Copy an existing one to add a new question.

## How to Swap Images

### Hero Image

1. Save your best beach/oceanfront photo as `images/hero.jpg` (landscape, at least 1920px wide recommended).
2. That's it — the CSS references `images/hero.jpg` automatically.
3. If you want to use a different filename, also update the path in `styles.css` (search for `images/hero.jpg`).

### Gallery Images

1. Save photos into the `images/` folder using these filenames (or rename the `src` attributes in `index.html`):

```
images/gallery-beach.jpg
images/gallery-patio.jpg
images/gallery-sunroom.jpg
images/gallery-living-room.jpg
images/gallery-kitchen.jpg
images/gallery-courtyard.jpg
images/gallery-bedroom-1.jpg
images/gallery-bedroom-queen.jpg
images/gallery-bunk-room.jpg
images/gallery-dining.jpg
images/gallery-beach-2.jpg
images/gallery-exterior.jpg
```

2. Recommended size: at least 1200px wide, landscape orientation.
3. Update the `alt` text in `index.html` if the photo content changes.

### About Section Image

Save a good exterior or overview photo as `images/about-exterior.jpg`.

## How to Embed a Google Map

1. Go to [Google Maps](https://maps.google.com) and search for the property address.
2. Click "Share" → "Embed a map" → copy the `<iframe>` code.
3. In `index.html`, find the `<div class="map-placeholder">` block inside the location section.
4. Replace that entire `<div class="map-placeholder">...</div>` with the copied `<iframe>` code.
5. Add `width="100%" height="350" style="border:0; border-radius:10px;" loading="lazy"` to the iframe attributes.

## How to Deploy to GitHub Pages

1. Push this folder to a GitHub repository (e.g., `windswept-site`).
2. Go to **Settings** → **Pages** in the repository.
3. Under "Source", select **Deploy from a branch**.
4. Choose the **main** branch and **/ (root)** folder.
5. Click **Save**. The site will be live at `https://yourusername.github.io/windswept-site/` within a few minutes.
6. To use a custom domain (e.g., `panamacitybeachhouse.com`), add it under the "Custom domain" section and configure your DNS provider to point to GitHub Pages.

No build step is needed — GitHub Pages serves the static files directly.

## Technical Notes

- **No build tools, no npm, no frameworks.** Everything is plain HTML/CSS/JS.
- **Fonts** are loaded from Google Fonts (DM Serif Display for headings, Inter for body).
- **No external JS libraries.** The `script.js` file is ~50 lines of vanilla JavaScript.
- **Responsive** across mobile, tablet, and desktop.
- **SEO** tags (title, meta description, Open Graph) are in the `<head>` of `index.html`.
