# Portfolio — Mohammedzaid Bhatti

A single-file portfolio: `index.html` holds the content, styles and scripts. There is no build step and nothing to install.

## Preview

Open `index.html` in a browser. To test it the way it will be served, run:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Update content

Everything on the page is rendered from the `PORTFOLIO_DATA` object at the top of `index.html`, including:

- profile and availability status
- contact links
- skills
- projects and their case studies
- experience, education, publications and certifications
- languages and volunteering
- the full text of the writing notes

Edit the values there; you don't need to touch any UI code. The conventions are documented in the comment above the object.

Before publishing, check these:

- `projects[].repo`: each one points to your GitHub profile for now. Replace it with the exact repository URL.
- `projects[].year`: the project years are estimates.
- `writing[]`: the four notes are drafts based on your projects. Review the text and set real publish dates.
- `publications[].url`: add the paper link when you have it.
- `resume.pdfUrl`: add a PDF file next to `index.html` and set this to show a "Download PDF" button. The resume preview can already print or save as PDF without it.
- `meta.siteUrl`: set this once you have a domain.

## Deploy

Any static host works. For example, push the folder to GitHub and enable GitHub Pages, or drag the folder into Netlify or Vercel.

## Features

| Feature | How to use it |
| --- | --- |
| Command menu | Press `⌘K` / `Ctrl K` (or `/`). Use `↑` `↓` to move, `↵` to select and `esc` to close. |
| Shareable links | `#project/<slug>` opens a case study and `#note/<slug>` opens a note. |
| Case studies and notes | Use `←` `→` to move to the previous or next item. |
| Resume | "Resume / CV" opens a print-ready A4 preview. |
| Theme | Dark by default. The chosen theme is remembered between visits. |
