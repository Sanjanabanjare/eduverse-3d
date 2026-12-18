
# EduVerse 3D — Learning Lab
### An Immersive, AI-Powered Learning Management & Virtual Education Platform

EduVerse 3D is a full-stack, browser-based learning ecosystem designed to transform traditional digital education into an interactive, intelligent, and collaborative experience.

The platform integrates three independent workspaces — Student, Teacher, and Administrator — with immersive 3D environments, AI-assisted learning, computer vision experiments, interactive assessments, virtual classrooms, institutional administration, and personalized learning analytics.

Built using a lightweight frontend architecture and a dependency-minimal Node.js backend, EduVerse combines educational technology, real-time communication, artificial intelligence, and computer vision into a unified learning platform.

**Engineering Focus:** Full-Stack Development · AI Integration · Computer Vision · WebRTC · REST API Architecture · Role-Based Access Control · Educational Technology

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, REST APIs |
| Real-Time Communication | WebSocket, WebRTC, WebSocket Signaling |
| AI Integration | OpenAI API, Nova AI |
| Computer Vision | Python, OpenCV, MediaPipe |
| 3D & Visualization | WebGL, Canvas API, Three.js |
| Authentication | Server-side Sessions, JWT, Google OAuth |
| Security | scrypt, CSRF Protection, TOTP, Rate Limiting |
| Database / Storage | JSON Persistence, PostgreSQL Migration Schema |
| Video Processing | MediaRecorder, WebRTC |
| External Integrations | Razorpay, Stripe, Google OAuth, Resend, SendGrid, S3 |
| Testing | Node.js Test Runner, API Integration Tests |
| DevOps | GitHub Actions, Render, Nginx, Systemd |

---

## Core Platform Architecture

EduVerse operates through three independent role-based workspaces, each with dedicated navigation, functionality, permissions, and backend authorization.

### 1. Student Portal — Learning Space

A personalized learning environment designed to make education interactive, measurable, and accessible.

**Features:**
- Personalized learning dashboard and progress tracking.
- Course discovery, enrollment, and lesson management.
- Interactive 3D campus with navigable learning environments.
- Virtual classrooms and collaborative whiteboards.
- Assignments, quizzes, examinations, and coding challenges.
- AI-powered learning assistant and personal study planner.
- Vision & Simulation Lab with webcam-based experiments.
- Learning Twin with concept mastery and performance insights.
- Digital certificates with public verification.
- Gamification through XP, levels, achievements, and daily streaks.
- Course discussions, study groups, and community interactions.
- Career guidance, internship discovery, and placement preparation.
- Personal notes, reading lists, and offline lesson access.
- Parent-linked learning progress and performance reports.

### 2. Teacher Portal — Teaching Workspace

A dedicated educational management environment for instructors to create learning content, manage classes, evaluate performance, and collaborate with students.

**Features:**
- Teaching dashboard with assigned classes and assessment summaries.
- Course creation, editing, publishing, and content management.
- Modular course structures with lessons and learning resources.
- Student enrollment and attendance management.
- Assignment creation, submission tracking, and grading.
- Advanced quiz and examination creation.
- Question banks and reusable assessment templates.
- Rubric-based evaluation and personalized feedback.
- Student performance and learning analytics.
- Vision Lab experiment assignments and attempt monitoring.
- Live classroom scheduling and collaborative teaching tools.
- Announcements, notifications, and discussion moderation.
- Teacher workload and course completion reports.

### 3. Administrator Portal — Institutional Control Center

A centralized administration environment for managing educational institutions, users, academic operations, security, and platform-wide configurations.

**Features:**
- User management and account approval workflows.
- Dedicated teacher, student, and parent management.
- Institution, campus, department, and academic term management.
- Class creation, assignment, and enrollment management.
- Role-Based Access Control and granular permission management.
- Course publishing and institutional content governance.
- Subscription plans, fee structures, and payment records.
- Institutional branding and platform configuration.
- Reports, analytics, and CSV exports.
- Security monitoring and authentication activity logs.
- Audit trails for administrative operations.
- Backup and restore management.
- Integration configuration for external services.
- Multi-institution administration and organizational scoping.

---

## Advanced Engineering Features

### 1. AI-Powered Learning Ecosystem — Nova

