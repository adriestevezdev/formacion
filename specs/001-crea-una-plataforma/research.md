# Research: Learning Platform Technology Stack

**Feature**: Learning Platform with Modules and Video Lessons
**Date**: 2025-09-25
**Status**: Complete

## Technology Decisions

### Frontend Framework: Next.js 15 with React 19
**Decision**: Next.js 15 with App Router and React 19
**Rationale**:
- Latest stable version with improved performance
- Built-in TypeScript support and excellent DX
- App Router provides better file-based routing
- Server Components for better SEO and performance
- Built-in optimizations for video content

**Alternatives considered**:
- Vite + React: Less opinionated but requires more configuration
- Remix: Good SSR but smaller ecosystem than Next.js

### Backend Framework: FastAPI 0.115+
**Decision**: FastAPI with Python 3.11+
**Rationale**:
- High performance async framework
- Automatic OpenAPI documentation generation
- Excellent TypeScript client generation
- Built-in data validation with Pydantic
- Perfect for REST API design

**Alternatives considered**:
- Express.js: Good but Python ecosystem better for data handling
- Django REST: More heavyweight than needed
- Flask: Less modern, no automatic docs

### Database: PostgreSQL 17
**Decision**: PostgreSQL 17 as primary database
**Rationale**:
- Robust relational database with JSON support
- Excellent performance for read-heavy workloads
- Strong ACID compliance for user data
- Good Docker support for development

**Alternatives considered**:
- MySQL: Less feature-rich JSON support
- SQLite: Not suitable for multi-user scenarios
- MongoDB: Overkill for structured learning platform data

### Authentication Strategy
**Decision**: JWT-based authentication with email/password
**Rationale**:
- Simple implementation for FastAPI
- Stateless design scales well
- Next.js has excellent JWT middleware support

**Implementation approach**:
- FastAPI-JWT or custom JWT implementation
- Password hashing with bcrypt
- Token refresh strategy for long sessions

### Video Content Strategy
**Decision**: YouTube embedding as primary, MP4 upload as secondary
**Rationale**:
- YouTube handles CDN, streaming, and mobile optimization
- Reduces storage costs and bandwidth requirements
- MP4 upload for private/custom content when needed

**Implementation approach**:
- YouTube iframe API for embedded videos
- Video progress tracking via YouTube API events
- Local MP4 with HTML5 video player fallback

### Container Architecture
**Decision**: Docker Compose with separate frontend/backend containers
**Rationale**:
- Isolated development environments
- Easy scaling and deployment
- Matches production container strategies

**Architecture**:
```
docker-compose.yml
├── frontend (Next.js on port 3000)
├── backend (FastAPI on port 8000)
├── database (PostgreSQL on port 5432)
└── redis (session/cache on port 6379)
```

### Development Workflow
**Decision**: Hot reload for both frontend and backend
**Rationale**:
- Fast development iteration
- Volume mounts for source code
- Separate dev/prod configurations

## Integration Patterns

### API Communication
**Pattern**: REST API with TypeScript client generation
**Rationale**:
- FastAPI auto-generates OpenAPI schemas
- TypeScript client ensures type safety
- Standard HTTP patterns for CRUD operations

### State Management
**Decision**: React Query + Zustand
**Rationale**:
- React Query handles server state and caching
- Zustand for lightweight client state
- Minimal boilerplate compared to Redux

### Database ORM
**Decision**: SQLAlchemy 2.0 with async support
**Rationale**:
- Mature Python ORM with FastAPI integration
- Async support for better performance
- Migration support via Alembic

### Testing Strategy
**Backend**: pytest with FastAPI TestClient
**Frontend**: Vitest + Testing Library
**E2E**: Optional Playwright for critical flows

## Performance Considerations

### Video Loading
- YouTube embedded player handles adaptive streaming
- Lazy loading for video thumbnails
- Preload next lesson in sequence

### Database Optimization
- Indexes on user_id, module_id for progress queries
- Pagination for lesson lists
- Connection pooling in production

### Caching Strategy
- Redis for session storage
- Browser caching for static assets
- API response caching for module/lesson metadata

## Security Considerations

### Authentication Security
- Password hashing with bcrypt (cost factor 12)
- JWT with reasonable expiration (1 hour access, 7 day refresh)
- HTTPS only in production

### API Security
- CORS configuration for frontend domain
- Rate limiting on authentication endpoints
- Input validation via Pydantic models

### Data Privacy
- No sensitive user data logging
- Secure video URL generation
- Admin-only access to user progress data

## Unknowns Resolved
All technical context items have been resolved with specific technology choices and implementation approaches.