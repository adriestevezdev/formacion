# Quickstart: Learning Platform Development

**Feature**: Learning Platform with Modules and Video Lessons
**Date**: 2025-09-25
**Prerequisites**: Docker, Docker Compose, Node.js 18+, Python 3.11+

## Development Environment Setup

### 1. Project Structure Creation
```bash
mkdir learning-platform
cd learning-platform

# Create main directories
mkdir -p frontend backend database/migrations
mkdir -p frontend/src/{components,pages,services,types}
mkdir -p backend/src/{models,services,api,tests}
```

### 2. Docker Compose Configuration
Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      - NEXT_PUBLIC_API_URL=http://localhost:8000
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend:/app
    environment:
      - DATABASE_URL=postgresql://postgres:password@database:5432/learning_platform
      - JWT_SECRET=your-dev-secret-key
      - CORS_ORIGINS=http://localhost:3000
    depends_on:
      - database
      - redis

  database:
    image: postgres:17
    environment:
      - POSTGRES_DB=learning_platform
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### 3. Backend Setup (FastAPI)

Create `backend/Dockerfile`:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

Create `backend/requirements.txt`:
```txt
fastapi==0.115.12
uvicorn[standard]==0.32.1
sqlalchemy==2.0.36
asyncpg==0.30.0
alembic==1.14.0
pydantic==2.10.4
python-jose[cryptography]==3.3.0
python-multipart==0.0.20
bcrypt==4.2.1
pytest==8.3.4
pytest-asyncio==0.24.0
httpx==0.28.1
```

Create `backend/src/main.py` (minimal setup):
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(
    title="Learning Platform API",
    description="API for video-based learning platform",
    version="1.0.0"
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/")
async def root():
    return {"message": "Learning Platform API"}

@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

### 4. Frontend Setup (Next.js)

Create `frontend/Dockerfile`:
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev"]
```

Create `frontend/package.json`:
```json
{
  "name": "learning-platform-frontend",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "vitest"
  },
  "dependencies": {
    "next": "15.1.8",
    "react": "19.0.0",
    "react-dom": "19.0.0",
    "@tanstack/react-query": "^5.64.3",
    "zustand": "^5.0.2",
    "axios": "^1.7.9"
  },
  "devDependencies": {
    "typescript": "^5.7.3",
    "@types/node": "^22.10.1",
    "@types/react": "^19.0.2",
    "@types/react-dom": "^19.0.2",
    "eslint": "^8.57.1",
    "eslint-config-next": "15.1.8",
    "vitest": "^2.1.8",
    "@testing-library/react": "^16.1.0",
    "@testing-library/jest-dom": "^6.6.3"
  }
}
```

Create `frontend/src/app/page.tsx`:
```tsx
'use client'

import { useEffect, useState } from 'react'

export default function Home() {
  const [apiStatus, setApiStatus] = useState<string>('checking...')

  useEffect(() => {
    fetch('http://localhost:8000/health')
      .then(res => res.json())
      .then(data => setApiStatus(data.status))
      .catch(() => setApiStatus('error'))
  }, [])

  return (
    <main className="p-8">
      <h1 className="text-4xl font-bold mb-4">Learning Platform</h1>
      <p>API Status: {apiStatus}</p>
    </main>
  )
}
```

## Quick Start Commands

### 1. Initial Setup
```bash
# Clone or create project
git clone <repository> learning-platform
cd learning-platform

# Start all services
docker-compose up --build
```

### 2. Verify Installation
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs
- Database: localhost:5432

### 3. Run Database Migrations
```bash
# Create migration files
docker-compose exec backend alembic revision --autogenerate -m "Initial migration"

# Apply migrations
docker-compose exec backend alembic upgrade head
```

### 4. Create Admin User
```bash
# Run Python script in backend container
docker-compose exec backend python -c "
from src.services.auth import create_user
import asyncio

async def create_admin():
    user = await create_user('admin@example.com', 'admin123', is_admin=True)
    print(f'Admin user created: {user.email}')

asyncio.run(create_admin())
"
```

## Testing the Setup

### 1. API Health Check
```bash
curl http://localhost:8000/health
# Expected: {"status":"healthy"}
```

### 2. Frontend Connection
- Visit http://localhost:3000
- Should show "API Status: healthy"

### 3. Database Connection
```bash
docker-compose exec database psql -U postgres -d learning_platform -c "\dt"
# Should list database tables after migrations
```

## Development Workflow

### 1. Making Changes
- Frontend: Hot reload enabled, changes reflect immediately
- Backend: Hot reload enabled via `--reload` flag
- Database: Use Alembic migrations for schema changes

### 2. Adding New API Endpoints
1. Update `contracts/api-spec.yaml`
2. Implement in `backend/src/api/`
3. Add tests in `backend/src/tests/`
4. Update frontend services in `frontend/src/services/`

### 3. Running Tests
```bash
# Backend tests
docker-compose exec backend pytest

# Frontend tests
docker-compose exec frontend npm test
```

### 4. Stopping Services
```bash
# Stop all services
docker-compose down

# Stop and remove volumes (fresh start)
docker-compose down -v
```

## Next Steps

1. **Implement Authentication**
   - JWT middleware in FastAPI
   - Auth context in Next.js

2. **Database Models**
   - SQLAlchemy models for User, Module, Lesson, Progress
   - Alembic migrations

3. **API Endpoints**
   - Implement endpoints per OpenAPI spec
   - Add validation and error handling

4. **Frontend Components**
   - Module listing and detail pages
   - Video player component
   - Progress tracking

5. **Admin Interface**
   - Module/lesson CRUD operations
   - Content management forms

This quickstart provides a working development environment that matches the planned architecture and can be extended with the full feature implementation.