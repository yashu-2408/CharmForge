# Charm Upgrade Calculator

A responsive React + Vite calculator for Kingshot Charm upgrades (Levels 1–22).

## Run locally

1. Install Node.js (LTS).
2. Extract this project.
3. Open a terminal in the project folder and run:

```bash
npm install
npm run dev
```

4. Open the local URL shown by Vite.

## Deploy to Netlify

### Option A — Netlify Drop
1. Run `npm install` and `npm run build`.
2. Open the `dist` folder created by the build.
3. Drag the **dist** folder into Netlify Drop: https://app.netlify.com/drop

### Option B — Git deployment
1. Push this project to a GitHub repository.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Select the repository.
4. Build command: `npm run build`
5. Publish directory: `dist`

The included `netlify.toml` already contains these settings.

## Included
- Current and target level selectors
- Total Guides, Designs, Power and Stat increase
- Resource inventory and shortage calculator
- Highest reachable level estimate
- Per-level upgrade breakdown
- Copyable upgrade summary
- Responsive mobile layout

All calculations use the upgrade values supplied for this project. No backend or API key is required.
