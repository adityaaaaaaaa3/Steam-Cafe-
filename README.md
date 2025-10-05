# Steam Café — Ready to Deploy (Vite + React + Tailwind)

This is a ready-to-deploy React site for *Steam Café* (name: **steam-cafe**).
It uses Vite, React, Tailwind CSS and Framer Motion.

## Quick start (preview locally)

1. Install dependencies:
```bash
cd steam-cafe
npm install
```

2. Run the dev server:
```bash
npm run dev
```

Open http://localhost:5173

## Build for production
```bash
npm run build
npm run preview
```

## Deploying to Vercel or Netlify (one-click)
- Push this repository to GitHub.
- On **Vercel**: Import the repo (Vite is auto-detected) and deploy.
- On **Netlify**: New site → Connect to Git → pick repo → Build command: `npm run build`, Publish directory: `dist`.

---
Files included: `index.html`, `vite.config.js`, `package.json`, `tailwind.config.cjs`, `postcss.config.cjs`, `src/*`.
