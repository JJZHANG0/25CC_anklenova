# Anklenova Rehabilitation Platform Website

This repository contains the static marketing site for **Anklenova**, an intelligent ankle rehabilitation platform that blends robotics, AI, and gamified therapy.

## Site Structure

- `index.html` – landing page (hero, metrics, testimonials, CTA)
- `aboutus.html` – mission, vision, values, origin story
- `innovations.html` – technology deep dive and control modes
- `impact.html` – outcomes and broader impact
- `model.html` – product gallery and showcases
- `timeline.html` – innovation milestones
- `teams.html` – core team and strengths
- `contactus.html` – contact form and company details
- `brand.html` – brand pillars and promise

## Local Preview

No build step is required. Open `index.html` (or any other page) directly in a browser for a quick preview.  
For a simple local server:

```bash
cd /path/to/25CC_anklenova
npx serve   # or python -m http.server 8000
```

Then visit `http://localhost:3000` (`serve`) or `http://localhost:8000`.

## Deployment

The site is designed for GitHub Pages and can be deployed from the `main` branch. Once pushed to GitHub:

1. Go to **Settings → Pages** in the repository.
2. In the **Build and deployment** section, choose **Source: Deploy from a branch**.
3. Select the `main` branch and `/ (root)` directory, then save.

GitHub Pages will publish the site at `https://<username>.github.io/25CC_anklenova/`.

