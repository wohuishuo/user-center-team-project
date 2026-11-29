<div align="center">

<p><a href="README.md">简体中文</a> · <b>English</b></p>

# User Center · Software Engineering Handbook & Full-Stack Implementation

**A practical engineering web book paired with a production-style full-stack implementation: master modern Java/React stacks, software engineering methodology, and team collaboration through a complete User Center system.**

Every chapter in the handbook corresponds to runnable, tested code in this repository.

<br>

### 📖 [**→ Read the Online Engineering Book ←**](https://wohuishuo.github.io/user-center-team-project/)

<br>

[![Read Online](https://img.shields.io/badge/Read_Online-VitePress-6c63ff?style=for-the-badge&logo=readthedocs&logoColor=white)](https://wohuishuo.github.io/user-center-team-project/)
[![Stars](https://img.shields.io/github/stars/wohuishuo/user-center-team-project?style=for-the-badge&logo=github&color=6c63ff)](https://github.com/wohuishuo/user-center-team-project/stargazers)
[![Web Book](https://img.shields.io/github/actions/workflow/status/wohuishuo/user-center-team-project/deploy.yml?style=for-the-badge&label=Web%20Book&color=48cfad)](https://github.com/wohuishuo/user-center-team-project/actions/workflows/deploy.yml)
[![Last Commit](https://img.shields.io/github/last-commit/wohuishuo/user-center-team-project?style=for-the-badge&color=fed766)](https://github.com/wohuishuo/user-center-team-project/commits/main)

</div>

---

## Repository Contents

| Deliverable | Path | Status |
| --- | --- | --- |
| **Engineering Web Book** (6 comprehensive parts) | [`web-book/`](web-book/) | Live at [GitHub Pages](https://wohuishuo.github.io/user-center-team-project/) |
| **Full-Stack User Center** (Backend + Frontend + DB + Cache) | [`user-center/`](user-center/) | Complete full-stack app with JUnit 5 tests & Docker Compose |
| **Engineering Course Deliverables** (SRS / DB Design / Test Reports) | [`文档产出/`](文档产出/) | Structured course artifacts |

> Built for the *Foundations of Software Engineering* course project. Rather than submitting isolated assignments, the team authored a structured engineering guide first and implemented the codebase strictly to match it.

> **Reused Downstream**: This authentication service later served as the foundational identity module for the archived [Spring + Android Reading Platform Demo](https://github.com/wohuishuo/spring-android-reading-demo).

## Key Features

- **Registration & Login**: BCrypt password hashing, stateless JWT authentication, and enumeration-safe error handling.
- **Role-Based User Management** (Admin only): Paginated search by username and logical deletion, enforced on both frontend routes and backend security filters.
- **Session & Profile Caching**: Redis-backed user lookup caching to reduce redundant database reads.
- **API Engineering**: Unified `/api` prefix, consistent `{code, data, message}` response envelope, global exception handling, and OpenAPI/Swagger UI.

## Quick Start

### Option A: Docker Compose (Recommended)

```bash
cd user-center
cp .env.example .env
docker compose up -d --build
# Open http://localhost in your browser
```

Four containers start automatically: Nginx frontend (`:80`), Spring Boot backend (`:8080`), MySQL 8 (auto-migrated with demo accounts), and Redis 7.

**Built-in Demo Accounts (local/demo use only):**

| Username | Password | Role |
| --- | --- | --- |
| `root` | `12345678` | Administrator |
| `demo` | `12345678` | Standard User |

> Delete demo accounts from `create_table.sql` before any production deployment. See [`user-center/DEPLOY.md`](user-center/DEPLOY.md) for deployment notes.

### Option B: Local Development

**Prerequisites**: JDK 21, Maven, Node.js 22+, MySQL 8, Redis.

1. Initialize MySQL schema:
   ```powershell
   mysql -u root < user-center/backend/src/main/resources/sql/create_table.sql
   ```
2. Start backend dependencies & Spring Boot:
   ```powershell
   cd user-center
   ./start-dev.ps1
   ```
3. Start frontend dev server:
   ```powershell
   cd user-center/frontend
   npm install
   npm run dev
   ```
4. Run backend tests (requires local MySQL):
   ```powershell
   cd user-center/backend
   mvn test
   ```
5. Swagger UI: `http://localhost:8080/api/swagger-ui.html` (after starting the backend).

## Tech Stack

- **Backend**: Java 21 · Spring Boot 3.3 · Spring Security (BCrypt) · JWT · MyBatis-Plus · MySQL 8 · Redis 7 · springdoc-openapi (Swagger)
- **Frontend**: React 19 · Vite 6 · TypeScript · Ant Design 5 · TanStack Query · Zustand
- **Engineering**: Maven · JUnit 5 (6 unit + 3 integration tests) · Docker Compose · VitePress · GitHub Actions

## Repository Layout

```text
user-center-team-project/
├── web-book/                  # VitePress engineering handbook
├── user-center/               # Full-stack implementation
│   ├── backend/               # Spring Boot 3 REST API
│   ├── frontend/              # React 19 + TypeScript UI
│   ├── docker-compose.yml     # Multi-container local stack
│   ├── start-dev.ps1          # Windows dev launcher
│   ├── DEV-SETUP.md           # Environment setup & troubleshooting
│   └── DEPLOY.md              # Deployment notes
├── 文档产出/                   # SRS, design, and test artifacts
├── 知识库/                     # Reference notes and templates
└── .github/workflows/         # GitHub Pages deployment & quality checks
```
