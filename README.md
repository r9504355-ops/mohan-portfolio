# Mohan — Website Creator (Freelance Portfolio)

A sample freelance portfolio website for **Mohan**, AIML student at Takshashila
University, to show potential clients what he can build.

## Sections

- **Hero** — "Mohan — Website Creator", with quick stats
- **Services** — Business Website, Portfolio Website, Landing Page
- **Sample Work** — live links to:
  - Image Classifier with AI Explanation: https://r9504355-ops.github.io/image-classifier-ai/
  - Tweet Sentiment Analyzer: https://r9504355-ops.github.io/tweet-sentiment-analyzer/
- **Pricing** — Starter ₹2,999 onwards, Business ₹4,999 onwards, Portfolio ₹3,499 onwards
- **Contact** — WhatsApp button (placeholder number)

## Before sharing ⚠️

Replace the WhatsApp placeholder in `index.html`:
- `https://wa.me/91XXXXXXXXXX` → `https://wa.me/91<your 10-digit number>`
- `+91 XXXXX XXXXX` → the real number

## Tech

Plain HTML, CSS and JavaScript — no frameworks, no build step.
Fully responsive (works on phones, tablets and laptops).

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (free)

- **GitHub Pages:** create a repo, upload these files, then
  Settings → Pages → Deploy from branch `main`, folder `/(root)`.
- **Netlify / Vercel:** drag-and-drop this folder, or connect the GitHub repo.

## Files

| File | Purpose |
|---|---|
| `index.html` | Page content and sections |
| `style.css` | Dark responsive design |
| `script.js` | Footer year + scroll fade-in animation |
| `README.md` | This file |
