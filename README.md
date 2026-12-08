<div align="center">

[![Live Demo](https://img.shields.io/badge/Live%20Demo-bongkarjudol--topaz.vercel.app-000000?logo=vercel&logoColor=white)](https://bongkarjudol-topaz.vercel.app/)
![React](https://img.shields.io/badge/React%2019-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)

</div>

# BongkarJudol

**Bongkar Peluang. Pahami Risikonya.**

**🔗 Live demo: [bongkarjudol-topaz.vercel.app](https://bongkarjudol-topaz.vercel.app/)**

## Overview

BongkarJudol is an interactive educational web app that explains how online gambling really works: **RNG, probability, RTP, house edge, expected value, and variance**. Learners play a simulated slot machine with a limited amount of virtual credits, then see exactly what the math did to their balance.

There is **no real money and no real gambling mechanics**, only toy credits for learning.

## Features

- **Educational slot simulator**: 6×5 grid with tumble, cluster wins, Wild, multipliers, and Free Spins. Starts with 1,000 toy coins, capped at 100 spins or 15 minutes.
- **Pre-test and post-test**: 8 questions each, with answer explanations, to measure what the learner picked up.
- **Learning materials**: 5 topics on how the machine works and the thinking traps it exploits.
- **Statistics page**: observed RTP, house edge, payout distribution, balance chart, and per-spin details.
- **Algorithm page**: full transparency on symbol weights, the paytable, and a 100,000-trial Monte Carlo result.

## Tech Stack

| Layer | Technology |
| ----- | ---------- |
| UI | React 19, TypeScript |
| Build | Vite 8 |
| Styling | Tailwind CSS 4 |
| Charts | Chart.js |
| Deployment | Vercel |

The entire game runs **client-side** in the browser. There is no backend and no database. Simulation sessions and quiz results are stored in the browser's `localStorage`, so they survive a refresh but **do not sync across devices** (switching browsers, using incognito, or clearing site data starts fresh). This is intentional: the app is purely educational.

## Getting Started

**Prerequisite:** Node.js 20+ (22+ recommended)

```bash
git clone https://github.com/zenoxyn/bongkarjudol.git
cd bongkarjudol
npm install
npm run dev
```

Open `http://localhost:5173`.

### Scripts

| Script | Description |
| ------ | ----------- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | TypeScript check |
| `npm test` | Run engine unit tests |
| `npm run montecarlo` | Regenerate `src/data/monteCarloReport.json` |

## Project Structure

```text
src/
├── engine/       # Pure game logic (RNG, grid, tumble, paytable)
├── data/         # Learning materials, question bank, Monte Carlo report
├── services/     # Session and quiz services backed by localStorage
├── components/   # Presentational components
├── pages/        # The 7 app pages
├── types/        # Type definitions and local "API" router
└── utils/        # Simulator controls, audio, browser RNG
docs/
└── software-design-document.md
```

## Deployment

Deployed on **Vercel**. Build settings are provided in `vercel.json` (output `dist/`, SPA rewrite), and Vercel detects the Vite framework automatically.

1. Push the repository to GitHub.
2. In Vercel, choose **Add New → Project** and select the repo.
3. Click **Deploy**.

No environment variables, database, or extra steps are needed.

## License

Educational project, free to use for learning.

## Author

**Novanda Ega Arenta**
Informatics Engineering student, Universitas Negeri Surabaya (UNESA)
