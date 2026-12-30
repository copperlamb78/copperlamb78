<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:14b8a6,100:38bdf8&height=200&section=header&text=Antonio%20Gabriel&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Backend%20%C2%B7%20Automation%20%28RPA%29%20%C2%B7%20Creator%20of%20VitriMini&descAlignY=55&descSize=17" alt="Antonio Gabriel — Backend · Automation (RPA) · Creator of VitriMini" />

<p><sub><b>🇺🇸 English</b> · <a href="./README.pt-BR.md">🇧🇷 Ler em Português</a></sub></p>

Full-stack developer focused on backend engineering. I build the production tax & accounting automation platform at **Contas Contabilidade** and ship my own products — the latest is **[VitriMini](https://vitrimini.com.br)**.

[![VitriMini](https://img.shields.io/badge/VitriMini-vitrimini.com.br-e11d48?style=for-the-badge)](https://vitrimini.com.br)
[![Portfolio](https://img.shields.io/badge/Portfolio-antoniogabriel.vercel.app-14b8a6?style=for-the-badge&logo=vercel&logoColor=white)](https://antoniogabriel.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Antonio%20Gabriel-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://br.linkedin.com/in/antoniofalcaonascimento)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nascimentogabriel.2004@gmail.com)

</div>

---

<div align="center">
  <a href="https://vitrimini.com.br">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/vitrimini-logo-escuro.png" />
      <img src="./assets/vitrimini-logo.png" alt="VitriMini" height="56" />
    </picture>
  </a>

![In production](https://img.shields.io/badge/status-in%20production-16a34a?style=flat-square)

**Digital storefront and link-in-bio for made-to-order sellers.**<br/>
Customers pick a date and shift, pay the deposit via Pix, and the order arrives ready on WhatsApp — with zero commission per sale.

<a href="https://vitrimini.com.br"><img src="./assets/vitrimini-capa.png" alt="VitriMini — digital storefront and link-in-bio in minutes" width="85%" /></a>

</div>

- **For sellers:** catalog set up in minutes, date/shift scheduling, and a live order dashboard.
- **For buyers:** instant cart totals, deposit via Mercado Pago or Pix key, and a ready-to-send WhatsApp order summary.
- **Stack:** React 19, Vite, Tailwind v4 · Node.js, Express, Prisma, PostgreSQL · Mercado Pago.

<p align="center"><a href="https://vitrimini.com.br"><b>Visit VitriMini</b></a> · <a href="https://github.com/copperlamb78/vitrimini">View source</a></p>

---

## 🏭 Production Tax Automation Platform (RPA)

At **Contas Contabilidade**, I build and maintain the **NestJS** platform that orchestrates **20+ tax and accounting automations** — SPED, PGDAS, DCTFWeb, NF-e/NFS-e, compliance certificates, and electronic mailboxes. Each company becomes a message in **RabbitMQ**, and an internal operations dashboard shows what ran, what failed, and why.

<div align="center">

| ⚙️ Automations | 🔁 Cycles | 🏢 Companies processed | ✅ Success per company |
| :---: | :---: | :---: | :---: |
| **20+** | **141**, all completed | **70,000+** | **97%** |

<sub>Production dashboard, Jun 27 – Nov 27, 2026. Client-side registration issues (missing certificate, incomplete data) are excluded from the rate since they are not code failures.</sub>

</div>

**Featured case — electronic mailbox monitoring (DTE).** Weekly sweep across ~620 companies, running in production since March 2026:

<div align="center">

| | Before | Today |
| :--- | :---: | :---: |
| ⏱️ Time per batch | 50 to 80 h | **~4h30** |
| 🏢 Time per company | ~6 min | **~26 s** |
| 💰 AI cost per batch | — | **~R$ 0.35** |

</div>

> Roughly 60 hours returned to the team every week, for ~R$ 0.35 in AI cost. The turning point was replacing brittle OCR for CAPTCHAs with computer vision, making the entire run unattended.

- 📨 **Event-driven:** one message per company and callbacks instead of *polling* — one failing company never brings down the others.
- 🔭 **Nothing fails silently:** dashboard with live status, history, costs, and missed-schedule alerts. That is where the numbers above come from.
- 🧠 **AI where it matters:** Gemini for CAPTCHA solving and document reading, built as a reliable system component rather than hype.

---

## 📌 Other projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| 📅 **[SinalizeGO](https://github.com/copperlamb78/api-sinalizego)**<br/><sub>🚧 in development</sub> | Appointment booking with Pix deposits held in escrow and settled via automated split payouts on completion. | NestJS, Prisma, PostgreSQL, Asaas |
| 🎙️ **[AI Meeting Assistant](https://github.com/copperlamb78/backend_conversor)** | Transcribes meeting audio and returns a structured summary. HTTP backend + desktop app. | Express, Whisper, Gemini, Electron |
| 🏋️ **[AriseFit](https://github.com/copperlamb78/AriseFit)** | Gamified calisthenics workout app: daily missions, levels, ranks, and streak tracking. | React Native, Expo, TypeScript, Zustand |

<sub>🔒 Company automations live in private repositories.</sub>

---

## 🛠️ Stack

<div align="center">

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)

</div>

<details>
<summary><b>🧰 Everything I've used in real projects</b></summary>

<div align="center">

### 💻 Frontend
![React](https://img.shields.io/badge/React-111827?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-111827?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=for-the-badge&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/JavaScript-111827?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-111827?style=for-the-badge&logo=tailwind-css&logoColor=38B2AC)
![Chakra UI](https://img.shields.io/badge/Chakra_UI-111827?style=for-the-badge&logo=chakraui&logoColor=319795)
![Styled Components](https://img.shields.io/badge/Styled_Components-111827?style=for-the-badge&logo=styled-components&logoColor=DB7093)
![Vite](https://img.shields.io/badge/Vite-111827?style=for-the-badge&logo=vite&logoColor=646CFF)
![Electron](https://img.shields.io/badge/Electron-111827?style=for-the-badge&logo=electron&logoColor=47848F)
![React Native](https://img.shields.io/badge/React_Native-111827?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-111827?style=for-the-badge&logo=expo&logoColor=white)

### ⚙️ Backend & APIs
![Node.js](https://img.shields.io/badge/Node.js-111827?style=for-the-badge&logo=node.js&logoColor=339933)
![NestJS](https://img.shields.io/badge/NestJS-111827?style=for-the-badge&logo=nestjs&logoColor=E0234E)
![Express](https://img.shields.io/badge/Express-111827?style=for-the-badge&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-111827?style=for-the-badge&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-111827?style=for-the-badge&logo=fastapi&logoColor=009688)
![Prisma](https://img.shields.io/badge/Prisma-111827?style=for-the-badge&logo=prisma&logoColor=2D3748)
![Swagger](https://img.shields.io/badge/Swagger-111827?style=for-the-badge&logo=swagger&logoColor=85EA2D)
![JWT](https://img.shields.io/badge/JWT-111827?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-111827?style=for-the-badge&logo=pm2&logoColor=2B037A)

### 🗄️ Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111827?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![MongoDB](https://img.shields.io/badge/MongoDB-111827?style=for-the-badge&logo=mongodb&logoColor=47A248)
![Supabase](https://img.shields.io/badge/Supabase-111827?style=for-the-badge&logo=supabase&logoColor=3FCF8E)
![Redis](https://img.shields.io/badge/Redis-111827?style=for-the-badge&logo=redis&logoColor=DC382D)
![SQLite](https://img.shields.io/badge/SQLite-111827?style=for-the-badge&logo=sqlite&logoColor=003B57)
![DuckDB](https://img.shields.io/badge/DuckDB-111827?style=for-the-badge&logo=duckdb&logoColor=FFF000)

### 📨 Messaging, Infra & Observability
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-111827?style=for-the-badge&logo=rabbitmq&logoColor=FF6600)
![Sentry](https://img.shields.io/badge/Sentry-111827?style=for-the-badge&logo=sentry&logoColor=362D59)
![Firebase](https://img.shields.io/badge/Firebase-111827?style=for-the-badge&logo=firebase&logoColor=FFCA28)
![Vercel](https://img.shields.io/badge/Vercel-111827?style=for-the-badge&logo=vercel&logoColor=white)

### 🧠 Applied AI
![Google Gemini](https://img.shields.io/badge/Gemini-111827?style=for-the-badge&logo=googlegemini&logoColor=8E75B2)
![Whisper](https://img.shields.io/badge/Whisper-111827?style=for-the-badge&logo=openai&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-111827?style=for-the-badge&logo=opencv&logoColor=5C3EE8)
![Tesseract OCR](https://img.shields.io/badge/Tesseract_OCR-111827?style=for-the-badge)

### 🤖 Automation (RPA), Scraping & Tools
![Selenium](https://img.shields.io/badge/Selenium-111827?style=for-the-badge&logo=selenium&logoColor=43B02A)
![Playwright](https://img.shields.io/badge/Playwright-111827?style=for-the-badge&logo=playwright&logoColor=2EAD33)
![Puppeteer](https://img.shields.io/badge/Puppeteer-111827?style=for-the-badge&logo=puppeteer&logoColor=40B5A4)
![Git](https://img.shields.io/badge/Git-111827?style=for-the-badge&logo=git&logoColor=F05032)
![GitHub](https://img.shields.io/badge/GitHub-111827?style=for-the-badge&logo=github&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-111827?style=for-the-badge&logo=figma&logoColor=F24E1E)

</div>

</details>

---

## 📊 On GitHub

<div align="center">
  <img src="./github-metrics.svg" alt="GitHub Metrics" width="100%" />
</div>

---

<div align="center">

Open to remote opportunities and freelance work in **backend, full-stack, automation (RPA), and SaaS** — reach out on [LinkedIn](https://br.linkedin.com/in/antoniofalcaonascimento) or via [email](mailto:nascimentogabriel.2004@gmail.com).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/copperlamb78/copperlamb78/output/github-contribution-grid-snake-dark.svg?v=3" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/copperlamb78/copperlamb78/output/github-contribution-grid-snake.svg?v=3" />
  <img src="https://raw.githubusercontent.com/copperlamb78/copperlamb78/output/github-contribution-grid-snake-dark.svg?v=3" alt="Snake eating contribution graph" />
</picture>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,50:14b8a6,100:0f172a&height=120&section=footer" alt="" />

</div>