Nova is an integrated educational assistant designed to support personalized learning, academic productivity, and intelligent content generation.

**AI Capabilities:**
- Personal AI tutor and doubt-solving assistant.
- Automated study notes and content summarization.
- AI-generated quizzes and flashcards.
- Personalized study plans based on actual course enrollments.
- Coding mentor and programming guidance.
- Assignment assistance through hints and explanations.
- Research and writing assistance.
- Learning recommendations based on recorded performance.
- Teacher-focused AI assistance.
- Student performance analysis.

**AI Chat Architecture:**
- OpenAI chat completion integration.
- Context-aware conversation history.
- Per-user persistent conversation records.
- Server-Sent Events (SSE) for streaming responses.
- Message regeneration and conversation management.
- Safe Markdown rendering and response handling.
- Built-in local fallback when external AI services are unavailable.

**Configuration:**

```bash
OPENAI_API_KEY=your_api_key
NOVA_MODEL=gpt-4o-mini
```

The API key is loaded from environment variables and is never stored in frontend code.

### 2. Computer Vision & Hand Gesture Recognition

An interactive Vision & Simulation Lab combining webcam input, computer vision, and browser-based educational experiments.

**Technology:** Python, OpenCV, MediaPipe, JavaScript.

**Capabilities:**
- Real-time hand landmark detection.
- Webcam-based air drawing.
- Gesture-controlled presentation.
- Virtual air keyboard.
- Gesture recognition and interaction experiments.
- Hand-controlled educational simulations.
- Object color detection and interaction.
- Physics and chemistry simulations.
- 3D molecule interaction.
- Accessibility-focused gesture controls.

**Hand Tracking Implementation:**
- MediaPipe hand landmark detection with 21 landmarks per hand.
- Adaptive One Euro filtering for fingertip smoothing.
- Gesture debouncing for stable drawing interactions.
- Quadratic curve rendering for smoother strokes.
- OpenCV contour-tracking fallback.
- Local webcam processing without storing camera frames.

**Gesture Controls:**

| Gesture | Action |
|---|---|
| Index finger raised | Draw |
| Open palm | Stop drawing |
| Two fingers | Change pen color |
| Closed fist | Toggle eraser |
| Thumbs up/down | Adjust brush size |

**Python Environment Setup:**

```bash
cd opencv-drawing

python3.12 -m venv .venv-mediapipe

.venv-mediapipe/bin/python -m pip install -r requirements-mediapipe.txt
```

The Node.js server automatically starts the local Python vision service when the configured environment is available.

### 3. Advanced Assessment & Examination Engine

A comprehensive assessment system designed for structured evaluation, automated grading, and measurable academic performance.

**Question Types:**
- Multiple Choice Questions.
- Multiple Select Questions.
- True / False.
- Fill in the Blanks.
- Match the Following.
- Short Answer.
- Essay and Descriptive Questions.
- Programming and Coding Challenges.

**Advanced Capabilities:**
- Reusable question banks.
- Randomized question selection.
- Time-limited examinations.
- Configurable attempt limits.
- Negative marking.
- Adaptive difficulty.
- Per-question time tracking.
- Automatic grading for objective questions.
- Manual grading for descriptive responses.
- Rubric-based evaluation.
- Detailed examination analytics.
- Consent-based webcam proctoring with transparent student-facing controls.
- Certificate eligibility based on course and assessment completion.

### 4. Interactive Coding Lab

An integrated programming environment that enables students to practice coding and solve programming challenges.

**Features:**
- Browser-based code editor.
- Line numbering and keyboard tab support.
- Standard input and output handling.
- Code execution and error reporting.
- Save, edit, and manage coding projects.
- Teacher-created coding challenges.
- Automated test-case evaluation.
- Programming language selection.

**Execution Architecture:**
- JavaScript execution using Node.js VM isolation with execution time limits.
- External Judge0 integration for Python, Java, C++, C, Go, Ruby, and Rust.
- Per-user execution rate limiting.
- Configurable execution kill switch.

**Configuration:**

```bash
CODE_EXEC_ENABLED=true

JUDGE0_API_URL=your_judge0_url
JUDGE0_API_KEY=your_judge0_key
JUDGE0_API_HOST=your_judge0_host
```

