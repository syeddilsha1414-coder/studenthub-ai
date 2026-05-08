<div align="center">

# ✨ AdminPro AI

### A Modern, Production-Grade AI SaaS Admin Dashboard

A premium **glassmorphism dark-themed** admin console inspired by **Stripe**, **Linear**, and **Vercel** — built with React 19, TanStack Start, Tailwind CSS v4, and shadcn/ui.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TanStack](https://img.shields.io/badge/TanStack_Start-1.x-FF4154?logo=react-router&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-New_York-000000)
![Recharts](https://img.shields.io/badge/Recharts-Charts-22B5BF)
![License](https://img.shields.io/badge/License-MIT-green)

[Live Demo](#) · [Report Bug](#) · [Request Feature](#)

</div>

---

## 📸 Screenshots

> Add your own screenshots to `/public/screenshots/` and update the paths below.

| Dashboard | Analytics |
| :---: | :---: |
| ![Dashboard](public/screenshots/dashboard.png) | ![Analytics](public/screenshots/analytics.png) |

| Users | AI Assistant |
| :---: | :---: |
| ![Users](public/screenshots/users.png) | ![Chat](public/screenshots/chat.png) |

| Login | Command Palette (⌘K) |
| :---: | :---: |
| ![Login](public/screenshots/login.png) | ![Command Palette](public/screenshots/command.png) |

---

## 🚀 Features

### 🎨 Design & UX
- 🌌 **Glassmorphism dark theme** with `oklch` color tokens
- 🌗 **Dark / Light mode** with `localStorage` persistence
- ✨ **Smooth animations** — fade-in-up, hover scale, glow shadows
- 📱 **Fully responsive** — mobile, tablet, laptop, desktop
- 🎯 **Semantic design tokens** — change one variable, retheme the app

### 🧭 Navigation
- 📂 **Animated collapsible sidebar** (icon-only, drawer on mobile)
- 🔍 **Global topbar** with search, notifications, profile menu
- ⌘ **Command Palette** — press `⌘K` / `Ctrl+K` anywhere

### 📊 Dashboard & Analytics
- 📈 **KPI cards** with delta indicators and trend icons
- 📉 **Interactive Recharts** — area, bar, gradient fills, themed tooltips
- 🕒 **Live activity feed** with status badges
- 🤖 **AI Insights panel** — auto-generated business signals

### 👥 User Management
- 🗂️ Sortable, searchable user table with avatars and role badges
- ⚡ Row-level actions and quick filters

### 🤖 AI Assistant
- 💬 Built-in **AI chat interface** ready to wire to any LLM gateway
- ✨ AI-generated insights surfaced on the dashboard

### 🔐 Authentication UI
- Polished **Login & Signup** pages with social buttons
- Auth shell ready to connect to **Lovable Cloud** (Supabase) or any provider

---

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| **Framework** | React 19 + TanStack Start (Vite 7) |
| **Routing** | TanStack Router (file-based, type-safe) |
| **Styling** | Tailwind CSS v4 (CSS variables in `src/styles.css`) |
| **UI Library** | shadcn/ui (Radix primitives) |
| **Charts** | Recharts |
| **Icons** | lucide-react |
| **State / Data** | TanStack Query |
| **Notifications** | Sonner |
| **Language** | TypeScript (strict) |

---

## 📁 Project Structure

```text
adminpro-ai/
├── public/                       # Static assets
├── src/
│   ├── routes/                   # File-based routing
│   │   ├── __root.tsx            # Root shell, providers, error boundary
│   │   ├── _app.tsx              # Authenticated layout (sidebar + topbar)
│   │   ├── _app.index.tsx        # Dashboard  →  /
│   │   ├── _app.analytics.tsx    # Analytics  →  /analytics
│   │   ├── _app.users.tsx        # Users      →  /users
│   │   ├── _app.chat.tsx         # AI Chat    →  /chat
│   │   ├── _app.settings.tsx     # Settings   →  /settings
│   │   ├── login.tsx             # Login      →  /login
│   │   └── signup.tsx            # Signup     →  /signup
│   ├── components/
│   │   ├── AppSidebar.tsx        # Collapsible animated sidebar
│   │   ├── Topbar.tsx            # Search · notifications · profile
│   │   ├── KpiCard.tsx           # Stat card with delta
│   │   ├── AIInsights.tsx        # AI insight panel
│   │   ├── CommandPalette.tsx    # ⌘K command palette
│   │   ├── ThemeToggle.tsx       # Dark/light switcher
│   │   ├── AuthShell.tsx         # Login/signup wrapper
│   │   └── ui/                   # shadcn primitives
│   ├── lib/                      # Utilities
│   ├── hooks/                    # Custom hooks
│   ├── styles.css                # Design tokens + Tailwind theme
│   └── router.tsx                # Router bootstrap
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## ⚡ Quickstart

> 💡 New to this? Just follow the 4 steps below — you'll have it running in under 2 minutes.

### 1. Prerequisites

You'll need one of these installed:
- [**Bun**](https://bun.sh) (recommended — fastest) ✅
- or [**Node.js 18+**](https://nodejs.org) with npm / pnpm / yarn

### 2. Clone the repository

```bash
git clone https://github.com/<your-username>/adminpro-ai.git
cd adminpro-ai
```

### 3. Install dependencies

```bash
bun install
# or: npm install
```

### 4. Start the dev server

```bash
bun dev
# or: npm run dev
```

Open **http://localhost:5173** in your browser. 🎉

### 🔥 Useful commands

| Command | What it does |
| --- | --- |
| `bun dev` | Start the dev server with hot reload |
| `bun run build` | Build a production-ready bundle |
| `bun run preview` | Preview the production build locally |
| `bun run lint` | Run ESLint across the codebase |

---

## 🎨 Design System

All colors, gradients, and shadows live in **`src/styles.css`** as CSS variables in `oklch` format.

```css
:root {
  --primary: oklch(0.62 0.21 265);
  --gradient-primary: linear-gradient(135deg, var(--primary), var(--primary-glow));
  --shadow-glow: 0 0 40px color-mix(in oklab, var(--primary) 30%, transparent);
}
```

Components consume **semantic tokens only** (`bg-primary`, `text-foreground`, `border-border`) — never raw hex values. Change one variable and the entire app re-themes instantly.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `⌘K` / `Ctrl+K` | Open command palette |
| `Esc` | Close any modal / palette |

---

## 🌍 Deployment

This project is a standard Vite + TanStack Start app — deploy anywhere:

- **Vercel** — Import the repo, framework auto-detected
- **Render** — New Web Service → `bun run build` → publish `dist/`
- **Netlify** — Build command `bun run build`, publish `dist/`
- **Cloudflare Pages** — Works out of the box with `wrangler.jsonc`

---

## 🗺️ Roadmap

- [ ] Wire AI chat to a real LLM via Lovable AI Gateway
- [ ] Real authentication via Lovable Cloud (Supabase)
- [ ] Persistent user / activity data in Postgres
- [ ] Role-based access control (RBAC)
- [ ] Email & in-app notifications
- [ ] Stripe subscription billing
- [ ] Audit logs and SSO (Enterprise tier)

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change.

```bash
# Fork the repo, then:
git checkout -b feature/amazing-feature
git commit -m "feat: add amazing feature"
git push origin feature/amazing-feature
# Open a Pull Request 🚀
```

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

## 💖 Acknowledgements

- [shadcn/ui](https://ui.shadcn.com) — beautiful component primitives
- [TanStack](https://tanstack.com) — routing, query, and start framework
- [Recharts](https://recharts.org) — composable React charts
- [Lucide](https://lucide.dev) — icon set
- Inspired by the design language of **Stripe**, **Linear**, and **Vercel**

---

<div align="center">

**Built with ❤️ using [Lovable](https://lovable.dev)**

⭐ Star this repo if you find it useful!

</div>
