# PlanbookAI

**An AI-assisted workspace for Vietnamese high-school Chemistry teachers.**

[![Java](https://img.shields.io/badge/Java-17_%7C_21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x_%7C_4-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.11-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

PlanbookAI is a capstone team project that brings lesson planning, question-bank management, exam generation, OCR-assisted grading, and teaching-resource organization into one role-based web platform. The current academic scope focuses on Chemistry for grades 10–12.

The frontend began as a [Figma Make prototype](https://www.figma.com/design/n97kz4g2WfaERtXdYWPzJW/AI-Tools-Portal-for-Teachers) and was subsequently adapted, connected to the backend APIs, and extended with role-based workflows.

> This repository is an academic prototype. Its default credentials and local configuration are intended for development only and must be replaced before deployment.

![PlanbookAI interface](https://github.com/user-attachments/assets/4440dd26-7961-4eee-a280-bb52a2c755b9)

## Features

### Teacher

- Create and manage lesson plans, exercises, and exams.
- Generate lesson-plan and exercise content with Gemini AI.
- Build exams from the shared question bank.
- Upload answer-sheet images for OCR-assisted grading.
- Review student results and register for service packages through the demonstration payment flow.

### Staff

- Maintain curriculum data, subjects, chapters, and topics.
- Create sample lesson plans and categorized questions.
- Create and submit AI prompt templates for approval.

### Manager

- Review and approve submitted educational content and AI prompts.
- Manage packages, subscriptions, and related operations.

### Admin

- Manage users, roles, curriculum templates, and system settings.
- Monitor package revenue and platform activity.

### Platform capabilities

- JWT access-token and refresh-token authentication.
- Role-based route and API protection for `TEACHER`, `STAFF`, `MANAGER`, and `ADMIN`.
- Firebase Cloud Messaging notifications for review and approval workflows.
- A SePay webhook prototype for bank-transfer subscription activation.
- A logical database per service inside one MySQL instance, plus Redis for user and token state.

## Architecture

```mermaid
flowchart LR
    Browser["React + Vite web app"] --> Gateway["Spring Cloud API Gateway :8080"]

    Gateway --> Auth["Auth service :8081"]
    Gateway --> User["User service :8082"]
    Gateway --> Curriculum["Curriculum service :8083"]
    Gateway --> Questions["Question-bank service :8084"]
    Gateway --> Exams["Exam service :8085"]
    Gateway --> AI["AI service :8086"]
    Gateway --> Packages["Package service :8087"]

    Auth --> MySQL[("MySQL 8")]
    User --> MySQL
    Curriculum --> MySQL
    Questions --> MySQL
    Exams --> MySQL
    AI --> MySQL
    Packages --> MySQL

    User --> Redis[("Redis 7")]
    AI --> Gemini["Gemini API"]
    Curriculum --> Firebase["Firebase Cloud Messaging"]
    AI --> Firebase
    Packages --> SePay["SePay webhook"]
```

The frontend sends requests to one public API Gateway. The gateway validates and routes each request to the responsible service. Each business service owns a separate logical database inside the local MySQL container so its schema can evolve independently.

## Services

| Component | Port | Responsibility | Data store |
| --- | ---: | --- | --- |
| Frontend | `3000` | React/Vite user interface | Browser storage |
| API Gateway | `8080` | Routing, CORS, and shared JWT filtering | — |
| Auth service | `8081` | Registration, login, refresh tokens, and passwords | `db_auth` |
| User service | `8082` | Profiles, roles, account status, and FCM tokens | `db_user`, Redis |
| Curriculum service | `8083` | Curriculum, templates, lesson plans, and approval flows | `db_curriculum` |
| Question-bank service | `8084` | Chemistry questions, filters, and AI suggestions | `db_question` |
| Exam service | `8085` | Exams, submissions, grading, and results | `db_exam` |
| AI service | `8086` | Gemini generation, OCR grading, and prompt templates | `db_ai` |
| Package service | `8087` | Packages, subscriptions, revenue, and SePay webhook | `db_package` |
| MySQL | `3307` | Host port for all service databases | Docker volume |
| Redis | `6379` | Runtime cache and shared user-service data | Docker volume |

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Material UI, Radix UI, Axios
- **Gateway and services:** Java 21 and Spring Boot 3.x for the main services; Java 17 and Spring Boot 4 for the package service; Spring Cloud Gateway, Spring Security, Spring Data JPA
- **AI service:** Python 3.11, FastAPI, SQLAlchemy, Alembic, Gemini API
- **Data:** MySQL 8, Redis 7
- **Integrations:** Firebase Cloud Messaging, SePay
- **Infrastructure:** Docker, Docker Compose, Maven, npm
- **Testing and validation:** JUnit, Spring Boot Test, H2/Testcontainers, Maven build checks, Vite production build

## Project structure

```text
planbook-ai/
├── frontend/                 # React and Vite web application
├── api-gateway/              # Public entry point for backend requests
├── auth-service/             # Authentication and refresh-token flow
├── user-service/             # Profiles, roles, and account management
├── curriculum-service/       # Curriculum and lesson-plan workflows
├── question-bank-service/    # Question repository and AI assistance
├── exam-service/             # Exam creation, submissions, and results
├── ai_service/               # FastAPI, Gemini, OCR, and prompt management
├── packageservice/           # Packages, subscriptions, and payment webhook
├── db/                       # Database initialization and seed scripts
└── docker-compose.yml        # Local microservice stack
```

## Getting started

### Prerequisites

- Git
- Docker Desktop with Docker Compose
- A Gemini API key
- Optional: a Firebase service-account credential for push notifications

### 1. Clone the repository

```bash
git clone https://github.com/HuynhThiPhuongThao/PlanbookAI---Build-an-AI-Tools-Portal-for-High-School-Teachers.git
cd PlanbookAI---Build-an-AI-Tools-Portal-for-High-School-Teachers/planbook-ai
```

### 2. Create the environment file

Create `planbook-ai/.env` and add:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
GEMINI_OCR_MODEL=gemini-2.5-flash

# Optional: enables Firebase Admin/FCM flows in the AI and curriculum services.
# Store the complete service-account JSON as one Base64-encoded line.
FIREBASE_SERVICE_ACCOUNT_BASE64=
```

Do not commit `.env`, Firebase Admin credentials, JWT secrets, or payment webhook tokens.

### 3. Start the stack

```bash
docker compose config
docker compose up -d --build
docker compose ps
```

The first start builds all images, creates the service databases, and loads the SQL seed data. When the stack is ready, open:

- Web application: <http://localhost:3000>
- API Gateway health: <http://localhost:8080/actuator/health>
- AI service documentation: <http://localhost:8086/docs>
- AI service readiness: <http://localhost:8086/health/ready>
- Auth Swagger UI: <http://localhost:8081/swagger-ui.html>
- User Swagger UI: <http://localhost:8082/swagger-ui.html>

Follow logs when troubleshooting:

```bash
docker compose logs -f --tail=200
```

Stop the stack without deleting data:

```bash
docker compose down
```

To recreate every database and rerun the seed scripts, remove the volumes before starting again:

```bash
# Warning: this permanently deletes local database and Redis data.
docker compose down -v
docker compose up -d --build
```

## Frontend development with hot reload

Keep the backend services running in Docker, then start Vite locally:

```bash
cd frontend
npm ci
npm run dev
```

Vite runs on <http://localhost:5173> and proxies `/api` requests to the API Gateway at <http://localhost:8080>.

## Running tests

The services are independent Maven or Python projects, so tests are run inside each service directory.

```bash
# Examples
mvn -f auth-service/pom.xml test
mvn -f user-service/pom.xml test
mvn -f curriculum-service/pom.xml test
mvn -f question-bank-service/pom.xml test
mvn -f exam-service/pom.xml test
mvn -f packageservice/packageservice/pom.xml test

npm --prefix frontend ci
npm --prefix frontend run build
```

The question-bank and package services include Maven Wrapper scripts and can be tested with `./mvnw test` (`mvnw.cmd test` on Windows).

The repository does not currently include automated frontend or AI-service tests; the commands above validate the existing Java tests and the frontend production build.

## External integrations

### Gemini

The AI service uses Gemini for exercise generation, lesson-plan generation, and answer extraction from uploaded grading images. A valid `GEMINI_API_KEY` is required for these endpoints.

### Firebase Cloud Messaging

The curriculum and AI services use Firebase Admin credentials to send workflow notifications. The frontend registers browser messaging tokens and receives foreground notifications.

### SePay

The package service exposes `POST /api/payment/webhook/sepay`. The current implementation is a demonstration flow that matches a transfer note to a pending subscription. Before using it outside local development, configure `SEPAY_WEBHOOK_TOKEN`, pass it into the package-service container, require the matching `Authorization: Bearer ...` header from SePay, and complete a production security review.

## API flow example

```text
Browser
  -> POST /api/auth/login
  -> API Gateway
  -> Auth service
  -> db_auth
  <- access token + refresh token

Browser
  -> Authorization: Bearer <access-token>
  -> API Gateway
  -> feature service
  -> that service's database
  <- JSON response
```

## Known limitations

- The academic dataset and curriculum currently focus on Chemistry for grades 10–12.
- Generated teacher exercises are currently kept in browser `localStorage` rather than a backend database.
- External AI, notification, and payment flows require credentials owned by the person deploying the project.
- Docker Compose and the included defaults target local development, not a hardened production environment.
- Generated educational content should be reviewed by a teacher before classroom use.

## Contributors

PlanbookAI was developed as a team capstone project by students at the University of Transport Ho Chi Minh City (UTH). See the full [contributors list](https://github.com/HuynhThiPhuongThao/PlanbookAI---Build-an-AI-Tools-Portal-for-High-School-Teachers/graphs/contributors).
