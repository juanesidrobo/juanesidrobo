### Hi, I'm Juan Esteban Solarte 👋

**Backend & Cloud Software Engineer** based in Colombia. I build scalable APIs on **Google Cloud Platform (GCP)**, automate legacy enterprise workflows (**SAP / .NET**), and deploy applied **AI pipelines (OCR / LLMs)** for Fintech and logistics.

Focused on clean architecture, database performance, and turning messy operational processes into reliable production systems.

🌐 **Portfolio:** [juanesidrobo.com](https://juanesidrobo.com) · 💼 **LinkedIn:** [linkedin.com/in/juan-esteban-solarte-idrobo](https://www.linkedin.com/in/juan-esteban-solarte-idrobo) · 📫 **Email:** contact@juanesidrobo.com

---

### 🚀 Featured Projects

#### 1. [Validatufactura](https://validatufactura.site) — *Fintech SaaS & Applied AI (Private Repo · Live in Production)*
> Automated fiscal invoice validation platform (DIAN Colombia) supporting XML, PDF, ZIP, and image inputs in seconds.

- **Key Engineering:** Dockerized **FastAPI (Python 3.11)** core featuring an XXE-hardened XML UBL 2.1 parser, safe ZIP/PDF unpacking, **Azure Document Intelligence (OCR)** for scanned/image fallback, and an isolated **Chrome + Xvfb** verification worker against DIAN's public registry.
- **Security & Data:** Bearer UUID authentication, rate limiting, upload sanitization, and **PostgreSQL** for daily quotas and reconciliation audit history.

```mermaid
flowchart TD
    Client["Next.js Dashboard / REST Client"]

    subgraph Container ["Dockerized FastAPI Core (Python 3.11)"]
        GW["Security & Edge Layer<br/>Bearer UUID Auth · Rate Limit · Upload Sanitization"]
        Orch["Validation Orchestrator<br/>Reconciliation & Currency Normalization"]

        subgraph Pipeline ["Multi-Format Extraction Layer"]
            direction LR
            XML["XML UBL 2.1<br/>(XXE-Hardened)"]
            PDF["PDF & ZIP<br/>(Safe Unpacking)"]
            IMG["Image Extractor"]
        end

        Worker["Verification Worker<br/>Isolated Subprocess · Chrome + Xvfb"]
    end

    subgraph External ["Cloud & External Services"]
        direction LR
        OCR["Azure Document<br/>Intelligence (OCR)"]
        DIAN["DIAN Public Registry<br/>(CUFE Fiscal Check)"]
        DB[("PostgreSQL<br/>Users · Daily Quotas · Audit History")]
    end

    Client -->|"HTTPS Multipart / JSON"| GW
    GW -->|"Check Auth & Quota"| DB
    GW --> Orch
    Orch --> Pipeline
    IMG -->|"OCR API"| OCR
    PDF -.->|"Scanned Fallback"| OCR
    Orch -->|"Verify CUFE"| Worker
    Worker -->|"Automated Browser Check"| DIAN
    Orch -->|"Save Reconciliation & Latency"| DB
```

---

#### 2. E-@GRO Microservices Platform — *Corporación Agroinnova (Private Repo · Lead Backend)*
> Cloud-native backend architecture powering a B2B AgroTech Marketplace and Learning Platform (+1,000 projected MAUs).

- **Key Engineering:** Modular **Node.js** microservices deployed on **GCP Cloud Run** (Users, Marketplace, Learning, News, Audit) protected by **Firebase Auth (JWT)** and custom **RBAC** middleware.
- **Performance & Storage:** Built **40+ optimized RESTful endpoints** achieving **<300ms average response times** via indexed **Cloud SQL (PostgreSQL)** queries, backed by **Cloud Storage** buckets and transactional email alerts.

```mermaid
flowchart TD
    Client["Web / Mobile Client"]
    Auth["Firebase Auth<br/>(Identity & JWT)"]
    Email["Email Service<br/>(Transactional Notifications)"]

    Client -->|"1. Sign In"| Auth
    Client -->|"2. HTTPS + JWT"| CloudRun

    subgraph GCP ["Google Cloud Platform (GCP)"]
        subgraph CloudRun ["Cloud Run · Node.js Microservices (RBAC Middleware)"]
            direction LR
            S1["Users"]
            S2["Marketplace"]
            S3["Learning"]
            S4["News"]
            S5["Audit"]
        end

        subgraph Data ["Data & Media Layer"]
            direction LR
            SQL[("Cloud SQL<br/>PostgreSQL")]
            Bucket[("Cloud Storage<br/>Media Buckets")]
        end
    end

    CloudRun -->|"Optimized Queries (<300ms)"| SQL
    CloudRun -->|"Static & Media Assets"| Bucket
    S1 -.->|"Verification & Alerts"| Email
    S2 -.->|"Order Notifications"| Email
```

---

#### 3. [pii-redactor](https://github.com/juanesidrobo/pii-redactor) — *n8n Community Node (Open Source)*
> An **n8n community node** that masks supported structured personally identifiable information (PII) before text is sent to an LLM, then restores the original values in the LLM response.

- **Use Case:** Enables privacy-first AI automation workflows, preventing sensitive user/enterprise data from leaking to external LLM providers while preserving full contextual utility in the final output.
- **Repository:** [`github.com/juanesidrobo/pii-redactor`](https://github.com/juanesidrobo/pii-redactor)

---

### 🛠️ Core Tech Stack

- **Backend & Cloud:** `Node.js (Express)` · `Python (FastAPI)` · `.NET (C#)` · `GCP (Cloud Run, Cloud SQL, Storage)` · `Docker` · `Microsoft Azure`
- **Databases & Data:** `PostgreSQL` · `SQL Server` · `Supabase` · `Sequelize` · `XML / ETL`
- **AI, Automation & Security:** `Azure Document Intelligence (OCR)` · `LLM Privacy & Pipelines` · `n8n` · `Firebase Auth (RBAC)` · `SAP (SOAP)`
- **Frontend & Tooling:** `Next.js` · `React` · `Git / GitHub` · `Swagger / OpenAPI`
```
