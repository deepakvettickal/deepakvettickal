# Deepak Antony

Senior Data Engineer · London, UK · deepakvettickal@gmail.com · +44 782 557 6871 · https://linkedin.com/in/deepak1610 · https://github.com/deepakvettickal

Senior Data Engineer with **5+ years** across data engineering, cloud platforms, data modelling and architecture, and more recently production AI systems built on governed data. Comfortable with a fair bit of web development too. Drawn to work at the leading edge of data and AI, and to anything involving geographic data or maps. Off the clock, an avid audiophile and cartophile; latest hobby project: https://map-paper.pages.dev.

## Work Experience

### Amro Partners, London, UK · Oct 2025 - Present
*Senior Data Engineer*

- Promoted to **technical lead** for real estate intelligence platform tracking **6,800+ buildings / 1.25M+ beds** across 8 geographies (UK, DE, FR, NL, BE, ES, AT, IE), supporting **EUR 500M+** in investment decisions
- Built a **company-wide conversational AI platform** letting staff chat with market intelligence data, fully GCP-native on Cloud Run, Vertex AI, BigQuery and Google IAP for authenticated access
- Engineered **GDPR-compliant, governed data access for the LLM**, enforcing row/column security through GCP-native controls, with the company hierarchy modelled as Cloud Identity groups for role- and geography-based access control (RBAC)
- Set up **Knowledge Catalog (Dataplex)** across the entire BigQuery estate, with an automation that drafts, validates and maintains table and column documentation using Gemini, checked against the data and a known-facts eval; enabled **BigQuery Conversational Analytics, Data Agents and Knowledge Studio** company-wide
- Designed and built **disaster recovery for GCP and GitHub** in Terraform: daily repo backups and weekly BigQuery, Firestore, Cloud Storage and org-config exports into an isolated backup project outside the org, with automatic discovery of new projects, 90-day retention and failure alerting
- Optimised Apache Beam / Dataflow ETL pipeline: runtime cut from **17 min to under 7 min**, over **50% compute cost reduction**
- Ported **two production pipelines from GCP to Azure** (Dataflow + BigQuery to ADF + Azure SQL Database) for a co-investor delivering on their preferred stack: scheduled 15-minute parallel ingestion across 7+ building management systems, plus an automated control pipeline that switches off HVAC in unoccupied rooms to cut energy use
- Designed a process-driven, AI-based search → scrape → summarise → audit pipeline that continuously validates internal market data against live internet sources, surfacing a lightweight human review layer that steadily improves data quality
- Built **multi-agent LLM data pipelines** (CrewAI, LangChain, OpenAI, Gemini, Vertex AI) for structured property data extraction from unstructured sources
- Automated metadata enrichment across datasets to make data AI-consumable, and resolved upstream data-quality issues to improve answer accuracy and trust
- Architected the GCP-native data platform, all as code in Terraform: Compute Engine Stateful MIGs, Cloud Run Jobs/Functions, Cloud Scheduler, Firestore, BigQuery, Dataform, Artifact Registry, Secrets Manager, IAM, VPC; CI/CD with GitHub Actions and isolated dev/prod environments
- Led third-party data vendor relationships for rental data procurement across European markets

### Amro Partners, London, UK · Jan 2023 - Oct 2025
*Data Engineer*

- Migrated a fragmented Excel + BI data setup maintained across multiple colleagues into a **cloud-native architecture**: designed the data model, provisioned Firestore (NoSQL metadata on UK PBSA / BTR buildings) with automated Firestore-to-BigQuery sync, and ported BI-tool computations into governed BigQuery SQL workflows in Dataform
- Built and maintained **60+ scraper monorepo** (Playwright, Scrapy, Selenium, Crawl4ai) across 7 countries, **70M+ records / 2 TB** collected; a reusable Playwright template cut new-source onboarding from **3 weeks to 3 days**, deployed with one line of config, later handed over to a junior engineer
- Built an **entity resolution** pipeline matching newly discovered student housing schemes (Google Places API) to existing records using multilingual embeddings, LLM classification and geo-validation
- Designed BigQuery warehouse and Dataform / dbt transformation layer powering analyst dashboards in Looker and PowerBI
- Re-architected batch processing from Cloud Functions to Dataflow (Apache Beam) for scalability and cost efficiency
- Developed location intelligence pipeline with competitor scorecard algorithm to support investment decisions
- Integrated OpenAI API into rental data pipelines to estimate structured data from unstructured text descriptions

### INRIX, Birmingham, UK · Apr 2022 - Jan 2023
*Data Editor (Part-time)*

- Scraped real-time incident data from US Department of Transport (DOT) websites and Twitter API using Python
- Pinpointed incident locations, identified blocked lanes, and calculated severity scores from scraped datasets
- Reported road-blocking incidents across US and Canada to support real-time traffic routing

