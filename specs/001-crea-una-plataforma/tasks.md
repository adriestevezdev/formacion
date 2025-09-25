# Tasks: Learning Platform with Modules and Video Lessons

**Input**: Design documents from `/home/adri/formacion/specs/001-crea-una-plataforma/`
**Prerequisites**: plan.md, research.md, data-model.md, contracts/api-spec.yaml
**Tech Stack**: Next.js 15, FastAPI 0.115+, PostgreSQL 17, Docker Compose
**Project Structure**: Web app (frontend/backend separation)

## Execution Flow (main)
```
1. Load plan.md from feature directory ✅
   → Extract: Next.js, FastAPI, PostgreSQL, Docker
2. Load optional design documents: ✅
   → data-model.md: User, Module, Lesson, Progress entities
   → contracts/: OpenAPI spec with auth, modules, lessons endpoints
   → research.md: JWT auth, YouTube embedding, TDD approach
3. Generate tasks by category: ✅
   → Setup: Docker Compose, dependencies, project structure
   → Tests: contract tests for all endpoints, integration tests
   → Core: SQLAlchemy models, FastAPI services, Next.js components
   → Integration: JWT auth, video players, progress tracking
   → Polish: unit tests, performance optimization, documentation
4. Apply task rules: ✅
   → Different files = mark [P] for parallel
   → Same file = sequential (no [P])
   → Tests before implementation (TDD)
5. Number tasks sequentially (T001-T044)
6. Generate dependency graph ✅
7. Create parallel execution examples ✅
8. Validate task completeness: ✅
   → All 13 endpoints have tests ✅
   → All 4 entities have models ✅
   → All user stories implemented ✅
```

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions

## Phase 3.1: Infrastructure Setup
- [ ] **T001** Create Docker Compose environment in `docker-compose.yml` with PostgreSQL, Redis, backend, frontend services
- [ ] **T002** [P] Initialize FastAPI backend project structure in `backend/` with src/, tests/, requirements.txt
- [ ] **T003** [P] Initialize Next.js frontend project structure in `frontend/` with TypeScript, package.json, src/
- [ ] **T004** [P] Configure backend linting (flake8, black, mypy) in `backend/pyproject.toml`
- [ ] **T005** [P] Configure frontend linting (ESLint, Prettier) in `frontend/.eslintrc.json`

## Phase 3.2: Database & Models (TDD) ⚠️ MUST COMPLETE BEFORE API
**CRITICAL: These tests MUST be written and MUST FAIL before ANY model implementation**
- [ ] **T006** [P] User model test in `backend/tests/unit/test_user_model.py`
- [ ] **T007** [P] Module model test in `backend/tests/unit/test_module_model.py`
- [ ] **T008** [P] Lesson model test in `backend/tests/unit/test_lesson_model.py`
- [ ] **T009** [P] Progress model test in `backend/tests/unit/test_progress_model.py`
- [ ] **T010** Database migration setup with Alembic in `backend/alembic/`
- [ ] **T011** [P] User model with SQLAlchemy in `backend/src/models/user.py`
- [ ] **T012** [P] Module model with SQLAlchemy in `backend/src/models/module.py`
- [ ] **T013** [P] Lesson model with SQLAlchemy in `backend/src/models/lesson.py`
- [ ] **T014** [P] Progress model with SQLAlchemy in `backend/src/models/progress.py`
- [ ] **T015** Database schema migration for all models in `backend/alembic/versions/`

