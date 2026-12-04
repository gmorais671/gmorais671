<h1 align="center">Gabriel Morais Marcondes</h1>

<h3 align="center">
Product Engineer • Senior Full-Stack & Mobile Engineer • Cloud & AI Systems Architect
</h3>

<p align="center">
End-to-end product engineering — from relational data modeling and mobile architecture to FinOps-driven cloud operations in production.
</p>

<p align="center">
  <a href="https://www.gabrielmoraisdev.com.br/en">
    <img src="https://img.shields.io/badge/Portfolio-gabrielmoraisdev.com.br-2563EB?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://gmarcondes.tech">
    <img src="https://img.shields.io/badge/Consulting-gmarcondes.tech-111726?style=flat-square&logo=globe&logoColor=60A5FA" alt="Consulting" />
  </a>
  <a href="https://www.linkedin.com/in/gabriel-morais-marcondes">
    <img src="https://img.shields.io/badge/LinkedIn-gabriel--morais--marcondes-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:gmorais671@gmail.com">
    <img src="https://img.shields.io/badge/Email-gmorais671%40gmail.com-111726?style=flat-square&logo=gmail&logoColor=F8FAFC" alt="Email" />
  </a>
</p>

---

## About Me

Control & Automation Engineer (**UNIFEI**) with **6+ years of experience** building, modernizing, and scaling digital products end-to-end — from product discovery and database modeling to automated CI/CD, observability, and production operations.

