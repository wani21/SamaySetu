# ✨ Features — SamaySetu

> A comprehensive breakdown of every feature in SamaySetu with implementation notes.

---

## 1. Timetable Builder

### 1.1 Interactive Grid

The core of SamaySetu is a visual timetable grid:
- **Rows**: Time slots for the division's shift template (TYPE_1 or TYPE_2)
- **Columns**: Days of the week (Monday – Saturday)
- **Cells**: Either empty (click to add) or filled with a timetable entry (click to edit, drag to move)
- **Break rows**: Rendered as greyed-out merged cells spanning all 6 day columns. Cannot be interacted with for scheduling.

### 1.2 Drag-and-Drop

Built with `@dnd-kit/core`:
- **Drag entry → empty cell**: Moves the entry (single PUT request)
- **Drag entry → filled cell**: Swaps the two entries (two sequential PUT requests)
- Accessible: keyboard-navigable, touch-screen compatible

### 1.3 Semester Filter

Divisions run multiple semesters. A dropdown filters the grid to show only entries for a selected semester (e.g., SEM_3), while still rendering the full grid structure.

### 1.4 Copy Timetable

Admin can clone all DRAFT theory entries from one division to another in a single action — useful when two sections (Division A and Division B) follow a nearly identical schedule.

---

## 2. Lab Session Wizard

Labs are complex: one "lab session" involves:
- 2 consecutive time periods (e.g., Period 3 + Period 4)
- N parallel batches (typically 3: A1, A2, A3)
- Each batch: different teacher + different lab room

The wizard handles this in a single dialog:
1. Select lab course
2. Select starting period (system auto-books the next period)
3. For each batch — pick teacher + lab room
4. Submit → `POST /api/timetable/lab-session` creates `N×2` entries atomically under one `LabSessionGroup`

**Deletion** is also atomic: deleting any lab entry in the group prompts to delete the entire group (all `N×2` entries).

---

## 3. 8-Point Conflict Detection Engine

Every entry creation/update passes through `ConflictCheckService` before being saved:

| Check | HTTP Response on Failure |
|-------|------------------------|
| 1. Break slot protection | `409 Conflict` |
| 2. Teacher already has a class (same day + period) | `409 Conflict` |
| 3. Room already booked (same day + period) | `409 Conflict` |
| 4. Division already has a class (same day + period) | `409 Conflict` |
| 5. Teacher daily period limit exceeded | `409 Conflict` |
| 6. Teacher weekly hour limit exceeded (uses `SUM(durationMinutes)`) | `409 Conflict` |
| 7. Room capacity < division/batch strength | `409 Conflict` |
| 8. Room type ≠ Course type (THEORY in LAB room) | Warning (non-blocking) |

The API response for a conflict includes a human-readable list of all violations found.

**Edge case — lab sessions bypass checks 2 & 4** for entries within the same lab group (intentional parallel batch scheduling).

---

## 4. Pre-Publish Validation Dashboard

Before publishing, `TimetableValidationService` runs a full audit:

| Category | Type | Example |
|----------|------|---------|
| No timetable entries at all | 🔴 Blocking Error | Prevents publish |
| Teacher weekly hours exceeded | 🔴 Blocking Error | Prevents publish |
| Empty day (e.g., Saturday has 0 entries) | 🟡 Warning | Allows override |
| Teacher below minimum weekly hours | 🟡 Warning | Allows override |
| Empty core morning slot | 🟡 Warning | Allows override |

The dashboard shows:
- Summary stats: total entries, unique teachers, days scheduled
- Full error/warning lists with affected entities named
- "Publish Now" button — disabled if blocking errors exist

---

## 5. Staff Lifecycle

### 5.1 Bulk CSV Upload
Admin uploads a CSV with columns: `Name, EmployeeID, Email, Phone, Specialization, Department, MinHours, MaxHours`. The parser is quote-aware and handles edge cases in name fields.

