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