## Phase 3.3: API Contract Tests (MUST FAIL BEFORE IMPLEMENTATION)
- [ ] **T016** [P] Contract test POST /auth/register in `backend/tests/contract/test_auth_register.py`
- [ ] **T017** [P] Contract test POST /auth/login in `backend/tests/contract/test_auth_login.py`
- [ ] **T018** [P] Contract test GET /auth/me in `backend/tests/contract/test_auth_me.py`
- [ ] **T019** [P] Contract test GET /modules in `backend/tests/contract/test_modules_list.py`
- [ ] **T020** [P] Contract test POST /modules in `backend/tests/contract/test_modules_create.py`
- [ ] **T021** [P] Contract test GET /modules/{id} in `backend/tests/contract/test_modules_get.py`
- [ ] **T022** [P] Contract test PUT /modules/{id} in `backend/tests/contract/test_modules_update.py`
- [ ] **T023** [P] Contract test DELETE /modules/{id} in `backend/tests/contract/test_modules_delete.py`
- [ ] **T024** [P] Contract test POST /modules/{id}/lessons in `backend/tests/contract/test_lessons_create.py`
- [ ] **T025** [P] Contract test GET /lessons/{id} in `backend/tests/contract/test_lessons_get.py`
- [ ] **T026** [P] Contract test PUT /lessons/{id} in `backend/tests/contract/test_lessons_update.py`
- [ ] **T027** [P] Contract test DELETE /lessons/{id} in `backend/tests/contract/test_lessons_delete.py`
- [ ] **T028** [P] Contract test PUT /lessons/{id}/progress in `backend/tests/contract/test_progress_update.py`

## Phase 3.4: Backend Services & API Implementation
- [ ] **T029** JWT authentication service in `backend/src/services/auth.py`
- [ ] **T030** Auth dependency injection in `backend/src/dependencies/auth.py`
- [ ] **T031** Authentication endpoints implementation in `backend/src/api/auth.py`
- [ ] **T032** [P] Module service with CRUD operations in `backend/src/services/module_service.py`
- [ ] **T033** [P] Lesson service with CRUD operations in `backend/src/services/lesson_service.py`
- [ ] **T034** [P] Progress service with tracking logic in `backend/src/services/progress_service.py`
- [ ] **T035** Module API endpoints in `backend/src/api/modules.py`
- [ ] **T036** Lesson API endpoints in `backend/src/api/lessons.py`
- [ ] **T037** Progress tracking endpoint in `backend/src/api/progress.py`
- [ ] **T038** FastAPI main app configuration in `backend/src/main.py`

## Phase 3.5: Frontend Core & Authentication
- [ ] **T039** [P] TypeScript API client with OpenAPI types in `frontend/src/lib/api.ts`
- [ ] **T040** [P] Auth context provider in `frontend/src/contexts/AuthContext.tsx`
- [ ] **T041** [P] Login/Register forms in `frontend/src/components/auth/`
- [ ] **T042** [P] Protected route wrapper in `frontend/src/components/ProtectedRoute.tsx`

## Phase 3.6: Frontend Pages & Components
- [ ] **T043** Module listing page in `frontend/src/app/modules/page.tsx`
- [ ] **T044** Module detail page in `frontend/src/app/modules/[id]/page.tsx`
- [ ] **T045** Lesson detail page with video player in `frontend/src/app/lessons/[id]/page.tsx`
- [ ] **T046** [P] Video player component with YouTube/MP4 support in `frontend/src/components/VideoPlayer.tsx`
- [ ] **T047** [P] Progress indicator component in `frontend/src/components/ProgressIndicator.tsx`
- [ ] **T048** [P] Admin module management page in `frontend/src/app/admin/modules/page.tsx`
- [ ] **T049** [P] Admin lesson management forms in `frontend/src/components/admin/LessonForm.tsx`

## Phase 3.7: Integration & User Stories
- [ ] **T050** [P] Integration test: Complete user registration flow in `backend/tests/integration/test_user_registration.py`
- [ ] **T051** [P] Integration test: Module access with authentication in `backend/tests/integration/test_module_access.py`
- [ ] **T052** [P] Integration test: Video progress tracking in `backend/tests/integration/test_progress_tracking.py`
- [ ] **T053** [P] Integration test: Admin module creation workflow in `backend/tests/integration/test_admin_workflow.py`
- [ ] **T054** YouTube API integration for video metadata in `backend/src/services/youtube_service.py`
- [ ] **T055** Video progress tracking events in `frontend/src/hooks/useVideoProgress.ts`
- [ ] **T056** Session management and token refresh in `frontend/src/hooks/useAuth.ts`

