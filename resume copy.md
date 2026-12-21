<!-- The (first) h1 will be used as the <title> of the HTML page -->

# Nguyen Duc An

<!-- The unordered list immediately after the h1 will be formatted on a single
line. It is intended to be used for contact details -->

- <ngducan.swe@mail.com>
- (84) 819-394-076
- 6 District, Ho Chi Minh City
<!-- - [richardhendricks.example.com](http://richardhendricks.example.com) -->

<!-- The paragraph after the h1 and ul and before the first h2 is optional. It
is intended to be used for a short summary. -->

<!-- CEO and Software Engineer with knowledge of applied information theory,
including optimizing lossless compression schema of both the length-limited and
adaptive variants. -->

## Experience

<!-- You have to wrap the "left" and "right" half of these headings in spans by
hand -->

### <span>Intership Software Engineer, Aemi</span> <span>Apr 2023 -- Nov 2023</span>

**AEMI** is a B2B e-commerce platform that connects cosmetic shop owners with trusted brands and suppliers.  
It was my first real-world experience and a great environment where I gained hands-on skills in both software development and soft skills.

- Built and updated REST APIs using GORM and MySQL
- Received tasks, fixed bugs, and added new features based on team requests
- Worked with other team members to understand requirements and deliver solutions
- Improved communication, teamwork, and learned from different working styles

### <span>Associate Developer, Bestarion</span> <span>Sep 2024 -- Current</span>

**Bestarion** là công ty cung cấp dịch vụ phát triển phần mềm và quy trình phát triển chuẩn hóa theo Agile/Scrum.

- Tham gia chương trình đào tạo 1.5 tháng về quy trình phát triển phần mềm (Scrum, Quality Management, Security Policy), được đào tạo về công nghệ: Golang, Ruby on Rails, PostgreSQL, Linux

---

#### <span>QBO AI Integration Tool</span> <span>Oct 2024 – Current</span>

**Description:** Dự án xây dựng công cụ hỗ trợ phòng ban kế toán xử lý sao kê tài chính bằng cách tích hợp AI (Google Document AI & OpenAI API).
Mục tiêu là tự động hóa việc trích xuất dữ liệu từ PDF, hình ảnh, biểu mẫu tài chính và chuyển đổi thành định dạng có cấu trúc.

**Team size:** 11 thành viên (frontend, backend, QA, AI)

**Role:** AI Integration Developer

- **Nghiên cứu tính khả thi & phân tích chi phí**

  - Phân tích tính năng **Google Document AI** và so sánh với các dịch vụ tương tự
    - Giới hạn GCD: file size (số trang, kích cỡ, dung lương file), rate limit
    - Có thể năng cao DPI file để có kết quả tốt hơn
    - Có thể sử dụng thêm cách nào cho kết quả tốt hơn
  - Tính toán chi phí sử dụng theo volume tài liệu và mức độ phù hợp

- **Thiết kế & triển khai pipeline trích xuất dữ liệu** cho chứng từ kế toán (bank statements, checks) bằng **Google Document AI (Form Parser)** và **OpenAI gpt‑4o**.

  - Lập báo cáo đánh giá, chủ động phân tích và thiết kế để đề xuất kiến trúc hệ thống tích hợp

- **Triển khai mô-đun Google Document AI:**

  - Xử lý batch/online API, parse kết quả từ GCD JSON
  - Xử lý dữ liệu các lỗi OCR
  - Trích xuất thông tin từ bảng biểu theo các rule đặc thù từng ngân hàng
  - Kết hợp highlight và bounding box để kiểm tra kết quả AI trả về
  - Tối ưu quy trình xử lý dữ liệu đầu ra từ GCD để giảm lỗi OCR và tăng độ chính xác đầu ra

- **Nâng cao và phát triển quy trình tự đông hóa**

  - Tích hợp dữ liệu từ QBO Desktop, thực hiện hệ thống mapping dữ liệu có sẵn
  - Dùng AI để phân tích dữ liệu và đề xuất dữ liệu phù hợp
  - Tìm hiểu các solution về AI, thiết kế mô hình tận dụng AI tiết kiệm chi phí
  - Tạo ra hiệu quả và nâng cao hiệu suất làm việc

- **Phối hợp với team & mentor:**

  - Review thiết kế, nhận feedback và cập nhật
  - Tham gia đầy đủ quy trình Agile: daily scrum, sprint planning, QA testing, release & approval
  - Viết tài liệu kỹ thuật (Design doc, test case) và trình bày tiến độ với mentor/team backend

- **Kết quả:**

  - Tự động hoá **90 %** khối lượng nhập liệu tay (\~500 trang/ngày).
  - **Độ chính xác 95 %** trên tập kiểm thử 200 trang/5 ngân hàng (đo bằng QA log).
  - Giảm **thời gian xử lý** từ 3 giờ → **<15 phút** / hồ sơ lớn nhờ batch 24 h & song song hoá.

**Tech stack:** Google Document AI, Ruby on Rails, ReactJS (Tailwind), PostgreSQL, Nginx, Passenger

---

#### <span>AI-Powered Accounting Automation</span> <span>Oct 2024 – Present</span>

**Description:** A tool designed to assist the accounting department in processing financial statements by integrating AI services such as **Google Document AI** and **OpenAI API**.
The goal is to automate the extraction of structured data from PDFs, images, and financial forms.

**Team size:** 11 thành viên (frontend, backend, QA, AI)

**Role:** AI Integration Developer

- **Feasibility Research & Cost Analysis**

  - Analyzed the capabilities of **Google Document AI** and compared them with similar services
  - Estimated usage costs based on document volume and alignment with business needs

- Designed and implemented end-to-end data extraction pipeline using **Google Document AI (Form Parser)** and **OpenAI gpt‑4o**

- **Developed the Google Document AI module:**

  - Built batch/online OCR API in Ruby on Rails
  - Parsed JSON to extract bank statement fields across 5+ bank formats
  - Handled OCR errors and normalized inconsistent data fields
  - Applied custom parsing rules for table extraction depending on each bank’s layout
  - Used bounding boxes and highlight features to enable visual result inspection
  - Optimized post-processing pipeline to reduce OCR errors and improve overall accuracy

- **Enhanced and extended automation process:**

  - Integrated data with **QuickBooks Desktop**, designed data mapping system from extracted content
  - Applied AI to analyze historical data and suggest appropriate mappings
  - Researched alternative AI solutions and designed a cost-efficient architecture
  - Improved accuracy and reduced human workload through smarter automation

- **Team collaboration & development process:**

  - Participated in code reviews, received feedback from mentor, and updated solutions accordingly
  - Actively involved in Agile processes: daily scrums, sprint planning, QA testing, release, and approvals
  - Wrote technical documentation (design docs, test cases) and presented progress to the team

- **Achievements:**

  - Automated **90%** of manual data entry (\~500 pages/day)
  - Achieved **95% accuracy** on a QA-verified test set (200 pages from 5 major banks)
  - Reduced processing time from 3 hours to **under 15 minutes** per large financial file by batching and parallel execution

## **Technology:** Google Document AI, Ruby on Rails, ReactJS (Tailwind), PostgreSQL, Nginx, Passenger

---

#### <span>AI-Powered Accounting Automation</span> <span>Oct 2024 – Present</span>

**Description:** A tool designed to assist the accounting department in processing financial statements by integrating AI services such as **Google Document AI** and **OpenAI API**.
The goal is to automate the extraction of structured data from PDFs, images, and financial forms.

**Team size:** 11 thành viên (frontend, backend, QA, AI)

**Role:** AI Integration Developer

- Developed a document processing system to help accountants extract structured data from PDFs (bank statements, checks).
- Designed a full pipeline using **Google Document AI (Form Parser)** & **OpenAI gpt-4o** for OCR, parsing, validation, and normalization.
- Built batch/online APIs, handled parsing of 5+ bank formats, visualized outputs with **bounding box highlights**.
- Integrated with QuickBooks Desktop and applied AI to map extracted fields to accounting schemas.
- Actively participated in Agile workflow, wrote test cases & technical documentation.
- Achieved **90% automation**, **95% accuracy**, and reduced processing time from 3 hours → **<15 minutes** per case.

**Technology:** Google Document AI, Ruby on Rails, ReactJS (Tailwind), PostgreSQL, Nginx, Passenger

---

### <span>QBO AI Document‑Processing Tool</span> <span>Sep 2024 – Dec 2024</span>

> **Vai trò:** _AI Integration Developer_ (7 dev, 4 QA, Scrum 1‑week sprints)

- **Thiết kế & triển khai pipeline trích xuất dữ liệu** cho chứng từ kế toán (bank statements, checks) bằng **Google Document AI (Form Parser)** và **OpenAI gpt‑4o**.
- **Nghiên cứu khả thi & phân tích chi phí** ➜ đề xuất kiến trúc batch/online, tối ưu giới hạn ≤ 100 trang / file; được mentor & PM phê duyệt.&#x20;
- **Xây dựng mô‑đun** xử lý: upload → GCS → Document AI → parse JSON → chuẩn hoá schema; tự động gộp 4 file JSON/20 trang thành dataset duy nhất.
- **Tích hợp vào Ruby on Rails backend** (API REST) & ReactJS dashboard; hiển thị _bounding‑box highlight_ và _confidence score_ cho người dùng kiểm tra.&#x20;
- **Kết quả:**

  - Tự động hoá **90 %** khối lượng nhập liệu tay (\~500 trang/ngày).
  - **Độ chính xác 95 %** trên tập kiểm thử 200 trang/5 ngân hàng (đo bằng QA log).
  - Giảm **thời gian xử lý** từ 3 giờ → **<15 phút** / hồ sơ lớn nhờ batch 24 h & song song hoá.

- **Tech stack:** Golang · Ruby on Rails · Google Document AI · OpenAI gpt‑4o · PostgreSQL · GCS · Docker · Nginx · Passenger.

Sau khi bổ sung, CV của bạn sẽ cho nhà tuyển dụng thấy:

- Bạn **biết thiết kế giải pháp AI thực chiến**, không chỉ toy‑project.
- Có kinh nghiệm **cloud + Golang + Rails** và **quy trình Agile chuẩn**.
- Đưa ra **con số định lượng** – yếu tố then chốt giúp CV nổi bật trong 10 giây đầu tiên.

### <span>QBO Management Tool</span> <span>Jan 2025 – Current</span>

**Description:** Dự án xây dựng công cụ hỗ trợ phòng ban kế toán quản lý công việc như nhận task từ email, quản lý task, hỗ trợ quản lý báo cáo theo tuần, theo tháng.

**Team size:** 2

**Role:** Associate Developer

- Thu thập yêu cầu phát triển từ người dùng
- Từ yêu cầu đóng góp ý kiến và ý tưởng cải thiện tính năng
- Viết tài liệu về requirement
- Thiết kế UI
- Thực hiện thêm tính năng mới
- Nâng cấp tính năng cũ
- Fix bug
- Viết code cùng với testcase
- Làm việc theo quy trình agile/scrum
- Phát triển kỹ năng làm việc nhóm, kỹ năng giao tiếp, kỹ năng quản lý thời gian, kỹ năng viết tài liệu

## Projects

### <span>URL Shortener</span> <span>Aug 2022 -- Current</span>

**URL Shortener** is a service that allows users to shorten URLs and choose between gRPC or JSON responses.

- Initially built a REST API using Gorilla/mux, containerized with Docker, and used PostgreSQL for data storage
- Later rebuilt the system (July 13–31, 2022) using gRPC and Swagger for better structure and documentation
- Generated service code from .proto files and implemented APIs with Gin and Swagger for gRPC documentation
- Improved performance by learning and applying caching techniques with Redis

**Technology:** Golang, gRPC, Swagger, PostgreSQL, Redis, Docker

**Link:** [https://github.com/ducanng/URLShortener](https://github.com/ducanng/URLShortener)

## Education

### <span>University of Science, BA Information Technology</span> <span>2020 -- 2024</span>

- GPA 2.9

## Career Objective

**Short-term:** My immediate goal is to gain hands-on experience and enhance my skills to handle tasks efficiently and accurately. I aim to learn from my colleagues and tackle challenging projects to improve my capabilities.

**Long-term:** Over the next two years, I aim to become a more proficient Middle Software Engineer by taking on more responsibility and contributing to complex projects. Further, develop my expertise, consistently deliver high-quality work, and actively contribute to the team's success. Ultimately, my goal is to be an asset to the organization, helping it achieve its goals while continuously improving my skills and knowledge.

## Skills

- Operating systems: Linux, Windows
- Database: MySQL, PostgreSQL
- Web security: XSS, CSRF, SQL Injection, Cross-Site Scripting
- Web development frameworks: React, Rails, Gin, Gorilla
- Web development libraries: jQuery, Bootstrap
- Sources control: Git
- Web development languages: Ruby, JavaScript, TypeScript, Go
