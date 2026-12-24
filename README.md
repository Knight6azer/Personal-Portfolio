# Ujjwal Tiwari — Personal Portfolio

An editorial personal portfolio showcasing the projects, internships, certifications, and scoped freelance services of **Ujjwal Tiwari** — a final-year B.E. Electronics & Computer Science Engineering student (2023–2027) based in Mumbai, India.

> **Ujjwal Tiwari builds practical solutions across data, AI, automation and connected technologies — with clear scope, honest capabilities and thoughtful delivery.**

- **Live Website:** [utpps.vercel.app](https://utpps.vercel.app/)
- **Repository:** [github.com/Knight6azer/Portfolio](https://github.com/Knight6azer/Portfolio)

---

## 1. Portfolio Overview

This single-page static portfolio documents Ujjwal Tiwari's path from electronics and sensor prototypes into data analysis, Python automation, and introductory AI/ML work. Alongside academic, hackathon, and learning projects, it offers a concise **Services** section for individuals, students, and small teams looking for clearly scoped technical assistance.

The repository intentionally maintains **one central `README.md`** and zero build tooling or backend infrastructure.

---

## 2. Design Philosophy

The site uses a **Warm Dark Editorial** visual identity built to stay calm, readable, and credible:

- **Palette:** Deep charcoal background (`#0f0e0c`), warm card surfaces (`#151412`), elevated hover surfaces (`#1a1916` / `#1c1b18`), ivory primary text (`#f4ede4`), taupe secondary text (`#a39c92`), sage accents (`#9bd79e`), and subtle amber highlights (`#cfa169`).
- **Typography:** **Newsreader** (editorial serif headings with italics), **Plus Jakarta Sans** (body and interface text), **Caveat** (handwritten hero note), and **JetBrains Mono** (indices, dates, tags, and metadata).
- **Positioning:** Honest, evidence-led copy — clearly separating prototypes, academic work, hackathon builds, and learning projects from commercial or clinical systems. No fabricated proficiency percentages, fake testimonials, or invented pricing.

---

## 3. Features and Sections

- **Hero & Identity Card:** Headline with sage squiggle underline, **See my work** and understated **Explore Services** CTAs, portrait/monogram card, availability badge (`Open to Work / Intern`), and marquee ticker.
- **Navigation:** Fixed responsive navbar with `About`, `Journey`, `Services`, `Work`, `Accolades`, `Learning`, `Code`, `Hello`, and `Resume`.
- **Services Showcase:** Six realistic, clearly scoped service categories, scope note, and direct contact CTA.
- **Interactive Projects Toggle:** Shows 6 highlighted projects by default with an accessible expand/collapse control (`aria-expanded`) revealing all 12 projects.
- **Code & Craft Telemetry:** GitHub overview card, interactive 3D HTML5 Canvas skills globe, live GitHub Streak Stats embed, repository language breakdown, and a qualitative **Core Focus Areas** card (no fabricated skill percentages).
- **Client-Side Contact Form:** EmailJS Browser SDK v3 form with whitespace checks, disabled in-flight button state, and live status announcements (`aria-live="polite"`), paired with direct email, phone, LinkedIn, GitHub, and resume links.
- **Accessibility & Motion:** Semantic headings, visible `:focus-visible` outlines, and `prefers-reduced-motion` support across CSS animations, scroll reveals, and the 3D globe canvas.

| # | Nav Label | Anchor | Purpose |
|---|---|---|---|
| 1 | *(Brand)* | `#home` | Hero, Explore Services CTA, ID card, stats, and marquee ticker |
| 2 | About | `#about` | Story, verified 6-category skills matrix, and education (SLRTCE) |
| 3 | Journey | `#experience` | Timeline of 3 internships |
| 4 | Services | `#services` | 6 scoped freelance service categories, scope note, and CTA |
| 5 | Work | `#projects` | 6 highlighted projects + toggle for all 12 |
| 6 | Accolades | `#accolades` | 4 leadership and competition highlights |
| 7 | Learning | `#certifications` | 16 linked certificate files |
| 8 | Code | `#coding-activity` | GitHub overview, 3D skills globe, languages, and core focus areas |
| 9 | Hello | `#contact` | Project enquiry prompt, direct links, and EmailJS form |

---

## 4. Freelance Services

Every engagement starts with a conversation covering your problem, available data or tools, scope, timeline, and deliverables. Larger or specialised requirements are evaluated separately before acceptance.

1. **Data Analytics & Business Intelligence** — Data cleaning and preparation, exploratory data analysis, SQL queries, sales/customer/inventory summaries, KPI tracking, data visualisation, recurring reports, and basic trend analysis. *(Excel, SQL, Python, Pandas, Matplotlib, Seaborn)*
2. **Python Automation** — CSV and spreadsheet processing, repetitive task automation, report generation, file and JSON handling, simple notifications, small workflow utilities, and basic API integrations. *(Python, CSV / Excel, JSON, REST APIs)*
3. **AI & Generative AI Prototypes** — Classification and regression prototypes, clustering experiments, NLP and text classification, text summarisation, FAQ assistant prototypes, basic document Q&A proof-of-concepts, prompt workflow design, and model output evaluation. *(Experimental prototypes only — not production-grade AI deployments or guaranteed accuracy.)*
4. **Web & Backend Development** — Simple Flask applications, Python scripting, internal tools and dashboards, forms and CRUD workflows, basic REST API integration, database-connected prototypes, bug fixing, setup assistance, and basic deployment support. *(Flask, Streamlit, REST APIs, SQL, HTML / CSS)*
5. **IoT & Embedded Systems** — Arduino and ESP32 prototypes, sensor integration, sensor data collection, data logging, basic monitoring dashboards, simple alerts and automation, Tinkercad and Wokwi simulation, and hardware/software troubleshooting. *(Academic and proof-of-concept prototypes — distinct from certified commercial hardware.)*
6. **Business, Documentation & Learning Support** — Requirements gathering, process mapping, workflow documentation, technical presentations, project coordination, basic workflow improvement suggestions, and beginner tutoring in Python, SQL, Excel, and data analysis.

---

## 5. Technology Stack

- **Core:** HTML5, CSS3 (custom design tokens), Vanilla JavaScript
- **UI & Icons (CDN):** Bootstrap 5.3.2, Font Awesome 6.4.0
- **Fonts (Google Fonts):** Newsreader, Plus Jakarta Sans, Caveat, JetBrains Mono
- **Contact Delivery:** EmailJS Browser SDK v3 (public client-side identifiers; origin allowlisting and rate limits should be enforced in the EmailJS dashboard)
- **Visual Elements:** HTML5 Canvas (3D skills globe), inline SVG (language donut & hero squiggle), external `streak-stats.demolab.com` embed

---

## 6. Technical Skills

Presented as practical areas of application without fabricated proficiency percentages:

- **Programming:** Python, C++, SQL, HTML, CSS, JavaScript
- **Data Science:** NumPy, Pandas, Matplotlib, Seaborn, data cleaning, EDA, data visualisation, SQL analysis
- **AI & Machine Learning:** ML fundamentals, NLP, Scikit-learn (learning & project experience), Hugging Face (exposure), AI-agent project experience
- **Development:** Flask, Streamlit, JSON, REST API fundamentals, Git / GitHub
- **Embedded & IoT:** Arduino, ESP32, Raspberry Pi (exposure), Tinkercad, Wokwi, embedded systems fundamentals
- **Professional Skills:** Problem-solving, technical documentation, project coordination, presentations, team collaboration, leadership

---

## 7. Featured Projects

All 12 projects retain their original GitHub links and are explicitly classified in the portfolio:

### Highlighted Lineup (01–06)

1. **[Business Intelligence & Insights Analytics System](https://github.com/Knight6azer/Business-Insights-Analytic)** *(Analytics Prototype)* — Turns raw transactional records into readable customer summaries, KPIs, and visual reports using Python, Pandas, and Seaborn.
2. **[Krishi_Kaar](https://github.com/Knight6azer/Krishi_Kaar)** *(Academic Prototype)* — Explores crop advisory modelling in Python by combining structured datasets with IoT-inspired environmental inputs.
3. **[Emotional Wellbeing Recommender](https://github.com/Knight6azer/Emotional-Wellbeing-Recommender)** *(Non-clinical Prototype)* — Educational NLP/Scikit-learn experiment suggesting everyday activities from text mood inputs. Not clinically validated or intended as mental-health care.
4. **[MediCore — Healthcare Management](https://github.com/Knight6azer/MediCore)** *(Non-clinical Prototype)* — Academic Flask and MongoDB CRUD/dashboard prototype demonstrating scheduling and record views. Not clinically validated, HIPAA-compliant, or intended for medical diagnosis or patient care.
5. **[Schedule Manager](https://github.com/Knight6azer/Schedule-Manager)** *(Web Prototype)* — Flask and PostgreSQL web app implementing user authentication, CRUD workflows, and task/deadline tracking summaries.
6. **[Vegetable Vendor App](https://github.com/Knight6azer/Vegetable_Vendor_App)** *(Learning Project)* — Lightweight Python CLI tool for vendor inventory tracking, order billing, and JSON persistence.

### Additional Projects (07–12, via in-page toggle)

7. **[Smart Home Security System](https://github.com/Knight6azer/Smart-Home-Security-System)** *(Academic Prototype)* — Sensors and ESP32 paired with a Telegram alert script for basic intrusion monitoring.
8. **[Acid Rain Data Analysis](https://github.com/Knight6azer/Acid-Rain-Analysis-Model)** *(Academic Analysis)* — Python and Matplotlib analysis exploring rainfall chemistry records and basic classification models.
9. **[Edith AI Agent](https://github.com/Knight6azer/CRM-Voice-Agent)** *(Hackathon Prototype)* — Built with a 4-member team at the Technivium AI Agent Buildathon to explore voice-guided CRM task handling. Shares its public repository with CRM Voice Agent.
10. **[Fake News Detector](https://github.com/Knight6azer/Fake-News-Detector)** *(NLP Prototype)* — Flask text-classification experiment scoring article text — not an authoritative fact-checker.
11. **[CRM Voice Agent](https://github.com/Knight6azer/CRM-Voice-Agent)** *(Hackathon Prototype)* — Demonstrates voice-assisted logging and report drafting for simple CRM workflows using Python, speech input, and LLM APIs. Experimental prototype, not a production CRM integration.
12. **[Temperature & Humidity Analysis](https://github.com/Knight6azer/Temperature-Humidiy-Analysis)** *(Academic Analysis)* — Python smoothing and plotting over logged sensor readings for time-series exploration.

---

## 8. Experience and Leadership

### Internships

- **Data Analysis Intern — Edunet Foundation** *(Jan — May 2026)*: Collected, cleaned, analysed, and visualised structured datasets using Python (Pandas, Matplotlib, Seaborn) and SQL to support exploratory analysis and predictive modelling exercises.
- **Embedded Systems Intern — Circuit Wizard** *(Oct — Nov 2025)*: Designed and simulated IoT circuits and microcontroller prototypes in Tinkercad and Wokwi, and practised hardware debugging using oscilloscopes and multimeters.
- **Python Automation Intern — Pyverse** *(Nov — Dec 2025)*: Built core Python automation scripts and small utility tools, and created a JSON-backed site to practise structured data handling and persistence.

### Leadership & Activities

- **Media Co-Head, R&D Cell** *(SLRTCE · 2024 — Present)* — Coordinated media efforts for department events.
- **Team Leader — Edith AI Agent Buildathon** *(Technivium, SLRTCE · Jan 2026)* — Led a 4-member team building an AI agent prototype.
- **Hackathon Participant & Leader** *(2024 — 2026)* — Contributed to multiple AI/ML hackathon builds.
- **Pyverse Course Completion** *(Dept. of IT, SLRTCE · Jul 2025)* — Completed the Python application development add-on program.

---

## 9. Certifications

16 certificate files are stored in `certificate/` (14 completion, 2 participation) alongside `Resume (UT).pdf`:

- **IBM SkillsBuild (3):** Artificial Intelligence Fundamentals, Job Application Essentials, Project Management Fundamentals
- **Infosys Springboard (6):** Deep Learning for Developers, Software Engineering, Programming in Python — Beginner, Python Program 101, Dictionaries in Python Programming, Java for Beginners
- **Coursera (2):** Python for Beginners: Variables & Strings, Python for Beginners: Data Structures
- **Edunet Foundation (1):** Green Skills and Artificial Intelligence
- **Simplilearn (1):** Open Source Models with Hugging Face
- **SLRTCE / Technivium (2):** Pyverse — Application Creation Using Python, Edith — AI Agent Buildathon *(participation)*
- **VCET (1):** TechBlitz 2026 — Accidental Programmers *(participation)*

---

## 10. Repository Structure

```text
Portfolio/
├── .gitignore
├── LICENSE
├── README.md
├── index.html          # Complete single-page static portfolio (HTML, CSS, JS)
├── ujjwal_photo.jpg    # Profile portrait image
└── certificate/        # 16 certificate files + Resume (UT).pdf
```

---

## 11. Local Setup and Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Knight6azer/Portfolio.git
   cd Portfolio
   ```
2. **Run locally:**
   - Open `index.html` directly in a modern browser, **or**
   - Serve the directory locally with Python:
     ```bash
     python -m http.server 8000
     ```
     Then open `http://localhost:8000`.

No Node.js build step or package installation is required. Internet access is only needed for CDN assets (Bootstrap, Font Awesome, Google Fonts, EmailJS SDK) and the external GitHub Streak Stats image.

---

## 12. Contact and Social Links

When reaching out about a project or prototype, feel free to include: **your problem**, **expected outcome**, **available data or tools**, and **preferred timeline**.

- **Email:** [tiwari.ujjwal10c27@gmail.com](mailto:tiwari.ujjwal10c27@gmail.com)
- **Phone:** +91 8652181562
- **LinkedIn:** [linkedin.com/in/ujjwal-tiwari-6a55122a7](https://www.linkedin.com/in/ujjwal-tiwari-6a55122a7)
- **GitHub:** [github.com/Knight6azer](https://github.com/Knight6azer)
- **Resume:** [certificate/Resume (UT).pdf](certificate/Resume%20%28UT%29.pdf)

**Data & Third-Party Processing:** This site has no backend server, database, login, analytics tracker, or cookies. Contact form submissions send your entered name, email address, and message directly from your browser to **EmailJS**. Loading the page also sends standard requests to jsDelivr, Cloudflare CDN, Google Fonts, GitHub Assets, and `streak-stats.demolab.com`.

---

## 13. License

Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Ujjwal Tiwari.
