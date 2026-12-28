<div align="center">

# 🌐 Yugam Nanda — Developer Portfolio

### Modern, Data-Driven Full-Stack Developer Portfolio

*Built with **React 18**, **Tailwind CSS**, **Framer Motion**, and **Radix UI** — featuring lazy-loaded sections, skeleton loaders, dark/light theme persistence, accessible modal previews, and SEO-ready structured metadata.*

<p>
  <a href="https://yugamnanda.netlify.app/">
    <img src="https://img.shields.io/badge/Live_Portfolio-Visit_Site-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Live Portfolio" />
  </a>
  <a href="https://github.com/YugamNanda18/portfolio">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repo" />
  </a>
  <a href="https://www.linkedin.com/in/yugamnanda">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer_Motion-12-FF0055?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Radix_UI-Primitives-161618?style=flat-square&logo=radixui&logoColor=white" alt="Radix UI" />
  <img src="https://img.shields.io/badge/SEO-Helmet_%2B_JSON--LD-4285F4?style=flat-square" alt="SEO" />
</p>

</div>

---

## 🔗 Quick Links

| Resource | Link |
| :--- | :--- |
| 🌐 **Live Website** | [yugamnanda.netlify.app](https://yugamnanda.netlify.app/) |
| 💻 **Source Code** | [github.com/YugamNanda18/portfolio](https://github.com/YugamNanda18/portfolio) |
| 🐙 **GitHub Profile** | [github.com/YugamNanda18](https://github.com/YugamNanda18) |
| 📧 **Contact** | `yugamnanda.work@gmail.com` |

---

## ✨ Key Features

- ⚡ **Code-Split Performance**: Below-the-fold sections (*Experience, Projects, Skills, Education, Certifications, Contact*) are lazy-loaded via `React.lazy()` + `Suspense` with custom skeleton grid fallbacks (`SkeletonGrid`).
- 🗂️ **Data-Driven Content Layer**: All portfolio data lives in modular JS config files (`src/data/`), making updates to projects, skills, or experience zero-friction without touching UI components.
- 🌗 **Theme Persistence**: Custom `ThemeProvider` supports **Dark**, **Light**, and **System** preferences synced with `localStorage` and the root `dark` class.
- 🎬 **Fluid Motion & Micro-Interactions**: Powered by **Framer Motion 12** scroll reveals, floating ambient gradients, `react-typed` role typing, and smooth anchor navigation (`react-scroll`).
- 🪟 **Accessible Project Modals**: Interactive **Radix UI Dialog** modals expose full project breakdowns, tech tags, source links, and live demos with keyboard/focus support.
- 🔍 **SEO & Rich Previews**: Configured via `react-helmet-async` with Open Graph, Twitter Card tags, robots directives, and Schema.org `Person` JSON-LD metadata.

---

## 🏗️ Component & Data Architecture

```mermaid
flowchart TB
    Root["index.js\nHelmetProvider • ThemeProvider"]
    App["App.js\nSEO Metadata + Layout Shell"]

    subgraph Eager["Eagerly Loaded (Above the Fold)"]
        Header["Header\nNav + ModeToggle"]
        About["About / Hero\nBio + Typed Titles"]
        Footer["Footer"]
    end

    subgraph Lazy["Lazy-Loaded via React.lazy + Suspense"]
        Skel["SkeletonGrid Fallback"]
        Exp["Experience"]
        Proj["Projects + Radix UI Dialog"]
        Skills["Skills"]
        Edu["Education"]
        Cert["Certifications"]
        Contact["Contact"]
    end

    Data[("src/data/*\nprofile • projects • skills\nexperience • education • certifications")]

    Root --> App
    App --> Eager
    App --> Skel --> Lazy
    Data --> Eager & Lazy
```

---

## 🚀 Featured Projects Showcased

| Project | Stack | Links |
| :--- | :--- | :--- |
| **FinSight** | React • Node.js • MongoDB • Socket.io • Charts • JWT | [Code](https://github.com/YugamNanda18/FinSight) • [Live](https://finsight-frontend-wikl.onrender.com/) |
| **HirePilot-AI** | React • Node.js • Express • MongoDB • Gemini API | [Code](https://github.com/YugamNanda18/HirePilot-AI) • [Live](https://hirepilot-ai-puwx.onrender.com/) |
| **Appointy** | React • Express • MongoDB • Razorpay • JWT | [Code](https://github.com/YugamNanda18/Appointy) • [Live](https://appointy-1584.onrender.com/) |

---

## 📁 Project Structure

```text
portfolio/
├── .github/workflows/deploy.yml   # GitHub Pages CI/CD workflow
├── public/                        # Static assets, manifest & robots.txt
└── src/
    ├── Assets/                    # Profile & organization logos
    ├── components/
    │   ├── theme/                 # ThemeProvider & ModeToggle (dark/light/system)
    │   ├── ui/                    # Reusable Skeleton loader primitives
    │   └── *.js                   # Header, About, Experience, Projects, Skills, etc.
    ├── data/                      # Modular data configs (profile, projects, skills...)
    ├── lib/utils.js               # clsx + tailwind-merge class helper
    ├── App.js                     # Helmet SEO + lazy-loaded section orchestration
    └── index.js                   # App root with HelmetProvider & ThemeProvider
```

---

## 🛠️ Local Setup & Scripts

Built with **Create React App (`react-scripts 5.0.1`)**.

```bash
# 1. Clone the repository
git clone https://github.com/YugamNanda18/portfolio.git
cd portfolio

# 2. Install dependencies
npm install

# 3. Start local development server (http://localhost:3000)
npm start

# 4. Build optimized production bundle
npm run build
```

Other available scripts:
- `npm test` — Run tests via Jest & React Testing Library
- `npm run deploy` — Build and deploy to `gh-pages` branch

---

## 🧠 Engineering Notes & Roadmap

- **CI/CD Branch Alignment**: `.github/workflows/deploy.yml` currently triggers on `master` while the repository default branch is `main` — updating the trigger branch keeps GitHub Pages deployments in sync with Netlify.
- **Metadata Hygiene**: Update the canonical URL and JSON-LD description in `src/App.js` to point directly to `https://yugamnanda.netlify.app/` and clean up leftover template text.
- **Catalog Expansion**: Add newer flagship projects (`FraudGuard`, `Eventflow`, `Floww`, `QuizArena`, `StaffSync`) to `src/data/projects.js` and consider migrating CRA → Vite for faster builds.

---

<div align="center">

Built by **[Yugam Nanda](https://github.com/YugamNanda18)** • Live at [yugamnanda.netlify.app](https://yugamnanda.netlify.app/)

⭐ *If you like the design, feel free to star the repo!*

</div>
