# 🔌 API Reference — SamaySetu

> REST API endpoints exposed by the Spring Boot backend.
> All authenticated endpoints require `Authorization: Bearer <jwt>` header.

---

## Base URL

| Environment | URL |
|-------------|-----|
| Development | `http://localhost:8083` |
| Production | `https://api.samaysetu.example.com` (AWS ALB + EC2) |

---

## Authentication

### Public Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/auth/login` | Login with email + password → returns JWT |
| `POST` | `/auth/register` | Self-registration (MITAOE email only) |
| `GET` | `/auth/verify-email?token=` | Verify email via one-time token |
| `POST` | `/auth/forgot-password` | Request password reset link |
| `POST` | `/auth/reset-password` | Submit new password with reset token |
| `POST` | `/auth/change-first-password` | First-login forced password change |

### Login Response
```json
{
  "email": "teacher@mitaoe.ac.in",
  "token": "<jwt>",
  "role": "TEACHER",
  "firstLogin": false
}
```

---

## Academic Structure (Admin/HOD/TC)

### Academic Years

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/academic-years` | List all academic years |
| `GET` | `/api/academic-years/current` | Get current academic year |
| `POST` | `/admin/api/academic-years` | Create academic year |
| `PUT` | `/admin/api/academic-years/{id}` | Update academic year |
| `DELETE` | `/admin/api/academic-years/{id}` | Delete academic year |

### Departments

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/api/departments` | List departments |
| `POST` | `/admin/api/departments` | Create department |
| `PUT` | `/admin/api/departments/{id}` | Update department |
| `DELETE` | `/admin/api/departments/{id}` | Delete department |

### Courses

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/api/courses` | List courses |
| `POST` | `/admin/api/courses` | Create course |
| `PUT` | `/admin/api/courses/{id}` | Update course |
| `DELETE` | `/admin/api/courses/{id}` | Delete course |

### Divisions

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/api/divisions` | List divisions |
| `POST` | `/admin/api/divisions` | Create division |
| `PUT` | `/admin/api/divisions/{id}` | Update division |
| `DELETE` | `/admin/api/divisions/{id}` | Delete division |

### Batches

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/api/batches` | List batches |
| `POST` | `/admin/api/batches` | Create batch |
| `DELETE` | `/admin/api/batches/{id}` | Delete batch |

### Rooms

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/api/rooms` | List all rooms |
| `POST` | `/admin/api/rooms` | Create room |
| `PUT` | `/admin/api/rooms/{id}` | Update room |
| `DELETE` | `/admin/api/rooms/{id}` | Delete room |

### Time Slots

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/time-slots` | List time slots (all authenticated users) |
| `GET` | `/admin/api/time-slots` | List time slots (admin view) |
| `POST` | `/admin/api/time-slots` | Create time slot |
| `PUT` | `/admin/api/time-slots/{id}` | Update time slot |
| `DELETE` | `/admin/api/time-slots/{id}` | Delete time slot |

---

## Timetable Operations (Admin/HOD/TC)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/timetable/entries` | Create timetable entry (runs 8 conflict checks) |
| `PUT` | `/api/timetable/entries/{id}` | Update entry (also used by drag-and-drop) |
| `DELETE` | `/api/timetable/entries/{id}` | Delete single entry |
| `POST` | `/api/timetable/lab-session` | Create lab session (N×2 entries atomically) |
| `DELETE` | `/api/timetable/lab-groups/{id}` | Delete entire lab session group |
| `POST` | `/api/timetable/copy` | Copy draft entries from one division to another |
| `GET` | `/api/timetable/validate` | Pre-publish validation (errors + warnings) |
| `POST` | `/api/timetable/publish` | Publish division timetable |
| `POST` | `/api/timetable/archive` | Archive published timetable |

### Timetable Read (All Authenticated)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/timetable/division/{id}` | Published division timetable |
| `GET` | `/api/timetable/teacher/{id}` | Published teacher timetable |

### Export

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/timetable/export/division/{id}/pdf` | Division PDF (A4 Landscape) |
| `GET` | `/api/timetable/export/division/{id}/excel` | Division Excel (.xlsx) |
| `GET` | `/api/timetable/export/teacher/{id}/pdf` | Teacher PDF |

---

## Staff Management (Admin + HOD)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/admin/upload-staff` | Bulk CSV staff upload |
| `POST` | `/admin/create-staff` | Manually create a staff member |
| `GET` | `/api/teachers` | List all teachers |
| `GET` | `/api/teachers/pending-approvals` | List pending teacher approvals |
| `POST` | `/api/teachers/{id}/approve` | Approve teacher |
| `POST` | `/api/teachers/{id}/reject` | Reject teacher with reason |
| `PUT` | `/api/teachers/{id}` | Update teacher profile (admin) |
| `DELETE` | `/api/teachers/{id}` | Deactivate teacher |

---

## Staff Self-Service (All Roles)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/staff/profile` | Get own profile |
| `PUT` | `/api/staff/profile` | Update own profile (limited fields) |
| `POST` | `/api/staff/change-password` | Change password (requires current) |
| `GET` | `/api/staff/availability` | Get own availability |
| `PUT` | `/api/staff/availability` | Save weekly availability (replaces all) |

---

## Error Responses

All errors return a consistent JSON structure:

```json
{
  "message": "Human-readable error description",
  "status": 409,
  "timestamp": "2026-06-06T10:30:00"
}
```

Conflict errors (409) include an additional field:
```json
{
  "message": "Timetable conflicts detected",
  "conflicts": [
    "Teacher conflict: Prof. Patil already has a class on MONDAY at Period 3",
    "Room conflict: H202 is already booked on MONDAY at Period 3"
  ]
}
```

---

*© 2026 SamaySetu Project — All rights reserved. Patent pending.*
