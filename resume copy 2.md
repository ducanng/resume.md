<!-- The (first) h1 will be used as the <title> of the HTML page -->

# Nguyen Duc An

<!-- The unordered list immediately after the h1 will be formatted on a single
line. It is intended to be used for contact details -->

- <ngducan.swe@mail.com>
- (84) 819-394-076
- 6 District, Ho Chi Minh City
- [linkedin.com/in/ducanngta](https://www.linkedin.com/in/ducanngta/)
- [github.com/ducanng](https://github.com/ducanng)
<!-- - [leetcode.com/u/ducanng](https://leetcode.com/u/ducanng/) -->
<!-- - [richardhendricks.example.com](http://richardhendricks.example.com) -->

<!-- The paragraph after the h1 and ul and before the first h2 is optional. It
is intended to be used for a short summary. -->

<!-- CEO and Software Engineer with knowledge of applied information theory,
including optimizing lossless compression schema of both the length-limited and
adaptive variants. -->
<!--
Aspiring Backend Engineer with hands-on experience in building real-world AI-integrated tools and scalable web applications using Golang and Ruby on Rails. Strong foundation in backend system design, cloud services, and Agile methodologies. Passionate about solving business problems with technology. -->

## Experience

<!-- You have to wrap the "left" and "right" half of these headings in spans by
hand -->

### <span>Associate Developer, Bestarion</span> <span>Sep 2024 -- Mar 2026</span>

<!-- **Bestarion** is a software development service provider with standardized Agile/Scrum development processes. -->

<!--
- Participated in a 1.5-month training program focused on software development processes including Scrum, Quality Management, and Security Policies
- Received technical training in **Golang**, **Ruby on Rails**, **PostgreSQL**, and **Linux** -->

**Quickbooks Automation Tool**
  **Description:** Internal bank statement and check image processing tool that converts PDFs to QuickBooks-ready data through OCR extraction, transaction mapping, anomaly detection, and export, replacing a 1–4 hour/book manual process.

<!-- - Designed an async document processing architecture to handle external OCR API calls, using SolidQueue with step-based job chaining, adaptive self-scheduling polling, per-document concurrency locks, and database-backed pipeline tracking -->
- Built a 3-phase OCR pipeline for bank statements, migrating from standard APIs (GCP, Eden AI) to Gemini AI, improving extraction accuracy from ~85% to ~95% via prompt engineering
- Optimized Gemini AI document processing from single whole-PDF requests to concurrent per-page calls, reducing processing time by ~70%
- Developed a check-image extraction pipeline, replacing OpenAI with Gemini AI to lower per-document cost by ~60%; iteratively refined prompts to reach ~90% field-level accuracy
- Implemented transaction-to-account mapping using Trie-based fuzzy matching on historical data, falling back to Gemini AI with Google Search grounding for unmatched transactions, achieving ~85% auto-match rate
- Built a rule-based anomaly detection engine automating 5 of 10+ manual QA checklist rules, pre-flagging transaction anomalies to reduce manual review effort

**Technology:** Ruby on Rails, PostgreSQL, Gemini AI, Eden AI, GCP Document AI, OpenAI

**QBO Management Tool**
  **Description:** An internal tool to help the accounting team manage tasks from emails and generate weekly/monthly reports.

- Self-learned Electron.js and resolved 30+ legacy bugs to restore tool stability for daily operations
- Refactored a core table module (4K+ lines, used across all features) into 9 modular sub-components, reducing recurring bugs and improving maintainability
- Planned and delivered 20+ new features and a redesigned workflow with 1 colleague by independently gathering requirements, building long-term roadmaps, and executing full-stack development, reducing operational effort by ~10% compared to the previous tool version

**Technology:** Ruby on Rails, ElectronJS, PostgreSQL

### <span>Software Engineer (Part-time), Aemi</span> <span>Apr 2023 -- Nov 2023</span>

<!-- **AEMI** is a B2B e-commerce platform that connects cosmetic shop owners with trusted brands and suppliers.   -->

It was my first real-world experience and a great environment where I gained hands-on skills in both software development and soft skills.

<!-- - Built and updated REST APIs using GORM and MySQL
- Received tasks, fixed bugs, and added new features based on team requests
- Worked with other team members to understand requirements and deliver solutions
- Improved communication, teamwork, and learned from different working styles -->

<!-- - Developed REST APIs using **GORM** and **MySQL** for B2B e-commerce platform
- Collaborated in feature development and resolved bugs based on team feedback -->
- I interned here for 3 months and then continued working part-time.
- My daily tasks involve receiving requests, analyzing, designing, implementing REST API, and using GORM for MySQL
storage. Additionally, I fix bugs and modify APIs.
- During my time at AEMI, I gained valuable experience in professional conduct, effective communication, and teamwork. I learned to listen, and accept others opinions and adopted diverse working methods from my colleagues, which enriched my skills and understanding.

## Projects

### <span>URL Shortener</span> <span>Aug 2022 -- Dec 2022</span>

**Description:** **URL Shortener** is a service that allows users to shorten URLs and choose between gRPC or JSON responses.

- Initially built a REST API using Gorilla/mux, containerized with Docker, and used PostgreSQL for data storage
- Later rebuilt the system (July 13–31, 2022) using gRPC and Swagger for better structure and documentation
- Generated service code from .proto files and implemented APIs with Gin and Swagger for gRPC documentation
- Improved performance by learning and applying caching techniques with Redis

**Technology:** Golang, gRPC, Swagger, PostgreSQL, Redis, Docker

**Link:** [https://github.com/ducanng/URLShortener](https://github.com/ducanng/URLShortener)

## Education

### <span>University of Science, VNU-HCMC</span> <span>2020 -- 2024</span>

Bachelor of Science in Information Technology

<!-- ## Career Objective

**Short-term:** My immediate goal is to gain hands-on experience and enhance my skills to handle tasks efficiently and accurately. I aim to learn from my colleagues and tackle challenging projects to improve my capabilities.

**Long-term:** Over the next two years, I aim to become a more proficient Middle Software Engineer by taking on more responsibility and contributing to complex projects. Further, develop my expertise, consistently deliver high-quality work, and actively contribute to the team's success. Ultimately, my goal is to be an asset to the organization, helping it achieve its goals while continuously improving my skills and knowledge. -->

## Skills

**Languages:** Ruby (Rails), Go, JavaScript

**Backend & Database:** PostgreSQL, Redis, Solid Queue