External code execution requires Judge0 configuration. The local JavaScript execution environment is not equivalent to container-level security isolation.

### 5. Virtual Classroom & Real-Time Collaboration

An interactive online teaching environment supporting collaborative learning and live communication.

**Features:**
- WebRTC-based peer-to-peer video and audio.
- Live screen sharing.
- Real-time classroom chat.
- Hand-raising functionality.
- Live polls and interactive results.
- Question and answer management.
- Collaborative whiteboard.
- Teacher-controlled presentation slides.
- Breakout room management.
- Participant management and mute controls.
- Classroom attendance timestamps.
- Browser-based session recording.
- Session history and classroom analytics.

**Communication Architecture:**

```text
            TEACHER / STUDENTS
                    |
                    |
             WEB APPLICATION
                    |
          +---------+---------+
          |                   |
       WebRTC              WebSocket
          |                   |
     Audio / Video       Signaling Server
     Screen Sharing      Collaboration
          |                   |
          +---------+---------+
                    |
             LIVE CLASSROOM
```

WebRTC media is exchanged peer-to-peer in mesh mode. The backend handles signaling and collaboration events. The mesh architecture is intended for smaller classrooms; larger deployments require an SFU media server.

### 6. Institutional & Academic Management

Designed to support educational organizations through centralized institutional management.

**Features:**
- Multiple institutions and campuses.
- Department and academic-year management.
- Semester and term configuration.
- Institution-specific course management.
- Custom institutional branding.
- Granular organizational permissions.
- Academic fee structures.
- Student payment records.
- Subscription plan management.
- Course marketplace.
- Bulk student and teacher imports.
- Institutional reports and analytics.
- Automated audit records.
- Administrative backup and restoration.

**Role Architecture:**

```text
                 EDUVERSE
                     |
             ACCESS CONTROL
                     |
          +----------+----------+
          |          |          |
       SUPER      INSTITUTION  TEACHER
       ADMIN        ADMIN        |
          |          |          |
          +----------+----------+
                     |
                  STUDENT
                     |
                  PARENT
```

Authorization is enforced on the backend, not merely through frontend navigation or hidden interface elements.

---

## Additional Platform Capabilities

| Module | Features |
|---|---|
| Learning Twin | Progress tracking, concept mastery, streaks |
| Certificates | Automatic issuance and public verification |
| Study Groups | Shared notes, group messaging, invitations |
| Discussion Forums | Threads, replies, teacher moderation |
| Gamification | XP, levels, badges, leaderboards |
| Career Center | Career paths, internships, placement preparation |
| Language Lab | Vocabulary, speaking practice, multilingual interface |
| Digital Library | Books, e-books, borrowing, reading lists |
| Offline Learning | Lesson downloads and progress synchronization |
| Calendar | Academic events, deadlines, and live sessions |
| Parent Portal | Linked student progress and attendance |
| LTI Integration | LTI 1.1 tool-provider support |
| SCORM | Basic package import and lesson launch |
| xAPI | Learning activity statement storage |

---

## Authentication & Security Architecture

Security is integrated into the application architecture through server-side identity verification, access control, and request validation.

**Authentication:**
- Salted scrypt password hashing.
- Server-side session authentication.
- JWT access and refresh token support.
- Refresh token rotation and revocation.
- Google OAuth 2.0 integration.
- Administrator-only account provisioning.
- Email verification workflows.
- Password recovery using secure one-time codes.
- Optional TOTP-based multi-factor authentication.

**Application Security:**
- Server-side role verification.
- Protected administrator endpoints.
- CSRF protection.
- Secure HTTP-only cookies.
- SameSite cookie policies.
- Security response headers.
- Content Security Policy.
- Authentication and API rate limiting.
- Ownership validation on resource-based endpoints.
- Generic authentication errors.
- Administrative audit logging.
- Secure file access restrictions.
- Session revocation after password changes.

**Privacy Considerations:**
- Camera processing takes place locally in the Vision Lab.
- Proctoring requires explicit student consent.
- No facial recognition or identity matching is implemented.
- Classroom recordings remain on the teacher's device.
- Sensitive environment variables are not exposed through public APIs.

---

## Backend Architecture

