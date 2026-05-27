# LinkedIn Profile Draft

> Nội dung đã chỉnh sửa theo resume mới nhất. Copy-paste từng section lên LinkedIn.

---

## About

Software Engineer with over 2 years of experience in backend development. Built document processing pipelines using cloud OCR + LLM APIs that automated manual accounting workflows, and REST APIs for a B2B e-commerce platform.

Most recently at Bestarion, I worked on internal tools using Ruby on Rails and PostgreSQL — from OCR extraction and transaction mapping to anomaly detection, turning manual processes into automated pipelines.

Before that, I self-taught Golang for about 2 years and landed my first role at Aemi, where I spent 8 months (including 3 months as an intern and subsequent part-time work) on the backend of a B2B e-commerce platform using Go, GORM, and MySQL.

<!-- Software Engineer with nearly 2 years of experience building web applications and AI-integrated tools. Currently working on backend systems using Ruby on Rails and PostgreSQL, with a focus on document processing pipelines leveraging cloud OCR and LLM APIs (Gemini AI, GCP Document AI).

Previously developed REST APIs using Golang for a B2B e-commerce platform. Passionate about backend architecture, automation, and solving real business problems with technology.

---

I have 8 months of experience working with web applications, focusing on backend development. During this time, I have implemented REST APIs using Go and utilized GORM for MySQL storage.  Moreover, I have enhanced my professional communication, teamwork, and critical listening skills. This experience has helped me establish effective collaboration across different teams and continuously improve my technical skills. Working with diverse team members has exposed me to various development methodologies and problem-solving approaches, significantly enriching my technical abilities and understanding.

I taught myself Golang as my favorite programming language for about 2 years. To be able to achieve this, I created a small application called URL shortener using Golang and applied other technologies that I learned like gRPC, RestAPI, Docker, and Swagger.

Link: https://github.com/ducanng/URLShortener -->

## Experience

### Bestarion · Full-time

---

#### Associate Software Developer · Dec 2024 - Present

**AI-Powered Accounting Automation** *(continued from intern prototype)*
Took over the document processing prototype built during internship and developed it into a production-ready tool handling bank statements and check images end-to-end — from OCR extraction to transaction mapping, anomaly detection, and accounting-ready export. Built with Ruby on Rails, PostgreSQL, SolidQueue, and Gemini AI.

- Built and iterated on a multi-phase OCR pipeline for bank statements, evaluating and migrating across multiple cloud AI providers to improve extraction accuracy from ~85% to ~95%
- Optimized document processing with concurrent page-level calls, reducing processing time by ~70%
- Developed a check-image extraction pipeline, switching AI providers to lower per-document cost by ~60% while achieving ~90% field-level accuracy through prompt tuning
- Implemented automated transaction-to-account mapping combining fuzzy matching with AI-powered search, achieving ~85% auto-match rate
- Built a rule-based anomaly detection engine that automates manual QA checks, pre-flagging transaction issues to reduce reviewer workload

**Internal Workflow & Reporting Tool**
A lightweight internal tool to help non-technical teams manage work assignments, reporting tasks, and generate weekly/monthly reports. Built with Ruby on Rails and Electron.js.

- Self-learned Electron.js and resolved 30+ legacy bugs to restore tool stability for daily operations
- Collected requirements from users and translated them into functional features; worked in Agile sprints with regular feedback and iteration cycles
- Refactored a core table module (4K+ lines, used across all features) into 9 modular sub-components, reducing recurring bugs and improving maintainability
- Planned and delivered 20+ new features and a redesigned workflow, reducing operational effort by ~10% compared to the previous tool version

---

#### Developer Intern · Sep 2024 - Dec 2024

- Participated in a 1.5-month training program focused on software development processes, including Scrum, Quality Management, and Security Policies
- Received technical training in Golang, Ruby on Rails, PostgreSQL, and Linux

**AI-Powered Financial Document Processor**
Contributed to the research and prototyping of an AI-based system that extracts structured data from financial documents using cloud-based OCR and language models.

- Evaluated document AI services, including Google Document AI, AWS Textract, and Azure AI Document Intelligence to determine the most effective solution for parsing financial documents
- Identified key system constraints (e.g., file size limits, format compatibility, throughput) and explored preprocessing techniques to improve OCR accuracy
- Estimated operational costs based on document volume and service limitations to guide scalable system design
- Designed and implemented a complete extraction pipeline leveraging cloud OCR + LLM APIs for parsing, normalization, and structured data generation

---

### Software Engineer (Part-time) · Aemi · Apr 2023 - Nov 2023

- Developed REST APIs using Golang, GORM and MySQL for a B2B e-commerce platform
- Collaborated in feature development and resolved bugs based on team feedback

---

## Projects

### URL Shortener · Aug 2022 - Dec 2022

- Built a URL shortening service with REST API (Gorilla/mux), then rebuilt using gRPC for better structure
- Containerized with Docker, used PostgreSQL for storage and Redis for caching
- Documented the API using Swagger

Technology: Golang, gRPC, Swagger, PostgreSQL, Redis, Docker
Link: https://github.com/ducanng/URLShortener

---

## Education

### University of Science, VNU-HCMC · Expected Graduation: June 2026

Bachelor of Science in Information Technology

---

## Skills (cập nhật trên LinkedIn)

Thêm các skills sau nếu chưa có:
- Ruby on Rails
- PostgreSQL
- Gemini AI
- Docker
- Electron.js
- Golang
- GORM
- MySQL
- SolidQueue
- GCP Document AI

Xóa hoặc giảm priority nếu không còn relevant:
- (Xem lại các skills hiện tại trên LinkedIn và loại bỏ những gì không còn phù hợp)

---

## Checklist cập nhật LinkedIn

- [ ] Cập nhật **Headline** → "Software Engineer" (nếu chưa đúng)
- [ ] Thay toàn bộ **About** section
- [ ] Cập nhật **Associate Software Developer** role → thay bullets bằng nội dung mới
- [ ] Cập nhật **Developer Intern** role → giữ 2 bullets training + giữ "AI-Powered Financial Document Processor" (thể hiện giai đoạn research/prototyping)
- [ ] Thêm **Aemi** experience (nếu chưa có)
- [ ] Cập nhật **Skills** section
- [ ] Cập nhật **Projects** section (nếu LinkedIn có featured/projects)
