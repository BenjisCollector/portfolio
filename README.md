# Yousef Qasem — Portfolio

A static portfolio site for Yousef Qasem, Machine Learning & Applied AI Engineer (RL, agentic systems, enterprise AI). Built to back his CV and deploy to GitHub Pages.

## Stack
- Hand-written static HTML and a single `style.css` — no build step, no dependencies.
- Google Fonts: Cairo (headings), Tajawal (body), IBM Plex Mono (code/labels).
- Neobrutalist design: cream canvas, ink borders, hard offset shadows, single coral accent.

## Structure
```
index.html              Hero + categorised project grid
projects/<slug>.html    Detail pages for the 12 strongest projects
blog/index.html         Blog listing
blog/*.html             Two technical posts
style.css               Shared stylesheet
.nojekyll               Disable Jekyll processing on GitHub Pages
```

## Deploy (GitHub Pages)
1. Push this repo to GitHub.
2. Settings → Pages → deploy from branch (root).
3. The `.nojekyll` file is included so paths and underscores are served as-is.

## Content honesty
Public projects link to their GitHub repos. Private and client projects (ASI Financial Analyst, daleel, Mission Control, Lugma, Dulab, ShotIQ, Reachox, the Mufeed pipeline) are described honestly, marked as private/client, carry no code link, and contain no client data. In-progress items are marked as such. No metrics, stars or user numbers are fabricated.
