# EduVerse 3D — Technical Architecture

## Overview

EduVerse 3D uses a modular architecture designed to support scalable learning services, flexible integrations, and local development.

## Architecture Principles

- Environment-based configuration
- Local development fallbacks
- Optional external integrations
- Modular backend services
- Role-based data access
- Clear documentation of integration limitations

## Technical Modules

### 1. PostgreSQL Schema

A relational migration schema covering:

- Institutions and campuses
- Departments and academic terms
- Users and enrollments
- Courses and lessons
- Quizzes and assessments
- Fee management
- Marketplace listings
- Subscriptions

The JSON store remains the runtime default. PostgreSQL is a migration target.

### 2. Storage Abstraction

Supports local file storage and optional S3-compatible storage.

- File saving and retrieval
- File deletion
- Image validation
- Environment-based provider configuration

### 3. Email Services

Supports a local development outbox and optional email providers.

- Resend
- SendGrid
- Password recovery emails
- Email notifications

### 4. Payment Integration

Supports development test mode and optional payment providers.

- Razorpay
- Stripe
- Payment order creation
- Webhook verification

### 5. Full-Text Search

An in-memory search index designed for:

- Courses
- Lessons
- Quizzes
- Organization-scoped search results

### 6. Caching

Supports local in-memory caching with optional Redis integration.

- Cache retrieval and updates
- Expiration management
- Frequently accessed data caching

### 7. Notifications

Supports notification workflows for:

- Fee assignments
- Quiz results
- Live classroom schedules
- Marketplace purchases
- Optional email delivery

### 8. Monitoring

Provides application error monitoring through:

- Local error logging
- Administrative error reporting
- Optional Sentry integration

### 9. Performance Testing

Load-testing utilities help evaluate API performance and application responsiveness.

## Technology Overview

| Module | Technology |
|---|---|
| Backend | Node.js |
| Runtime Storage | JSON |
| Database Migration | PostgreSQL |
| Object Storage | S3-compatible services |
| Email | Resend, SendGrid |
| Payments | Razorpay, Stripe |
| Cache | In-memory cache, Redis |
| Monitoring | Local logging, Sentry |
| Search | In-memory inverted index |

## Configuration & Privacy

External integrations are configured through environment variables.

Keep credentials, API keys, private application data, and production configuration outside the public repository.

## Implementation Status

External services require appropriate configuration and validation before production use. PostgreSQL migration requires additional data-layer work.

---

EduVerse 3D — Learning Without Boundaries
