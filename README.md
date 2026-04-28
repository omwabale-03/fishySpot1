# 🐟 Fishy Spot

Mumbai's freshest fish delivery app — from the sea to your plate. Built with React, Vite, Tailwind CSS, Express.js, and a full monorepo workspace.

---

## 🚀 Quick Start (Local Development)

### Prerequisites
- [pnpm](https://pnpm.io/) installed globally
- Node.js 20+

### 1. Install dependencies
```bash
pnpm install
```

### 2. Build workspace packages
```bash
pnpm run build
```

### 3. Start API server (port 8080)
```bash
cd artifacts/api-server
pnpm run build
set PORT=8080
pnpm run start
```

### 4. Start frontend (port 5173)
```bash
cd artifacts/fishy-spot
set PORT=5173
set BASE_PATH=/
pnpm run dev
```

---

## 📦 Project Structure

| Directory | Purpose |
|-----------|---------|
| `artifacts/fishy-spot/` | React + Vite frontend app |
| `artifacts/api-server/` | Express.js REST API |
| `artifacts/mockup-sandbox/` | UI component playground |
| `lib/api-client-react/` | Auto-generated TanStack Query hooks |
| `lib/api-zod/` | Zod schemas for type-safe API |
| `lib/db/` | Drizzle ORM database schema |
| `lib/api-spec/` | OpenAPI 3.0 specification |

---

## 🌐 Deployment Guide

### Frontend → Vercel (Recommended)

The frontend is configured to deploy on **Vercel** as a static site.

#### Step 1: Push to GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/fishy-spot.git
git push -u origin main
```

#### Step 2: Import to Vercel
1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your GitHub repository
3. **Configure:**
   - **Root Directory:** `artifacts/fishy-spot`
   - **Build Command:** `pnpm run build`
   - **Output Directory:** `dist`

#### Step 3: Add Environment Variables
In Vercel Dashboard → Project Settings → Environment Variables:
| Variable | Value |
|----------|-------|
| `VITE_API_BASE_URL` | `https://your-api-server.com/api` |

> The `VITE_API_BASE_URL` sets the production API endpoint. If not set, the frontend uses relative `/api` paths (works with local dev proxy).

---

### Backend API → Render / Railway / Fly.io

The API uses **in-memory JSON file storage** (`data/orders.json`). For production, deploy to a persistent host.

#### Option A: Render (Free Tier)
1. Go to [render.com](https://render.com)
2. Create a new **Web Service**
3. Connect your GitHub repo
4. Set:
   - **Build Command:** `cd artifacts/api-server && pnpm install && pnpm run build`
   - **Start Command:** `cd artifacts/api-server && set PORT=10000 && node ./dist/index.mjs`

#### Option B: Railway
1. Go to [railway.app](https://railway.app)
2. Deploy from GitHub repo
3. Add a **volume** for `data/orders.json` persistence
4. Set env var: `PORT=8080`

#### Option C: Self-Hosted (VPS/VM)
```bash
cd artifacts/api-server
pnpm install
pnpm run build
set PORT=8080
node ./dist/index.mjs
```

> **Note:** The API stores orders in `data/orders.json`. On serverless platforms (Vercel, Netlify Functions), the filesystem is ephemeral — use Render/Railway/Fly.io for persistence.

---

## 🛠 Changes Made for Production

| File | Change |
|------|--------|
| `vite.config.ts` | `PORT` and `BASE_PATH` now optional with defaults (`5173`, `/`) |
| `main.tsx` | Reads `VITE_API_BASE_URL` env var and calls `setBaseUrl()` |
| `vercel.json` | SPA rewrite fallback for client-side routing |
| `.gitignore` | Added `.vercel` directory |

---

## 📋 Tech Stack

- **Frontend:** React 19, Vite 7, Tailwind CSS 4, wouter, TanStack Query, shadcn/ui
- **Backend:** Express.js 5, Pino logging, Zod validation
- **Monorepo:** pnpm workspaces
- **API Gen:** OpenAPI 3.0 → orval → TanStack Query hooks
- **Build:** esbuild (API), Vite (frontend), TypeScript

---

## 📄 License

MIT