### 5.2 Manual Staff Creation
Admin fills a form. Default password in dev is `mitaoe@123`; in prod it's a UUID (configured via `app.staff.default-password=random`).

### 5.3 Self-Registration
Teachers register at `/register` using their `@mitaoe.ac.in` email. Backend:
1. Creates user as `isEmailVerified=false`, `isApproved=false`, `isActive=false`
2. Sends email verification link

### 5.4 Email Verification
One-time UUID token, verified at `GET /auth/verify-email?token=`. Sets `isEmailVerified=true`.

### 5.5 Admin/HOD Approval
After verification, teacher appears in "Pending Approvals" list. Admin/HOD approves → `isApproved=true`, `isActive=true`, welcome email sent.

### 5.6 First-Login Password Change
Admin-created users are born with `isFirstLogin=true`. On first login, the API response includes `firstLogin=true` and the frontend forcibly redirects to `/change-first-password`. Only TEACHER-role users go through this (admins skip it).

---

## 6. Teacher Experience

### 6.1 Personal Timetable
`GET /api/timetable/teacher/{id}` returns all PUBLISHED entries where the teacher is assigned. Displayed as the same interactive grid (read-only). Shows subject name, room, division, time.

### 6.2 Availability Editor
Teacher marks their weekly availability preferences — per day, per time slot. Stored as `TeacherAvailability` rows. The conflict checker respects these:
- If teacher has *any* availability rows for a day, only slots overlapping a marked-available window are accepted.
- If teacher has never entered availability, the check is skipped (opt-in model).

### 6.3 Profile Management
- Edit: phone number, specialization
- Read-only: name, employee ID (protected against self-modification)
- Change password: requires current password, enforces strength rules, must differ from current

---

## 7. Export

### 7.1 PDF (A4 Landscape)
Generated with **OpenPDF 1.3.35**:
- MITAOE college header with logo
- Full weekly grid with merged break rows (grey)
- Lab cells highlighted in purple with batch names
- Available for division timetable AND individual teacher timetable

### 7.2 Excel (.xlsx)
Generated with **Apache POI 5.2.5**:
- Styled identical to PDF
- Auto-sized columns
- Merged cells for breaks
- 3-line cell content: Subject · Teacher · Room
- Available for division AND teacher

---

## 8. Academic Structure Management

All managed through the Admin dashboard:

| Entity | Key Fields |
|--------|-----------|
| Academic Year | Name (e.g. 2025-26), start/end dates, `isCurrent` flag |
| Department | Name, 3-letter code, HOD name, academic year |
| Course | Name, code, `courseType` (THEORY/LAB), credits, hours/week, semester |
| Division | Year (1–4), branch, section, total students, `timeSlotType`, class teacher |
| Batch | Name (A1/A2/A3), division, student count |
| Classroom/Room | Number, type (CLASSROOM/LAB/AUDITORIUM), capacity, department, wing |
| Time Slot | Label, start/end time, `type` (TYPE_1/TYPE_2), `isBreak`, `durationMinutes` |

---

## 9. Security Features

| Feature | Implementation |
|---------|---------------|
| JWT Auth | JJWT 0.12.6, 1-hour expiry, stateless |
| Password hashing | BCryptPasswordEncoder |
| Account lockout | 5 failed attempts → 15-min lock, stored as `accountLockedUntil` timestamp |
| XSS protection | `InputSanitizationAdvice` (@RestControllerAdvice) strips HTML from all String fields on request DTOs |
| Rate limiting | `RateLimitFilter`: per-IP sliding window — auth 10/min, writes 30/min, reads 60/min |
| Password rules | Min 8 chars, 1 uppercase, 1 lowercase, 1 digit, 1 special character |
| Security headers | HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store` |
| Audit logging | `[AUDIT]` structured prefix on all admin action logs |
| Secrets | Zero hardcoded secrets in prod — all from environment variables |

---

*© 2026 SamaySetu Project — All rights reserved. Patent pending.*
