# Data Model: Learning Platform

**Feature**: Learning Platform with Modules and Video Lessons
**Date**: 2025-09-25
**Based on**: spec.md requirements

## Core Entities

### User
**Purpose**: Represents both admin and learner users
**Attributes**:
- `id` (UUID, primary key)
- `email` (string, unique, required) - Authentication identifier
- `password_hash` (string, required) - bcrypt hashed password
- `is_admin` (boolean, default: false) - Admin privilege flag
- `created_at` (timestamp, required)
- `updated_at` (timestamp, required)

**Validation Rules**:
- Email must be valid format and unique
- Password minimum 8 characters before hashing
- Only admins can create/modify modules and lessons

**Relationships**:
- One-to-many with Progress (user can have many progress records)

### Module
**Purpose**: Learning topic grouping multiple related lessons
**Attributes**:
- `id` (UUID, primary key)
- `title` (string, required, max 200 chars) - Module display name
- `description` (text, optional) - Module overview/objectives
- `display_order` (integer, required) - Sort order for display
- `is_published` (boolean, default: false) - Visibility to users
- `created_by` (UUID, foreign key to User, required) - Admin who created
- `created_at` (timestamp, required)
- `updated_at` (timestamp, required)

**Validation Rules**:
- Title must be non-empty and unique
- Display order must be positive integer
- Only admins can create/modify modules

**Relationships**:
- One-to-many with Lesson (module contains many lessons)
- Many-to-one with User (created_by admin)

### Lesson
**Purpose**: Individual learning unit with video content
**Attributes**:
- `id` (UUID, primary key)
- `module_id` (UUID, foreign key to Module, required)
- `title` (string, required, max 200 chars) - Lesson display name
- `description` (text, optional) - Lesson overview/learning objectives
- `video_type` (enum: 'youtube', 'mp4', required) - Video source type
- `video_url` (string, required) - YouTube URL or MP4 file path
- `video_duration_seconds` (integer, optional) - Video length for progress tracking
- `display_order` (integer, required) - Sort order within module
- `is_published` (boolean, default: false) - Visibility to users
- `created_at` (timestamp, required)
- `updated_at` (timestamp, required)

**Validation Rules**:
- Title must be non-empty
- video_url format validated based on video_type
- Display order must be positive integer within module
- YouTube URLs must match pattern: youtube.com/watch or youtu.be

**Relationships**:
- Many-to-one with Module (lesson belongs to one module)
- One-to-many with Progress (lesson can have many progress records)

### Progress
**Purpose**: Tracks user completion and viewing progress for lessons
**Attributes**:
- `id` (UUID, primary key)
- `user_id` (UUID, foreign key to User, required)
- `lesson_id` (UUID, foreign key to Lesson, required)
- `completed` (boolean, default: false) - Lesson completion status
- `watch_time_seconds` (integer, default: 0) - Total time watched
- `last_position_seconds` (integer, default: 0) - Resume position
- `completion_date` (timestamp, nullable) - When lesson was completed
- `created_at` (timestamp, required) - First access time
- `updated_at` (timestamp, required) - Last progress update

**Validation Rules**:
- Composite unique constraint on (user_id, lesson_id)
- watch_time_seconds and last_position_seconds must be non-negative
- completion_date set when completed changes to true

**Relationships**:
- Many-to-one with User (progress belongs to one user)
- Many-to-one with Lesson (progress tracks one lesson)

## Database Schema Considerations

### Indexes
```sql
-- Primary lookups
CREATE INDEX idx_user_email ON users(email);
CREATE INDEX idx_module_display_order ON modules(display_order);
CREATE INDEX idx_lesson_module_order ON lessons(module_id, display_order);
CREATE INDEX idx_progress_user_lesson ON progress(user_id, lesson_id);

-- Admin queries
CREATE INDEX idx_module_created_by ON modules(created_by);
CREATE INDEX idx_lesson_published ON lessons(is_published);

-- Progress tracking
CREATE INDEX idx_progress_completion ON progress(user_id, completed, updated_at);
```

### Constraints
```sql
-- Unique constraints
ALTER TABLE users ADD CONSTRAINT uk_users_email UNIQUE(email);
ALTER TABLE progress ADD CONSTRAINT uk_progress_user_lesson UNIQUE(user_id, lesson_id);

-- Check constraints
ALTER TABLE modules ADD CONSTRAINT ck_modules_display_order CHECK (display_order > 0);
ALTER TABLE lessons ADD CONSTRAINT ck_lessons_display_order CHECK (display_order > 0);
ALTER TABLE progress ADD CONSTRAINT ck_progress_times CHECK (
    watch_time_seconds >= 0 AND last_position_seconds >= 0
);
```

## State Transitions

### Module Lifecycle
1. **Created** (is_published = false) → Only visible to admins
2. **Published** (is_published = true) → Visible to all authenticated users
3. **Updated** → Timestamp tracking for change management

### Lesson Progress Lifecycle
1. **Not Started** → No Progress record exists
2. **In Progress** → Progress record with completed = false, watch_time > 0
3. **Completed** → Progress record with completed = true, completion_date set
4. **Resume** → Can return to any lesson and continue from last_position_seconds

## Data Access Patterns

### User Dashboard
- Fetch all published modules with lesson counts
- Fetch user's progress summary per module
- Query: JOIN modules → lessons → progress WHERE user_id = ?

### Module Detail View
- Fetch module with ordered lessons
- Fetch user's progress for all lessons in module
- Query: Module + Lessons (ordered) + Progress WHERE user_id = ?

### Admin Module Management
- CRUD operations on modules and lessons
- Restricted to users with is_admin = true
- Audit trail via created_by relationships

### Progress Tracking
- Upsert progress records on video interaction
- Batch updates for video position tracking
- Completion triggers based on watch percentage thresholds