The backend uses Node.js built-in modules and a lightweight dependency model to provide authentication, learning operations, administrative workflows, AI integrations, and real-time communication.

**Core Backend Modules:**

| Module | Responsibility |
|---|---|
| Authentication | Login, registration, sessions, JWT, OAuth |
| Authorization | Role and permission enforcement |
| Courses | Course creation, enrollment, lesson completion |
| Assignments | Submission, grading, feedback |
| Examinations | Question banks, tests, evaluation |
| Nova AI | AI assistant, chat, learning tools |
| Vision | Computer vision integration |
| Classroom | WebSocket signaling and collaboration |
| Payments | Test-mode and gateway integration |
| Storage | Local and S3-compatible storage |
| Notifications | In-app and email notification workflows |
| Analytics | Learning and institutional reporting |
| Monitoring | Error tracking and security events |
| Administration | Institutional and platform management |

---

## API Architecture

The application exposes RESTful API endpoints for independent platform modules.

**Authentication & Account**

```text
POST   /api/auth/signup
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/me
POST   /api/auth/refresh
POST   /api/auth/change-password
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
DELETE /api/auth/account
```

**Student & Learning**

```text
GET    /api/courses
POST   /api/courses/:id/enroll
GET    /api/my-enrollments
GET    /api/progress
POST   /api/attempts
GET    /api/vision/progress
GET    /api/notes
POST   /api/notes
GET    /api/search
```

**Teacher Operations**

```text
GET    /api/teacher
GET    /api/teacher/analytics
GET    /api/teacher/courses
POST   /api/teacher/courses
GET    /api/teacher/grading
GET    /api/teacher/vision-results
GET    /api/teacher/course-progress
```

**Administration**

```text
GET    /api/admin/users
GET    /api/admin/teachers
GET    /api/admin/students
GET    /api/admin/classes
GET    /api/admin/courses
GET    /api/admin/reports
GET    /api/admin/audit
GET    /api/admin/services
```

**Real-Time Communication**

```text
/ws
```

The API surface evolves with the application. Refer to the backend route implementation for the complete current endpoint list.

---

## Project Structure

```text
eduverse-3d/
│
├── index.html
├── app.js
├── styles.css
├── vision-hands.js
│
├── backend/
│   ├── server.js
│   ├── nova.js
│   ├── jwt.js
│   ├── google.js
│   ├── payments.js
│   ├── storage.js
│   ├── email.js
│   ├── cache.js
│   ├── search.js
│   ├── monitor.js
│   ├── notify.js
│   └── data/
│
├── opencv-drawing/
│   ├── server.py
│   ├── requirements-mediapipe.txt
│   └── .venv-mediapipe/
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
├── render.yaml
├── package.json
├── package-lock.json
├── .env.example
├── TECH_STACK.md
├── BACKEND_STRUCTURE.md
└── README.md
```

*Directory names above describe the major components; consult the repository for the complete file structure.*

---

## Getting Started

### Prerequisites

- Node.js 18 or later.
- npm.
- Python 3.12 for the optional MediaPipe hand-tracking service.
- A modern browser with WebGL and webcam support.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd eduverse-3d
```

### 2. Install Dependencies

```bash
npm ci
```

### 3. Start the Application

```bash
npm start
```

### 4. Open in Browser

```text
http://127.0.0.1:4173
```

The Node.js server delivers the frontend and API through the same origin, ensuring consistent session handling and browser permissions.

---

## Environment Configuration

Copy the example environment file and configure the services you intend to use.

```bash
cp .env.example .env
```

Common configuration variables:

```env
NODE_ENV=development
PORT=4173
APP_BASE_URL=http://127.0.0.1:4173

OPENAI_API_KEY=
NOVA_MODEL=gpt-4o-mini

JWT_SECRET=
EDUVERSE_ADMIN_SETUP_CODE=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
STRIPE_SECRET_KEY=

REDIS_URL=
SENTRY_DSN=

