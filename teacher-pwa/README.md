# Teacher PWA

## Setup

```sh
npm install
cp .env.example .env
npm run dev
```

The app runs at `http://localhost:5173`. Set `VITE_API_BASE_URL` to the backend origin, and set that exact PWA origin as `CORS_ORIGIN` in the backend. Authentication uses an HttpOnly cookie sent with `credentials: 'include'`; no JWT is stored in browser JavaScript storage. Pages (Spanish UI, El Principito theme): Panel, Estudiantes, Detalle de estudiante/sesión and Progreso, all behind authentication. `npm run build` generates the static PWA and service worker in `dist/`.

With the backend, PWA dev server, and development professor running, `npm run test:auth` runs the browser flow in an installed Chrome using Playwright Core. Set `CHROME_PATH` if Chrome is installed elsewhere.

## GitHub Pages (API and database stay local)

The workflow `.github/workflows/deploy-teacher-pwa.yml` builds this app and publishes it to GitHub Pages on every push to `main` that touches `teacher-pwa/`, or manually from the Actions tab. It builds with `VITE_BASE_PATH=/<repo>/` (the site lives at `https://storyscapeapp.github.io/storyscape-platform/`), copies `index.html` to `404.html` so deep links such as `/students` work, and uses `VITE_API_BASE_URL=http://localhost:3000` unless the repository variable `VITE_API_BASE_URL` says otherwise.

One-time setup: in the repository, go to Settings → Pages and set Source to **GitHub Actions**. GitHub Pages on a private repository requires a paid GitHub plan.

To log in from the published site, run the backend locally with these values in `backend/.env` (several origins are separated by commas):

```env
CORS_ORIGIN=http://localhost:5173,https://storyscapeapp.github.io
COOKIE_SECURE=true
COOKIE_SAME_SITE=none
```

Limitations: the published portal calls `http://localhost:3000`, so it only works on the computer that runs the API. Chrome and Edge ask once for permission to access the local network or this device; allow it. Safari blocks both the request to `localhost` from an HTTPS site and the cross-site session cookie, so use Chrome or Edge.
