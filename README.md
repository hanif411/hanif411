# Hanif Sholihin

**Full Stack Engineer**

+62 815-1624-951 · [hanifsholihin884@gmail.com](mailto:hanifsholihin884@gmail.com) · Bekasi, Indonesia

[LinkedIn](https://www.linkedin.com/in/hanifsholihin411/) ·
[GitHub](https://github.com/hanif411) ·
[Portfolio](https://www.hanifsholihin.my.id/)

---

## Summary

Full Stack Engineer who ships production systems end to end, from requirements and UAT to monitoring. Works across a nationwide multi-outlet platform (10+ production modules) with Go microservices and Next.js, and cut a government tax system's API response time from ~5-6 s to ~200 ms. Also runs AI in production: RAG, vector search, and live voice.

---

## Skills

| Category | Technologies |
| :--- | :--- |
| **Languages** | Go (Golang), TypeScript, JavaScript, SQL, Python |
| **Frontend** | React.js, Next.js, Tailwind CSS, TanStack Query, Zustand, Redux |
| **Backend & Data** | Go (Gin, GoFiber, net/http, sqlc), Node.js (Express), gRPC, REST, WebSocket, WebRTC, RabbitMQ, PostgreSQL, MySQL, MongoDB, Redis |
| **AI & LLM** | RAG, Vector Embeddings & k-NN Search, OpenAI API, Gemini API, Gemini Live |
| **DevOps** | Docker, Docker Compose, GitHub Actions (CI/CD), Nginx, Linux, Prometheus, Grafana, Loki |
| **Others** | Git/GitHub, Postman, Vercel, Figma |

---

## Work Experience

### Full Stack Engineer — PT Nusa Prima Pangan (Solaria)
`Nov 2026 – Present` · Jakarta, Indonesia

- Work across a platform of 10+ production modules (SSO portal, HRIS, accounting, operations audit, BI reporting), building microservices in Go, gRPC, PostgreSQL, and sqlc with Next.js frontends as one of two full-stack engineers reporting directly to the Head of IT.
- Built real-time chat over WebSocket, peer-to-peer voice and video calling with WebRTC, and AI-assisted triage that uses vector embeddings and k-NN search to suggest ticket category, priority, and type, integrated with Master, HRIS, and Notification services over gRPC.
- Defined a DDD-based backend standard (one repository per service, gRPC + REST, sqlc) documented as team guidelines, and manage the team's development VM.
- Gather requirements directly from internal users and run UAT to close the gap between business expectations and shipped features.

### Back End Engineer — PT Digi Sistem Solusindo
`Feb 2026 – Nov 2026` · Jakarta, Indonesia

- Optimized a legacy regional government tax system (property, hotel, and restaurant tax) whose list endpoints returned 100–1,000 records in ~5–6 s by adding pagination, database indexing, and Redis caching, bringing response time down to ~200 ms.
- Replaced slow ILIKE searches with PostgreSQL trigram (pg_trgm) indexes, accepting slower inserts as a deliberate trade-off for a read-heavy workload.
- Built Go APIs integrating with a regional bank for secure financial data exchange and reporting, and monitored production with Prometheus, Grafana, and Loki.
- Acted as a liaison between project stakeholders and the development team, collaborating with Project Managers, Team Leads, and Frontend Engineers, and used AI-assisted tooling to generate and verify unit tests.

### Full Stack Developer (Internship) — PT Dumbways Indonesia Teknologi
`Dec 2025 – Jan 2026` · Tangerang, Indonesia

- Developed scalable web applications using Go (Golang) and Next.js, implementing Redis caching and Socket.io to deliver high-performance, real-time user experiences with minimal latency.
- Architected backend systems with PostgreSQL and Prisma ORM, integrating a payment gateway and automated webhooks for secure, seamless transaction handling.
- Collaborated within a fast-paced Agile team, participating in sprint planning and rigorous code reviews via Git/GitHub to maintain strict clean code standards and system stability.

### IT & Digital Operations — Toko Imam Syafii
`Jan 2024 – Aug 2025` · Bekasi, Indonesia

- Led the migration of legacy POS systems to Odoo ERP, synchronizing complex inventory databases to maintain data integrity between stock levels and sales reports.
- Built an internal automation to upload supplier invoices, eliminating manual data entry, and optimized the WordPress site and digital catalog.
- Managed network infrastructure and hardware systems, providing remote and on-site troubleshooting to guarantee system uptime for daily operations.

---

## Education

### Dumbways Indonesia
`Sep 2025 – Nov 2025` — Full Stack Web Development Bootcamp

- Built production-style web applications with Go (Golang), Next.js, and Node.js.
- Designed and optimized relational and caching data structures with PostgreSQL, MySQL, and Redis.
- Applied Agile/Scrum methodologies and clean code practices, executing rigorous code reviews via Git/GitHub.

### SMK Negeri 3 Kota Bekasi
`Jul 2017 – Mar 2020` — Computer and Network Engineering

- Built a solid technical foundation in server administration and network infrastructure.
- **Certification:** MTCNA (MikroTik Certified Network Associate).

---

## Projects

### Educasi.id — AI-Powered Learning Platform (Founder & Developer)
[www.educasi.id](https://www.educasi.id) · `Go` `Next.js` `RabbitMQ` `Gemini Live` `OpenAI/Gemini API` `RAG` `PWA` `SumoPod`

- Built an AI learning platform (PWA) that turns a topic or source (YouTube, PDF, URL) into lessons, quizzes, flashcards, slides, podcasts, and learning videos, with a live voice tutor and a browser-sandboxed coding lab.
- Designed a RAG pipeline to generate lessons from YouTube, PDF, and web sources, and a real-time voice tutor on Gemini Live.
- Used RabbitMQ to queue long-running video rendering asynchronously; integrated the SumoPod payment gateway. Live in production with ~80 registered users.

### Bolu Delight — Food E-Commerce Platform
[ecommerce-food-sigma.vercel.app](https://ecommerce-food-sigma.vercel.app) · `Next.js` `Express.js` `MongoDB` `Zustand` `Midtrans`

- Built a full-stack food e-commerce platform covering product browsing and checkout, with a Next.js storefront on top of an Express.js and MongoDB API.
- Integrated the Midtrans payment gateway and secure webhooks to update order status in real time.

### Home Server Infrastructure & CI/CD Pipeline
`Proxmox VE` `LXC` `Docker Compose` `GitHub Actions` `Nginx`

- Architected a personal home lab on Proxmox VE using LXC containers for application hosting with strict service isolation.
- Automated deployment workflows with GitHub Actions and Docker Compose, and configured Nginx reverse proxies for SSL/TLS traffic management.

---

## GitHub Stats

![Streak](https://streak-stats.demolab.com?user=hanif411&theme=default)
![Activity Graph](https://activity-graph.vercel.app/graph?username=hanif411&theme=github)

![Visitors](https://komarev.com/ghpvc/?username=hanif411)
