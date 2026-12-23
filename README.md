# EduVerse 3D — Learning Lab

### An Immersive, AI-Powered Learning Management Platform

EduVerse 3D is a full-stack virtual education platform combining immersive 3D environments, AI-assisted learning, computer vision, live classrooms, and academic management.

The platform provides dedicated workspaces for students, teachers, and administrators.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, REST APIs |
| 3D Visualization | Three.js, WebGL, Canvas API |
| Computer Vision | Python, OpenCV, MediaPipe |
| Real-Time Communication | WebRTC, WebSocket |
| AI Integration | Nova AI, OpenAI API |
| Authentication | Sessions, JWT, Google OAuth |
| Security | scrypt, CSRF Protection, TOTP |
| Storage | JSON, PostgreSQL Migration Schema |
| Payments | Razorpay, Stripe |
| Testing | Node.js Test Runner |
| Deployment | Render, GitHub Actions, Nginx |

---

## User Portals

### 1. Student Portal

A personalized workspace for interactive learning.

- Learning dashboard and progress tracking
- Course discovery and enrollment
- Interactive 3D campus
- Virtual classrooms
- Assignments and examinations
- Coding challenges
- Nova AI learning assistant
- Computer vision experiments
- Digital certificates
- Study groups and discussions
- Career guidance
- Personal notes and reading lists
- Achievement badges and learning streaks

### 2. Teacher Portal

A dedicated workspace for teaching and academic management.

- Course creation and management
- Student enrollment tracking
- Assignment creation and grading
- Quiz and examination builder
- Question banks
- Rubric-based evaluation
- Live classroom management
- Student performance analytics
- Classroom announcements
- Discussion moderation

### 3. Administrator Portal

A centralized platform for institutional management.

- User and role management
- Institution and campus management
- Department and academic term configuration
- Class and enrollment management
- Permission management
- Institutional branding
- Payment and subscription records
- Reports and analytics
- Administrative audit logs
- Backup management

---

## Key Features

### Nova AI Learning Assistant

Nova supports personalized learning and academic productivity.

- AI-powered tutoring
- Study notes and summaries
- Quiz and flashcard generation
- Programming guidance
- Personalized study plans
- Assignment explanations
- Learning recommendations
- Streaming chat responses
- Local fallback when AI services are unavailable

### Computer Vision & Vision Lab

An interactive lab combining webcam input and computer vision.

- Real-time hand tracking
- Air drawing
- Gesture recognition
- Virtual keyboard
- Gesture-controlled presentations
- Interactive simulations
- Hand-controlled learning experiences

#### Gesture Controls

| Gesture | Action |
|---|---|
| Index finger raised | Draw |
| Open palm | Stop drawing |
| Two fingers | Change pen color |
| Closed fist | Toggle eraser |
| Thumbs up/down | Adjust brush size |

### Virtual Classrooms

- Live audio and video
- Screen sharing
- Real-time chat
- Collaborative whiteboard
- Hand raising
- Live polls
- Breakout rooms
- Participant management
- Session recording

### Assessment Engine

- Multiple-choice questions
- True or false questions
- Fill-in-the-blank questions
- Short and descriptive answers
- Coding challenges
- Randomized question banks
- Timed examinations
- Automatic objective grading
- Rubric-based evaluation
- Performance analytics

### Interactive Coding Lab

- Browser-based code editor
- Standard input and output
- Programming challenges
- Automated test cases
- Saved coding projects
- Optional external language execution integration

### Additional Modules

| Module | Features |
|---|---|
| Learning Twin | Concept mastery and progress insights |
| Certificates | Issuance and public verification |
| Study Groups | Shared notes and messaging |
| Language Lab | Vocabulary and speaking practice |
| Career Center | Career preparation and guidance |
| Digital Library | Reading lists and borrowing |
| Gamification | XP, levels and achievements |
| Parent Portal | Linked student progress |
| Calendar | Events, deadlines and sessions |

---

## System Architecture

```text
                    EDUVERSE 3D
                         |
               +---------+---------+
               |                   |
           FRONTEND             BACKEND
        HTML / CSS / JS        Node.js API
               |                   |
       +-------+-------+    +------+------+
       |       |       |    |      |      |
    Student Teacher   Admin Auth  Learning Admin
               |                   |
               +---------+---------+
                         |
                  Storage Layer
                         |
              +----------+----------+
              |          |          |
            Users      Courses    Results
```

---

## Project Structure

```text
eduverse-3d/
|
|-- index.html
|-- app.js
|-- styles.css
|-- vision-hands.js
|
|-- backend/
|   |-- server.js
|   |-- nova.js
|   |-- jwt.js
|   |-- google.js
|   |-- payments.js
|   |-- storage.js
|   |-- email.js
|   |-- search.js
|   |-- monitor.js
|   `-- notify.js
|
|-- opencv-drawing/
|   |-- server.py
|   |-- hands.py
|   |-- gestures.py
|   `-- requirements-mediapipe.txt
|
|-- migrations/
|   `-- 001_initial.sql
|
|-- scripts/
|   |-- backup.sh
|   |-- check-production.mjs
|   `-- load-test.mjs
|
|-- docs/
|   |-- DEPLOYMENT.md
|   `-- POSTGRES.md
|
|-- .github/
|   `-- workflows/
|
|-- .env.example
|-- .gitignore
|-- package.json
|-- package-lock.json
|-- render.yaml
|-- TECH_STACK.md
`-- README.md
```

---

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- Modern web browser
- Python 3.12 for optional MediaPipe support

### 1. Clone the Repository

```bash
git clone https://github.com/Sanjanabanjare/eduverse-3d.git
cd eduverse-3d
```

### 2. Install Dependencies

```bash
npm ci
```

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Add your own credentials to the local `.env` file for any external services you intend to use.

### 4. Start the Application

```bash
npm start
```

### 5. Open in Browser

[http://127.0.0.1:4173](http://127.0.0.1:4173)

---

## Security & Privacy

EduVerse includes security and privacy controls such as

- Password hashing
- Server-side authorization
- JWT and session management
- CSRF protection
- Rate limiting
- Role-based permissions
- Administrative audit logging
- Environment-based secret management
- Consent-based camera features

Never commit real credentials, API keys, or private user data.

---

## Testing

The project includes automated tests covering

- Authentication and authorization
- Course and enrollment management
- Assignments and grading
- Examination workflows
- API validation
- Security controls
- AI assistant functionality
- Classroom operations

---

## Deployment

Deployment resources include

- Render configuration
- GitHub Actions workflows
- Nginx configuration guidance
- Environment-based settings
- Backup utilities
- Production readiness checks

External integrations require configuration and validation before production use.

---

## Future Roadmap

- PostgreSQL-backed persistence
- Scalable video conferencing
- Improved code execution isolation
- Advanced adaptive learning
- Mobile application support
- Expanded institutional integrations

---

## License & Acknowledgements

Review the project's license and third-party notices before redistribution.

Third-party notices are available in the `LICENSES/` directory.

---

### EduVerse 3D — Learning Without Boundaries

Bridging education, artificial intelligence, computer vision, and immersive technology.
