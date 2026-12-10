# Portfolio — Mohammedzaid Bhatti

A hand-built portfolio: `index.html` holds the content, styles and scripts, and `assets/` holds the images and icons. It's vanilla HTML, CSS and JavaScript, with no framework, no build step and nothing to install.

## Preview

Run this, then visit http://127.0.0.1:8000:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Opening `index.html` directly mostly works, but use the server: it loads the assets, the GitHub heatmap and the clipboard the same way a real host would.

## Update content

Everything on the page is rendered from the `PORTFOLIO_DATA` object at the top of `index.html`. Edit the values there; you don't need to touch any UI code. The conventions are documented in the comment above the object.

- **Placeholders.** A value starting with `"TODO"` renders as a dashed yellow TODO chip and never as a link. Search the file for `TODO` to find every placeholder.
- **Repos and demos.** Leave `repo: ""` empty to hide a project's repository button and badge. Setting `demo` adds a **Live demo** badge on the card and a button in the case study.
- **Tool logos.** These are inline SVGs from [Simple Icons](https://simpleicons.org) (CC0), stored in the `BRAND` table. Tools without a logo show a small text chip.

### Static parts of `<head>`

Link-preview crawlers and search engines don't run JavaScript, so the social meta tags and the JSON-LD block in `<head>` are written by hand. Update them if your name, headline or links change.

## Assets

| File | What it is |
| --- | --- |
| `assets/Mohammedzaid_Bhatti_CV.pdf` | Your CV. Target of every "Download CV (PDF)" link. Replace the file to update it. |
| `assets/avatar.jpg` | Hero profile photo, 400×400, under 60 KB, metadata stripped. To change it, replace the file with another square image. To show only your initials, set `profile.avatar` to `""`. |
| `assets/og-image.png` | 1200×630 social card, generated from the hero. |
| `assets/favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest` | Favicon set. |

## Features

| Feature | How to use it |
| --- | --- |
| Header | A floating frosted-glass bar that shrinks into a compact pill after about 40px of scrolling (the location and clock line fades out, and `EN` / `DE` becomes one button showing the other language). Below 640px it shows the photo, first name, search and a menu button; the menu holds the links, the language switch and the theme toggle, and closes with `esc`, a tap outside or a link. |
| Command menu | Press `⌘K` / `Ctrl K` (or `/`). Use `↑` `↓` to move, `↵` to select and `esc` to close. |
| Shareable links | `#project/<slug>` opens a case study, `#note/<slug>` opens a note, and `#education`, `#publications`, `#certifications` or `#community` opens that Background tab. |
| Case studies and notes | Use `←` `→` to move to the previous or next item. |
| Background tabs | Use `←` `→`, `Home` and `End` on the tab bar. On phones the tabs become a 2×2 grid. |
| GitHub activity | Contribution heatmap fetched in the browser from a public API when the Work section nears the viewport (or shortly after page load at the latest) and cached for 6 hours per tab. It's hidden if the request fails twice; the reason is logged to the console as a warning. |
| Resume | "Resume / CV" shows `assets/Mohammedzaid_Bhatti_CV.pdf` unchanged in the browser's PDF viewer, with Open and Download buttons. Phones, tablets and browsers without a built-in PDF viewer get Open / Download buttons instead. To update it, replace the PDF. |
| Theme | Dark by default. The chosen theme is remembered between visits. |
| Language | `EN` / `DE` switch next to the theme toggle, or "Switch to Deutsch" in the command menu. English on the first visit (the browser language is never used); the choice is remembered. UI strings live in `i18n` in the first script; translated content sits in `de: {}` objects next to the English fields in `PORTFOLIO_DATA`. Case studies and notes stay in English. `i18n-review-de.md` lists every German string for review; it isn't needed by the site. |
| Background | A flowing monochrome "liquid marble" behind the page: thin grey veins drawn by a WebGL shader (fbm noise with two levels of domain warping), plus generated noise and grain layers. Text that sits directly on it gets a soft pool of the base colour behind it, so it stays readable. It renders at 0.75× resolution within a 1-megapixel budget, at most 30 fps, starts after the page has loaded, and pauses when the tab is hidden. Without WebGL it shows a static gradient. Tune the pattern, speed and resolution in the Tunables block at the top of the "Background shader" script, and the colours in the "Background marble: colours" block of the styles. |
| Motion | The background shader (one static frame), scroll reveals, diagram packets, hover lifts, the project-card tilt, the header's shrink animation and the name scramble all stop under *Reduce motion*. |
| Name scramble | Hovering your name in the hero (or focusing it, when it's inside a link or button) re-reveals it left to right through random letters, digits and symbols from the heading font (each no wider than the letter it stands in for) in about 1.4 s; it also plays once after the page loads. Add `data-scramble` to any other text element to give it the same effect. Glyphs, speed and the on-load play are set in the `SCRAMBLE` block in the main script. Screen readers only ever get the real text. |
| Card tilt | Project cards tilt in 3D toward the mouse (up to ±15°, set by `CARD_MAX_TILT` in the main script) and settle flat when it leaves. Mouse and trackpad only; touch screens keep the plain lift. |
