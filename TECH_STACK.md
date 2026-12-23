# EduVerse 3D — Technology Stack

## Overview

EduVerse 3D is a full-stack learning platform built with a lightweight, modular architecture.

The technology stack supports immersive education, AI-assisted learning, real-time collaboration, and role-based academic management.

---

## Technology Overview

| Category | Technology | Purpose |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript | Interactive user interfaces |
| Backend | Node.js | Server-side application logic |
| API | REST APIs | Client-server communication |
| Authentication | Sessions, JWT | Secure account access |
| Authorization | Role-Based Access Control | Permission management |
| Real-Time Communication | WebSocket (`ws`) | Live classroom signaling and chat |
| Video Communication | WebRTC | Audio, video, and screen sharing |
| 3D Visualization | CSS 3D Transforms | Interactive campus environments |
| Computer Vision | Python, OpenCV, MediaPipe | Hand tracking and gesture recognition |
| AI Integration | Nova AI, OpenAI API | Personalized learning assistance |
| Storage | JSON | Local application persistence |
| Database Migration | PostgreSQL | Future relational persistence |
| Object Storage | Local Disk, S3-compatible Storage | File management |
| Security | scrypt, CSRF Protection, TOTP | Application security |
| Testing | Node.js Test Runner | Automated testing |
| DevOps | GitHub Actions, Render | CI and deployment |

---

## Frontend Architecture

The frontend uses vanilla HTML, CSS, and JavaScript.

### Features

- Responsive interfaces
- Role-based navigation
- Interactive dashboards
- CSS-based 3D campus visualization
- Browser-based learning tools
- Real-time classroom interactions
- No mandatory frontend build step

---

## Backend Architecture

The backend uses Node.js with the built-in HTTP module.

### Features

- REST API architecture
- Authentication and authorization
- Course and enrollment management
- Assessment processing
- WebSocket communication
- File storage abstraction
- AI integration
- Administrative reporting

---

## AI Integration

Nova provides AI-assisted educational tools.

### Capabilities

- Personalized tutoring
- Study planning
- Quiz generation
- Content summarization
- Programming assistance
- Learning recommendations
- Local fallback responses

External AI functionality can be enabled through environment configuration.

---

## Data Storage

### Current Runtime

- JSON-based persistence
- Local development storage
- S3-compatible file storage integration

### Migration Target

PostgreSQL schema files are available for future relational data persistence.

Full PostgreSQL runtime support requires additional data-layer implementation.

---

## Real-Time Communication

EduVerse uses WebSocket and WebRTC technologies.

### WebSocket

- Classroom signaling
- Live chat
- Collaborative events

### WebRTC

- Audio communication
- Video communication
- Screen sharing

---

## Security

The application includes security mechanisms such as

- Password hashing with scrypt
- Session authentication
- JWT authentication
- Role-based authorization
- CSRF protection
- Rate limiting
- Optional TOTP authentication
- Environment-based secret configuration

---

## Computer Vision

The Vision Lab combines Python, OpenCV, and MediaPipe.

### Capabilities

- Hand landmark detection
- Gesture recognition
- Webcam-based drawing
- Virtual keyboard interactions
- Interactive learning experiments

---

## Architecture Decisions

The following technology choices support a lightweight development workflow.

| Component | Current Approach |
|---|---|
| React + Vite | Vanilla HTML, CSS, and JavaScript |
| Three.js Campus | CSS 3D transforms |
| Express.js | Node.js HTTP module |
| MongoDB | JSON persistence with PostgreSQL migration schema |
| Cloudinary | Local and S3-compatible storage |
| Socket.IO | WebSocket (`ws`) |
| FastAPI AI Services | Node.js-based Nova integration |

---

## Future Improvements

Potential architecture enhancements include

- PostgreSQL-backed persistence
- Distributed caching
- Scalable video conferencing
- Container-isolated code execution
- Expanded AI capabilities
- Automated browser testing

---

## Configuration

External integrations use environment variables.

Keep API keys, passwords, tokens, and private application data out of the public repository.

---

**EduVerse 3D — Learning Without Boundaries**
