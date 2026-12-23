# EduVerse 3D — Parent Portal & Announcements

## Overview

The Parent Portal connects parents and guardians with student learning progress, academic performance, attendance, and institutional announcements.

It provides a dedicated workspace for family engagement within EduVerse 3D.

---

## Key Features

### Parent Dashboard

- Linked student profiles
- Course enrollment summaries
- Course completion tracking
- Quiz performance insights
- Attendance reports
- XP and learning levels
- Digital certificate viewing
- Personalized student progress cards

### Parent–Student Linking

- Secure student linking workflow
- Support for multiple guardians
- Student-generated linking codes
- Administrative linking tools
- Duplicate link prevention
- Institutional access controls

### Announcements

- Institution-specific announcements
- Parent, student, and teacher audiences
- Announcement feeds
- Administrative publishing tools
- Announcement editing and deletion
- Role-based visibility

---

## User Roles

| Role | Access |
|---|---|
| Parent | Linked student progress and announcements |
| Student | Personal learning information and announcements |
| Teacher | Teaching workspace and relevant announcements |
| Institution Admin | Family management and institutional announcements |
| Super Admin | Platform-wide administrative management |

---

## Parent Dashboard

The dashboard provides a consolidated view of linked students.

### Student Information

- Student name and profile
- Learning level
- XP achievements
- Enrolled courses
- Completed courses

### Academic Performance

- Average quiz scores
- Recent assessment results
- Course completion progress
- Earned certificates

### Attendance

- Attendance summary
- Sessions attended
- Attendance percentage

---

## System Architecture

```text
                  EDUVERSE 3D
                       |
              Access Control Layer
                       |
       +---------------+---------------+
       |               |               |
     Admin          Teacher         Student
                                       |
                                 Parent Linking
                                       |
                                     Parent
                                       |
                                Parent Dashboard
```

Access to student information is controlled through backend authorization and verified parent–student relationships.

---

## Backend Modules

| Module | Responsibility |
|---|---|
| `backend/family.js` | Parent and student relationship management |
| `backend/server.js` | API routing and authorization |
| `backend/org.js` | Institutional access and permissions |

---

## Data Model

| Entity | Purpose |
|---|---|
| Parent Links | Stores parent–student relationships |
| Announcements | Stores institution announcements |
| Student Link Codes | Supports student linking workflows |

---

## API Overview

### Parent APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/parent/link` | Link a student account |
| GET | `/api/parent/children` | Retrieve linked students |
| GET | `/api/parent/children/:id/results` | Retrieve academic results |
| GET | `/api/parent/announcements` | View relevant announcements |

### Student APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/student/link-code` | Retrieve a student linking code |
| GET | `/api/announcements` | View relevant announcements |

### Administrative APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/admin/parent-links` | Create a parent–student link |
| GET | `/api/admin/parent-links` | List authorized links |
| DELETE | `/api/admin/parent-links/:id` | Remove a link |
| POST | `/api/admin/announcements` | Publish an announcement |
| GET | `/api/admin/announcements` | List announcements |
| PATCH | `/api/admin/announcements/:id` | Update an announcement |
| DELETE | `/api/admin/announcements/:id` | Delete an announcement |

---

## Security & Privacy

The module is designed around

- Role-based authorization
- Institutional data isolation
- Parent–student relationship validation
- Restricted access to academic records
- Duplicate relationship prevention
- Administrative permission checks
- Audience-based announcement visibility

Parents should only access academic information for students linked to their accounts.

---

## Frontend Experience

### Parent Portal

- Dedicated navigation
- Student profile cards
- Academic progress indicators
- Attendance summaries
- Certificate lists
- Announcement feed

### Administrative Workspace

- Parent–student linking tools
- Announcement creation
- Announcement management
- Audience selection

---

## Testing

The planned test coverage includes

- Parent–student linking
- Duplicate link prevention
- Institutional access restrictions
- Parent dashboard authorization
- Announcement visibility
- Administrative permission validation

---

## Related Modules

- Authentication
- Institutional Management
- Course Management
- Assessments
- Attendance
- Digital Certificates
- Notifications

---

**EduVerse 3D — Learning Without Boundaries**