S3_ENDPOINT=
S3_BUCKET=
S3_ACCESS_KEY=
S3_SECRET_KEY=
```

Never commit real credentials, API keys, administrator passwords, or application data to version control.

---

## Testing & Quality Assurance

The project includes automated API, security, integration, and feature validation.

**Documented test results from previous validation runs:**

| Test Suite | Result |
|---|---:|
| Core API Tests | 44/44 passed |
| Security Tests | 39/39 passed |
| Full Feature Audit | 66/66 passed |
| Nova Chat Tests | 13 assertions |
| Live Classroom / Assignment / Coding Lab | 175/175 cumulative tests |
| Missing-Features Round | 144/144 cumulative tests |
| Additional Audit Fixes | Regression tests added |

These are historical results from their respective development rounds, not a claim that every current feature or third-party integration has been revalidated after every subsequent change.

**Validation Coverage:**
- Authentication and account provisioning.
- Role-based access and authorization.
- Course and enrollment workflows.
- Assignment submissions and grading.
- Institutional data isolation.
- Password recovery and MFA.
- API request validation.
- Static file exposure prevention.
- Administrative permissions.
- Learning progress persistence.
- AI response handling and local fallbacks.
- Classroom and assessment workflows.

---

## Deployment & Infrastructure

The project includes deployment-oriented infrastructure and operational tooling.

**Deployment Support:**
- Render deployment blueprint.
- HTTPS configuration through Caddy or Nginx.
- Systemd service configuration.
- Environment-based production configuration.
- Persistent storage configuration.
- Automated JSON backup scripts.
- Database migration documentation.
- Production readiness checks.
- Load-testing utilities.
- GitHub Actions workflow.

**Production Considerations:**

Although the application includes extensive engineering capabilities, several integrations require production configuration and validation.

| Component | Implementation Status |
|---|---|
| Student / Teacher / Admin Portals | Implemented |
| Backend API | Implemented |
| Role-Based Authorization | Implemented |
| AI Tools | Built-in fallback; OpenAI requires API key |
| Computer Vision | Local Python service |
| WebRTC Classroom | Implemented in documented development builds |
| JWT Authentication | Implemented |
| Google OAuth | Requires real credentials and live verification |
| Payments | Test mode / gateway configuration required |
| Email | Provider configuration required |
| S3 Storage | Optional external integration |
| Redis | Optional external integration |
| PostgreSQL | Migration schema available; JSON remains runtime storage |
| Monitoring | Local fallback; Sentry requires configuration |

---

## Engineering Highlights

- **Full-Stack Architecture:** Designed a modular learning platform with three independent role-based workspaces and centralized backend authorization.
- **AI Engineering:** Integrated contextual AI conversations, streaming responses, educational content generation, and personalized learning assistance.
- **Computer Vision:** Implemented webcam-based hand tracking, gesture interaction, and real-time visual processing using OpenCV and MediaPipe.
- **Real-Time Systems:** Developed WebRTC-based communication and WebSocket signaling for collaborative classroom experiences.
- **Security Engineering:** Implemented session authentication, JWT rotation, MFA, CSRF protection, resource ownership validation, and granular permissions.
- **Assessment Systems:** Engineered adaptive examinations, automated evaluation, question banks, and rubric-based grading.
- **Institutional Architecture:** Built multi-institution administration, academic management, enrollment workflows, and reporting capabilities.
- **Developer Infrastructure:** Added automated testing, backup scripts, deployment configuration, and production pre-flight checks.

---

## Future Engineering Roadmap

Potential improvements for larger-scale deployments include:

- PostgreSQL-backed transactional persistence.
- Distributed session management.
- SFU-based video infrastructure for large classrooms.
- Container-isolated multi-language code execution.
- Advanced AI-driven adaptive learning models.
- Centralized observability and performance monitoring.
- Automated end-to-end browser testing.
- Mobile application support.
- Production-grade object storage and backup infrastructure.
- Expanded institutional integrations.

---

## License & Third-Party Acknowledgements

Review the project's existing license files and third-party notices before redistribution.

The webcam drawing implementation references two supplied OpenCV sketching examples. The MIT notice for the first reference is preserved in:

`LICENSES/livecam-sketching-MIT.txt`

The second referenced archive did not include a license file. Review its provenance and licensing before redistributing derived material.

---

<p align="center">
  <h3>EduVerse 3D — Learning Without Boundaries.</h3>
  <p>Bridging Education, Artificial Intelligence, Computer Vision, and Immersive Technology.</p>
</p>