### IQVIA, Kochi, India · Aug 2020 - Aug 2021
*Software Developer (Analytics)*

- Designed and maintained ETL pipelines for clinical trial data processing at big-pharma clients
- Built analytical dashboards using Python, SQL, JavaScript, Tableau, Spotfire, and Google Charts
- Wrote and tuned complex T-SQL queries on SQL Server to extract and validate regulated clinical trials data



## Projects

### Caturankam · https://github.com/deepakvettickal/caturankam

- Super-lightweight native chess client for https://lichess.org, written in **Rust**. OAuth with PKCE, token held in the macOS Keychain and never written to disk; distributed as a signed Homebrew cask.

### Map Paper · https://github.com/deepakvettickal/map-paper · https://map-paper.pages.dev

- Open-source browser tool that turns any place on Earth into a print-ready poster or wallpaper, with **41 cartographic styles** defined purely as JSON data. GPU-rendered vector tiles (MapLibre GL, OpenFreeMap) with a single-pass WebGL shader for paper texture, grain and ink effects; exports A4/A3 at 300 DPI. TypeScript, React, Vite, deployed on Cloudflare Pages with a serverless function logging anonymous usage to Firestore.

### Shortbread · https://github.com/deepakvettickal/shortbread

- Custom firmware for the Xteink X4 ESP32-C3 e-paper device: a lean, e-reader-first build (EPUB 2/3, KOReader sync, Calibre wireless transfer) with WiFi/BLE tools and games. Added an on-device WordNet dictionary within a 380KB RAM budget. Written in **C/C++** on PlatformIO.

### F-91W New Tab · https://github.com/deepakvettickal/f91w-newtab · Chrome Web Store

- Chrome extension (Manifest V3) that replaces the new-tab page with an interactive Casio F-91W watch face: clock, stopwatch, and day + HH:MM:SS timer, with customisable neon backlight themes and locally-persisted settings. Published on the Chrome Web Store. Vanilla JavaScript, CSS, HTML.

### Idukki Reservoir Live Map · https://github.com/deepakvettickal

- Self-updating GitHub profile page: a scheduled GitHub Actions workflow pulls the Idukki reservoir's water level from Kerala SDMA's **daily dam report** and weather from Open-Meteo, then re-renders a map of the reservoir with Map Paper, coloured by official alert level.

## Education

### University of Birmingham, Birmingham, UK · 2021 - 2022
*MSc in Advanced Computer Science*

- Project: "Memories", a full-stack social timeline app (ReactJS, Firebase Firestore + Storage, Google/Email auth)

### Mar Athanasius College of Engineering, Kerala Technological University · 2016 - 2020
*BTech in Computer Science & Engineering*

- Project: Voice Segregation System, an RNN separating speakers from audio. **Awarded best project of the batch.**

## Skills
- **Cloud (GCP):** Compute Engine (Stateful MIGs), Cloud Run, Cloud Build, Cloud Scheduler, Cloud Storage, Firestore, BigQuery, Dataform, Dataplex Knowledge Catalog, Vertex AI, Identity-Aware Proxy (IAP), Cloud Identity, Pub/Sub, Artifact Registry, Secrets Manager, IAM, VPC, Terraform
- **Cloud (Azure):** Azure Data Factory (ADF), Azure Synapse Analytics, Azure SQL Database, SQL Server, Azure Blob Storage / ADLS Gen2, Azure Key Vault, Microsoft Fabric, Terraform (Azure + GCP)
- **Data Engineering:** Apache Beam, Apache Spark, ETL/ELT Pipelines, Data Modelling, dbt, Entity Resolution, Warehouse Optimisation, Disaster Recovery, Data Governance & GDPR, Cloud-to-Cloud & On-Prem to Cloud Data Migration, Web Scraping (Playwright, Scrapy, Selenium, Crawl4ai)
- **Databases:** BigQuery, Azure SQL Database, SQL Server, PostgreSQL, Firestore / Firebase
- **Languages:** Python (Expert), SQL / T-SQL (Advanced), JavaScript/TypeScript, Java, C/C++, Rust, HTML/CSS
- **AI Engineering:** RAG Architectures, Vector Databases, Agentic Workflows, Multi-Agent Orchestration, Claude Agent SDK, Claude Code, Google ADK (Gemini), LangChain, LlamaIndex, CrewAI, Conversational AI over Enterprise Data, OpenAI API, Vertex AI, Gemini Enterprise, Perplexity API
- **DevOps & Tools:** Docker, GitHub Actions (CI/CD), Terraform, Linux, Pytest, Pydantic, Jira
- **Visualisation:** PowerBI, Looker, Tableau, Spotfire, Google Charts
- **Frontend:** React, React-Three-Fiber (Three.js), Vite, MapLibre GL
