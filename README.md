# AI Seasonal Pricing Strategy Advisor

A production-ready full-stack SaaS application built for **Manivtha Tours & Travels**. This system helps fleet managers optimize tour tariffs dynamically using real-time predictions powered by **Gemini 2.5 Flash** integrated with **Firebase Auth** and **Firestore**.

---

## 🚀 Tech Stack

### Frontend
- **React + Vite** (Single Page State Router)
- **Tailwind CSS** (Modern utility layout and animations)
- **Recharts** (High-fidelity dashboards for monthly demand trends, projected revenue, and seasonal profiles)
- **jsPDF** (Dynamic corporate-branded PDF exports)
- **Lucide Icons** & **Framer Motion** for polished micro-interactions

### Backend
- **Node.js + Express** (High-performance backend API serving port `3000`)
- **Vite Middleware Integration** (Dynamic hot asset reloading in dev, static compiled rendering in prod)
- **@google/genai SDK** (Secure, server-side API communication, keeping keys fully hidden from browsers)

### Database & Authentication
- **Firebase Authentication** (Secure, email-based credentials verification)
- **Firebase Firestore** (Optimized document collections for real-time history logging, analytics compilation, and operations feedback)

---

## 📁 Key Directories

- `/src/` - React frontend source code
  - `App.tsx` - Applet state coordinator and router
  - `/components/` - Sidebar, Topbar, Search, Notifications, and general Page shell layouts
  - `/pages/` - Login, Dashboard, Strategy Generator, Firestore History archives, Recharts Analytics, and Settings
  - `types.ts` - Shared TS models
- `/server/` - Backend node codebase
  - `/config/` - Backend Firebase initialization
  - `/services/` - Gemini LLM structured parsing and operational intelligence
  - `/routes/` - REST API controllers with complete input validations
- `server.ts` - Main Express server entry point

---

## 📡 API Endpoints

- **`POST /api/login`**: Authenticates credentials securely. Autoprovisions account on first run for seamless verification.
- **`POST /api/generate`**: Runs the pricing simulator. Validates parameters, requests Gemini predictions, and records strategy run in Firestore.
- **`GET /api/history`**: Wires down history entries.
- **`DELETE /api/history/:id`**: Removes single prediction document from Firestore.
- **`GET /api/analytics`**: Aggregates lifetime simulation metrics to supply Recharts with live metrics.
- **`POST /api/feedback`**: Saves operations and predictive quality ratings.

---

## 🗄️ Database Schemas

Wired under `/firebase-blueprint.json` across:
- **`users`**: Registered operations manager details.
- **`pricing_history`**: Saved seasonal strategies, metrics, and recommendations.
- **`analytics`**: Cached KPI records.
- **`feedback`**: Customer and predictor quality feedback.
