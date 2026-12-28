# Portfolio Site Audited and Optimized with Lighthouse

A responsive portfolio site that was audited with Google Lighthouse and then optimized. The full audit, the changes, and the before and after results are in [LIGHTHOUSE-REPORT.md](LIGHTHOUSE-REPORT.md).

## Task Steps

| Step | Where it is done |
|---|---|
| 1. Run Lighthouse report | Chrome DevTools, Lighthouse tab. Results in `lighthouse/before.png` and `before.json` |
| 2. Identify biggest opportunities | Section 3 of `LIGHTHOUSE-REPORT.md` |
| 3. Apply code changes | `index.html`, `style.css`, `script.js` (changes listed in section 4 of the report) |
| 4. Retest and document improvements | Section 5 of `LIGHTHOUSE-REPORT.md`, and `lighthouse/after.png` and `after.json` |

## Project Structure

```
lighthouse-portfolio/
├── index.html
├── style.css
├── script.js
├── lighthouse/
│   ├── before.png
│   ├── before.json
│   ├── after.png
│   └── after.json
├── LIGHTHOUSE-REPORT.md
└── README.md
```

## How to Run It

Open `index.html` in a browser, or publish the folder with GitHub Pages.

