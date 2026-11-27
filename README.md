# Helpdesk Intelligent — Automatic Prioritization & Real-Time Management

End-of-year project (PFA) at the Faculté des Sciences de Monastir, 2025–2026.

A full-stack IT helpdesk where users open support tickets and the platform automatically categorizes them, sets a priority and an SLA deadline, assigns the right technician, and notifies everyone in real time.

## Features

- **JWT authentication** with three roles: `USER`, `TECHNICIEN`, `ADMIN`
- **Ticket lifecycle**: `OUVERT` → `EN_COURS` → `RESOLU` → `FERME`, with full status history
- **Automatic categorization**: keyword analysis of the title and description (Network, Hardware, Security, Software)
- **Priority & SLA engine**: urgency scoring sets the priority (`LOW` → `CRITICAL`) and an SLA deadline (2 h to 5 days)
- **Automatic assignment** to the least-loaded technician with the matching specialty
- **Real-time notifications** over WebSocket (STOMP + SockJS), plus e-mail notifications
- **Comments and file attachments** on tickets
- **Admin dashboard**: statistics by category, priority and technician; user management
- **API documentation** with Swagger / OpenAPI

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 3.4, Spring Security, JWT (jjwt), Spring Data JPA, WebSocket, Spring Mail, springdoc-openapi |
| Database | PostgreSQL (H2 console available for development) |
| Frontend | React 18, Vite, React Router, Axios, STOMP.js, SockJS |

## Project structure

```
backend/    Spring Boot REST API (controllers, services, engines, security, entities)
frontend/   React + Vite single-page app (pages, context, notifications)
```

## Getting started

### Prerequisites

- Java 17+ and Maven
- Node.js 18+
- PostgreSQL with a `helpdesk_db` database

### Backend

1. Set the environment variables listed in [`backend/.env.example`](backend/.env.example). `JWT_SECRET` is required, for example: `openssl rand -base64 64`.
2. Run:

```bash
cd backend
mvn spring-boot:run
```

The API starts on `http://localhost:8080`. Swagger UI: `http://localhost:8080/swagger-ui.html`.

### Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

The app runs on `http://localhost:3000`.

Demo accounts are created on first start by `DataSeeder` (see `backend/src/main/java/com/pfa/helpdesk/config/DataSeeder.java`). They are for local development only.

## Authors

- Mohamed Yassine Maaloul
- Melek Zaalouni Nsaibi

Supervised by M. Hedi Nsibi.