I combine high-performance mobile engineering (**Flutter / Dart**), resilient backends (**Python / FastAPI**, **C# / .NET**, **PHP**), modern web frontends (**Next.js / React**, **TypeScript**, **Vue / Nuxt**), and FinOps-oriented cloud security (**AWS Serverless**, **Supabase RLS**, **Docker / Nginx**).

Currently focused on **Product Engineer**, **Founding Engineer**, and **Senior Full-Stack / Mobile Engineer** roles (Brazil & international remote teams), alongside strategic product builds via **G. Morais Marcondes Soluções em TI** (`gmarcondes.tech`).

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=flutter,dart,python,fastapi,cs,dotnet,php,nextjs,react,ts,postgres,supabase,firebase,aws,docker,nginx,kotlin,githubactions&perline=9&theme=dark" alt="Tech Stack" />
</p>

- **Architecture & Backend:** Python 3.12 (FastAPI, SQLAlchemy 2.0, Alembic), C# / ASP.NET Core, PHP MVC, Feature-First Clean Architecture (CI AST guards), Multi-Tenancy (RLS & Composite FKs), WebSockets, JWT ES256/JWKS, RBAC
- **Mobile & Web:** Flutter / Dart (Riverpod 3, BLoC, Provider, MobX, GoRouter, Dio), Offline-First SQLite, Kotlin Method Channels / ZXing, Next.js 15, React 19, TypeScript, Tailwind CSS, Angular, Vue.js / Nuxt.js
- **Cloud, Data & Observability:** PostgreSQL 16 (Triggers & `BIGINT` ledgers), Supabase, MySQL, AWS SAM (Lambda Web Adapter, API Gateway HTTP v2, SQS + DLQ, ECR, CloudWatch, Budgets), Docker, Nginx, Cloudflare Pages, Vercel, GlitchTip, Crashlytics
- **AI & Payments:** Google Gemini (AI copilot, voice transcription, live summaries), Meta WhatsApp Cloud API (HMAC & `wamid`), Asaas v3 / Asaas Connect (Zero-PCI, Fernet, PIX Automático), n8n

---

## Featured Projects

### [BarberSpace — Multi-Tenant B2B Barbershop SaaS](https://www.gabrielmoraisdev.com.br/en/projects/barbershop-platform) · [barberspace.com.br](https://barberspace.com.br)
End-to-end platform with **6 monorepo subprojects** (Android/Web ERP in Google Play Closed Testing `v1.0.3+5`, customer mobile app, slug-based public booking SPA, and branded landings) and a live pilot at **Barbearia Camisa 10**.
- Python 3.12 + FastAPI + PostgreSQL 16 (**28 Alembic migrations**, **500+ automated tests** including a real PostgreSQL 16 suite)
- Multi-tenant defense-in-depth with composite FKs `(tenant_id, id)`, integer centavos (`BIGINT`), immutable ledger guard triggers, and client `operation_id` idempotency
- Zero-PCI payments via **Asaas Connect** (0% split subaccounts, Fernet encryption at rest, PIX, fail-closed webhooks) and Zero-PII observability (Crashlytics + GlitchTip)

### [Multi-Tenant WhatsApp Cloud, CRM & AI Platform (AWS Serverless)](https://www.gabrielmoraisdev.com.br/en/projects/whatsapp-crm-ai)
B2B multi-agent SaaS combining **Meta WhatsApp Cloud API**, real-time **Kanban CRM**, **Google Gemini** AI receptionist (voice transcription + live summaries), and **Asaas** recurring billing (Card & Pix Automático).
- IaC via **AWS SAM** engineered for FinOps (**$0–2/month** MVP cost, no NAT Gateway / ALB): API Gateway HTTP v2 + Lambda Web Adapter 1.1.0 + SQS/DLQ (`ReportBatchItemFailures`), validated at **~440 ms** end-to-end
- Feature-First Clean Architecture enforced by **CI Python AST boundary tests** blocking SDK imports inside `domain/`
- Supabase PostgreSQL with operation-split **RLS (`USING` + `WITH CHECK`)** and asymmetric **ES256 JWT** verification via JWKS

### [Olá Cliente — Telecom Mobile Flagship (Sinapse Informática)](https://www.gabrielmoraisdev.com.br/en/projects/ola-cliente)
Led the conception, architecture, store release, and **2 years and 10 months** of production evolution of the company's first full **Flutter** product.
- Real-time technician tracking with Google Maps polylines, live **WebSockets** chat, digital billing, and direct alignment with Product Owners
- Cross-stack maintenance across enterprise **C# / ASP.NET** APIs and native Android (**Kotlin**) modules

---

## Other Production Deliveries

- **[Sanorte — Sabesp Digitization & RBAC](https://www.gabrielmoraisdev.com.br/en/projects/sanorte):** Cross-platform Flutter & PHP app eliminating **1,000+ monthly paper forms** (3-week MVP), 14-year monolith refactoring to MVC, drag-and-drop RBAC engine, and PontoMais API integration.
- **[Native Bluetooth Thermal Printing Package](https://www.gabrielmoraisdev.com.br/en/projects/thermal-printing):** Decoupled Flutter package bridging native Android (**Kotlin**) via Method Channels and **ZXing** for high-density optical barcodes & receipts.
- **[Offline-First Field Research (URBSocial)](https://www.gabrielmoraisdev.com.br/en/projects/field-research):** Resilient Flutter + SQLite + GPS + on-device Excel/CSV sync shipped in 7 days for intermittent connectivity.
- **[VM Tabacos Commercial ERP](https://www.gabrielmoraisdev.com.br/en/projects/vm-tabacos):** Flutter + Firebase Functions/Firestore ERP actively used in production for **2+ years**.
- **Live Next.js Web Products:** [ACTeam](https://ac-team-dusky.vercel.app/) (Zod-validated lead routing) · [Dra. Victoria Feroldi](https://dravictoriaferoldi.com/) (healthcare SEO).

---

## GitHub Activity

![Snake animation](https://github.com/gmorais671/gmorais671/blob/output/github-contribution-grid-snake.svg)

---

## What I'm Looking For

- Product Engineering & Founding Engineer roles
- Senior Full-Stack & Mobile Engineering (Flutter · Python/FastAPI · .NET · Next.js)
- FinOps Cloud Architecture (AWS Serverless) & AI-Powered Systems
- Remote teams (Brazil & International)

---

## Let's Connect

<p align="center">
  <a href="https://www.gabrielmoraisdev.com.br/en">Portfolio (EN)</a>
  •
  <a href="https://www.gabrielmoraisdev.com.br/pt">Portfolio (PT)</a>
  •
  <a href="https://www.linkedin.com/in/gabriel-morais-marcondes">LinkedIn</a>
  •
  <a href="https://gmarcondes.tech">gmarcondes.tech</a>
  •
  <a href="https://github.com/gmorais671">GitHub</a>
</p>
