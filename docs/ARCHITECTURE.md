# 🏗️ System Architecture — SamaySetu

> **Deep-dive into the architectural decisions, data flow, and infrastructure of SamaySetu.**

---

## 1. High-Level Overview

SamaySetu follows a classic **3-tier architecture** with a stateless REST API backend:

```
┌─────────────────────────────────────────────┐
│              CLIENT TIER                    │
│  React SPA (AWS Amplify CDN)                │
│  • Zustand for state management             │
│  • Axios with JWT interceptor               │
│  • React Router v6 protected routes         │
└────────────────────┬────────────────────────┘
                     │ HTTPS / REST API
                     ▼
┌─────────────────────────────────────────────┐
│           APPLICATION TIER                  │
│  Spring Boot 3.5.5 on EC2 Auto Scaling      │
│  • Filter chain: Rate limit → JWT → Route   │
│  • Controller → Service → Repository        │
│  • ConflictCheckService (8 checks)          │
│  • TimetableValidationService               │
│  • TimetableExportService (PDF + Excel)     │
└──────┬───────────────────────┬──────────────┘
       │ JDBC (Spring Data JPA) │ Lettuce
       ▼                       ▼
┌──────────────┐      ┌──────────────────────┐
│ AWS RDS      │      │ Redis                │
│ PostgreSQL17 │      │ • Cached timetables  │
│              │      │ • Rate limit buckets │
└──────────────┘      └──────────────────────┘
       │
       ▼
┌──────────────┐
│ Gmail SMTP   │
│ Email flows  │
└──────────────┘
```

---

## 2. Key Architectural Decisions

### 2.1 Stateless JWT over Server Sessions
- **Why**: Backend runs behind an Auto Scaling Group. Session stickiness adds operational complexity.
- **Trade-off**: No server-side token revocation. Mitigated with 1-hour expiry + account lockout.

### 2.2 Redis for Read-Through Cache
- **Why**: Published timetables are read hundreds of times daily but changed rarely.
- **Strategy**: `@Cacheable` on read paths, `@CacheEvict` on publish/archive/update.
- **TTL**: 10-minute fallback so even a missed eviction bounds staleness.

### 2.3 `ddl-auto=update` (dev) vs `validate` (prod)
- **Why**: Fast iteration in dev; safety in prod (no accidental destructive DDL).
- Flyway is wired in `pom.xml` (disabled by default) for production migrations.

### 2.4 Lab Session Group as a First-Class Entity
- A lab session = `N batches × 2 consecutive periods` = `N×2` database rows.
- All rows share a `lab_session_group_id` parent record.
- **Why**: Stores as flat rows (easy to query per teacher) but deletes atomically (cascade on group).

### 2.5 Two Time-Slot Templates (TYPE_1 / TYPE_2)
- MITAOE runs first-half (7:30–14:00) and second-half (14:00–20:00) shifts.
- Each `Division` carries a `timeSlotType`; the grid and exports filter accordingly.

### 2.6 Role Enforcement: URL Matchers + `@PreAuthorize`
- `SecurityConfig` handles broad path patterns (`/admin/**`).
- `@PreAuthorize` on individual methods adds fine-grained, refactor-safe guards.

### 2.7 Zustand over Redux
- SamaySetu's global state is minimal (auth user + hydration flag).
- Zustand with `persist` gives free localStorage sync and hydration flag to prevent SSR flicker.

### 2.8 `open-in-view=false`
- DB sessions are kept tight. Forces every lazy association to be explicitly fetched — no hidden N+1 queries from the view layer.

---

## 3. Request Lifecycle

### READ — `GET /api/timetable/division/{id}`
1. CORS preflight answered
2. **JWTRequestFilter** extracts Bearer → validates → sets SecurityContext
3. **Spring Security** checks role
4. **Controller** calls `TimetableService`
5. **Redis** cache hit → return immediately; cache miss → query PostgreSQL → populate cache
6. **Response**: `200 OK` with JSON timetable

### WRITE — `POST /api/timetable/entries`
1. CORS preflight
2. **RateLimitFilter** checks per-IP sliding window (30 writes/min in prod)
3. **JWTRequestFilter** validates token
4. **Spring Security** + `@PreAuthorize` authorization
5. **Bean Validation** (JSR-380) on request DTO
6. **InputSanitizationAdvice** strips XSS chars from all String fields
7. **ConflictCheckService** runs 8 checks; throws `TimetableConflictException` on failure
8. **Repository** saves entry with `status=DRAFT`
9. **Response**: `201 Created` or `409 Conflict` with conflict list

---

## 4. Database Schema (Conceptual)

```
academic_years
    ↓ 1:N
departments (scoped per year)
    ↓ 1:N
courses (THEORY / LAB, semester)
    ↓
divisions (year+branch+section, timeSlotType)
    ↓ 1:N
batches (A1, A2, A3 for lab splitting)

users (role: ADMIN/HOD/TIMETABLE_COORDINATOR/TEACHER)
    ↓ 1:N
teacher_availability (day, start, end, is_available)

time_slots (type: TYPE_1/TYPE_2, isBreak, durationMinutes)

class_rooms (type: CLASSROOM/LAB/AUDITORIUM, capacity)

timetable_entries (core: division + course + teacher + room + slot + day + year)
    status: DRAFT | PUBLISHED | ARCHIVED
    ↑ optional
lab_session_groups (parent for N×2 lab entries)
```

---

## 5. CI/CD Pipeline

```
Developer pushes to feature branch
        ↓
GitHub Actions: ci.yml
  • Checkout
  • Set up Java 17 + Node 18
  • mvn test (backend unit tests)
  • npm ci + npm run build (frontend)
        ↓ (on PR merge to main)
Manual trigger: deploy-backend.yml
  • Build Docker image
  • Push to ECR
  • Update EC2 Auto Scaling Group AMI
  • Rolling update (zero downtime)
        ↓
AWS Amplify: auto-build frontend
  • npm ci + npm run build
  • Deploy to CloudFront CDN
```

---

## 6. Infrastructure (AWS)

| Component | Service | Details |
|-----------|---------|---------|
| Frontend hosting | AWS Amplify | CDN delivery, Git-triggered builds |
| Backend compute | EC2 Auto Scaling Group | Rolling deployments, min 1 / max 3 instances |
| Load balancing | Application Load Balancer | Health checks, HTTPS termination |
| Database | AWS RDS (PostgreSQL 17) | Private subnet, automated backups |
| Secrets | Environment variables | Set in EC2 user-data + Amplify console |
| CI/CD | GitHub Actions | Build, test, deploy workflows |

---

*© 2026 SamaySetu Project — All rights reserved. Patent pending.*
