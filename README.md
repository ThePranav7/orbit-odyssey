# Orbit Odyssey — Space Exploration Experience

A responsive, frontend-only space exploration website built for a practical assessment.

## Tech stack
- **HTML5** — semantic page structure (`index.html` and React markup)
- **CSS3** — custom visual system, responsive layouts, keyframe animations
- **JavaScript (ES6+)** — interactions and UI logic
- **React 18** — reusable components and application rendering
- **Redux Toolkit** — saved discoveries and mission filtering state
- **jQuery** — small progressive-enhancement interactions (smooth anchor navigation and reveal observer setup)
- **Bootstrap 5** — responsive grid, utility classes, and layout helpers
- **Vite** — development server and production build

> These technologies are intentionally combined in one application. React owns the component UI; Redux manages shared state; Bootstrap supports layout; jQuery is limited to non-React DOM enhancements to avoid competing with React rendering.

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Production build
```bash
npm run build
npm run preview
```
The production output is generated in `dist/`.

## Deploy
### Vercel
1. Push this folder to a GitHub repository.
2. Import the repository in Vercel.
3. Framework preset: **Vite**.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Deploy.

### GitHub Pages
Configure Vite's `base` option if deploying under a repository subpath, then build and publish `dist/`.

## Project structure
```text
orbit-odyssey/
├── public/assets/       # Locally bundled SVG illustrations
├── src/
│   ├── app/store.js     # Redux store
│   ├── features/        # Redux slices
│   ├── components/      # Reusable UI components
│   ├── data/            # Space facts and mission data
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── index.html
└── package.json
```

## Assessment walkthrough
- Explore the hero and scroll-based story sections.
- Use the planet cards to open planet detail panels.
- Save discoveries using the bookmark controls; saved count is managed by Redux.
- Filter mission cards by mission type.
- Use the responsive navigation on mobile.
- The countdown is a live client-side timer to a fictional exploration launch date. No backend or API is required.

All mission names, dates, and statistics are illustrative demo content, not live space-agency data.
