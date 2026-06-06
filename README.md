# SamaySetu — College Timetable Management System

<div align="center">

![SamaySetu Banner](./assets/banner-placeholder.png)

> **"Connect, Plan, Manage"** — *Samay* (Time) + *Setu* (Bridge) = The Bridge of Time

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=java&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![AWS](https://img.shields.io/badge/AWS-Deployed-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)

**Built for MIT Academy of Engineering (MITAOE), Alandi, Pune**

> ⚠️ **Note:** This is a **public showcase repository**. The source code is kept private as this project is pending patent registration. This repository documents the system design, architecture, features, and visual demonstrations.

</div>

---

## 📌 Table of Contents

- [What is SamaySetu?](#-what-is-samaysetu)
- [The Problem It Solves](#-the-problem-it-solves)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Role-Based Access Control](#-role-based-access-control)
- [Conflict Detection Engine](#-conflict-detection-engine)
- [Security Highlights](#-security-highlights)
- [Screenshots](#-screenshots)
- [Demo Videos](#-demo-videos)
- [Deployment](#-deployment)
- [Project Structure Overview](#-project-structure-overview)
- [Authors](#-authors)

---

## 🌉 What is SamaySetu?

**SamaySetu** is an enterprise-grade, full-stack **college timetable management web application** built for MIT Academy of Engineering (MITAOE), Pune. The name blends:

- *Samay* = Time (Marathi/Hindi)
- *Setu* = Bridge

It is **"The Bridge of Time"** — software that unifies students, faculty, rooms, and courses across the fabric of weekly academic scheduling.

At its core:

| Layer | Technology |
|-------|-----------|
| Backend | Java 17 + Spring Boot 3.5.5 REST API |
| Frontend | React 18 + TypeScript SPA |
| Database | PostgreSQL 17 (relational, ACID-compliant) |
| Cache | Redis (hot-path timetable reads) |
| Deployment | AWS EC2 Auto Scaling + ALB (backend), AWS Amplify (frontend) |

---

## 🧩 The Problem It Solves

Before SamaySetu, MITAOE managed timetables via **spreadsheets and Word documents**. This caused:

| Pain Point | Example |
|-----------|---------|
| Double-booking | Prof. Patil shown in two classrooms at the same time |
| Room overlap | Two divisions both booked in H202 at 11 AM Monday |
| Lab conflicts | Lab scheduled during lunch break |
| Over-allocation | A teacher assigned 38 hrs/week when their limit is 30 |
| Stale copies | Published PDF still shows last semester's schedule |
| No visibility | Teacher hunts through three documents to find Thursday 2 PM class |
| Manual repetition | Every semester, someone re-types the whole timetable from scratch |

**SamaySetu replaces all of that** with a centralized, validated, role-aware digital system.

---

## 🚀 Key Features

### 🗓️ Visual Timetable Builder
- **Interactive grid** — Days as columns (Mon–Sat), Time Slots as rows
- **Drag-and-drop** — Move entries between cells or swap two entries
- **Click-to-add / click-to-edit** on any cell
- **Semester filter** — View/edit entries for a specific semester within a division
- **Copy Timetable** — Clone draft entries from one division to another in one click

### 🧪 Lab Session Wizard
- Single dialog creates `N × 2` entries atomically (N batches × 2 consecutive periods)
- Each batch gets its own teacher + lab room assignment
- Auto-reserves the consecutive slot — no manual double-entry
- Break-between-slots rejection built in

### ✅ Pre-Publish Validation Dashboard
- **Blocking errors** — Empty timetable, teacher weekly hours exceeded → prevents publishing
- **Warnings** — Empty Saturday, teacher below minimum hours → shows but allows override
- Summary stats: total entries, teachers involved, days scheduled

### 📤 Export (PDF & Excel)
- **PDF (A4 Landscape)** with MITAOE header, merged break rows, purple lab cells
- **Excel (.xlsx)** with styled, auto-sized columns and merged cells
- Available for both division-level and teacher-level timetables

### 👥 Staff Lifecycle Management
- Bulk **CSV upload** with quote-aware parsing
- Manual staff creation with secure default passwords
- Teacher **self-registration** with MITAOE email domain enforcement
- Admin/HOD **approval workflow** — new teacher is inactive until approved
- **First-login password change** forced via flag
- Email verification with one-time token

### 📊 Role-Specific Dashboards
- **Teacher Dashboard**: Today's classes, weekly load summary, personal timetable grid
- **Admin Dashboard**: Overview metrics, pending approvals count, academic structure management
- **Availability Editor**: Teachers set weekly availability preferences; conflict checker respects them

---

## 🏗️ System Architecture

```
┌───────────────────────────────────────────────────────────┐
│                         BROWSER                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │     React SPA (Vite build, served by Amplify CDN)   │  │
│  │  - Zustand store with persisted auth state          │  │
│  │  - Axios instance with JWT interceptor              │  │
│  │  - React Router (protected routes by role)          │  │
│  └─────────────────────────────────────────────────────┘  │
└──────────────────────┬────────────────────────────────────┘
                       │  HTTPS + CORS (allowed origins only)
                       │  Authorization: Bearer <jwt>
                       ▼
┌───────────────────────────────────────────────────────────┐
│         AWS ALB (Application Load Balancer)               │
│              ↓  routes to healthy instance                │
│         AWS EC2 Auto Scaling Group                        │
│  ┌─────────────────────────────────────────────────────┐  │
│  │           SPRING BOOT APPLICATION                   │  │
│  │  RateLimitFilter → JWTRequestFilter → Controllers   │  │
│  │  Services (TimetableService, ConflictCheckService)  │  │
│  │  Repositories (Spring Data JPA)                     │  │
│  └─────────────────────────────────────────────────────┘  │
└──────────┬──────────────────────────────┬─────────────────┘
           │ JDBC                         │ Lettuce (Redis client)
           ▼                              ▼
┌─────────────────────┐      ┌────────────────────────────┐
│   AWS RDS           │      │        Redis               │
│   PostgreSQL 17     │      │  - Cached timetables       │
│   Academic data     │      │  - Rate-limit buckets      │
│   Users + entries   │      │  - TTL: 10 minutes         │
└─────────────────────┘      └────────────────────────────┘
           │
           ▼
┌─────────────────────┐
│   Gmail SMTP        │
│  (Email verify /    │
│   approve / reset)  │
└─────────────────────┘
```

### Request Lifecycle (Write Path — Create Timetable Entry)

1. **CORS preflight** answered by `CorsFilter` bean
2. **RateLimitFilter** — per-IP sliding window (30 writes/min)
3. **JWTRequestFilter** — validates Bearer token, sets SecurityContext
4. **Spring Security** — URL + method-level `@PreAuthorize` authorization
5. **Bean Validation** — JSR-380 validates request DTO (400 on failure)
6. **XSS Sanitization** — `InputSanitizationAdvice` strips HTML-unsafe chars
7. **ConflictCheckService** — runs 8 checks; throws `TimetableConflictException` (409) on conflict
8. **Persistence** — saves entry with `status=DRAFT`
9. **Response** — `201 Created` or `409 Conflict` with human-readable conflict list

---

## 🛠️ Tech Stack

| Layer | Technology | Reason |
|-------|-----------|--------|
| Backend | Java 17, Spring Boot 3.5.5 | LTS, mature ecosystem |
| ORM | Spring Data JPA + Hibernate | Declarative repositories |
| Database | PostgreSQL 17 | Strong relational guarantees |
| Cache | Redis (Memurai on dev / ElastiCache on prod) | Low-latency published timetable reads |
| Security | Spring Security + JJWT 0.12.6 | Industry-standard JWT |
| Password | BCryptPasswordEncoder | Slow hash, per-password salt |
| PDF Export | OpenPDF 1.3.35 | LGPL, no iText licensing issues |
| Excel Export | Apache POI 5.2.5 | Native XSSF workbook API |
| Build | Maven 3.6+ (with mvnw wrapper) | Declarative, portable |
| Frontend | React 18.3 + TypeScript 5.x | Type safety, hooks, concurrent rendering |
| Bundler | Vite 5.1 | Fast dev server, ESBuild transforms |
| Routing | react-router-dom 6.22 | Nested routes, `Navigate` redirect |
| State | Zustand 4.5 + `persist` middleware | Lighter than Redux, built-in persistence |
| HTTP | Axios 1.6 | JWT interceptor support |
| Drag & Drop | @dnd-kit/core 6.3 | Accessible, keyboard-aware, touch support |
| Animations | Framer Motion 11 | Sidebar transitions |
| Toasts | react-hot-toast 2.4 | Global toast queue |
| Styling | Tailwind CSS 3.4 | Utility-first, no CSS-in-JS overhead |
| CI | GitHub Actions | Free, repo-native |
| Backend Deploy | AWS EC2 Auto Scaling + ALB | Elastic, zero-downtime rolling updates |
| Frontend Deploy | AWS Amplify | Auto-build from Git, CDN, env vars |

---

## 🔐 Role-Based Access Control

| Feature | Admin | HOD | Timetable Coordinator | Teacher |
|---------|:-----:|:---:|:---------------------:|:-------:|
| Academic Structure (CRUD) | ✅ | ✅ | ✅ | ❌ |
| Staff Management | ✅ | ✅ | ❌ | ❌ |
| Approve / Reject Teachers | ✅ | ✅ | ❌ | ❌ |
| Rooms & Time Slots | ✅ | ✅ | ✅ | ❌ |
| Timetable Builder | ✅ | ✅ | ✅ | ❌ |
| View Own Timetable | ❌ | ❌ | ❌ | ✅ |
| Set Availability | ❌ | ❌ | ❌ | ✅ |
| Export PDF / Excel | ✅ | ✅ | ✅ | ✅ |
| Profile & Password | ✅ | ✅ | ✅ | ✅ |

---

## ⚡ Conflict Detection Engine

Every timetable entry creation/update runs **8 sequential checks**:

| # | Check | Description |
|---|-------|-------------|
| 1 | **Break Slot Protection** | Rejects scheduling in any slot marked `isBreak=true` |
| 2 | **Teacher Conflict** | Teacher already has a class that day & period |
| 3 | **Room Conflict** | Room already booked that day & period |
| 4 | **Division Conflict** | Division already has a class that day & period |
| 5 | **Teacher Daily Limit** | Configurable max periods per day (default: 6) |
| 6 | **Teacher Weekly Hours** | Uses `SUM(durationMinutes)` — not entry count, so 30-min tutorials count correctly |
| 7 | **Room Capacity** | Division/batch strength must not exceed room capacity |
| 8 | **Room-Course Type Match** | Warns if THEORY course booked in LAB room or vice versa |

Conflicts return HTTP `409` with a human-readable list of all violations.

---

## 🔒 Security Highlights

- **JWT authentication** — 1-hour token expiry, stateless
- **BCrypt** password hashing
- **Account lockout** — 5 failed attempts → 15-minute lock
- **XSS sanitization** — Global `@RestControllerAdvice` strips unsafe input on all request bodies
- **Tiered rate limiting** — Auth: 10 req/min · Writes: 30 req/min · Reads: 60 req/min
- **Password strength** — 8+ chars, uppercase, lowercase, digit, special character enforced
- **Security headers** — HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Cache-Control`
- **Audit logs** — `[AUDIT]` structured logs for all admin actions
- **Environment-driven config** — Zero hardcoded secrets in production profile

---

## 📸 Screenshots

> 📂 See the full [`/screenshots`](./screenshots/) folder

<!-- Add screenshots below as you fill them in -->

### Login & Authentication
| | |
|--|--|
| ![Login Page](./screenshots/auth/login_page.png) | ![Register Page](./screenshots/auth/register_page.png) |
| Login Page | Self-Registration |

### Admin Dashboard
| | |
|--|--|
| ![Admin Dashboard](./screenshots/admin/dashboard.png) | ![Academic Structure](./screenshots/admin/academic_structure.png) |
| Admin Dashboard Home | Academic Structure Management |

### Timetable Builder
| | |
|--|--|
| ![Timetable Grid](./screenshots/timetable/grid_builder.png) | ![Lab Session Wizard](./screenshots/timetable/lab_wizard.png) |
| Interactive Grid Builder | Lab Session Wizard |
| ![Conflict Detection](./screenshots/timetable/conflict_detection.png) | ![Pre-Publish Validation](./screenshots/timetable/pre_publish_validation.png) |
| Conflict Detection (409 Response) | Pre-Publish Validation Dashboard |

### Teacher View
| | |
|--|--|
| ![Teacher Timetable](./screenshots/teacher/timetable_view.png) | ![Availability Editor](./screenshots/teacher/availability_editor.png) |
| Personal Timetable Grid | Weekly Availability Editor |

### Export
| | |
|--|--|
| ![PDF Export](./screenshots/export/pdf_export.png) | ![Excel Export](./screenshots/export/excel_export.png) |
| PDF Export (A4 Landscape) | Excel (.xlsx) Export |

---

## 🎬 Demo Videos

> 📂 See the full [`/screen-recordings`](./screen-recordings/) folder

| Demo | Description |
|------|-------------|
| [Full Admin Workflow](./screen-recordings/admin_full_workflow.mp4) | Creating academic structure → Building timetable → Publishing |
| [Drag-and-Drop Builder](./screen-recordings/drag_drop_demo.mp4) | Moving and swapping timetable entries |
| [Lab Session Wizard](./screen-recordings/lab_session_wizard.mp4) | Creating multi-batch lab sessions atomically |
| [Conflict Detection](./screen-recordings/conflict_detection.mp4) | Live demo of 8-point conflict checks |
| [Teacher Experience](./screen-recordings/teacher_flow.mp4) | Login → View timetable → Set availability |
| [PDF & Excel Export](./screen-recordings/export_demo.mp4) | One-click export for division and teacher |

---

## ☁️ Deployment

### Architecture
- **Frontend**: AWS Amplify — auto-builds from `main` branch, serves via CDN
- **Backend**: AWS EC2 Auto Scaling Group behind an Application Load Balancer
- **Database**: AWS RDS (PostgreSQL 17), private subnet
- **CI/CD**: GitHub Actions — auto build+test on push, manual deploy trigger

### CI/CD Workflows
| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` | Auto on push/PR to `main` | Build + unit tests |
| `deploy-backend.yml` | Manual (`workflow_dispatch`) | Full AWS deployment |

---

## 📁 Project Structure Overview

```
SamaySetu/
├── Backend/                    # Java 17 + Spring Boot 3.5.5
│   └── src/main/java/
│       ├── Configuration/      # SecurityConfig, RedisConfig, XSS sanitization
│       ├── Controller/         # 12 REST controllers (Auth, Timetable, Staff, etc.)
│       ├── Entity/             # 15+ JPA entities
│       ├── Service/            # Business logic (ConflictCheck, Validation, Export)
│       ├── Repository/         # Spring Data JPA repositories with custom @Query
│       ├── Filter/             # JWT + Rate-limit Filters
│       └── IO/                 # 15+ DTOs for request/response
│
├── Frontend/                   # React 18 + TypeScript + Tailwind CSS
│   └── src/
│       ├── components/admin/   # Timetable builder, Staff management, Academic pages
│       ├── components/common/  # Reusable UI (Button, Modal, Card, Input)
│       ├── pages/teacher/      # Teacher timetable, Availability, Profile
│       ├── services/api.ts     # All API calls with JWT Axios interceptor
│       ├── store/authStore.ts  # Zustand auth store with persistence
│       └── types/              # Shared TypeScript interfaces
│
├── screenshots/                # 📸 UI screenshots by feature area
├── screen-recordings/          # 🎬 Demo videos and walkthroughs
└── docs/                       # Feature deep-dives and architecture docs
```

---

## 👨‍💻 Authors

| Name | Role | Contact |
|------|------|---------|
| **Rohan Wani** | Backend + Frontend + DevOps Lead | wanirohan21@gmail.com |
| **Abhijeet Rane** | Frontend Development | abhijeetrane204@gmail.com |
| **Suryank Chavan** | Frontend Development | suryankchavan05@gmail.com |
| **Swarup Daphal** | Backend Development | swarupdaphal@gmail.com |

---

## ⚖️ License & IP Notice

© 2026 SamaySetu Project. All rights reserved.

This project is the intellectual property of the authors listed above.
**A patent application is pending.** Source code is not publicly disclosed.
This repository exists solely for portfolio and evaluation purposes.

Unauthorized copying, modification, or commercial use is strictly prohibited without prior written permission from the authors.

---

<div align="center">
  <i>Built with ❤️ at MIT Academy of Engineering, Pune</i>
</div>
