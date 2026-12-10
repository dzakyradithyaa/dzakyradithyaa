# Dzaky Radithya Abimanyu

**Product Engineer · Full-Stack & AI Systems Engineer**  
Architecting production web platforms, applied AI optimization engines, geospatial data pipelines, and real-time IoT telemetry systems.

[![Portfolio](https://img.shields.io/badge/Portfolio-dzakyradithyaa.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white)](https://dzakyradithyaa.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-dzakyradithyaa-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dzakyradithyaa)
[![Resume / CV](https://img.shields.io/badge/Resume-View_CV-0F766E?style=flat-square&logo=readthedocs&logoColor=white)](https://dzakyradithyaa.vercel.app)
[![Email](https://img.shields.io/badge/Email-radithyadzaky040505%40gmail.com-374151?style=flat-square&logo=gmail&logoColor=white)](mailto:radithyadzaky040505@gmail.com)

---

### Recruiter & Hiring Snapshot

| Focus Area | Details |
| :--- | :--- |
| **Target Roles** | Product Engineer · Full-Stack Software Engineer · AI Systems Engineer |
| **Core Domains** | Applied AI & Optimization · Geospatial SaaS · MedTech & Edge IoT · Web Platforms |
| **Experience** | 3+ years building and shipping end-to-end production digital products |
| **Location & Timezone** | Yogyakarta, Indonesia (`UTC+7`) — Open to Remote, Hybrid, or Relocation |
| **Availability** | Open to full-time roles, engineering fellowships, and high-impact product teams |

---

### Overview

I design and ship end-to-end software systems that bridge **full-stack web engineering**, **applied AI/mathematical optimization**, and **connected hardware (IoT/MedTech)**. With hands-on delivery across precision agriculture, healthcare devices, geospatial SaaS, and digital public infrastructure, I focus on turning ambiguous product requirements into reliable, measurable production software.

### Engineering Principles

- **Pragmatic AI + Deterministic Math:** Use LLMs where semantic reasoning adds leverage, and pair them with mathematical optimization (e.g., linear programming) when hard constraints and accuracy matter.
- **Complete Vertical Slices:** Own the full lifecycle—from database schema design, API contracts, and cloud storage to responsive UI, SEO, and payment webhooks.
- **Performance & Accessibility by Default:** Treat Core Web Vitals, lighthouse audits (`98–100`), and clean UX flows as baseline engineering standards rather than post-launch polish.
- **Hardware-to-Cloud Observability:** Design resilient telemetry ingestion pipelines (`ESP32` / `MQTT`) with real-time visualization and automated threshold alerting.

---

### Featured Architecture: Geospatial Data-as-a-Service

A high-level view of the full-stack geospatial SaaS architecture engineered at **AMX UAV Technologies** for serving processed agricultural orthomosaic, NDVI, and NPK datasets with tiered subscription gating:

```mermaid
flowchart LR
    subgraph DataPipeline["1. Geospatial & Object Storage"]
        GIS["GIS Studio<br/>(Orthomosaic / NDVI / NPK TIFF)"] --> R2[("Cloudflare R2<br/>Object Storage")]
        GIS --> Tiles["PMTiles Generator<br/>(Vector & Raster Tiles)"]
    end

    subgraph CoreBackend["2. Backend & Spatial Data (Railway)"]
        API["Backend API & Auth<br/>(RBAC & Subscription Gating)"]
        DB[("PostgreSQL + PostGIS<br/>Plot Metadata & Coordinates")]
        Pay["Midtrans Payment<br/>& Webhook Handler"]
        API <--> DB
        Pay --> API
    end

    subgraph ClientApp["3. Frontend Delivery (Vercel)"]
        Web["Next.js + TypeScript<br/>Interactive Map & Dashboard"]
    end

    Tiles --> Web
    R2 --> API
    API <--> Web
```

---

### Selected Engineering Work & Deep Dives

| Project | Domain & Stack | Key Outcome |
| :--- | :--- | :--- |
| **UAV Agricultural Data-as-a-Service** | `Next.js` `PostGIS` `PMTiles` `Cloudflare R2` `Midtrans` | Deployed production geospatial visualization and subscription monetization on `Vercel` & `Railway`. |
| **AI Nutrition Optimization Engine** | `Python` `AI Reasoning` `Linear Programming` | Built a constraint-based meal planning engine for national-scale institutional nutrition programs. |
| **StrokeFlux MedTech Platform** | `Systems Architecture` `MedTech Software` | Defined core software architecture and digital clinical assessment workflows (`Arkadhyra Biomedics`). |
| **Pagergunung Digital Public Platform** | `Next.js` `TypeScript` `AI Services` | Delivered an AI-assisted village service portal achieving **100 SEO** and **98 Performance** on Lighthouse. |
| **Smart Village Environmental Monitor** | `ESP32` `MQTT` `FastAPI` `React` `Next.js` | Built a real-time microclimate & soil telemetry dashboard with automated threshold alerts. |
| **Blended Learning & IoT LMS** | `Next.js` `Node.js` `PostgreSQL` `FastAPI` | Engineered a custom LMS and trained **32 students** in full-stack and Python IoT development. |
| **Colorimeter Research Platform** | `React` `RGB Sensor` `Blender CAD` | Created a lab sensor visualization web app paired with a custom 3D-printed hardware enclosure. |
| **NFT Staking dApp Recovery** | `Solidity` `Web3` | Audited and restored broken wallet connections and smart contract state synchronization. |

<details>
<summary><strong>Click to inspect technical architecture & trade-offs for flagship projects</strong></summary>
<br/>

- **UAV Geospatial DaaS (AMX UAV Technologies)**
  - **Challenge:** Rendering heavy multi-layer agricultural TIFF outputs (orthomosaic, NDVI, NPK) on the browser without degrading client performance, while enforcing subscription-based data access.
  - **Architecture:** Offloaded raw raster assets to `Cloudflare R2`, served tiled map layers via `PMTiles` aligned with `PostgreSQL/PostGIS` plot coordinates, and integrated `Midtrans` webhooks to automate role-based access control (RBAC).
- **AI Nutrition Optimization Engine (National Nutrition Program Initiative)**
  - **Challenge:** Pure LLM outputs struggle with strict nutritional macro/micro limits and per-meal budget ceilings at scale.
  - **Architecture:** Combined AI reasoning for culinary coherence with deterministic `Python` linear programming solvers to guarantee mathematically valid, cost-optimized meal plans.
- **Smart Village Environmental Monitor (G-Connect Project)**
  - **Challenge:** Unstable rural connectivity requiring lightweight telemetry transmission from field sensors to actionable farmer dashboards.
  - **Architecture:** Used `MQTT` over `ESP32` nodes for low-overhead packet delivery into a `FastAPI` ingestion service, streaming real-time metrics and threshold alerts to a `Next.js` frontend.

</details>

> Full case studies and live deployments are available at **[dzakyradithyaa.vercel.app](https://dzakyradithyaa.vercel.app)**.

---

### Engineering Experience

- **Sep 2026 – Present · Systems & Product Engineer — Arkadhyra Biomedics**  
  Architecting digital software platforms and hardware-software workflows for medical technology initiatives, including the *StrokeFlux* stroke assessment system.
- **Aug 2023 – Present · Full-Stack & Product Engineer — Jakdit Studio**  
  Delivering end-to-end web applications, AI integrations, and UI/UX design systems from technical discovery to production deployment for startups and organizations.
- **Jun 2026 – Aug 2026 · Product & Full-Stack Engineer — KKN-PPM UGM (Pagergunung)**  
  Engineered AI-integrated public service web infrastructure (`100 SEO` / `98 Performance`) and digital product ecosystems for local MSMEs.
- **Feb 2026 – Jul 2026 · Full-Stack & Geospatial Software Engineer — AMX UAV Technologies**  
  Developed geospatial TIFF/PMTiles rendering layers, PostgreSQL/PostGIS schemas, Cloudflare R2 storage pipelines, and Midtrans subscription workflows.
- **Sep 2025 – Dec 2025 · AI & Optimization Engineer — National Nutrition Program Initiative**  
  Architected an AI reasoning and linear programming engine to automate nutritionally balanced meal generation.
- **Jul 2025 – Nov 2025 · Full-Stack & IoT Software Engineer — Smart Village & PkM Bootcamp**  
  Built real-time ESP32/MQTT environmental dashboards (`FastAPI`, `Next.js`) and a custom `Node.js`/`PostgreSQL` e-learning platform.
- **Jan 2025 – Feb 2026 · Full-Stack Systems Engineer — Elins Research Club UGM**  
  Established development workflows, code review standards, and full-stack architecture across multidisciplinary AI, IoT, and web projects.
- **Aug 2024 – Mar 2025 · Frontend & Hardware Prototyping Engineer — Colorimeter Research**  
  Built a `React` RGB sensor analytics dashboard and engineered 3D-printed hardware enclosures in `Blender`.
- **Jul 2025 · Web3 & Smart Contract Engineer — Dredsoft Labs**  
  Debugged Web3 wallet integrations and validated smart contract staking transactions.

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Frontend & Geospatial** | ![React](https://img.shields.io/badge/React-1F2937?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-1F2937?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-1F2937?style=flat-square&logo=typescript&logoColor=3178C6) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1F2937?style=flat-square&logo=tailwind-css&logoColor=38B2AC) ![PMTiles](https://img.shields.io/badge/PMTiles_%2F_GIS-1F2937?style=flat-square&logo=mapbox&logoColor=38BDF8) |
| **Backend, AI & Optimization** | ![Python](https://img.shields.io/badge/Python-1F2937?style=flat-square&logo=python&logoColor=3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-1F2937?style=flat-square&logo=fastapi&logoColor=009688) ![Node.js](https://img.shields.io/badge/Node.js-1F2937?style=flat-square&logo=nodedotjs&logoColor=339933) ![AI Reasoning](https://img.shields.io/badge/LLM_&_Optimization-1F2937?style=flat-square&logo=openai&logoColor=10A37F) |
| **Database & Cloud Infra** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_%2F_PostGIS-1F2937?style=flat-square&logo=postgresql&logoColor=4169E1) ![Cloudflare R2](https://img.shields.io/badge/Cloudflare_R2-1F2937?style=flat-square&logo=cloudflare&logoColor=F38020) ![Azure](https://img.shields.io/badge/Azure-1F2937?style=flat-square&logo=microsoftazure&logoColor=0089D6) ![AWS](https://img.shields.io/badge/AWS-1F2937?style=flat-square&logo=amazonwebservices&logoColor=FF9900) ![Vercel](https://img.shields.io/badge/Vercel_%2F_Railway-1F2937?style=flat-square&logo=vercel&logoColor=white) |
| **Embedded, IoT & Web3** | ![ESP32](https://img.shields.io/badge/ESP32-1F2937?style=flat-square&logo=espressif&logoColor=E7352C) ![MQTT](https://img.shields.io/badge/MQTT-1F2937?style=flat-square&logo=mqtt&logoColor=A855F7) ![Solidity](https://img.shields.io/badge/Solidity_%2F_Web3-1F2937?style=flat-square&logo=solidity&logoColor=white) |
| **Product Design & 3D CAD** | ![Figma](https://img.shields.io/badge/Figma-1F2937?style=flat-square&logo=figma&logoColor=F24E1E) ![Blender](https://img.shields.io/badge/Blender-1F2937?style=flat-square&logo=blender&logoColor=F5792A) ![Illustrator](https://img.shields.io/badge/Illustrator-1F2937?style=flat-square&logo=adobeillustrator&logoColor=FF9A00) |

---

### Education, Certifications & Recognition

- **Education:** B.Sc. in Electronics and Instrumentation — **Universitas Gadjah Mada (UGM)** *(2023 – Present)*
- **Certifications:**
  - *Building Generative AI Applications with Microsoft Azure* — Microsoft
  - *No-code Machine Learning and Generative AI on AWS* — Amazon Web Services
  - *Code Generation and Optimization Using IBM Granite* — IBM × Hacktiv8
  - *Google Gemini Certified Students* — Google
  - *The Field Guide to Human-Centered Design* — IDEO.org
- **Recognition:**
  - Featured in *Kedaulatan Rakyat* Newspaper — Digital Literacy & IoT Training Program
  - Selected Participant — IBM × Hacktiv8 Student Developer Initiative
  - Best Staff of the Month

---

### GitHub Activity

![Contribution Graph](https://raw.githubusercontent.com/dzakyradithyaa/dzakyradithyaa/output/github-contribution-grid-snake-dark.svg)
