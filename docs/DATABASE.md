# 🗄️ Database Design — SamaySetu

> Entity-relationship overview, key design decisions, and table descriptions.

---

## Entity Relationship Overview

```
academic_years
│  id, name (2025-26), start_date, end_date, is_current
│
├──→ departments (1:N per year)
│       id, name, code (COMP/ENTC/MECH), hod_name, academic_year_id
│
│    ├──→ courses (1:N per department)
│    │      id, name, code (CS201), course_type (THEORY/LAB),
│    │      credits, hours_per_week, semester (SEM_1..SEM_8), department_id
│    │
│    └──→ divisions (1:N per department)
│           id, year (1-4), branch, section (A/B), total_students,
│           time_slot_type (TYPE_1/TYPE_2), class_teacher, academic_year_id, department_id
│
│           └──→ batches (1:N per division)
│                   id, name (A1/A2/A3), division_id, student_count

users  [maps to all staff roles]
│  id, name, employee_id, email, password_hash, role (ADMIN/HOD/TC/TEACHER)
│  phone, specialization, department_id
│  is_email_verified, is_approved, is_active, is_first_login
│  failed_login_attempts, account_locked_until
│  min_weekly_hours, max_weekly_hours
│
└──→ teacher_availability (1:N per user)
        id, user_id, day_of_week, start_time, end_time, is_available

time_slots
│  id, label, start_time, end_time, type (TYPE_1/TYPE_2),
│  is_break, duration_minutes, order_index

class_rooms
│  id, room_number, room_type (CLASSROOM/LAB/AUDITORIUM),
│  capacity, department_id, building_wing (auto-inferred from room_number)

timetable_entries  [the core table]
│  id, division_id, course_id, teacher_id, room_id,
│  time_slot_id, day_of_week (MON..SAT), academic_year_id
│  status (DRAFT/PUBLISHED/ARCHIVED)
│  semester (SEM_1..SEM_8, nullable)
│  batch_id (nullable — only for lab entries)
│  lab_session_group_id (nullable — links lab entries)

lab_session_groups  [parent for lab entries]
   id, division_id, academic_year_id, created_at
```

---

## Key Tables

### `timetable_entries`
The heart of SamaySetu. Every cell in every timetable grid is one row here.

| Column | Type | Description |
|--------|------|-------------|
| `division_id` | FK | Which class section |
| `course_id` | FK | Which subject |
| `teacher_id` | FK | Who teaches |
| `room_id` | FK | Where |
| `time_slot_id` | FK | Which period |
| `day_of_week` | Enum | MON–SAT |
| `academic_year_id` | FK | Which year |
| `status` | Enum | DRAFT / PUBLISHED / ARCHIVED |
| `semester` | Enum | SEM_1..SEM_8 (optional filter) |
| `batch_id` | FK | For lab batch splitting (nullable) |
| `lab_session_group_id` | FK | Groups N×2 lab entries (nullable) |

**Conflict check queries** run custom `@Query` JPQL directly on this table, checking for overlapping (teacher + day + slot), (room + day + slot), and (division + day + slot) tuples.

### `users`
All four staff roles share one table. Discrimination is via the `role` column.

| Key Column | Purpose |
|-----------|---------|
| `is_email_verified` | Set by email verification link |
| `is_approved` | Set by Admin/HOD approval |
| `is_active` | Derived from email verified + approved |
| `is_first_login` | Forces password change on first login |
| `failed_login_attempts` + `account_locked_until` | Implements 5-attempt lockout |
| `min_weekly_hours` / `max_weekly_hours` | Used by conflict check #6 |

### `teacher_availability`
Opt-in: a teacher with zero rows has no availability restrictions. A teacher with rows is only bookable in periods overlapping a marked-available window for that day.

---

## Design Decisions

### Flat entries, not a compound structure
Lab sessions could be a header + detail table, but storing everything as flat `timetable_entries` rows means:
- A teacher's personal timetable query is a simple `WHERE teacher_id = ?` — no joins to a separate lab structure
- The `lab_session_group_id` foreign key handles atomic deletion

### Departments are scoped per academic year
COMP 2024-25 and COMP 2025-26 are separate department rows. This lets the academic structure evolve year-by-year without breaking historical data.

### ARCHIVED status preserves history
Publishing a second time doesn't delete the first published version — it flips it to ARCHIVED. This means historical timetables are always queryable.

### `durationMinutes` on TimeSlot
Early versions counted entries for the weekly-hours check. Switching to `SUM(durationMinutes)` correctly accounts for 30-minute tutorial periods and 120-minute double-period labs.

---

## Development Seed Data

| Entity | Count |
|--------|-------|
| Academic Years | 2 (2024-25 past, 2025-26 current) |
| Departments | 8 |
| Divisions | 10 |
| Courses | 32 |
| Classrooms | 16 |
| Time Slots | 10 (7 periods + 3 breaks, TYPE_1 & TYPE_2) |
| Teachers | 21 |
| Batches | 12 |
| Students | 10 (sample) |
| Teacher-Course assignments | 32 |

---

*© 2026 SamaySetu Project — All rights reserved. Patent pending.*
