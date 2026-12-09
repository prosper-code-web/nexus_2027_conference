# NEXUS 2027 Tech Conference Website

A responsive multi-page conference website built with HTML, CSS, and Vanilla JavaScript.

## Pages
- `index.html`: landing page and countdown
- `speakers.html`: speaker cards with search and expertise filters
- `schedule.html`: session schedule with day/track filters and save buttons
- `saved.html`: your bookmarked talks

## Run
Unzip the folder and open `index.html` in a modern browser. No build tools or server are required. Google Fonts are used for typography; the system fallback fonts work offline.

Saved sessions are stored in browser `localStorage` on the same device/browser.

## Customize
Conference content lives in `js/data.js`. Update speaker and session arrays there.
