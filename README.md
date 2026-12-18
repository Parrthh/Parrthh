<h1 align="center">Hi, I'm Parth Kharkar 👋</h1>

<p align="center">
  <strong>Software Engineer | Full-Stack & Backend Systems | Cloud | Applied AI</strong>
</p>

<p align="center">
  I build software that connects reliable systems, intuitive applications, and practical artificial intelligence.
</p>

<p align="center">
  <a href="https://parthkharkar.com/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-24292f?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/parrthhkharkar/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/Parrthh?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-24292f?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

## About me

I'm Parth Kharkar, a software engineer with 3+ years of experience across full-stack development, backend engineering, cloud computing, and applied artificial intelligence. I hold a Master's degree in Electrical and Computer Engineering with a specialization in Software Engineering from Rutgers University.

My work spans the full software development lifecycle — from understanding product requirements and making architectural decisions to writing APIs, designing databases, building user interfaces, integrating AI models, and deploying applications. I particularly enjoy solving problems involving distributed workflows, data consistency, automation, and the integration of large language models into useful products.

I currently work at Rutgers University's Institute for Health, Health Care Policy and Aging Research, where I develop healthcare and research software, lead technical initiatives, and collaborate with researchers and developers to turn real-world requirements into usable applications.

| My focus | What I work on |
| :--- | :--- |
| **Backend engineering** | REST APIs, microservices, asynchronous processing, database design, authentication and authorization |
| **Full-stack development** | Responsive applications, React, TypeScript, Next.js, Node.js, and end-to-end integrations |
| **Cloud & infrastructure** | AWS serverless architecture, cloud databases, deployment pipelines, infrastructure as code |
| **Artificial intelligence** | LLM integration, AI-assisted workflows, prompt engineering, machine learning, evaluation |
| **Distributed systems** | Event-driven architecture, workflow orchestration, consistency, idempotency, and failure recovery |

## Professional experience

### Rutgers University — Institute for Health, Health Care Policy and Aging Research (IFH)
**Software engineering & research technology | October 2024 – Present**

I develop software and technical solutions that support digital health, healthcare innovation, and research operations.

- **SATHI — AI-powered diabetes prevention platform:** Lead development of the consumer application and contribute to the provider-facing application, which uses generative AI to draft personalized health recommendations for review.
- **Architecture and backend engineering:** Design REST APIs, PostgreSQL data models, authentication flows, and AWS-based application components, including API Gateway, Lambda, RDS, and Bedrock.
- **Technical leadership:** Coordinate development priorities, system design discussions, implementation planning, technical documentation, and collaboration across a multidisciplinary project team.
- **Research workflow automation:** Develop Python and SharePoint-based tools for document processing, revision tracking, audit records, and streamlined analytic workflows.
- **Research platforms:** Build and maintain responsive websites and data discovery tools, including the Center for Climate, Health and Healthcare website, Geospatial Data Hub, and US Flood Exposure Explorer.

### The Daily Targum
**Full Stack Developer | July 2023 – May 2024**

- Built responsive editorial and content-management interfaces with React and TypeScript, integrated with Node.js REST APIs and MySQL.
- Improved backend data access through SQL query optimization, indexing, and API refinements.
- Automated build and testing workflows using GitHub Actions and worked on end-to-end application functionality.

## Selected engineering results

| 1,985 orders | 51,664 incidents | 5/5 benchmark bugs |
| :---: | :---: | :---: |
| Recorded in distributed order platform load tests; all five correctness assertions passed. | Processed across three incident pipeline load-test runs with no lost or duplicate incident summaries. | Passed tests in both cold and warm debugging benchmark runs; warm run required zero Claude API calls. |

These are results from my public project benchmarks, not production traffic or clinical outcomes. See individual repositories for test methods and limitations.

## Featured projects

### [Distributed Order Management & Fulfillment Platform](https://github.com/Parrthh/Distributed-Order-Management-Fulfillment-Platform)
**Distributed systems · Backend architecture · Reliability engineering**

An event-driven platform demonstrating how order, inventory, payment, and fulfillment services coordinate across distributed transactions.

- Four independently deployable FastAPI microservices communicate using Apache Kafka.
- Saga orchestration coordinates business workflows and compensating actions when failures occur.
- Transactional outbox and idempotent consumers handle message retries and duplicate delivery.
- PostgreSQL conditional inventory updates prevent overselling under concurrency; Redis provides an idempotency fast path.
- Unit, integration, concurrency, chaos, and k6 load tests validate system behavior.

**Stack:** Python, FastAPI, Kafka, PostgreSQL, Redis, Docker, k6

### [AI Incident Intelligence Platform](https://github.com/Parrthh/AI-Incident-Intelligence-Platform)
**Applied AI · Observability · Reliable event processing | In development**

A self-hostable incident intelligence copilot designed to turn operational alerts into evidence-backed root-cause hypotheses.

- Designed around alert ingestion, service dependency correlation, and evidence collection from observability systems.
- Uses background processing with Redis Streams, transactional outbox patterns, and idempotent consumers.
- Load tests with a stub LLM sustained 125–175 alerts per second on a 4-vCPU CI runner, depending on available CPU.
- Working toward evidence-grounded LLM reasoning, incident similarity, and reproducible root-cause evaluation.

**Stack:** Python, FastAPI, PostgreSQL, pgvector, Redis, Gemini, Docker, Prometheus, GitHub Actions

