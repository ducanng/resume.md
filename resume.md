<!-- The (first) h1 will be used as the <title> of the HTML page -->

# Nguyen Duc An
<!-- The unordered list immediately after the h1 will be formatted on a single
line. It is intended to be used for contact details -->
<p style="text-align: center; font-size: 14px; margin: 0;">Software Engineer</p>

- <ngducan.swe@gmail.com>
- (84) 819-394-076
- Binh Phu District, Ho Chi Minh City
- [linkedin.com/in/ducanngta](https://www.linkedin.com/in/ducanngta/)
- [github.com/ducanng](https://github.com/ducanng)
- [leetcode.com/u/ducanng](https://leetcode.com/u/ducanng/)
<!-- - [richardhendricks.example.com](http://richardhendricks.example.com) -->

<!-- The paragraph after the h1 and ul and before the first h2 is optional. It
is intended to be used for a short summary. -->

<!-- CEO and Software Engineer with knowledge of applied information theory,
including optimizing lossless compression schema of both the length-limited and
adaptive variants. -->

<!-- Backend Software Engineer with 2+ years of experience building REST APIs and backend services using Go, Gin, GORM, Ruby on Rails, PostgreSQL, and MySQL. Experienced in OCR/AI integrations, data processing workflows, debugging, performance optimization, and maintaining production tools. -->

## Experience

<!-- You have to wrap the "left" and "right" half of these headings in spans by
hand -->

### <span>Software Engineer, Bestarion</span> <span>Sep 2024 -- Mar 2026</span>

<!-- **Bestarion** is a software development service provider with standardized Agile/Scrum development processes. -->

<!--
- Participated in a 1.5-month training program focused on software development processes including Scrum, Quality Management, and Security Policies
- Received technical training in **Golang**, **Ruby on Rails**, **PostgreSQL**, and **Linux** -->

**QuickBooks Automation Tool**: Built a **Rails/PostgreSQL backend system** with **Solid Queue** and OCR/AI API integrations to convert bank statement and check-image PDFs into structured QuickBooks-ready data, replacing a **1–4 hour/book manual workflow**.

- Designed and implemented **async document processing workflows** using **Solid Queue** and scheduled jobs to handle long-running OCR/AI API calls from **Google Document AI, Eden AI, and Gemini AI**.
- Built a **3-phase OCR pipeline** for bank statements, improving extraction accuracy from **~85% to ~95%**.
- Optimized document processing by moving from whole-PDF requests to **concurrent per-page processing**, reducing processing time by **~70%**.
- Developed a check-image extraction workflow and migrated from **OpenAI to Gemini AI**, reducing per-document cost by **~60%** while reaching **~90% field-level accuracy**.
- Implemented transaction-to-account mapping using **Trie-based fuzzy matching** with AI fallback for unmatched cases, achieving **~85% auto-match rate**.
- Built rule-based anomaly detection for **5+ accounting QA rules**, pre-flagging transaction issues and reducing manual review effort.

**QBO Management Tool**: Built an internal application using Ruby on Rails, PostgreSQL, and an Electron.js desktop client to manage email-based accounting tasks and automate weekly/monthly report generation.

- Self-learned **Electron.js** and resolved **30+ legacy bugs** to restore tool stability for daily operations.
- Refactored a core table module (**4K+ lines**, used across all features) into **9 modular sub-components**, reducing recurring bugs and improving maintainability.
- Planned and delivered **20+ features** and a **redesigned workflow** by gathering requirements directly from accounting users, reducing operational effort by **~10%**.
<!-- - Self-learned Electron.js, resolved 30+ legacy bugs, and refactored a 4K-line core module into 9 modular sub-components, improving maintainability
- Planned and delivered 20+ new features with redesigned workflow, reducing operational effort by ~10% -->

### <span>Software Engineer (Part-time), Aemi</span> <span>Apr 2023 -- Nov 2023</span>

- Built and maintained B2B e-commerce REST APIs in **Go** with **GORM** and **MySQL**.
- Implemented API changes, database updates, and backend business logic based on product requirements
- Debugged production issues and fixed API bugs to improve reliability for internal and customer-facing workflows.

## Projects

### <span>URL Shortener</span> <span>Aug 2022 -- Dec 2022</span>

- Built REST APIs in Go with Gorilla/mux, then migrated routing to Gin and redesigned part of the service using gRPC.
- Designed **PostgreSQL** schema for URL mappings and integrated **Redis** caching to reduce repeated database lookups.
- Containerized with **Docker** and documented APIs with **Swagger** for reproducible setup and easier API testing.

**Technology**: Go, Gin, gRPC, Swagger, PostgreSQL, Redis, Docker.

**Link:** [https://github.com/ducanng/URLShortener](https://github.com/ducanng/URLShortener)

## Education

### <span>University of Science, VNU-HCMC</span> <span>Expected Graduation: June 2026</span>

Bachelor of Science in Information Technology

<!-- ## Career Objective

**Short-term:** My immediate goal is to gain hands-on experience and enhance my skills to handle tasks efficiently and accurately. I aim to learn from my colleagues and tackle challenging projects to improve my capabilities.

**Long-term:** Over the next two years, I aim to become a more proficient Middle Software Engineer by taking on more responsibility and contributing to complex projects. Further, develop my expertise, consistently deliver high-quality work, and actively contribute to the team's success. Ultimately, my goal is to be an asset to the organization, helping it achieve its goals while continuously improving my skills and knowledge. -->

## Skills

**Backend:** Go, Ruby on Rails, RESTful APIs, gRPC, Gin, GORM

**Databases & Tools:** PostgreSQL, MySQL, Docker, Git, Linux, Swagger

**AI Integration:** Google Document AI, OpenAI, Gemini AI