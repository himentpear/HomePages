# Structure - Personal Structuralist Website

A minimalist, structuralist collage-style personal website designed for simplicity and aesthetic impact.

## Features
- **Structuralist Design**: Asymmetric grid layout, brutalist borders, and paper textures.
- **Responsive**: Adapts to mobile and desktop screens.
- **Lightweight**: Pure HTML/CSS, no heavy frameworks required for the basic version.

## Deployment Guide

### 1. Push to GitHub
This repository is ready to be pushed to GitHub.
```bash
git push -u origin main
```

### 2. Deploy to Cloudflare Pages
1. Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. Go to **Workers & Pages** > **Create Application** > **Pages** > **Connect to Git**.
3. Select the repository `HomePages`.
4. **Build Settings**:
   - **Framework preset**: None (since this is static HTML).
   - **Build command**: (Leave empty).
   - **Build output directory**: `.` (or leave empty if it defaults to root).
5. Click **Save and Deploy**.

Your site will be live globally in seconds!