### [AI Debug Assistant](https://github.com/Parrthh/AI-Debug-Assistant)
**Generative AI · Developer tools · Human feedback**

An AI-assisted debugging pipeline that analyzes bugs, generates fixes, runs tests, and learns from prior fixes and developer preferences.

- Integrates Claude for code analysis and fix generation.
- Stores reusable fixes and preferences in a two-level SQLite-backed memory system.
- On a five-bug repeated benchmark, the warm run reduced Claude API calls from five to zero and average resolution time from 4.05 to 3.03 seconds.

**Stack:** Python, Claude API, SQLite, LLMs

### [Recall — DSA & System Design Learning Platform](https://github.com/Parrthh/Recall-Learning-Platform)
**Full-stack development · Learning tools · Authentication**

A unified platform for learning data structures, algorithms, and system design through theory, reusable patterns, practice questions, and progress tracking.

- Includes a topic library, progressively revealed hints, practice tracking, and review scheduling.
- Uses PostgreSQL and Prisma for data persistence, Auth.js for authentication, and automated unit, integration, and end-to-end tests.

**Stack:** TypeScript, Next.js, Tailwind CSS, PostgreSQL, Prisma, Auth.js, Vitest, Playwright

### [Last-Mile Delivery Delay Intelligence](https://github.com/Parrthh/Delhivery-delay-intelligence)
**Machine learning · Data engineering · Operational analytics**

An end-to-end AI/ML certification capstone simulating a logistics team's decision-making using synthetic shipment data.

- Combines data cleaning, exploratory analysis, feature engineering, and model training.
- Estimates delivery duration with regression, identifies at-risk shipments with classification, and segments operational hubs using clustering.
- Packages a model and scoring workflow to generate operational action lists for new shipments.

**Stack:** Python, pandas, scikit-learn, regression, classification, clustering

### More projects

| Project | Overview |
| :--- | :--- |
| [**FinTrack**](https://github.com/Parrthh/FinTrack-A-Financial-Platform) | Read-only financial market intelligence platform built with Next.js, FastAPI, PostgreSQL, and free-tier infrastructure. In development. |
| [**Personal Portfolio**](https://github.com/Parrthh/Parth-Personal-Website) | React and Three.js portfolio with AWS CDK infrastructure, S3, CloudFront, a serverless contact form, and automated deployment. [Visit the site](https://parthkharkar.com/). |

## What I'm building and exploring

- **Distributed workflow orchestration** — exploring a full-stack workflow engine with dependency-aware task scheduling, asynchronous execution, retries, Kafka, Redis, and real-time monitoring.
- **AI-powered digital health** — building application workflows, secure API integrations, and human-reviewed generative AI experiences.
- **Production-minded AI systems** — exploring tool use, retrieval-augmented generation, model evaluation, observability, and reliable AI integrations.
- **System design** — deepening my understanding of scalability, data consistency, caching, message delivery, and resilient distributed services.

## Technical toolkit


**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

**Backend & frontend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white)

**Data, cloud & infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**AI & machine learning**

![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

## Additional tools & practices

| Area | Technologies and practices |
| :--- | :--- |
| Languages & web | Python, TypeScript, JavaScript, SQL, C++, PHP, HTML, CSS, responsive design |
| Backend | FastAPI, Node.js, REST APIs, API integration, JWT, role-based access, OAuth |
| Frontend | React, Next.js, Tailwind CSS, WordPress |
| Databases | PostgreSQL, MySQL, SQLite, MongoDB, Redis, Prisma |
| Cloud | AWS (Lambda, API Gateway, S3, RDS, IAM, Cognito, SES, CloudFront, Bedrock, CDK), Google Cloud |
| Infrastructure | Docker, Kafka, GitHub Actions, Git, CI/CD |
| AI/ML | Claude API, Gemini, Amazon Bedrock, prompt engineering, LLM integration, scikit-learn, pandas |
| Quality & observability | pytest, Playwright, k6, Prometheus, API testing, integration and end-to-end testing |

## How I approach engineering

- Start with the user problem, then design the architecture around the actual requirements.
- Make systems maintainable through clear interfaces, structured data models, and documentation.
- Design for failure: consider retries, duplicate messages, timeouts, observability, and recovery.
- Validate decisions with automated tests, reproducible benchmarks, and measurable evidence.
- Treat AI output as something to evaluate, not simply trust; build human review into workflows when appropriate.

## Education & certification

| Institution | Qualification |
| :--- | :--- |
| **Rutgers University** · New Brunswick, NJ | M.S., Electrical and Computer Engineering — Software Engineering (2022–2024); GPA: 3.89/4.00 |
| **Vivekanand Education Society's Institute of Technology** · Mumbai | B.E., Electronics Engineering (2018–2022); CGPA: 8.56/10 |
| **E&ICT Academy, IIT Roorkee** | Artificial Intelligence and Machine Learning Certification Program (2026) |

**Graduate coursework:** Software Engineering, Cloud Computing & Big Data, Database Systems, Introduction to Deep Learning, Data Structures & Algorithms, and Computer Architecture.

## Let's connect

I'm interested in opportunities and collaborations involving software engineering, full-stack and backend development, cloud-based systems, distributed architecture, and applied AI.

If you're building a meaningful product or working on an interesting engineering problem, I'd love to connect.

<p align="center">
  <a href="https://parthkharkar.com/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/parrthhkharkar/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/Parrthh?tab=repositories"><strong>Explore my repositories</strong></a>
</p>
