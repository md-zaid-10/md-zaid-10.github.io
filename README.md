# Mohammedzaid Bhatti · Portfolio

**Live site: [md-zaid-10.github.io](https://md-zaid-10.github.io/)**

The personal site of Mohammedzaid Bhatti, an AI Master's student at BTU Cottbus who builds LLM applications end to end: RAG, agents and MLOps. It shows selected projects with case studies, experience, education, publications and a live GitHub activity calendar, in English and German.

![Social preview of the portfolio](assets/og-image.png)

## How it's built

- **One file, no framework.** `index.html` holds the content, styles and scripts. It's plain HTML, CSS and JavaScript, with no build step and no dependencies.
- **Data-driven.** Everything on the page is rendered from the `PORTFOLIO_DATA` object at the top of `index.html`.
- **Hosted on GitHub Pages** from the `main` branch.

## Features

| Feature | What it does |
| --- | --- |
| Project case studies | Each project opens a case study with the problem, architecture, design decisions and outcomes. `#project/<slug>` links straight to one; `←` `→` move between them. |
| Architecture diagrams | Every project card has its own animated SVG diagram of the system, coloured by category. |
| Command menu | `⌘K` / `Ctrl K` (or `/`) to jump to a section, open a project, copy the email, switch language or theme. |
| English and German | `EN` / `DE` switch in the header; the choice is remembered. Case studies are in English. |
| Floating header | A frosted-glass bar that shrinks into a compact pill as you scroll. On phones it becomes a menu. |
| GitHub activity | Contribution calendar loaded in the browser from a public API and cached for a few hours. |
| Resume | "Resume / CV" opens the PDF in the browser's viewer, with Open and Download buttons. |
| Motion | A WebGL "liquid marble" background, 3D tilt on project cards and a text-scramble effect on the name. All of it stops under *Reduce motion*, and the background falls back to a static gradient without WebGL. |
| Theme | Dark by default, with a light theme; the choice is remembered. |
| Accessibility | Skip link, keyboard-friendly dialogs, tabs and menus, visible focus, and screen-reader text for animated content. |

## Repository layout

| Path | Contents |
| --- | --- |
| `index.html` | The whole site: content (`PORTFOLIO_DATA`), UI strings (`i18n`), styles and scripts |
| `assets/` | CV (PDF), profile photo, social preview image, favicons and web manifest |
| `i18n-review-de.md` | Every German string next to its English original, for review. Not used by the site. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Updating

- **Content.** Edit `PORTFOLIO_DATA` at the top of `index.html`; the comment above it explains the conventions. A value starting with `"TODO"` shows as a marked placeholder, and writing notes with `draft: true` stay hidden.
- **Projects.** `repo` and `demo` control the GitHub and Live demo buttons; `diagram` picks the architecture illustration.
- **Head tags.** The social preview tags and the JSON-LD block in `<head>` are written by hand, because link previews and search engines don't run JavaScript. Update them if the name, headline or address changes.
- **Publishing.** Pushing to `main` updates the live site within a minute or so.

Tool logos are from [Simple Icons](https://simpleicons.org) (CC0).
