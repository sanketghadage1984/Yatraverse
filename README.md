# 🌍 Yatraverse — Personalised Travel Planning Universe

> An intelligent, full-stack travel planning platform built with React 18, Vite, Tailwind CSS, Express.js, Prisma, and Gemini AI.

[**Open the live app on Vercel →**](https://yatraverse-pi.vercel.app)

---

## ✨ Features

- 🗺️ **Multi-City Itinerary Builder**: Visual stop planner with drag-and-drop reordering (`@dnd-kit`), interactive Leaflet route maps, and timeline scheduling.
- 🤖 **AI Travel Assistant**: Generates customized multi-city itineraries from natural language prompts, with 1-click conversion to active trips.
- ⚡ **AI Itinerary Optimizer**: Analyzes existing itineraries to eliminate geographic backtracking, balance pacing, and reduce accommodation expenses.
- 📊 **Dynamic Budget Analytics**: Real-time spending breakdown (Stays, Transport, Food, Activities) with Recharts pie/bar charts and overbudget alerts.
- 🔗 **Public Shared Itineraries**: Shareable `/s/:slug` routes with interactive maps, day-by-day itineraries, instant "Clone Trip" capability, and SVG QR codes.
- 📍 **Catalog & Wishlist**: Search 15+ curated world cities and 25+ activities with cost, duration, and category filters.
- 👤 **Traveller Profile & Settings**: Custom avatars, multilingual interface (English, Hindi, Spanish, French), currency selector, and saved wishlist.
- 🛡️ **Admin Analytics Dashboard**: System KPI metrics (active users, trips, average duration), trip volume charts, and user account management.
- 💬 **Conversational AI Dock**: Persistent contextual assistant with awareness of active trip details.

---

## 🛠️ Tech Stack & 100% Free Production Architecture

| Layer | Technology | Free Tier / Production Provider |
|---|---|---|
| **Frontend** | React 18, Vite, Tailwind CSS, Lucide Icons, Framer Motion, Recharts, React-Leaflet | **Vercel / Netlify / Render** (Unlimited free deployments) |
| **Backend API** | Node.js, Express.js, REST API | **Render** (Free Web Service tier) |
| **Database** | Relational SQL via **Prisma ORM** (SQLite for local dev, PostgreSQL for production) | **Neon.tech / Supabase** (500MB free PostgreSQL) |
| **AI / GenAI** | Google Gemini 1.5 Flash + Heuristic Fallback Engine | **Google AI Studio** (100% Free: 1,500 req/day) |
| **Auth** | JWT (JSON Web Tokens) with bcrypt password hashing | Self-hosted Express (Free) |
| **Maps & QR** | OpenStreetMap / Leaflet, `qrcode.react` | Open-source, zero API cost |

---

## 🔑 Demo Credentials

| Role | Email | Password |
|---|---|---|
| **Demo Traveler** | `demo@yatraverse.app` | `demo1234` |
| **Admin User** | `admin@yatraverse.app` | `admin1234` |

*(You can also click **"Explore as Guest"** on the login page for instant 1-click access!)*

---