## Phase 3.8: Polish & Performance
- [ ] **T057** [P] Frontend unit tests for components in `frontend/src/components/__tests__/`
- [ ] **T058** [P] Backend performance tests for API endpoints in `backend/tests/performance/`
- [ ] **T059** [P] Error handling and user feedback in `frontend/src/components/ErrorBoundary.tsx`
- [ ] **T060** [P] Loading states and skeleton screens in `frontend/src/components/ui/`
- [ ] **T061** [P] API response caching with React Query in `frontend/src/lib/queries.ts`
- [ ] **T062** Database query optimization and indexing in `backend/src/models/`
- [ ] **T063** CORS, security headers, rate limiting in `backend/src/middleware/`
- [ ] **T064** Production Docker configuration in `docker-compose.prod.yml`

## Dependencies
**Critical Path Dependencies:**
- **Infrastructure**: T001 → T002,T003 → T004,T005
- **Database**: T006-T009 → T011-T014 → T015
- **API Tests**: T015 → T016-T028 (tests must fail before implementation)
- **Backend API**: T016-T028 → T029-T038
- **Frontend Auth**: T031 → T039-T042
- **Frontend Pages**: T039-T042 → T043-T049
- **Integration**: T031,T035-T037 → T050-T056
- **Polish**: All core tasks → T057-T064

**Blocking Relationships:**
- T029 (JWT service) blocks T030,T031 (auth endpoints)
- T032-T034 (services) block T035-T037 (API endpoints)
- T039 (API client) blocks T040-T042 (auth components)
- T040-T042 (auth) blocks T043-T049 (pages)

## Parallel Execution Examples

### Phase 3.2: Models (can run T006-T009 in parallel)
```bash
# Launch model tests together:
Task: "User model test in backend/tests/unit/test_user_model.py"
Task: "Module model test in backend/tests/unit/test_module_model.py"
Task: "Lesson model test in backend/tests/unit/test_lesson_model.py"
Task: "Progress model test in backend/tests/unit/test_progress_model.py"
```

### Phase 3.3: Contract Tests (can run T016-T028 in parallel)
```bash
# Launch all API contract tests together:
Task: "Contract test POST /auth/register in backend/tests/contract/test_auth_register.py"
Task: "Contract test GET /modules in backend/tests/contract/test_modules_list.py"
Task: "Contract test POST /modules in backend/tests/contract/test_modules_create.py"
Task: "Contract test PUT /lessons/{id}/progress in backend/tests/contract/test_progress_update.py"
# ... (all 13 contract tests can run in parallel)
```

### Phase 3.4: Services (can run T032-T034 in parallel)
```bash
# Launch service implementations together:
Task: "Module service with CRUD operations in backend/src/services/module_service.py"
Task: "Lesson service with CRUD operations in backend/src/services/lesson_service.py"
Task: "Progress service with tracking logic in backend/src/services/progress_service.py"
```

### Phase 3.5: Frontend Components (can run T039-T042 in parallel after T031)
```bash
# Launch frontend auth components together:
Task: "TypeScript API client with OpenAPI types in frontend/src/lib/api.ts"
Task: "Auth context provider in frontend/src/contexts/AuthContext.tsx"
Task: "Login/Register forms in frontend/src/components/auth/"
Task: "Protected route wrapper in frontend/src/components/ProtectedRoute.tsx"
```

## Task Validation Checklist
*GATE: Verified before task execution*

- [x] All 13 API endpoints have corresponding contract tests (T016-T028)
- [x] All 4 entities (User, Module, Lesson, Progress) have model tasks (T011-T014)
- [x] All tests come before implementation (T006-T028 before T029-T049)
- [x] Parallel tasks are truly independent (different files, no shared state)
- [x] Each task specifies exact file path
- [x] No task modifies same file as another [P] task
- [x] TDD approach enforced (tests must fail before implementation)
- [x] All user stories from spec.md are covered in integration tests
- [x] Docker containerization included for development and production
- [x] Both YouTube and MP4 video support implemented
- [x] Admin functionality separated from user functionality
- [x] Progress tracking implemented with video position resume

## Notes
- **[P] tasks** = different files, no dependencies, can run in parallel
- **Verify tests fail** before implementing the corresponding functionality
- **Commit after each task** to maintain clean git history
- **Follow TDD strictly**: Red → Green → Refactor cycle
- **Admin access**: Only users with `is_admin=True` can create/modify content
- **Video types**: Support both YouTube embedding and MP4 file uploads
- **Progress tracking**: Resume from last position, mark lessons as complete
- **Authentication**: JWT-based with email/password, token refresh support