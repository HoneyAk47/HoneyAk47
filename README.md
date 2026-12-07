<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Awais Khalid, Data Engineer and Web Scraping Specialist"/>
</p>

<h1 align="center">Hi, I'm Awais Khalid 👋</h1>
<h3 align="center">Data Engineer · Web Scraping & Data Automation Specialist</h3>

<p align="center">
  I build production scrapers and data pipelines for the hard parts of the web —<br/>
  JavaScript-heavy sites, CAPTCHAs, bot protection, logins and government portals —<br/>
  and deliver the data clean, deduplicated and ready in PostgreSQL, MySQL, Excel or the cloud.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/awais-khalid-bb6989256"><img src="https://img.shields.io/badge/LinkedIn-Awais%20Khalid-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:ak9557110@gmail.com"><img src="https://img.shields.io/badge/Email-ak9557110%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Location-Gujrat%2C%20Pakistan-2ea44f?style=for-the-badge" alt="Location"/>
</p>

---

### 🧑‍💻 About me

- 💼 **Data Engineer at [Trajan AI](https://trajan.ai/)** (USA · Remote) — building automated Scrapy & Selenium pipelines that extract, transform and deliver large-scale structured data.
- 🕷️ **100+ scrapers built** across government registries, real estate, e-commerce, maps, reviews and lead-generation sources.
- 🏛️ Scraped **25+ US state Secretary of State portals**, Accela permit & license portals and state unclaimed-property databases.
- 🛡️ Comfortable with the tough stuff: **CAPTCHA solving, rotating proxies, fingerprint impersonation, hidden-API reverse engineering**.
- 🤖 Built an **AI audio-CAPTCHA solver** using OpenAI Whisper.
- 🎯 Currently moving toward **Agentic AI & Generative AI** — combining data engineering with modern AI.

---

### ⭐ Featured work: free IP rotation for rate-limited portals

<p align="center">
  <img src="assets/rotate.gif" width="640" alt="Animation: a scraper sends 25 searches through one IP, then moves to the next key"/>
</p>

A US state licensing portal blocks any IP after about **29 searches** (it answers HTTP 400, not the usual 429). Covering **1,035 zip codes** meant thousands of searches, which one IP can never finish. Instead of paying for residential proxies, I built a **self-managing IP-rotation layer** on free Outline (Shadowsocks) keys. It is a beta of a residential-proxy alternative.

```mermaid
flowchart LR
    A["Fetch free keys<br/>(background workers)"] --> B["Test every key on<br/>the real portal"]
    B --> C["Rotation pool"]
    C --> D["Scraper: 25 requests<br/>per IP, then the next"]
    D -- "HTTP 400 / 429" --> E["Repeat on another IP"]
    D -- "search fails" --> F["Re-queue at the end"]
    F --> D
```

| | Before | Now |
|---|---|---|
| **Runtime** | 1–2 days, split between two people on local machines | **8 h 15 m**, one automatic run on a VM |
| **Errors** | Failed after about 20 zip codes, restarted by hand | **None**, all 1,035 zip codes completed |
| **Proxy cost** | Paid residential proxy | **None** |

<details>
<summary><b>Problems I hit and how I solved them</b></summary>

| Problem | Fix |
|---|---|
| IP blocked after ~29 requests, with an unusual 400 instead of 429 | Rotate **before** the limit (25 per IP); if blocked anyway, repeat the request on the next IP and rest the blocked one |
| Free keys die within hours; in one test only 1 of 56 worked on the portal | Test every key on the **real portal** first; dead keys back off (15 min, doubling, up to 6 h); new keys are fetched every 10 minutes |
| The key-list website was very slow (25–90 s per page) | Fetched in the background with parallel workers, so the scraper never waits |
| Early runs stopped halfway | The run **never stops**: it waits, fetches fresh keys and carries on |
| `Too many open files` crash from unclosed connections | Closed adapters and processes on every switch; the open-file count stayed flat for the whole 8-hour run |
| A failed search meant missing data | **Retry queue**: failures go to the end of the line and are retried, so no search is skipped |
| Two extra key types (VLESS, Trojan) | Tested 72+ keys, none worked on the portal, so I removed them and kept the design simple |

</details>

**Highlights:** zero-setup on a VM or Docker (downloads and SHA-256-verifies the proxy client, installs what it needs) · same behaviour for dry runs and database runs · polite by design: a fixed, low request count per IP.
**Stack:** Python · requests + PySocks · shadowsocks-rust · BeautifulSoup · Docker · PostgreSQL.
*The code lives in a private company repository. Happy to walk through the design in an interview.*

**Also relevant to scraping infrastructure:** Zyte API and smart proxy (Amazon, Zillow) · rotating proxies · CAPTCHA handling (reCAPTCHA, hCaptcha, Turnstile, 2Captcha) · an AI audio-CAPTCHA solver with OpenAI Whisper · hidden-API reverse engineering · Selenium, SeleniumBase, undetected-chromedriver and Playwright · loading deduplicated data into PostgreSQL.

---

### 🧩 How I build production scrapers

<p align="center">
  <img src="assets/pipeline.svg" width="100%" alt="Pipeline: discover, fetch, parse, validate, load, recover"/>
</p>

| 100+ | 25+ | 1,035 | 8 h 15 m |
|:---:|:---:|:---:|:---:|
| scrapers built | US state portals | zip codes in one full-state run | one run, no errors |

| Layer | What I use |
|---|---|
| 🌐 **IP and proxies** | Rotating proxies, Zyte smart proxy and API, and my own free-key IP-rotation layer (see above) |
| 🧩 **CAPTCHA** | reCAPTCHA, hCaptcha and Cloudflare Turnstile through 2Captcha-style token flows, plus an AI audio-CAPTCHA solver with OpenAI Whisper |
| 🕵️ **Browsers and fingerprints** | Selenium, SeleniumBase, undetected-chromedriver, Playwright, curl_cffi impersonation |
| 🔌 **Hidden APIs** | Reverse-engineering the XHR, REST and GraphQL calls behind a page, so there is less to render and less to block |
| 🛡️ **Resilience** | Retry queues, backoff, resumable runs, dry-run mode, logs that show exactly which version ran |
| 🗄️ **Data quality** | Deduplication, change detection (a new status row only when the status really changes), idempotent PostgreSQL loads |

---

### 🛠️ Tech stack

**Scraping & Crawling**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scrapy](https://img.shields.io/badge/Scrapy-60A839?style=flat-square&logo=scrapy&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![SeleniumBase](https://img.shields.io/badge/SeleniumBase-0C7BDC?style=flat-square)
![undetected--chromedriver](https://img.shields.io/badge/undetected--chromedriver-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Requests](https://img.shields.io/badge/Requests-2B5B84?style=flat-square)
![curl_cffi](https://img.shields.io/badge/curl__cffi-073551?style=flat-square&logo=curl&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-3C873A?style=flat-square)
![Zyte](https://img.shields.io/badge/Zyte%20API-E8392D?style=flat-square)

**Anti-bot & CAPTCHA**

![reCAPTCHA](https://img.shields.io/badge/reCAPTCHA-4285F4?style=flat-square&logo=google&logoColor=white)
![hCaptcha](https://img.shields.io/badge/hCaptcha-0074BF?style=flat-square)
![Cloudflare](https://img.shields.io/badge/Cloudflare%20Turnstile-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![2Captcha](https://img.shields.io/badge/2Captcha-1A1A1A?style=flat-square)
![Proxies](https://img.shields.io/badge/Rotating%20Proxies-555555?style=flat-square)
![Whisper](https://img.shields.io/badge/OpenAI%20Whisper-412991?style=flat-square&logo=openai&logoColor=white)

**Databases & Storage**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Azure](https://img.shields.io/badge/Azure%20Blob-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)

**Data & APIs**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![REST](https://img.shields.io/badge/REST%20APIs-009688?style=flat-square)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel%20%2F%20CSV%20%2F%20JSON-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

**Front-end**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

---

### 💼 Experience

| Role | Company | Period |
|---|---|---|
| **Data Engineer** | [Trajan AI](https://trajan.ai/) · USA (Remote) | Mar 2026 — Present |
| **Web Scraping Engineer** | [GulzarSoft Click](https://gulzarsoft.com) · Gujrat, Pakistan | Until Apr 2026 |
| **Front-end Developer** | [LogixBit Click](https://www.logixbit.com/) · Mandi Bahauddin, Pakistan | Feb 2024 — Aug 2024 |

<details>
<summary><b>What I did in each role</b></summary>

**Trajan AI — Data Engineer**
- Develop and maintain automated data pipelines using Scrapy and Selenium to extract, transform and deliver large-scale structured data.
- Scrape protected government and business portals — handling CAPTCHAs, sessions and anti-bot measures — and load results into PostgreSQL.
- Build data-mapping workflows and automation scripts for business use cases, working with a professional remote team.
- Built a self-managing **free IP-rotation layer** for a rate-limited government portal: a full-state run went from 1–2 days (two people, frequent errors) to one 8-hour run with no errors and no paid proxy.

**GulzarSoft Click — Web Scraping Engineer**
- Developed and optimised scraping pipelines with Scrapy, Selenium and APIs for e-commerce, real-estate and directory sites.
- Automated dynamic data extraction and delivered outputs in CSV, Excel, JSON and databases.
- Reduced processing time and computational cost by optimising pipelines.

**LogixBit Click — Front-end Developer**
- Built and optimised responsive UIs with React.js, JavaScript and CSS.
- Worked on feature development, bug fixing, performance and cross-browser compatibility.

</details>

---

### 🌐 What I scrape

| Area | Examples |
|---|---|
| 🏛️ Government & registries | Secretary of State portals (25+ US states), Accela permits & licenses, USDOT, licensing directories |
| 📄 Unclaimed property & legal | State unclaimed-money databases, ClaimIt (TX, CA), foreclosure & auction listings |
| 🏠 Real estate | Zillow, Redfin, PropStream, property & owner records |
| 🛒 E-commerce & retail | Amazon, eBay, Sam's Club, ASDA, Shopify stores, brand catalogues |
| 📍 Maps, reviews & directories | Google Maps & Business, Tripadvisor, BBB, Zomato, Goodreads |
| 📈 Leads & market intelligence | LinkedIn, Meta Ad Library, maritime registries (Equasis) |

---

### 🚀 Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**Google Maps Lead Generation**](https://github.com/HoneyAk47/google-maps-lead-generation) | Scraped Spa & Beauty businesses across France and Germany — **30,000+ verified leads** with emails, phones, websites and ratings. | Selenium · Python · Pandas |
| [**Amazon Catalog & Reviews Scraper**](https://github.com/HoneyAk47/Amazon-Catalog-Customer-Reviews-Scraper) | Full product details, pricing, specs, images and customer reviews; Zyte smart proxy for anti-bot & CAPTCHA bypass. | Scrapy · Zyte |
| [**Zillow Agent Scraper**](https://github.com/HoneyAk47/zillow_scraper) | Top real-estate agents with contact info, agency and annual production; recursively scrapes team members. | Scrapy · Zyte API |
| [**AirsoftStation → Shopify CSV**](https://github.com/HoneyAk47/AirsoftStation-Shopify-CSV-Scraper) | Entire catalogue with variants, SKUs, prices and images, exported in Shopify-ready import format. | Scrapy |
| [**The Cover Guy Configurator Scraper**](https://github.com/HoneyAk47/the_cover_guy-scraper) | Automates brand → model → configurator flow to extract dynamic shape and dimension data into Excel. | Selenium · openpyxl |
| [**Pak-Labour**](https://github.com/HoneyAk47/fyp-pak-labour) | Final-year project: construction job marketplace with job posting, bidding, geolocation and messaging. | React.js |

---

### 🎓 Education

**BS Software Engineering** — [University of Gujrat](https://uog.edu.pk) · 2021 — 2025
<br/>Relevant courses: AI, Machine Learning, Deep Learning, Data Structures & Algorithms, Database Systems, Web Development, Parallel & Distributed Computing.

---

### 🕹️ A scraper of my own: Pac-Man eats my contributions

Pac-Man crawls my contribution graph, one green square at a time. It is generated by a GitHub Action and refreshed every day.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HoneyAk47/HoneyAk47/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/HoneyAk47/HoneyAk47/output/pacman-contribution-graph.svg">
  <img alt="Pac-Man eating my GitHub contribution graph" src="https://raw.githubusercontent.com/HoneyAk47/HoneyAk47/output/pacman-contribution-graph.svg" width="100%">
</picture>

---

### 🤝 Let's work together

Have a portal that's hard to scrape, or need data delivered straight into your database on a schedule?
I'm open to **full-time roles, freelance projects and collaborations** — especially in data engineering and AI.

📫 **ak9557110@gmail.com** · 🔗 [LinkedIn](https://www.linkedin.com/in/awais-khalid-bb6989256)
