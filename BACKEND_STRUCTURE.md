# EduVerse 3D — Backend Structure

## Overview

EduVerse 3D uses a modular Node.js backend designed to support academic management, interactive learning, real-time classrooms, AI assistance, and institutional administration.

The architecture combines REST APIs, WebSocket communication, role-based authorization, and modular service implementations.

---

## Architecture Layout

| Component | Implementation | Purpose |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Browser-based learning platform |
| Backend | `backend/server.js` | HTTP server and API routing |
| Data Layer | JSON persistence | Runtime application storage |
| Database Schema | `migrations/001_initial.sql` | PostgreSQL migration target |
| Services | Backend JavaScript modules | Specialized application functionality |
| Real-Time Communication | WebSocket | Classroom signaling and collaboration |
| Authentication | Sessions and JWT | Account authentication |
| Authorization | Role-based access control | Permission enforcement |

---

## Project Structure

```text
eduverse-3d/
│
├── index.html
├── app.js
├── styles.css
├── security-utils.js
├── vision-hands.js
│
├── backend/
│   ├── server.js
│   ├── jwt.js
│   ├── google.js
│   ├── org.js
│   ├── exam.js
│   ├── classroom.js
│   ├── live.js
│   ├── nova.js
│   ├── payments.js
│   ├── storage.js
│   ├── email.js
│   ├── search.js
│   ├── cache.js
│   ├── notify.js
│   ├── monitor.js
│   ├── csv.js
│   └── idempotency.js
│
├── opencv-drawing/
│   ├── server.py
│   ├── hands.py
│   ├── gestures.py
│   └── requirements-mediapipe.txt
│
├── migrations/
│   └── 001_initial.sql
│
├── scripts/
│   ├── backup.sh
│   ├── check-production.mjs
│   └── load-test.mjs
│
├── docs/
│   ├── DEPLOYMENT.md
│   └── POSTGRES.md
│
├── .github/
│   └── workflows/
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

This structure highlights the main application components.

---

## Backend Modules

| Module | Responsibility |
|---|---|
| `server.js` | HTTP server, API routing, and application logic |
| `jwt.js` | JWT generation and verification |
| `google.js` | Google OAuth integration |
| `org.js` | Institutional and organizational management |
| `exam.js` | Examination and assessment functionality |
| `classroom.js` | Classroom management |
| `live.js` | Live classroom communication |
| `nova.js` | AI-powered learning assistance |
| `payments.js` | Payment provider integration |
| `storage.js` | Local and S3-compatible file storage |
| `email.js` | Email delivery workflows |
| `search.js` | Platform search |
| `cache.js` | Cache management |
| `notify.js` | Notification workflows |
| `monitor.js` | Error monitoring |
| `csv.js` | CSV processing |
| `idempotency.js` | Duplicate request prevention |

---

## Application Domains

### Authentication & Accounts

- User registration and login
- Session management
- JWT authentication
- Google OAuth integration
- Password recovery
- Email verification
- Multi-factor authentication

### Courses & Learning

- Course creation and enrollment
- Lessons and learning materials
- Progress tracking
- Learning activity records
- Digital certificates

### Assignments & Assessments

- Assignment management
- Submission tracking
- Quiz and examination management
- Question banks
- Automated and manual grading
- Performance analytics

### Live Classrooms

- WebSocket signaling
- WebRTC communication
- Live classroom chat
- Collaborative whiteboards
- Attendance tracking
- Classroom session management

### Institutional Management

- Institution and campus management
- Department administration
- Academic terms
- User and role management
- Organizational permissions
- Reporting and analytics

### AI & Computer Vision

- Nova AI learning assistance
- Personalized study tools
- AI-generated quizzes
- Programming guidance
- Hand gesture recognition
- Webcam-based learning experiments

---

## Data Layer

EduVerse currently uses JSON-based persistence for runtime application data.

A PostgreSQL migration schema is available in `migrations/001_initial.sql`.

Full PostgreSQL runtime integration requires additional data-layer implementation.

### Core Data Collections

| Domain | Data |
|---|---|
| Users | Accounts, roles, and profiles |
| Courses | Courses, modules, and lessons |
| Enrollments | Student course registrations |
| Assignments | Assignments and submissions |
| Assessments | Quizzes, exams, and attempts |
| Classrooms | Live sessions and attendance |
| Discussions | Discussion threads and replies |
| Notifications | User notification records |
| Certificates | Certificate issuance and verification |
| Progress | Lesson completion and learning activity |

---

## Real-Time Architecture

```text
          STUDENT / TEACHER
                  |
          WEB APPLICATION
                  |
         +--------+--------+
         |                 |
      WebRTC           WebSocket
         |                 |
    Audio / Video      Signaling
    Screen Sharing     Chat Events
         |             Collaboration
         +--------+--------+
                  |
            LIVE CLASSROOM
```

WebRTC supports peer-to-peer media communication.

WebSocket handles signaling and collaborative events.

---

## Security Architecture

The backend includes security controls such as

- Password hashing with scrypt
- Server-side authentication
- JWT verification
- Role-based access control
- CSRF protection
- Request rate limiting
- Resource ownership validation
- Administrative audit logging
- Environment-based secret configuration

---

## External Integrations

External services are configured through environment variables.

| Service | Purpose |
|---|---|
| OpenAI | AI-assisted learning |
| Google OAuth | Authentication |
| Razorpay | Payment processing |
| Stripe | Payment processing |
| S3-compatible Storage | Object storage |
| Resend | Email delivery |
| SendGrid | Email delivery |
| Redis | Caching |
| Sentry | Error monitoring |

External integrations may require credentials and additional production validation.

Local development uses available fallback mechanisms.

---

## Configuration & Privacy

Use `.env.example` as a template for local configuration.

Keep the following private

- Environment files containing real credentials
- API keys and access tokens
- Administrator passwords
- User data
- Private uploads
- Database backups

These files should remain outside the public repository.

---

## Testing

The backend includes automated tests for

- Authentication and authorization
- API request handling
- Academic workflows
- Assessments and grading
- Classroom functionality
- Institutional permissions
- Security controls
- Service integrations

---

## Deployment

Deployment resources include

- GitHub Actions workflows
- Render configuration
- Environment-based configuration
- Backup utilities
- Production readiness checks
- Load-testing scripts

Review the deployment documentation before configuring a production environment.

---

## Future Improvements

- PostgreSQL-backed runtime persistence
- Distributed caching and sessions
- Scalable video infrastructure
- Container-isolated code execution
- Expanded monitoring
- Additional institutional integrations

---

## Related Documentation

- [Technology Stack](TECH_STACK.md)
- [Technical Contract](TECHNICAL_CONTRACT.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [PostgreSQL Migration Guide](docs/POSTGRES.md)
- [Project README](README.md)

---

**EduVerse 3D — Learning Without Boundaries**
