<div align="center">
  <img width="100%" alt="Yashasvi Gupta — Backend Engineer" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:173B2B,100:6DB33F&height=220&section=header&text=Yashasvi%20Gupta&fontSize=48&fontColor=E6EDF3&animation=fadeIn&fontAlignY=38&desc=Java%20Backend%20Engineer%20%7C%20Distributed%20Systems&descAlignY=60" />
  <img alt="Engineering focus" src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&pause=1200&color=6DB33F&center=true&vCenter=true&width=650&lines=Java+Backend+Developer+%40+TCS;Spring+Boot+%7C+Microservices+%7C+Kafka;Secure+APIs+%7C+Distributed+Systems;Building+Scalable+and+Reliable+Backend+Systems" />

  **Java · Spring Boot · Microservices · Kafka · Redis · AWS**

  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/yashasvigupta11)
  [![Portfolio](https://img.shields.io/badge/Portfolio-173B2B?style=for-the-badge&logo=netlify&logoColor=white)](https://portfolioyashasvi11.netlify.app/#main)
  [![LeetCode](https://img.shields.io/badge/LeetCode-0D1117?style=for-the-badge&logo=leetcode&logoColor=FFA116)](https://leetcode.com/u/gyashasvi85/)
  [![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gyashasvi85@gmail.com)

  [![AWS Certified Developer Associate](https://img.shields.io/badge/AWS-Certified%20Developer%20Associate-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)](https://www.credly.com/badges/1a4d33c3-8eea-4efd-ad69-e15927c7ef03/linked_in_profile)
  ![Location](https://img.shields.io/badge/Location-Noida%2C%20India-6DB33F?style=flat-square)
  ![Profile views](https://komarev.com/ghpvc/?username=yashgupta3538&style=flat-square&color=6DB33F)
</div>

## 👨‍💻 About Me

I'm a **System Engineer (Java Backend Developer) at Tata Consultancy Services**, building secure, scalable and maintainable enterprise backend systems since January 2025.

My work spans microservice architecture, event-driven processing, API security, database performance, observability and CI/CD automation. I enjoy translating engineering challenges into reusable backend components and measurable performance improvements.

- Currently working with **Java 17, Spring Boot 3+, Spring Cloud, Kafka, PostgreSQL and Redis**.
- AWS Certified Developer – Associate (DVA-C02).
- Interested in distributed systems, high availability, system design and backend infrastructure.
- Open to Java Backend / Software Engineer opportunities.

## 📈 Engineering Impact

<div align="center">

| 15+ | 50+ | ~30% |
| :---: | :---: | :---: |
| Production microservices | REST APIs | API response-time improvement |
| **80%+** | **Up to 50%** | **85%+** |
| Fewer code-style violations | Less debugging time | Test coverage |
| **1,000+** | **4h → 20min** | **40%** |
| Notifications per batch | Deployment time | Less manual release effort |

</div>

## 🛠️ Technology Stack

| Domain | Technologies |
| :--- | :--- |
| Languages | Java 8/17, C++, SQL |
| Backend | Spring Boot, Spring MVC, Spring Cloud, Spring Security, Spring Data JPA, Hibernate, AOP |
| Data & Messaging | Apache Kafka, PostgreSQL, Oracle SQL, Redis, HikariCP |
| Cloud & DevOps | AWS EC2, S3, Lambda, EBS, Docker, Jenkins, Maven, CI/CD |
| Observability | ELK Stack, AOP logging, request tracing |
| Quality & Testing | JUnit, Mockito, JMeter, SonarQube, Checkstyle, Spotless |
| Architecture | Microservices, distributed systems, event-driven architecture, REST, JWT, idempotency, rate limiting, fault tolerance |
| Engineering Practices | HLD, LLD, SOLID, design patterns, DSA, Git, Agile/Scrum, Jira, Confluence |

<div align="center">
  <img alt="Technology icons" src="https://skillicons.dev/icons?i=java,cpp,spring,kafka,postgres,redis,aws,docker,jenkins,maven,git,github,postman&theme=dark&perline=7" />
</div>

## 💼 Professional Experience

### Tata Consultancy Services — System Engineer (Java Backend Developer)
**January 2025 – Present · Noida, India**

- **Microservices:** Engineered and maintained 15+ production services supporting 50+ REST APIs and enterprise integrations.
- **Modernization:** Led Java 8 → 17 and Spring Boot 2.x → 3.x migrations, introducing automated quality gates and reducing code-style violations by 80%+.
- **Configuration:** Centralized dependencies and environment-specific configuration using Maven Parent POM and Spring Cloud Config Server.
- **Performance:** Optimized PostgreSQL queries, schemas, Redis caching and HikariCP connection pooling, improving API response times by approximately 30%.
- **Observability:** Built a reusable AOP logging library integrated with ELK, reducing debugging and issue-analysis time by up to 50%.
- **Event-driven systems:** Developed a Kafka-based, idempotent email notification service using JavaMailSender and SMTP with retry and recovery, processing 1,000+ notifications per batch.
- **Security:** Centralized Spring Security and JWT authentication at Spring Cloud Gateway, securing 50+ REST endpoints.
- **CI/CD:** Automated builds, tests and deployments using Jenkins, Docker and SonarQube, reducing manual release effort by 40% and deployment time from 4 hours to 20 minutes.
- **Testing:** Maintained 85%+ unit/integration test coverage using JUnit and Mockito.
- **Collaboration:** Worked in a 50-member Agile/Scrum team alongside architects, business analysts and QA engineers.

## 🏗️ Backend Engineering in Practice

> Simplified conceptual diagrams of engineering work; not internal production topology or proprietary source code.

<details open>
<summary><b>01 — Event-driven notification system</b></summary>

<br />

```mermaid
flowchart LR
    P[Producer] --> K[Apache Kafka]
    K --> N[Notification Service]
    N --> I{Idempotency check}
    I -->|New event| S[JavaMailSender / SMTP]
    I -->|Already processed| D[Skip duplicate]
    S -->|Failure| R[Retry / Recovery]
    R --> N
```

**Engineering focus:** asynchronous processing, duplicate prevention, retry and failure recovery; 1,000+ notifications per batch.

</details>

<details>
<summary><b>02 — Centralized API security</b></summary>

<br />

```mermaid
flowchart LR
    C[Client] --> G[Spring Cloud Gateway]
    G --> A{JWT validation}
    A -->|Valid| M[Downstream Microservices]
    A -->|Invalid| E[Reject request]
```

**Engineering focus:** centralized authentication, authenticated request propagation and consistent security across 50+ REST endpoints.

</details>

<details>
<summary><b>03 — Third-party API access management</b></summary>

<br />

```mermaid
flowchart LR
    C[External Client] --> F[API Security Filter]
    F --> V{Client ID and API key valid?}
    V -->|Yes| P{API and data permissions}
    P -->|Allowed| A[Protected API]
    V -->|No| R[Reject]
    P -->|Denied| R
    L[Key refresh and revocation] -.-> V
```

**Engineering focus:** client identification, API key validation, client-specific endpoint and data permissions, credential refresh and revocation.

</details>

## 🚀 Featured Open-Source Project

### [Token Bucket Rate Limiter](https://github.com/yashgupta3538/springboot-rate-limiter)

A Java and Spring Boot service designed to protect backend APIs from traffic spikes using the Token Bucket algorithm.

```mermaid
flowchart LR
    C[Client Request] --> B{Token available?}
    B -->|Yes| A[Allow request]
    B -->|No| R[HTTP 429 Too Many Requests]
    T[Token refill] --> B
```

- Enforces **100 requests per second per client**.
- Validated with Apache JMeter, sustaining 100 RPS with low latency during load testing.
- Rejects requests that exceed the configured limit.

**Stack:** Java · Spring Boot · Redis · Token Bucket · Apache JMeter

[![Source code](https://img.shields.io/badge/View%20Source%20Code-173B2B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yashgupta3538/springboot-rate-limiter)

## 🏆 Certifications & Recognition

| Recognition | Details |
| :--- | :--- |
| ☁️ AWS Certified Developer – Associate | [Verify credential (DVA-C02)](https://www.credly.com/badges/1a4d33c3-8eea-4efd-ad69-e15927c7ef03/linked_in_profile) |
| 🏅 Technical Excellence Award | Tata Consultancy Services |
| ⭐ Star of the Month | Three-time recipient at TCS |
| 🏅 On the Spot Award | Tata Consultancy Services |
| 💻 HackerRank | [Gold: Java & Problem Solving · Silver: SQL](https://www.hackerrank.com/profile/Yashasvi_Gupta) |

**Education:** B.Tech in Computer Science, Kurukshetra University (2020–2024) · CGPA: 8.76/10

## 📊 GitHub Activity

<div align="center">
  <img width="48%" alt="GitHub statistics" src="https://github-readme-stats.shion.dev/api?username=yashgupta3538&show_icons=true&theme=transparent&hide_border=true&title_color=6DB33F&icon_color=6DB33F" />
  <img width="48%" alt="Most used repository languages" src="https://github-readme-stats.shion.dev/api/top-langs/?username=yashgupta3538&layout=compact&theme=transparent&hide_border=true&title_color=6DB33F" />
  <br />
  <img width="65%" alt="GitHub contribution streak" src="https://streak-stats.demolab.com/?user=yashgupta3538&theme=dark&hide_border=true&ring=6DB33F&fire=6DB33F&currStreakLabel=6DB33F" />
</div>

## 🎯 Currently Exploring

```yaml
system_design:
  - Distributed systems and high availability
  - Low-level design, design patterns and SOLID
  - Caching strategies and scalable API design
backend_engineering:
  - Advanced Kafka and event-driven architecture
  - Cloud-native services and reliability engineering
  - API security and performance optimization
problem_solving:
  - Data structures and algorithms
  - Practical engineering projects
```

<div align="center">

### Let's connect and build reliable systems.

[LinkedIn](https://linkedin.com/in/yashasvigupta11) · [Portfolio](https://portfolioyashasvi11.netlify.app/#main) · [LeetCode](https://leetcode.com/u/gyashasvi85/) · [Email](mailto:gyashasvi85@gmail.com)

*Building scalable systems, one service at a time.*

<img width="100%" alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:6DB33F,50:3A7D44,100:0D1117&height=110&section=footer" />
</div>
