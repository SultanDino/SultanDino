<div align="center">

# Building Fast, Production-Grade Web Systems.

### Dino Abdurahmanovic · Vue · Nuxt · TypeScript · Laravel · Node.js

**Senior Full-Stack Web Developer with 10+ years shipping SaaS platforms, distributed APIs, Cloudflare Edge infrastructure, and GPU-accelerated browser tools.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dino%20Abdurahmanovic-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sultan-dino/)
[![Email](https://img.shields.io/badge/Email-dino%40goodcode.agency-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dino@goodcode.agency)
[![Location](https://img.shields.io/badge/Based%20in-Vara%C5%BEdin%2C%20Croatia%20(CET)-181717?style=for-the-badge&logo=googlemaps&logoColor=white)]()
[![Status](https://img.shields.io/badge/Open%20to-Senior%20Full--Stack%20Roles-16A34A?style=for-the-badge)]()

</div>

---

## About Me

I'm a **Senior Full-Stack Web Developer** with **10+ years of production experience** and **4,800+ GitHub contributions across 80+ repositories** (predominantly private commercial platforms). I take products from architecture to production — spanning modern **Vue 3 / Nuxt 3** frontends, **Laravel** and **TypeScript / Hono** backends, **Supabase / PostgreSQL** data layers, **Cloudflare Workers** edge infrastructure, and specialized **WebGL / GLSL / WebAssembly** browser graphics pipelines.

- **Core strengths:** End-to-end full-stack ownership, legacy-to-modern migrations, Core Web Vitals / Lighthouse performance optimization, API orchestration, and complex frontend engineering.
- **Looking for:** **Senior Full-Stack Web Developer** roles — **Full-Time Remote (EU) or B2B Contract** — where I can architect scalable products, ship high-craft UX, and work with strong engineering teams.
- **Note on visibility:** Most of my commercial engineering work lives in private client and product repositories — below is an overview of the production systems I've architected and maintained.

---

## Production Experience & Flagship Systems

### 1. Enterprise Vehicle Rental Platform — *[Autovermietung ADAC](https://autovermietung.adac.de) (BPCS Consulting Services)* `Oct 2024 – Jan 2026`
*Full-Stack Developer (Full-Time) · Nuxt, React, Contentful, Ibexa, AWS*

- **High-Traffic DACH Enterprise Platform:** Developed and maintained the **Autovermietung ADAC** vehicle rental web application serving millions of users across the German, Swiss, Austrian, and Slovenian markets.
- **Cross-Functional Enterprise Delivery:** Translated complex multi-market business processes and CMS/booking workflows into reliable, production-ready software within a cross-functional team of developers and Product Owners.

---

### 2. Multi-Service Content, Community & Edge Platform — *[Digitale Neuordnung (DNO)](https://digitaleneuordnung.de)* `2023 – Present`
*Full-Stack & Edge Architecture · TypeScript, Hono 4, Nuxt 3, Vue 3, Supabase, Directus, Ghost CMS, Cloudflare Workers*

- **Central Orchestration API (`dno-api`):** Engineered a TypeScript **Hono 4** (Node.js 22+) API server handling bidirectional content, tag, and event synchronization across **Directus, Supabase (PostgreSQL / PLpgSQL), Ghost CMS, Discourse, and Algolia** — alongside SSO/community gateways, GDPR-compliant account lifecycles, **Stripe Checkout**, rate limiting, Zod validation, and transactional email delivery.
- **Cloudflare Workers Edge Layer (`dno-cloudflare-edge`):** Built a **Cloudflare Worker** using `HTMLRewriter`, `@resvg/resvg-wasm`, and Cloudflare image optimization for server-side OpenGraph, Schema.org structured data, and dynamic content injection, backed by automated **Vitest** suites and PostHog error tracking with source maps.
- **Modern Web & CMS Frontends (`dno-ghost-theme`, `dno-main`):** Built a **Nuxt 3 + Vue 3 + TypeScript + Pinia + Supabase** application targeting near-100% Google Lighthouse compliance, plus a custom **Ghost CMS** theme integrating **Vite, Vue 3, Nuxt UI, Tailwind CSS 4, Alpine.js, and Algolia InstantSearch**.
- **Developer Experience & Automation:** Designed multi-repository workspace tooling, GitHub Actions CI/CD pipelines, automated Ghost routing deployments, and AI-assisted development workflows.

---

### 3. Cloud & Browser AI Color Grading Platform — *[fylm.ai](https://fylm.ai) / [Lutify.me](https://lutify.me)* `2018 – Present`
*Senior Full-Stack & WebGL Engineer · Vue.js, Three.js, GLSL, WebAssembly, Laravel (PHP 8.3), Redis, AWS S3, Adobe CEP*

- **GPU-Accelerated Browser Color Engine:** Built and maintained real-time browser color grading and LUT preview applications using **Vue.js, Three.js, custom GLSL shaders, half-float WebGL rendering pipelines, TensorFlow.js / scikit.js**, and **WebAssembly (Emscripten / LibRaw / ACES EXR)** for in-browser RAW decoding and color transforms.
- **Production Laravel Backend (`colord-api`):** Maintained and evolved the **Laravel (PHP 8.3 / Laravel 13)** API powering accounts, subscriptions (**FastSpring** webhooks), cloud asset pipelines (**AWS S3**), background job queues (**Laravel Horizon + Redis**), real-time collaboration (**Ably / Pusher**), JWT + 2FA authentication, Docker dev stacks, and PHPUnit testing.
- **Adobe Premiere Pro Desktop Integration (`PP-CEP`):** Built and maintained a signed **Adobe Premiere Pro CEP Extension** (Vue + ExtendScript + Ably) synchronizing color grades, frame exports, and cloud assets directly inside editors' desktop NLE workflows.
- **Server-Side Rendering Service:** Prototyped headless **Nitro (UnJS) + Three.js + `gl` + Sharp** image-processing pipelines.

---

### 4. Multi-Portal Video & Creator Marketplace Platform `2019 – 2024`
*Lead Full-Stack Modernization · Laravel 10, Nuxt 3, Vue 3, TypeScript, Pinia, Tailwind CSS, Quasar, Cloudflare Stream*

- **Monolith-to-Modern Migration:** Architected the transition from a legacy PHP platform into a decoupled **Laravel 10 + Sanctum + AWS S3 + Cloudflare Stream** REST API serving **three dedicated Nuxt 3 + TypeScript + Pinia + Tailwind CSS + Quasar** web applications (Customer, Creator, and Admin portals).
- **Video Pipeline & Open-Source Contributions:** Integrated **Cloudflare Stream** for signed video playback, clipping, metadata management, and webhook ingestion — contributing **6 pull requests** back to `laravel-cloudflare-stream`.

---

### 5. Agency & Client Web Platforms — *[Good Code](https://goodcode.agency) (`@goodcodehr`)* `Jul 2016 – Present`
*Founder & Principal Full-Stack Architect · Nuxt, Vue, Laravel, WordPress, Tailwind CSS, Cloudflare*

- **Dynamic Media & Publishing Portals:** Built SSR **Nuxt + Vue + Tailwind CSS** news/media platforms (e.g., [GRHeute](https://grheute.ch)) with dynamic layout builders, SSR caching, and editorial workflows.
- **Custom Web Apps & Real-Time Dashboards:** Delivered full-stack **Laravel + Vue** applications featuring real-time updates (**Pusher / Laravel Echo**), OAuth (**Socialite**), data visualization (**Chart.js**), custom **WordPress** themes/integrations, and edge-deployed **NuxtHub / Cloudflare** sites.

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Frontend** | `Vue 2 & 3` · `Nuxt 2 & 3` · `TypeScript` · `React` · `JavaScript (ES2024+)` · `Pinia` · `Vuex` · `Tailwind CSS` · `Nuxt UI` · `Vuetify` · `Quasar` · `Vite` · `SCSS` · `Alpine.js` |
| **Backend & APIs** | `Laravel (PHP 8.3)` · `Node.js (22+)` · `Hono` · `Nitro (UnJS)` · `REST APIs` · `Zod` · `Laravel Sanctum` · `Laravel Horizon` · `JWT / 2FA` · `Stripe` · `FastSpring` |
| **Data, CMS & Realtime** | `PostgreSQL` · `Supabase (PLpgSQL)` · `MySQL` · `Redis` · `Directus` · `Ghost CMS` · `Contentful` · `Ibexa` · `WordPress` · `Algolia` · `Ably` · `Pusher / Laravel Echo` |
| **Cloud, Edge & DevOps** | `Cloudflare Workers (HTMLRewriter, Stream)` · `AWS (S3)` · `Docker & Docker Compose` · `GitHub Actions` · `Coolify` · `PostHog` · `Linux` |
| **Graphics, Media & Desktop** | `Three.js` · `WebGL` · `GLSL Shaders` · `WebAssembly (Emscripten / LibRaw / ACES)` · `TensorFlow.js` · `Adobe Premiere Pro CEP` |
| **Quality & Performance** | `Vitest` · `PHPUnit` · `ESLint` · `Prettier` · `Google Lighthouse / Core Web Vitals` |

---

## Open-Source & Ecosystem Contributions

- **[`laravel-cloudflare-stream`](https://github.com/SultanDino/laravel-cloudflare-stream):** Contributed 6 PRs adding signed playback URLs, video clipping, webhook subscription fixes, metadata updates, and filtered video listing.
- **Upstream Diagnostics & Bug Reports:** Active contributor of reproducible bug reports and technical diagnostics across **`nuxt/ui`**, **`three.js`** (`EXRLoader` `rational` & `v3f` data types), **`Adobe-CEP`**, **`XMPwebconverter`** (WASM), and **`FriendlyCaptcha`**.

---

## How I Work

- **Product-minded engineering:** I care as much about load speed, UX polish, and business conversion goals as I do about clean architecture.
- **Full-stack ownership:** Comfortable taking a feature from database schema & edge caching through API design, frontend state management, CI/CD, and production observability.
- **Pragmatic modernization:** Experienced at evolving long-lived production codebases safely without halting delivery.
- **AI-assisted engineering & DX:** I design multi-repository workspaces, reusable agent rules/skills, and MCP tool integrations to accelerate delivery while maintaining strict architecture and review standards.

---

<div align="center">

### Let's Connect

Open to **Full-Time Remote (EU)** or **B2B Contract** — **Senior Full-Stack Web Developer** roles (Vue/Nuxt, TypeScript/Node.js, Laravel, Cloudflare/Supabase).

[![LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sultan-dino/)
[![Email](https://img.shields.io/badge/Send%20an%20Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dino@goodcode.agency)

</div>
