# Hi, I'm Walter Alfonso (`WBOK-GM`) 👋

**Java Backend & Cybersecurity Intern (AppSec / DevSecOps)**

Computer Systems Engineering student focused on building **security-first Java backend services**, **secure APIs**, and **hardened containerized environments**. I design systems around OWASP Top 10 defenses, cryptographic integrity, least-privilege access control, and automated DevSecOps pipelines.

---

## Core Technical Stack

- **Backend & Security:** Java 21, Spring Boot 3.4, Spring Security 6, Spring Data JPA, Flyway, JWT (`HS256` with refresh-token rotation), Argon2id, AES-256-GCM, Bucket4j
- **Data & Messaging:** PostgreSQL, Redis, RabbitMQ
- **Containers, Cloud & Mesh:** Docker, Docker Compose, Kubernetes, Istio (mTLS)
- **AppSec & DevSecOps:** OWASP Top 10, STRIDE Threat Modeling, GitHub Actions, Trivy, Semgrep, CodeQL
- **Systems & Tooling:** Linux (Parrot OS), Bash, Git, Maven, JUnit 5, MockMvc

---

## Engineering & Release Workflow

Projects follow a structured **GitFlow 3-environment promotion model** and **Conventional Commits** (`feat`, `fix`, `sec`, `test`, `docs`, `ci`, `chore`, `refactor`):

- `feature/*` / `sec/*` → **`dev`** (Development & continuous integration) → **`qa`** (Pre-production validation & SAST/SCA gates) → **`main`** (Hardened production releases tagged `vX.Y.Z`)

---

## Featured Projects

| Project | Role & Stack | Architecture & Security Highlights |
| :--- | :--- | :--- |
| **[vaultguard-api](https://github.com/WBOK-GM/vaultguard-api)** | Java 21, Spring Boot 3.4, Spring Security 6, PostgreSQL, Redis, Flyway | Zero-trust secrets vault API with **AES-256-GCM** encryption at rest, **Argon2id** hashing, JWT rotation with **reuse detection**, RBAC (`ADMIN`/`OPERATOR`/`AUDITOR`), tamper-evident **SHA-256 hash-chain audit log**, Bucket4j rate limiting, and Trivy/Semgrep/CodeQL CI gates. |
| **[MedPlatform](https://github.com/WBOK-GM/MedPlatform)** | Java, Spring Boot, Kubernetes, Istio, Docker | Microservices healthcare platform enforcing **Istio mTLS** service-to-service encryption, Kubernetes network isolation, and modular service boundaries. |
| **[UniLink](https://github.com/WBOK-GM/UniLink)** | Backend Services, REST APIs, Containerized Architecture | University collaboration platform focused on structured API design, role-aware access flows, and maintainable service integration. |

---

## Currently Focused On

- Hardening Spring Boot REST APIs against OWASP API Security Top 10 risks (IDOR/BOLA, broken authentication, rate limiting, and auditability)
- Automating container and static security scanning (Trivy, Semgrep, CodeQL) across `dev` → `qa` → `main` promotion gates
- Preparing for **Java Backend** and **Application Security / DevSecOps** internships

---

## Connect

- **GitHub:** [github.com/WBOK-GM](https://github.com/WBOK-GM)
- **LinkedIn:** [linkedin.com/in/walter-alfonso-martinez](https://www.linkedin.com/in/walter-alfonso-martinez/)
- **Email:** [waltermauricioalfonso@gmail.com](mailto:waltermauricioalfonso@gmail.com)
