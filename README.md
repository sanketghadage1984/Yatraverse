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

## 🛠️ Technology Stack

| Layer | Technologies and implementation |
|---|---|
| **Frontend** | React 18, Vite, Tailwind CSS, Lucide Icons, Framer Motion, Recharts, React-Leaflet |
| **Backend API** | Node.js and Express.js REST API, deployed alongside the frontend on Vercel |
| **Database** | PostgreSQL, accessed by the Express API through Prisma ORM; Supabase provides the hosted PostgreSQL database |
| **Authentication** | Supabase Auth for sign-in and registration; the Express API validates Supabase access tokens |
| **AI / GenAI** | Google Gemini 3.5 models with a heuristic fallback engine |
| **Maps and QR codes** | OpenStreetMap, Leaflet, and `qrcode.react` |

---
