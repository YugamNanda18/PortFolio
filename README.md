<div align="center">

# 🌐 Yugam Nanda — Developer Portfolio

### Interactive, Data-Driven Full-Stack & AI Engineer Portfolio

*A responsive, SEO-ready personal portfolio built with **React 18**, **Tailwind CSS**, **Framer Motion**, and **Radix UI** — showcasing production full-stack applications, event-driven backends, and GenAI platforms with lazy-loaded architecture.*

<p>
  <a href="https://yugamnanda.netlify.app/">
    <img src="https://img.shields.io/badge/Live_Portfolio-Visit_Site-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Live Portfolio" />
  </a>
  <a href="https://github.com/YugamNanda18">
    <img src="https://img.shields.io/badge/GitHub-YugamNanda18-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile" />
  </a>
  <a href="https://www.linkedin.com/in/yugamnanda">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:yugamnanda.work@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer_Motion-12-FF0055?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Radix_UI-Accessible_Primitives-161618?style=flat-square&logo=radixui&logoColor=white" alt="Radix UI" />
  <img src="https://img.shields.io/badge/SEO-Helmet_%2B_JSON--LD-4285F4?style=flat-square&logo=google&logoColor=white" alt="SEO" />
  <img src="https://img.shields.io/badge/CI%2FCD-Netlify_%26_GH_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="CI/CD" />
</p>

</div>

---

## 🔗 Quick Links

