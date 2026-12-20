# 🤖 Smart Finance Hub (`robo-advisor_lk`)

A personal finance web application combining a financial dashboard, portfolio builder, news hub, crypto tracker, savings advisor, community challenges, and AI coach UI with a Node.js/Express + MongoDB backend API.

> **Live Frontend Demo:** https://robo-adviser-lk1.vercel.app/

---

## ⚠️ Important Heads-Up Before Running Locally

Before following setup instructions, note these current repository gaps so you don't hit unexpected errors:

1. **Missing backend route (startup blocker):** `backend/server.js` mounts `app.use('/api/news', require('./routes/news'))` on line 45, but `backend/routes/news.js` does not exist in the repository (`crypto.js`, `market.js`, `portfolio.js`, and `user.js` exist). Running `npm run dev` or `npm start` in `backend/` throws `Error: Cannot find module './routes/news'` unless you add `backend/routes/news.js` or temporarily comment out line 45 locally.
2. **Frontend currently uses local demo state:** `src/App.jsx` manages mock `userData` and calculates portfolio projections client-side with `setTimeout`. `src/services/api.js` is not yet imported by any component and points to `http://localhost:8000/api` (`POST /portfolio-recommendations`), whereas the Express backend listens on port `5000` and has no `/portfolio-recommendations` route.
3. **Vite port vs. backend CORS default:** `vite.config.js` leaves `server.port` unset (Vite defaults to `http://localhost:5173`), while `backend/env.example`, `backend/middleware/auth.js`, and `backend/start.sh` default `FRONTEND_URL` to `http://localhost:5174`. Align them using one of the options in [Local Setup](#-local-setup).
4. **No `LICENSE` file in repo root:** `backend/package.json` declares `"license": "MIT"`, but there is no root `LICENSE` file yet.

---

## 🏗️ System Architecture

![Smart Finance Hub System Architecture](docs/architecture.svg)

### Request & Data Flow Walkthrough

| Step | Flow | Current Status | Details |
| :--- | :--- | :--- | :--- |
| **1** | User / Browser → Vite 7 Server → React 19 SPA | Active | Vite serves the frontend on `:5173` (or outputs static files to `dist/`). `src/App.jsx` renders 10 views using local demo state and persists dark mode in `localStorage`. |
| **2** | Browser UI → `src/services/api.js` (Axios) | Unwired | Exported `getPortfolioRecommendations()` is not currently imported anywhere in `src/` and targets `http://localhost:8000/api/portfolio-recommendations`. |
| **3** | Client → Security & Auth Middleware | Active on API | Incoming backend requests pass through `helmet()`, `cors(corsOptions)`, `compression()`, `morgan('combined')`, `requestLogger`, and `apiLimiter` (`100` requests/min). Protected `/api/user/*` routes verify JWTs. |
| **4** | Middleware → Express 4 Server | Active | `backend/server.js` listens on `PORT` (default `5000`) and exposes `GET /health`. |
| **5** | Express Server → `backend/routes/*` | Active (except `/api/news`) | Dispatches to `user.js`, `crypto.js`, `market.js`, and `portfolio.js`. Mounting missing `routes/news.js` blocks startup until resolved. |
| **6** | `/api/user/*` ↔ MongoDB (Mongoose 8) | Active | Persists users, financial profiles, goals, watchlists, alerts, and health scores via `backend/models/User.js`. (`config/database.js` also creates indexes for `users`, `portfolios`, `transactions`, `news`, and `cryptoprices`.) |
| **7** | `/api/crypto/*` → CoinGecko API v3 | Live + Fallback | Queries `https://api.coingecko.com/api/v3` for prices and coin details (no API key required). Falls back to mock data on error/rate limits for `/prices`. |
| **8** | `/api/crypto/*` → Binance Public REST API | Live | Queries `https://api.binance.com/api/v3` for active `USDT` trading pairs and spot ticker prices (no API key required). |
| **9** | Backend → Optional / Planned Services | Template only | `backend/env.example` includes placeholders for NewsAPI, Alpha Vantage, OpenAI, Google Cloud TTS, Redis, and SMTP, but none are currently wired into route handlers. |

---

## 🌟 Features & Current Data Source Status

### Implemented Views (`src/App.jsx`)
| View Key | Component | Data Source Today | Notes |
| :--- | :--- | :--- | :--- |
| `dashboard` | `src/components/dashboard` | Mock / Demo state | Financial health score, savings/expense summary, mock interval updates |
| `investment-form` | `src/components/investmentForm` | Local state | Feeds client-side `handleFormSubmit` (`setTimeout` + compound interest formula) |
| `portfolio` | `src/components/portfolioResult` | Local state | Displays projected allocation and returns from `investment-form` |
| `symbols` | `src/components/professionalSymbols` | Mock / Static | Market cards with external Binance redirect URLs |
| `charts` | `src/components/priceCharts` | Mock / Static | Historical chart view (custom rendering; `recharts` is installed but not yet imported) |
| `news` | `src/components/newsSection` | Mock / Static | Uses local `mockNews` array and simulated updates |
| `crypto` | `src/components/cryptoTracker` | Mock / Static | Uses `userData.cryptoPortfolio` with simulated updates (live endpoints exist on backend) |
| `savings` | `src/components/savingsAdvisor` | Mock / Static | Goal-based saving tips using `INR` formatting |
| `community` | `src/components/communitySection` | Mock / Static | Demo community posts and saving challenges |
| `ai-coach` | `src/components/aiCoach` | Mock / Static | Keyword/FAQ responses with `setTimeout` simulated typing delay |

### Backend Data Source Summary
| Area | Status | Notes |
| :--- | :--- | :--- |
| `/api/user/*` | **MongoDB (Live)** | Uses Mongoose `User` model, `bcryptjs` (`12` salt rounds), and `jsonwebtoken` (`7d` expiry). |
| `/api/crypto/*` | **External Public REST + Mock Fallback** | Calls CoinGecko v3 and Binance public REST endpoints; no API key required. |
| `/api/market/*` | **Mock** | Returns static and randomized stock/market data; Alpha Vantage is not yet wired. |
| `/api/portfolio/*` | **In-Memory Mock** | Reads/mutates an in-memory `portfolios` array (resets on restart; no auth middleware attached). |
| `/api/news` | **Missing** | Referenced in `backend/server.js`, but `backend/routes/news.js` is absent. |

### UI/UX Features
- Dark / Light theme toggle persisted to `localStorage` (`darkMode`)
- Responsive layouts with `styled-components` animations and backdrop blur effects
- Inter font loaded from Google Fonts in `index.html`

---

## 🛠️ Tech Stack

### Frontend
- **React 19** (`react`, `react-dom` `^19.1.1`)
- **Vite 7** (`vite` `^7.1.2`, `@vitejs/plugin-react` `^5.0.0`)
- **styled-components** (`^6.1.19`) for theming and CSS-in-JS
- **axios** (`^1.11.0`) — present in `src/services/api.js` (not yet wired)
- **recharts** (`^3.1.2`) — installed in `package.json`, not yet imported in `src/`
- **ESLint 9** with React Hooks & React Refresh plugins

### Backend
- **Node.js** (CommonJS) & **Express 4** (`^4.18.2`)
- **MongoDB** with **Mongoose 8** (`^8.0.0`)
- **Authentication & Security:** `jsonwebtoken` (`^9.0.2`), `bcryptjs` (`^2.4.3`), `helmet` (`^7.1.0`), `cors` (`^2.8.5`), `express-rate-limit` (`^7.1.5`)
- **Utilities:** `axios` (`^1.6.0`), `dotenv` (`^16.3.1`), `compression` (`^1.7.4`), `morgan` (`^1.10.0`)
- **Dev / Test Tooling:** `nodemon` (`^3.0.1`), `jest` (`^29.7.0`)

### External APIs & Services
- **Active (Public, No Key Required):** CoinGecko API v3, Binance Public REST API
- **Planned / Optional (Placeholders in `backend/env.example`):** NewsAPI, Alpha Vantage, OpenAI API, Google Cloud Text-to-Speech, Redis, SMTP

---

## 📦 Local Setup

### Prerequisites
- **Node.js** v18+ recommended (Vite 7 requires Node.js `^20.19.0 || >=22.12.0` for optimal compatibility; older LTS may warn or fail)
- **npm** (or yarn)
- **MongoDB** (local instance at `mongodb://localhost:27017` or a MongoDB Atlas cluster) — required by the backend (`connectDB()` calls `process.exit(1)` if connection fails)

### 1. Clone the Repository
```bash
git clone https://github.com/Kushack07/robo-advisor_lk.git
cd robo-advisor_lk
```

### 2. Frontend Setup
```bash
# From the repository root
npm install

# Starts Vite dev server on http://localhost:5173 (default)
npm run dev

# Or run on port 5174 to match backend FRONTEND_URL default:
npx vite --port 5174
```

### 3. Backend Setup
```bash
cd backend
npm install

# Note: filename is env.example (no leading dot)
cp env.example .env
```

Edit `backend/.env` with at least your MongoDB connection string, JWT secret, and frontend origin:
```env
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
MONGODB_URI=mongodb://localhost:27017/smart-finance
JWT_SECRET=replace-with-a-long-random-secret
```

**Before starting the backend**, resolve the missing `backend/routes/news.js` module:
- **Option A:** Implement or stub `backend/routes/news.js` exporting an Express `router`.
- **Option B:** Temporarily comment out line 45 in `backend/server.js` (`app.use('/api/news', require('./routes/news'));`).

Then start the backend server:
```bash
# Option 1: Using npm scripts (inside backend/)
npm run dev      # development with nodemon
# or
npm start        # production mode with node server.js

# Option 2: Using the helper script (must run from inside backend/)
chmod +x start.sh
./start.sh
```

> **Note on `backend/start.sh`:** The script checks `node_modules` and runs `npm run dev` in the **current working directory**, and it exports `PORT=5000`, `NODE_ENV=development`, `FRONTEND_URL=http://localhost:5174`, and `NEWS_API_KEY=demo_key`. Run it from inside `backend/` (`cd backend && ./start.sh`), and pass `--port 5174` to Vite (or edit `FRONTEND_URL` in `start.sh`) so CORS matches.

Verify the backend is running:
```bash
curl http://localhost:5000/health
```

### 4. Aligning Ports, CORS & `src/services/api.js`
- **Vite default port:** `http://localhost:5173` (no `server.port` or `server.proxy` is configured in `vite.config.js`).
- **Backend CORS (`backend/middleware/auth.js`):** Uses `process.env.FRONTEND_URL || 'http://localhost:5174'` (single origin — `ALLOWED_ORIGINS` is listed in `env.example` but not currently read in code).
- **Frontend API client (`src/services/api.js`):** Hardcodes `http://localhost:8000/api` and calls `POST /portfolio-recommendations`, which does not match the Express server (`http://localhost:5000/api`).

To wire the frontend to the Express backend in a future change, consider:
1. Setting `VITE_API_URL=http://localhost:5000/api` in a root `.env` file and reading `import.meta.env.VITE_API_URL` in `src/services/api.js`.
2. Setting `FRONTEND_URL=http://localhost:5173` in `backend/.env` (or configuring `server.port: 5174` and/or `server.proxy` for `/api` in `vite.config.js`).

---

## ⚙️ Environment Variables Reference

All variables below come from [`backend/env.example`](backend/env.example). The **Read in Code?** column indicates whether the current backend source references `process.env.<VAR>`.

### Backend (`backend/.env`)

| Variable | Requirement | Default / Example | Read in Code? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `PORT` | Optional | `5000` | **Yes** (`server.js`) | Port Express listens on. |
| `NODE_ENV` | Optional | `development` | No (set in `start.sh`) | Runtime mode (`development` / `production`). |
| `FRONTEND_URL` | Required for CORS | `http://localhost:5174` | **Yes** (`middleware/auth.js`) | Single allowed CORS origin. Set to `http://localhost:5173` if using default Vite port. |
| `MONGODB_URI` | Required | `mongodb://localhost:27017/smart-finance` | **Yes** (`config/database.js`) | MongoDB local or Atlas connection string. |
| `JWT_SECRET` | **Required (prod)** | `your-super-secret-jwt-key-change-this-in-production` | **Yes** (`middleware/auth.js`, `routes/user.js`) | Secret for signing/verifying JWTs (falls back to `'your-secret-key'` if unset — always override in prod). |
| `JWT_EXPIRES_IN` | Optional | `7d` | No (`user.js` hardcodes `'7d'`) | Planned token expiry setting. |
| `NEWS_API_KEY` | Optional | `your-news-api-key-here` | No (set to `demo_key` in `start.sh`) | Planned NewsAPI integration key. |
| `COINGECKO_API_KEY` | Optional | `your-coingecko-api-key-here` | No (public v3 used) | Optional pro key for CoinGecko rate limits. |
| `BINANCE_API_KEY` | Optional | `your-binanace-api-key-here` *(typo in template)* | No (public REST used) | Optional key for authenticated Binance endpoints. |
| `BINANCE_SECRET_KEY` | Optional | `your-binance-secret-key-here` | No | Optional secret paired with `BINANCE_API_KEY`. |
| `ALPHA_VANTAGE_API_KEY` | Optional | `your-alpha-vantage-api-key-here` | No | Planned live stock/market data provider. |
| `OPENAI_API_KEY` | Optional | `your-openai-api-key-here` | No | Planned AI Coach integration. |
| `GOOGLE_CLOUD_PROJECT_ID` | Optional | `your-google-cloud-project-id` | No | Planned Google Cloud TTS voice briefings. |
| `GOOGLE_CLOUD_PRIVATE_KEY` | Optional | `your-google-cloud-private-key` | No | Service account private key for Cloud TTS. |
| `GOOGLE_CLOUD_CLIENT_EMAIL` | Optional | `your-google-cloud-client-email` | No | Service account email for Cloud TTS. |
| `SMTP_HOST` | Optional | `smtp.gmail.com` | No | Planned SMTP server host for email alerts. |
| `SMTP_PORT` | Optional | `587` | No | Planned SMTP port. |
| `SMTP_USER` | Optional | `your-email@gmail.com` | No | Planned SMTP username. |
| `SMTP_PASS` | Optional | `your-email-password` | No | Planned SMTP password/app password. |
| `REDIS_URL` | Optional | `redis://localhost:6379` | No | Planned Redis cache URL. |
| `RATE_LIMIT_WINDOW_MS` | Optional | `900000` | No (`auth.js` hardcodes `60000`) | Planned rate-limit window in ms. |
| `RATE_LIMIT_MAX_REQUESTS` | Optional | `100` | No (`auth.js` hardcodes `100`) | Planned max requests per window. |
| `BCRYPT_SALT_ROUNDS` | Optional | `12` | No (`user.js` hardcodes `12`) | Planned bcrypt cost factor. |
| `SESSION_SECRET` | Optional | `your-session-secret-key` | No | Planned session secret. |
| `LOG_LEVEL` | Optional | `info` | No | Planned logging verbosity. |
| `LOG_FILE` | Optional | `logs/app.log` | No | Planned log file destination. |
| `ALLOWED_ORIGINS` | Optional | `http://localhost:5174,http://localhost:3000` | No (`auth.js` reads `FRONTEND_URL`) | Planned multi-origin CORS allowlist. |
| `MAX_FILE_SIZE` | Optional | `5242880` | No | Planned upload limit (5 MB). |
| `UPLOAD_PATH` | Optional | `uploads/` | No | Planned upload directory. |
| `PUSH_NOTIFICATIONS_ENABLED` | Optional | `true` | No | Feature flag placeholder for push notifications. |
| `EMAIL_NOTIFICATIONS_ENABLED` | Optional | `true` | No | Feature flag placeholder for email notifications. |
| `ENABLE_AI_FEATURES` | Optional | `true` | No | Feature flag placeholder for AI features. |
| `ENABLE_VOICE_FEATURES` | Optional | `true` | No | Feature flag placeholder for voice features. |
| `ENABLE_REAL_TIME_UPDATES` | Optional | `true` | No | Feature flag placeholder for real-time updates. |
| `ENABLE_SOCIAL_FEATURES` | Optional | `true` | No | Feature flag placeholder for community features. |
| `DEBUG` | Optional | `true` | No | Development debug flag placeholder. |
| `ENABLE_MOCK_DATA` | Optional | `true` | No | Mock data toggle placeholder. |
| `ENABLE_API_LOGGING` | Optional | `true` | No | API logging toggle placeholder. |

### Recommended Frontend Env (Not Yet Defined in Repo)
When connecting `src/services/api.js` to the Express backend, add a root `.env`:
```env
VITE_API_URL=http://localhost:5000/api
```

---

## 📜 Available Scripts

### Root Frontend (`package.json`)
| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server (default `http://localhost:5173`). |
| `npm run build` | Build production static bundle into `dist/`. |
| `npm run lint` | Run ESLint across the frontend codebase (`eslint .`). |
| `npm run preview` | Preview the built `dist/` bundle locally. |

*(There is currently no `test` script in root `package.json`.)*

### Backend (`backend/package.json`)
| Command | Description |
| :--- | :--- |
| `npm start` | Start Express server (`node server.js`). |
| `npm run dev` | Start Express server with auto-reload (`nodemon server.js`). |
| `npm test` | Run Jest (`jest`) — no test files exist in `backend/` yet. |

---

## 🔧 API Reference

All routes below are verified against `backend/server.js` and `backend/routes/*.js`. Base URL: `http://localhost:5000`.

### Health Check
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | Returns `{ status: 'OK', message, timestamp, version }`. |

### User (`/api/user`) — MongoDB-backed
Protected routes require `Authorization: Bearer <token>`. *(Note: `routes/user.js` defines its own inline `authenticateToken` middleware rather than importing from `middleware/auth.js`.)*

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/user/register` | Public | Register a new user (`email`, `password`, `name`, optional `phone`, `dateOfBirth`). |
| `POST` | `/api/user/login` | Public | Authenticate user and return JWT + user summary. |
| `GET` | `/api/user/profile` | JWT | Get user profile, financial profile, health score, and preferences. |
| `PUT` | `/api/user/profile` | JWT | Update basic info and `financialProfile` fields. |
| `PUT` | `/api/user/preferences` | JWT | Update `theme`, `notifications`, `currency`, `language`, `timezone`. |
| `GET` | `/api/user/dashboard` | JWT | Aggregated dashboard snapshot (savings rate, goals, recent transactions, unread alerts). |
| `POST` | `/api/user/goals` | JWT | Add an investment goal. |
| `PUT` | `/api/user/goals/:goalId` | JWT | Update an investment goal by ID. |
| `DELETE` | `/api/user/goals/:goalId` | JWT | Delete an investment goal by ID. |
| `POST` | `/api/user/watchlist` | JWT | Add an asset to the user's watchlist. |
| `DELETE` | `/api/user/watchlist/:symbol` | JWT | Remove a symbol from the watchlist. |
| `GET` | `/api/user/notifications` | JWT | List user alerts (supports `?limit=10&offset=0`). |
| `PUT` | `/api/user/notifications/:alertId/read` | JWT | Mark an alert as read. |
| `PUT` | `/api/user/change-password` | JWT | Verify `currentPassword` and update to `newPassword`. |
| `DELETE` | `/api/user/account` | JWT | Delete account after verifying `password`. |
| `GET` | `/api/user/statistics` | JWT | Summary metrics (portfolio value, return %, savings rate, diversification, counts). |

### Portfolio (`/api/portfolio`) — In-Memory Mock
No auth middleware is currently attached; data lives in an in-memory `portfolios` array and resets on restart.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/portfolio` | Get the mock portfolio object. |
| `GET` | `/api/portfolio/summary` | Get totals, allocation breakdown, and top 3 performers. |
| `GET` | `/api/portfolio/assets` | List portfolio assets. |
| `GET` | `/api/portfolio/transactions` | List transactions (supports `?limit=10&offset=0`). |
| `POST` | `/api/portfolio/assets` | Add a new asset and buy transaction, then recalculate totals. |
| `PUT` | `/api/portfolio/assets/:id/price` | Update an asset's `currentPrice` and recalculate returns/allocations. |
| `POST` | `/api/portfolio/assets/:id/sell` | Sell an asset *(known bug: references undefined `type` variable on lines 312–313 and 328, returning 500)*. |
| `GET` | `/api/portfolio/performance` | Return portfolio totals, mock period changes, and best/worst performer. |

### Crypto (`/api/crypto`) — Live Public APIs + Mock Fallback
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/crypto/prices` | CoinGecko live USD/INR prices (`?ids=bitcoin,ethereum,cardano,solana,binancecoin`). Falls back to mock data on error. |
| `GET` | `/api/crypto/:id` | CoinGecko detailed coin info (e.g., `/api/crypto/bitcoin`). |
| `GET` | `/api/crypto/trending` | CoinGecko trending coins *(known caveat: registered after `/:id`, so Express currently matches `/trending` against `/:id` with `id = "trending"`)*. |
| `GET` | `/api/crypto/binance/pairs` | Top 50 active `USDT` trading pairs from Binance `exchangeInfo`. |
| `GET` | `/api/crypto/binance/price/:symbol` | Spot ticker price from Binance (e.g., `/api/crypto/binance/price/BTCUSDT`). |

### Market (`/api/market`) — Mock Data
*(Note: `GET /api/market/indices` does not exist; use `/api/market/global` instead.)*

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/market/overview` | Mock Sensex, Nifty, Bank Nifty, Gold, Silver, Crude Oil, and Dollar Index values. |
| `GET` | `/api/market/stocks/:symbol` | Mock/randomized quote data for a stock symbol. |
| `GET` | `/api/market/top-movers` | Mock top gainers and losers. |
| `GET` | `/api/market/sectors` | Mock sector performance list. |
| `GET` | `/api/market/global` | Mock global indices (S&P 500, NASDAQ, DOW JONES, FTSE 100, NIKKEI 225). |

### News (`/api/news`) — Missing
`backend/server.js` mounts `require('./routes/news')`, but `backend/routes/news.js` is missing from the repository.

---

## 📁 Project Structure

```text
robo-advisor_lk/
├── docs/
│   └── architecture.svg            # AWS-style system architecture diagram
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── components/
│   │   ├── aiCoach/index.jsx
│   │   ├── communitySection/index.jsx
│   │   ├── cryptoTracker/index.jsx
│   │   ├── dashboard/index.jsx
│   │   ├── investmentForm/index.jsx
│   │   ├── loader/index.jsx
│   │   ├── navigation/index.jsx
│   │   ├── newsSection/index.jsx
│   │   ├── portfolioResult/index.jsx
│   │   ├── priceCharts/index.jsx
│   │   ├── professionalSymbols/index.jsx
│   │   └── savingsAdvisor/index.jsx
│   ├── services/
│   │   └── api.js                  # Axios client (currently unwired; targets :8000)
│   ├── App.css
│   ├── App.jsx                     # Themes, header, view switcher, demo state
│   ├── index.css
│   └── main.jsx
├── backend/
│   ├── config/
│   │   └── database.js             # Mongoose connection & index creation
│   ├── middleware/
│   │   └── auth.js                 # JWT helpers, rate limiters, CORS, error handler
│   ├── models/
│   │   └── User.js                 # User schema, health score hook, instance methods
│   ├── routes/
│   │   ├── crypto.js               # Live CoinGecko & Binance + fallback
│   │   ├── market.js               # Mock market/stock routes
│   │   ├── portfolio.js            # In-memory mock portfolio routes
│   │   └── user.js                 # MongoDB-backed auth, profile, goals, watchlist
│   ├── env.example                 # Environment variable template (no leading dot)
│   ├── package.json
│   ├── package-lock.json
│   ├── server.js                   # Express entry point (mounts missing ./routes/news)
│   └── start.sh                    # Local dev startup script (run inside backend/)
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

---

## 🗄️ Database Schema (`User` Model)

Defined in [`backend/models/User.js`](backend/models/User.js) with Mongoose timestamps enabled:

- **Identity:** `email` (unique, lowercased), `name`, `password` (bcrypt-hashed), `avatar`, `phone`, `dateOfBirth`, `location`
- **Financial Profile:** `monthlyIncome`, `monthlyExpenses`, `totalSavings`, `emergencyFund`, `riskTolerance` (`conservative` | `moderate` | `aggressive`), `investmentExperience`, `investmentGoals[]`
- **Portfolio:** `totalValue`, `totalReturn`, `totalReturnPercent`, `assets[]`, `transactions[]`
- **Crypto Portfolio:** `BTC`, `ETH`, `ADA`, `SOL`, `BNB` (`amount`, `value`)
- **Preferences:** `theme` (`light`), `notifications`, `currency` (`INR`), `language` (`en`), `timezone` (`Asia/Kolkata`)
- **Tracking & Security:** `watchlist[]`, `alerts[]`, `financialHealthScore`, `isEmailVerified`, `emailVerificationToken`, `passwordResetToken`, `passwordResetExpires`, `lastLogin`, `loginHistory[]`

A `pre('save')` hook automatically recalculates `financialHealthScore.score` (base `50`, capped `0–100`) from savings rate (up to `+25`), emergency fund ratio (up to `+20`), asset diversification (up to `+15`), and portfolio performance (up to `+10`).

---

## 🎨 Customization & Reusability Guide

If you fork `robo-advisor_lk` for your own finance app:

- **Branding & Page Title:** Update `<title>` in [`index.html`](index.html) and the header `<Title>` / `<Subtitle>` in [`src/App.jsx`](src/App.jsx).
- **Colors & Themes:** Edit `lightTheme` and `darkTheme` objects in [`src/App.jsx`](src/App.jsx) (`primary`, `secondary`, `gradient`, `crypto`, `news`, `savings`, `cardBg`, etc.).
- **Default Currency & Locale:** Update `INR` / `₹` and `Asia/Kolkata` defaults in:
  - Backend model: `preferences.currency` and `preferences.timezone` in [`backend/models/User.js`](backend/models/User.js)
  - Frontend components using `INR` / `₹` (e.g., `dashboard`, `savingsAdvisor`, `priceCharts`, `professionalSymbols`, `communitySection`, `aiCoach`, `newsSection`) and `USD` (`cryptoTracker`, `portfolioResult`, `newsSection`).
- **Demo / Mock User Data:** Replace the initial `userData` state and `handleFormSubmit` mock calculator in [`src/App.jsx`](src/App.jsx) with API calls.
- **API Base URL:** Update `API_URL` in [`src/services/api.js`](src/services/api.js) (recommended: `import.meta.env.VITE_API_URL || 'http://localhost:5000/api'`).
- **CORS Origin:** Update `FRONTEND_URL` in `backend/.env` (or expand `corsOptions` in `backend/middleware/auth.js` to parse comma-separated `ALLOWED_ORIGINS`).
- **Adding Routes:** Create a new Express router in `backend/routes/` (such as `news.js`) and mount it in `backend/server.js`.

---

## 🚀 Deployment Checklist

### Frontend (Vercel / Netlify)
1. Run `npm run build` locally (or configure build command `npm run build`, output directory `dist`).
2. Set `VITE_API_URL` to your deployed backend `/api` URL (once `src/services/api.js` is wired to read it).
3. Add SPA fallback rewrite (`/* -> /index.html`) if you introduce client-side URL routing.

### Backend (Railway / Render / Heroku / VPS)
1. Deploy the `backend/` subdirectory with start command `npm start` (`node server.js`).
2. Ensure `backend/routes/news.js` exists (or its mount in `backend/server.js` is removed) before deploying.
3. Provision a **MongoDB Atlas** cluster and set `MONGODB_URI`.
4. Set required production environment variables:
   - `NODE_ENV=production`
   - `PORT` (provided by most PaaS hosts)
   - `MONGODB_URI` (Atlas SRV URI with restricted network access)
   - `JWT_SECRET` (strong random secret — never leave the fallback `'your-secret-key'`)
   - `FRONTEND_URL` (exact deployed frontend origin, e.g., `https://robo-adviser-lk1.vercel.app`, with no trailing slash)
5. Verify `GET https://<your-backend-host>/health` returns HTTP `200`.

### Pre-Production Hardening Checklist
- [ ] Move `backend/routes/portfolio.js` from in-memory array to MongoDB and attach `authenticateToken`.
- [ ] Fix `POST /api/portfolio/assets/:id/sell` (`type` undefined) and move `/api/crypto/trending` above `/api/crypto/:id`.
- [ ] Reuse `authenticateToken` from `backend/middleware/auth.js` inside `backend/routes/user.js`.
- [ ] Wire `ALLOWED_ORIGINS`, `JWT_EXPIRES_IN`, `BCRYPT_SALT_ROUNDS`, and `RATE_LIMIT_*` env vars instead of hardcoded values.
- [ ] Add a root `LICENSE` file matching the intended license.

---

## 🤝 Contributing

1. Fork the repository on GitHub.
2. Create a feature branch (`git checkout -b docs/your-change`).
3. Make focused changes and verify locally (`npm run lint` / `npm run build` for frontend).
4. Commit your changes and push the branch to your fork.
5. Open a pull request against `main` referencing the relevant issue.

---

## 📄 License

`backend/package.json` specifies `"license": "MIT"`, though **no `LICENSE` file currently exists in the repository root**. Adding a standard MIT `LICENSE` file in the root directory is recommended before redistributing or accepting external licensed contributions.

---

**Smart Finance Hub** — Issues & contributions: https://github.com/Kushack07/robo-advisor_lk/issues
