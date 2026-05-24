<!-- The (first) h1 will be used as the <title> of the HTML page -->

# Nguyen Duc An
<!-- The unordered list immediately after the h1 will be formatted on a single
line. It is intended to be used for contact details -->
<!-- <p style="text-align: center; font-size: 14px; margin: 0;">Software Engineer</p> -->

- <ngducan.swe@gmail.com>
- (84) 819-394-076
- Binh Phu District, Ho Chi Minh City
- [linkedin.com/in/ducanngta](https://www.linkedin.com/in/ducanngta/)
- [github.com/ducanng](https://github.com/ducanng)
<!-- - [leetcode.com/u/ducanng](https://leetcode.com/u/ducanng/) -->
<!-- - [richardhendricks.example.com](http://richardhendricks.example.com) -->

<!-- The paragraph after the h1 and ul and before the first h2 is optional. It
is intended to be used for a short summary. -->

<!-- CEO and Software Engineer with knowledge of applied information theory,
including optimizing lossless compression schema of both the length-limited and
adaptive variants. -->

Backend Software Engineer with 2+ years building RESTful APIs and backend services using Go, Ruby on Rails, PostgreSQL, and MySQL. Strong in API design, debugging, and Agile delivery.

## Experience

<!-- You have to wrap the "left" and "right" half of these headings in spans by
hand -->

### <span>Software Engineer, Bestarion</span> <span>Sep 2024 -- Mar 2026</span>

<!-- **Bestarion** is a software development service provider with standardized Agile/Scrum development processes. -->

<!--
- Participated in a 1.5-month training program focused on software development processes including Scrum, Quality Management, and Security Policies
- Received technical training in **Golang**, **Ruby on Rails**, **PostgreSQL**, and **Linux** -->

**Quickbooks Automation Tool**: Internal Rails/PostgreSQL tool that converts bank statements and check images into QuickBooks-ready data through OCR extraction, transaction mapping, anomaly detection, and export, replacing a 1–4 hour/book manual process.
  <!-- **Description:** Internal bank statement and check image processing tool that converts PDFs to QuickBooks-ready data through OCR extraction, transaction mapping, anomaly detection, and export, replacing a 1–4 hour/book manual process. Built with Ruby on Rails and PostgreSQL, utilizing SolidQueue for async processing, and Gemini AI for document analysis. -->

<!-- - Designed an async document processing architecture to handle external OCR API calls, using SolidQueue with step-based job chaining, adaptive self-scheduling polling, per-document concurrency locks, and database-backed pipeline tracking -->
- Built a **3-phase OCR pipeline** for bank statements, migrating from standard APIs (**GCP Document AI**, **Eden AI**) to **Gemini AI**, improving extraction accuracy from **~85% to ~95%** via prompt engineering.
- Optimized Gemini AI document processing from single whole-PDF requests to **concurrent per-page calls**, reducing processing time by **~70%**.
- Developed a check-image extraction pipeline, replacing **OpenAI** with **Gemini AI** to lower per-document cost by **~60%**; iteratively refined prompts to reach **~90% field-level accuracy**.
- Implemented transaction-to-account mapping using **Trie-based fuzzy matching** on historical data, falling back to **Gemini AI** with **Google Search grounding** for unmatched transactions, achieving **~85% auto-match rate**.
- Built a **rule-based anomaly detection engine** automating **5 of 10+** manual QA checklist rules, pre-flagging transaction anomalies to reduce manual review effort.

**QBO Management Tool**: An internal tool to help the accounting team manage tasks from emails and generate weekly/monthly reports. Built with Ruby on Rails and Electron.js.

- Self-learned **Electron.js** and resolved **30+ legacy bugs** to restore tool stability for daily operations.
- Refactored a core table module (**4K+ lines**, used across all features) into **9 modular sub-components**, reducing recurring bugs and improving maintainability.
- Planned and delivered **20+ new features** and a **redesigned workflow** with 1 colleague by independently gathering requirements, building long-term roadmaps, and executing full-stack development, reducing operational effort by **~10%** compared to the previous tool version.
<!-- - Self-learned Electron.js, resolved 30+ legacy bugs, and refactored a 4K-line core module into 9 modular sub-components, improving maintainability
- Planned and delivered 20+ new features with redesigned workflow, reducing operational effort by ~10% -->

### <span>Software Engineer (Part-time), Aemi</span> <span>Apr 2023 -- Nov 2023</span>

- Built and maintained B2B e-commerce REST APIs in **Go** with **GORM** and **MySQL**.
- Analyzed requests, designed API changes, implemented backend logic, modified APIs, and fixed bugs.

## Projects

### <span>URL Shortener</span> <span>Aug 2022 -- Dec 2022</span>

- Initially built REST APIs using Go and **Gorilla/mux**, then migrated routing to **Gin** and redesigned part of the service using **gRPC**.
- Designed **PostgreSQL** schema for URL mappings and integrated **Redis** caching to reduce repeated database lookups.
- Containerized with **Docker** and documented APIs with **Swagger** for reproducible setup and easier API testing.

**Technology:** Golang, gRPC, Swagger, PostgreSQL, Redis, Docker.

**Link:** [https://github.com/ducanng/URLShortener](https://github.com/ducanng/URLShortener)

## Education

### <span>University of Science, VNU-HCMC</span> <span>Expected Graduation: June 2026</span>

Bachelor of Science in Information Technology

<!-- ## Career Objective

**Short-term:** My immediate goal is to gain hands-on experience and enhance my skills to handle tasks efficiently and accurately. I aim to learn from my colleagues and tackle challenging projects to improve my capabilities.

**Long-term:** Over the next two years, I aim to become a more proficient Middle Software Engineer by taking on more responsibility and contributing to complex projects. Further, develop my expertise, consistently deliver high-quality work, and actively contribute to the team's success. Ultimately, my goal is to be an asset to the organization, helping it achieve its goals while continuously improving my skills and knowledge. -->

## Skills

**Languages & Frameworks**: Go, Ruby, JavaScript, Ruby on Rails, Gin, GORM

**Databases & Tools**: PostgreSQL, MySQL, Git, Docker, Swagger
<!-- **AI Integration:** Gemini AI, GCP Document AI, Eden AI -->