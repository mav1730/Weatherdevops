# Weatherdevops

React + Vite weather dashboard with a GitHub Actions CI pipeline that builds, tests, and deploys the static site to GitHub Pages. Built as a DevOps-oriented front-end project: environment-based API keys, automated quality gates, and artifact-based deployment.

## What it does

- City search with country filter and autocomplete from a bundled city list (`src/data/cities.json`)
- Current conditions (temperature, feels like, humidity, wind, pressure) with °C / °F toggle
- 7-day forecast tiles when a WeatherAPI.com key is configured
- Air Quality Index panel; optional live AQI via WAQI when `VITE_AQI_API_KEY` is set
- Provider selection by key shape: WeatherAPI.com (31-character key) for forecast + AQI path, otherwise OpenWeatherMap current-weather path used by tests and fallback

## DevOps in this repo

Only what is present today:

| Piece | Location | Role |
| --- | --- | --- |
| GitHub Actions CI | `.github/workflows/ci.yml` | On every push and pull request: `npm ci`, ESLint, Jest (`--ci`), production build, upload `dist` artifact |
| GitHub Pages deploy | same workflow, `deploy` job | On push to `main` only: download `dist`, publish with `actions/deploy-pages` |
| Env / secrets | `.env.example`, `src/config.js`, Actions secret `WEATHER_API_KEY` | Vite injects `VITE_*` at build time; CI maps `secrets.WEATHER_API_KEY` → `VITE_WEATHER_API_KEY` |
| Relative asset base | `vite.config.js` (`base: './'`) | Supports GitHub Pages under a project path |

Not in this repository: Docker, docker-compose, Terraform/CloudFormation, Kubernetes/Helm, or other IaC.

## Architecture

```mermaid
flowchart LR
  Browser[Browser SPA]
  Vite[Vite + React]
  Config[src/config.js]
  WA[WeatherAPI.com]
  OWM[OpenWeatherMap]
  WAQI[WAQI aqicn.org]
  GHA[GitHub Actions]
  Pages[GitHub Pages]

  Browser --> Vite
  Vite --> Config
  Config -->|VITE_WEATHER_API_KEY| WA
  Config -->|VITE_WEATHER_API_KEY| OWM
  Config -->|VITE_AQI_API_KEY optional| WAQI
  GHA -->|build + artifact| Pages
  Pages --> Browser
```

Local and CI both produce a static bundle in `dist/`. Runtime weather calls go from the browser to the weather/AQI APIs using keys baked in at build time (`import.meta.env.VITE_*`).

## Setup

**Prerequisites:** Node.js 20+ and npm 10+ (matches the CI Node 20 image).

```bash
git clone https://github.com/mav1730/Weatherdevops.git
cd Weatherdevops
npm ci
cp .env.example .env
```

Edit `.env` and set:

- `VITE_WEATHER_API_KEY` — required for live weather (WeatherAPI.com preferred)
- `VITE_AQI_API_KEY` — optional WAQI token

`.env` is gitignored. Do not put real keys in `.env.example` or source files.

## Run locally

```bash
npm run dev          # Vite dev server (default http://localhost:5173)
npm run lint         # ESLint
npm test             # Jest
npm test -- --ci     # CI-style Jest
npm run build        # production bundle → dist/
npm run preview      # serve dist/ locally
```

Without real API keys the app still builds and the Jest suite passes (network is mocked). Live search in the browser needs a valid `VITE_WEATHER_API_KEY`.

## Deploy

Deployment is the `deploy` job in `.github/workflows/ci.yml`:

1. Add a repository Actions secret named `WEATHER_API_KEY` (Settings → Secrets and variables → Actions).
2. Push to `main` (or merge a PR into `main`).
3. After `build-test` succeeds, `deploy` publishes the `dist` artifact to the `github-pages` environment.

Optional local AQI enrichment uses `VITE_AQI_API_KEY` only; the workflow does not currently inject an AQI secret into the Pages build.

## Project structure

```text
Weatherdevops/
├── .env.example                 # Env var names only (no secrets)
├── .github/workflows/ci.yml     # CI build/test + Pages deploy
├── .gitignore
├── __mocks__/styleMock.js       # CSS stub for Jest
├── eslint.config.js
├── index.html
├── jest.config.cjs
├── package.json
├── package-lock.json
├── public/favicon.svg
├── src/
│   ├── App.css                  # Dashboard styles
│   ├── App.jsx                  # UI + weather/AQI fetch logic
│   ├── App.test.jsx             # Jest + Testing Library tests
│   ├── config.js                # Reads VITE_WEATHER_API_KEY / VITE_AQI_API_KEY
│   ├── data/cities.json         # City/country suggestions
│   ├── main.jsx
│   └── setupTests.js
└── vite.config.js
```

## Security note

A real weather API key was previously committed in `.env.example` (git history). That key should be rotated at the provider. Current tree uses env vars only; placeholders belong in `.env.example`, values in local `.env` or GitHub Actions secrets.