| Resource | Link |
| :--- | :--- |
| 🌐 **Live Portfolio** | [yugamnanda.netlify.app](https://yugamnanda.netlify.app/) |
| 💻 **Source Code** | [github.com/YugamNanda18/portfolio](https://github.com/YugamNanda18/portfolio) |
| 🐙 **All GitHub Projects** | [github.com/YugamNanda18?tab=repositories](https://github.com/YugamNanda18?tab=repositories) |
| 💼 **LinkedIn** | [linkedin.com/in/yugamnanda](https://www.linkedin.com/in/yugamnanda) |

---

## ✨ Engineering Highlights

| Pillar | Implementation |
| :--- | :--- |
| ⚡ **Code-Split Performance** | Above-the-fold `Header` & `About` load eagerly; `Experience`, `Projects`, `Skills`, `Education`, `Certifications`, and `Contact` are **lazy-loaded via `React.lazy()` + `Suspense`** with custom `SkeletonGrid` fallbacks |
| 🗂️ **Decoupled Data Layer** | All content lives in clean JS modules under `src/data/` (`profile`, `projects`, `skills`, `experience`, `education`, `certifications`) — update portfolio content without touching UI components |
| 🌗 **Persistent Theming** | Custom React `ThemeProvider` supports **Dark**, **Light**, and **System** modes synced to `localStorage` and root Tailwind `dark` class |
| 🎬 **Motion & Interactivity** | **Framer Motion 12** scroll reveals & ambient gradients • `react-typed` dynamic role titles • Smooth section scrolling (`react-scroll`) • Accessible **Radix UI Dialog** project deep-dive modals |
| 🔍 **SEO & Discoverability** | `react-helmet-async` manages dynamic `<title>`, Open Graph, Twitter Card tags, robots directives, and Schema.org **`Person` JSON-LD** structured data |

---

## 🏗️ Component & Data Architecture

```mermaid
flowchart TB
    Root["src/index.js\nHelmetProvider • ThemeProvider"]
    App["src/App.js\nSEO Head + Suspense Shell"]

    subgraph Eager["⚡ Eager Bundle (Instant First Paint)"]
        Header["Header\nSmooth Nav + Theme Toggle"]
        About["About / Hero\nTyped Roles • Bio • Social Links"]
        Footer["Footer"]
    end

    subgraph Lazy["🧩 Lazy Chunks (React.lazy + Suspense)"]
        Skel["SkeletonGrid Fallback"]
        Exp["Experience Timeline"]
        Proj["Projects Grid\n+ Radix UI Detail Modal"]
        Skills["Skills Matrix\n(Devicon SVGs)"]
        Edu["Education"]
        Cert["Certifications\n(Forage Job Sims)"]
        Contact["Contact"]
    end

    Data[("src/data/*\nprofile • projects • skills\nexperience • education • certifications")]

    Root --> App --> Eager
    App --> Skel --> Lazy
    Data -.->|"feeds"| Eager & Lazy
```

---

## 🚀 Project Ecosystem

### Featured in Portfolio (`src/data/projects.js`)
| Project | Summary | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **FinSight** | AI-driven personal finance, CSV import, budgets & cash-flow charts | React • Node.js • MongoDB • Socket.io • JWT | [Repo](https://github.com/YugamNanda18/FinSight) • [Live](https://finsight-frontend-wikl.onrender.com/) |
| **HirePilot AI** | GenAI interview prep, skill-gap analysis & Puppeteer ATS PDF resumes | React • Express • MongoDB • Gemini 2.5 • Zod | [Repo](https://github.com/YugamNanda18/HirePilot-AI) • [Live](https://hirepilot-ai-puwx.onrender.com/) |
| **Appointy** | Multi-role doctor booking portal with Cloudinary & Razorpay payments | React • Express • MongoDB • Razorpay • JWT | [Repo](https://github.com/YugamNanda18/Appointy) • [Live](https://appointy-1584.onrender.com/) |

### More Flagship Builds on GitHub *(Ready to Add to Portfolio)*
| Project | Summary | Stack | Links |
| :--- | :--- | :--- | :--- |
| **FraudGuard** | Autonomous multi-agent banking fraud & compliance platform | FastAPI • Next.js 14 • LangGraph • Qdrant • Groq | [Repo](https://github.com/YugamNanda18/FraudGuard) • [Live](https://fraud-guard-sooty.vercel.app/chat) |
| **Eventflow** | Reliable event processing & webhook automation with Outbox pattern | Java 21 • Spring Boot 3.3 • Kafka • Redis • Postgres | [Repo](https://github.com/YugamNanda18/Eventflow) • [Live](https://eventflow-6fi3.onrender.com/login) |
| **Floww** | Institutional fee collection & double-entry general ledger platform | React • Node.js • MongoDB • Redis • Razorpay | [Repo](https://github.com/YugamNanda18/Floww) • [Live](https://floww-gamma-gilt.vercel.app/) |
| **StaffSync** | Event-driven EMS with attendance, payroll & Inngest cron reminders | React 19 • Express 5 • MongoDB • Inngest • SMTP | [Repo](https://github.com/YugamNanda18/StaffSync) • [Live](https://staffsync-frontend.onrender.com) |
| **QuizArena** | Interactive quiz & assessment platform | TypeScript • Full-Stack | [Repo](https://github.com/YugamNanda18/QuizArena) • [Live](https://quizarena-swart.vercel.app) |
| **MGNREGS Portal** | Accessible bilingual-ready citizen work demand wizard UI | HTML5 • Tailwind 3 • JavaScript • localStorage | [Repo](https://github.com/YugamNanda18/MGNREGS_PORTAL) • [Live](https://yugamnanda18.github.io/MGNREGS_PORTAL/) |

---

## 💼 Experience & Credentials Snapshot

- **Full-Stack Developer Intern** — *PSAR Communications, Jaipur* (`May 2026 – Jun 2026`) • Built **StaffSync** (RBAC, attendance, leave & payroll workflows).
- **Frontend Developer Intern** — *CODEXINTERN, Remote* (`Nov 2025 – Dec 2025`) • Reusable React components, Express REST optimization, SonarQube & AWS CodeBuild.
- **Open-Source Mentor** — *GSSoC, Remote* (`Jul 2025 – Aug 2025`) • Mentored 10+ contributors on Git workflows and code reviews.
- **Industry Simulations (Forage)** — *JPMorgan Chase* (Software Engineering) • *TATA Group* (Data Visualisation) • *Deloitte* (Technology).
- **Education** — B.Tech in Information Technology, *SKIT Jaipur* (`2025 – 2028`, CGPA: `8.0`).

---

## 🛠️ Core Stack Displayed in Portfolio

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Python • Java • TypeScript • JavaScript • C++ • C • SQL |
| **Backend** | Node.js • Express • MongoDB • REST APIs • GraphQL |
| **Frontend** | React • Redux • HTML5 • CSS3 • Tailwind CSS |
| **Cloud & Tools** | Git • GitHub • Docker • Kubernetes • AWS • Azure DevOps • Hoppscotch |

---

## 📁 Project Structure

```text
portfolio/
├── .github/workflows/deploy.yml   # GitHub Pages CI/CD pipeline
├── public/                        # Favicons, manifest.json, robots.txt
└── src/
    ├── Assets/                    # Profile photo & certification logos
    ├── components/
    │   ├── theme/                 # ThemeProvider & ModeToggle (dark/light/system)
    │   ├── ui/skeleton.jsx        # Suspense loading skeleton grid
    │   └── *.js                   # Header, About, Experience, Projects, Skills, Contact, Footer
    ├── data/                      # Modular JSON-like content modules
    ├── lib/utils.js               # clsx + tailwind-merge class helper
    ├── App.js                     # Helmet SEO tags & lazy-loaded section layout
    └── index.js                   # App root wrapped with HelmetProvider & ThemeProvider
```

---

## 🚀 Local Setup & Commands

Powered by **Create React App (`react-scripts 5.0.1`)**.

```bash
# 1. Clone the repository
git clone https://github.com/YugamNanda18/portfolio.git
cd portfolio

# 2. Install dependencies
npm install

# 3. Start development server (http://localhost:3000)
npm start

# 4. Run production build
npm run build
```

| Script | Purpose |
| :--- | :--- |
| `npm start` | Launches local dev server with hot reload on port `3000` |
| `npm run build` | Creates optimized production bundle in `build/` |
| `npm test` | Runs Jest + React Testing Library test runner |
| `npm run deploy` | Builds & publishes `build/` to `gh-pages` branch |

---

## 🧠 Engineering Notes & Roadmap

- **SEO & CI/CD Hygiene**: Update the canonical URL and JSON-LD description in `src/App.js` to match `https://yugamnanda.netlify.app/`, and update `.github/workflows/deploy.yml` trigger from `master` → `main`.
- **Portfolio Expansion**: Add `FraudGuard`, `Eventflow`, `Floww`, `StaffSync`, and `QuizArena` into `src/data/projects.js` with category filters (*AI/GenAI*, *Backend/Systems*, *Full-Stack*).
- **Tooling Modernization**: Migrate from Create React App (`react-scripts 5`) to **Vite** for faster HMR and smaller production bundles.

---

<div align="center">

Designed & built by **[Yugam Nanda](https://github.com/YugamNanda18)** • Live at [yugamnanda.netlify.app](https://yugamnanda.netlify.app/)

⭐ *If you like the portfolio, consider giving it a star!*

</div>
