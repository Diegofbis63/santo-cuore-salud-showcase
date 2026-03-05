# 🏥 Santo Cuore Salud — Medical Center Platform

<div align="center">

![Santo Cuore Banner](https://img.shields.io/badge/💉_Santo_Cuore_Salud-Medical_Platform-CA141C?style=for-the-badge&logoColor=white)

### Full-stack institutional website for a private medical center
### with AI-powered appointment booking · Real-time database · Dual theme system

[![Live Demo](https://img.shields.io/badge/🌐_LIVE_DEMO-Visit_Site-008389?style=for-the-badge)](https://santo-cuore-salud.vercel.app)
[![Private Repo](https://img.shields.io/badge/📁_Source-Private_Repo-6c757d?style=for-the-badge)](https://github.com/Diegofbis63/Santo-Cuore-Salud)

</div>

---

## 🎯 About This Project

**Santo Cuore Salud** is a complete, production-deployed web platform built for a private medical clinic in Córdoba, Argentina. The system covers the entire patient and administration lifecycle — from the first visit to the website, through appointment booking, to the administrator managing schedules in the back office.

> 💡 **No recurring AI API costs** — the intelligent booking chat is 100% deterministic. This means the client pays nothing extra per month for the chat functionality.

---

## 🧠 What Makes This Special

### 🤖 AI Booking Chat — Without AI Bills
The appointment booking system is a **conversational state machine** that mimics an AI assistant. It:
- Asks for specialty, name, and contact in natural language
- Fetches **real-time available slots** from PostgreSQL
- **Validates contact data** on input: phone (≥7 digits) vs email (@) vs invalid
- Prevents **double-bookings** with conflict checking before confirmation
- Allows the user to **change specialty** if they selected the wrong one

All of this without touching OpenAI, Anthropic, or any LLM provider.

### 🎨 Dual Theme System
Two complete, production-quality themes with a single toggle:

| Modo A — Dark Premium | Modo B — Clinical Light |
|---|---|
| Glassmorphism + color glows | Clean white cards + teal accents |
| For modern tech look | For clinical/medical feel |
| Persists across page reloads | Persists across page reloads |

---

## 📸 Screens

> **Home · Especialidades · Staff · Booking Chat · Admin Dashboard**

Visit the [live demo](https://santo-cuore-salud.vercel.app) to see all screens in action across both themes.

---

## 🛠️ Tech Stack

```
Frontend:    React 18 · TypeScript · Vite · Framer Motion · Lucide React
Backend:     Vercel Edge Functions (serverless, <1ms cold start)
Database:    Neon PostgreSQL (cloud serverless)
Hosting:     Vercel (CDN + CI/CD from GitHub)
Styling:     Vanilla CSS with CSS Variables (~1,500 lines)
Fonts:       Google Fonts — Inter
```

---

## 📦 Key Features at a Glance

| Feature | Status |
|---------|--------|
| 🌐 7-section public landing page | ✅ Live |
| 👥 16 staff profiles with photos | ✅ Live |
| 🤖 Conversational appointment booking | ✅ Live |
| 📅 Real-time slot availability from DB | ✅ Live |
| ☎️ Phone vs Email contact validation | ✅ Live |
| 🔒 Protected admin dashboard | ✅ Live |
| 📊 KPI cards (total / today / pending / confirmed) | ✅ Live |
| ✏️ Full CRUD for appointments | ✅ Live |
| 🌗 Dark + Light theme toggle | ✅ Live |
| 📱 100% mobile responsive | ✅ Live |
| 🚀 Production deployment on Vercel | ✅ Live |

---

## 💰 Project Investment

This platform was developed as a **complete client solution** encompassing:
- UI/UX design (dual theme)
- Full frontend development
- Backend API development (6 endpoints)
- Database architecture and deployment
- Production hosting and CI/CD setup
- QA and cross-device testing

**Project value: $1,500 USD**

---

## 📬 Want Something Similar?

I build complete web solutions for businesses, clinics, and startups. If you need a similar platform — or something more advanced — let's talk.

**[→ View my portfolio](https://dfbportfolio.vercel.app)**
**[→ Contact me](mailto:diegofbisquerra@gmail.com)**

---

<div align="center">

Made with ❤️ by **[Diego Federico Bisquerra](https://dfbportfolio.vercel.app)**

*Full-Stack Developer · Córdoba, Argentina*

`React` · `TypeScript` · `PostgreSQL` · `Framer Motion` · `Vercel`

</div>
