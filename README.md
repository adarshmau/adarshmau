<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&amp;color=0:071124,50:1756B3,100:38BDF8&amp;height=280&amp;section=header&amp;text=Adarsh%20Maurya&amp;fontSize=52&amp;fontColor=FFFFFF&amp;animation=fadeIn&amp;fontAlignY=42" width="100%" alt="Adarsh Maurya" />

# Java Full Stack Developer

**Microservices Architecture · Agentic AI & Intelligent Automation**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=20&amp;pause=1100&amp;color=4285F4&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=Building+Java+%26+Spring+Boot+Applications;Designing+Distributed+Systems;Exploring+Agentic+AI+%26+Spring+AI;Design.+Develop.+Deploy.+Innovate." alt="Animated developer focus areas" />

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-2563EB?style=for-the-badge)
![AI](https://img.shields.io/badge/Exploring_Agentic_AI-7C3AED?style=for-the-badge)

[![Repositories](https://img.shields.io/badge/Explore_Projects-0969DA?style=for-the-badge&logo=github&logoColor=white)](https://github.com/adarshmau?tab=repositories)
[![Featured Project](https://img.shields.io/badge/Featured-SaaS_Ecommerce-0F766E?style=for-the-badge)](https://github.com/adarshmau/saas-ecommerce)

</div>

---

## 01 / About me

I am a Java developer with a backend-first approach to full stack application development. I enjoy designing maintainable services, building secure REST APIs, working with relational databases, and understanding how distributed applications operate.

I am expanding my frontend and AI engineering skills through practical projects, with a focus on React, event-driven architecture, Spring AI, and intelligent automation.

| Full Stack Development | Microservices Architecture | Agentic AI |
| :--- | :--- | :--- |
| Java, Spring Boot, REST APIs | API Gateway, service discovery, independent services | Exploring AI agents, tool calling, and human-reviewed workflows |
| PostgreSQL and web application development | Docker-based development environments | Learning Spring AI and LLM integration |

## 02 / Technology ecosystem

### Languages & backend

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![REST](https://img.shields.io/badge/REST_APIs-0969DA?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-334155?style=for-the-badge)

### Data & distributed systems

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-1756B3?style=for-the-badge)
![API Gateway](https://img.shields.io/badge/API_Gateway-334155?style=for-the-badge)
![Eureka](https://img.shields.io/badge/Eureka-334155?style=for-the-badge)

### Build tools & developer workflow

![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-111827?style=for-the-badge&logo=intellijidea&logoColor=white)

### Expanding my skills

![React](https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-7C3AED?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS_EC2-232F3E?style=for-the-badge)

## 03 / Selected projects

| Project | Engineering focus | Status |
| :--- | :--- | :--- |
| Logistics & Shipment Platform | Spring Boot, microservices, service discovery, PostgreSQL, Docker | Development project |
| [SaaS E-Commerce](https://github.com/adarshmau/saas-ecommerce) | Java backend, REST APIs, commerce workflows | Repository available |
| Lokai Infotech | Independent full stack website, security, deployment | Personal project |
| FinRecon AI | Financial reconciliation, intelligent automation, agent workflows | Planned / exploration |

[View all repositories →](https://github.com/adarshmau?tab=repositories)

## 04 / Architecture focus

An illustrative architecture for the kind of distributed applications I build and study:

```mermaid
flowchart TD
    UI[Web Client] --> GW[API Gateway]
    GW --> U[User Service]
    GW --> O[Order Service]
    U --> UD[(User Database)]
    O --> OD[(Order Database)]
    U -. Registration .-> SD[Service Discovery]
    O -. Registration .-> SD
    GW -. Discovery .-> SD
    classDef core fill:#1756b3,stroke:#60a5fa,color:#ffffff
    classDef data fill:#163b55,stroke:#38bdf8,color:#ffffff
    class UI,GW,U,O,SD core
    class UD,OD data
```

## 05 / AI engineering lab

**Exploring the intersection of Java enterprise development and intelligent software.**

My learning roadmap includes Spring AI, LLM integration, retrieval-augmented generation (RAG), tool calling, structured outputs, and evaluation of agent workflows.

Conceptual AI workflow — a planned learning architecture, not a deployed integration:

```mermaid
flowchart LR
    R[Request] --> A[Spring AI Application]
    A --> M[Language Model]
    M --> T[Approved Tools]
    T --> V[Validation]
    V --> H[Human Review]
    H --> F[Result]
    classDef ai fill:#49328a,stroke:#a78bfa,color:#ffffff
    class A,M,T,V,H ai
```

### AI-assisted development

![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge) ![Copilot](https://img.shields.io/badge/GitHub_Copilot-181717?style=for-the-badge&logo=githubcopilot&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge) ![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=for-the-badge)

Exploring how AI coding assistants can support debugging, test design, documentation and code review, while keeping human verification and software engineering fundamentals at the center of the workflow.

## 06 / Engineering principles

| Design | Build | Verify | Operate |
| :--- | :--- | :--- | :--- |
| Separation of concerns | Clean, readable Java | Automated testing | Containerization |
| Clear API contracts | Dependency management | Input validation | Logging & monitoring |
| Database modeling | Secure defaults | Code review | CI/CD fundamentals |

## 07 / GitHub activity

<div align="center">

<img alt="GitHub contribution activity" width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=adarshmau&theme=github-compact&hide_border=true" />

<img alt="GitHub statistics" width="48%" src="https://github-readme-stats.vercel.app/api?username=adarshmau&show_icons=true&theme=transparent&hide_border=true" />
<img alt="Repository language distribution" width="40%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=adarshmau&layout=compact&theme=transparent&hide_border=true" />

</div>

[View native GitHub activity](https://github.com/adarshmau)

---

<div align="center">

**Always learning. Always building. Always improving.**

<img alt="Decorative blue wave" src="https://capsule-render.vercel.app/api?type=waving&color=0:071124,100:1756B3&height=110&section=footer" width="100%" />

</div>
