# AlumiBridge

AlumiBridge is a full-stack university alumni networking, placement intelligence, and AI career assistance platform. It connects students, alumni, placement cell coordinators, and administrators on a unified system built with Django REST Framework, React, MySQL/TiDB, Qdrant vector search, and free-tier LLM integrations.

---

## Table of Contents

1. [Project Purpose](#project-purpose)
2. [Codebase Numerical Overview](#codebase-numerical-overview)
3. [Technology Stack](#technology-stack)
4. [System Architecture](#system-architecture)
5. [Database Schema and Models](#database-schema-and-models)
6. [API Reference](#api-reference)
7. [AI Module Architecture](#ai-module-architecture)
8. [Frontend Structure and Dashboards](#frontend-structure-and-dashboards)
9. [Step-by-Step Local Setup](#step-by-step-local-setup)
10. [Running Tests](#running-tests)
11. [Production Deployment](#production-deployment)

---

## Project Purpose

Universities often manage student academic records, alumni career trajectories, placement drives, interview experiences, and career mentorship across disconnected spreadsheets and portals. AlumiBridge consolidates these workflows into four role-based capabilities (`STUDENT`, `ALUMNI`, `PLACEMENT_CELL`, `ADMIN`):

- **Identity and Role Onboarding:** University roll-number / registration verification backed by OTP email validation and JWT authentication with token rotation and blacklisting.
- **Community and Knowledge Sharing:** Unified feed supporting general posts, job/internship opportunities, interview experiences with round-by-round breakdowns, technical resources, bookmarks, comments, likes, and moderation reports.
- **Multi-View Placement Analytics:** Aggregated KPI dashboards for platform overview, individual student readiness, alumni career distribution, and placement cell cohort tracking.
- **AI Career Assistant:** Semantic student-alumni mentor matching, multi-dimensional ATS resume scoring against job descriptions, and a guarded RAG chatbot for university rules, placement policies, and interview preparation.

---

## Codebase Numerical Overview

| Metric | Count | Notes |
| --- | --- | --- |
| Django Apps | 15 | 14 domain/data apps + 1 query/aggregation app (`analytics`) |
| Database Models / Tables | 36 | Concrete Django models (`User` + 35 domain tables) |
| Django Migrations | 36 | Schema migration files across domain apps |
| API Route Definitions | 70 | Across 8 API modules (`accounts` mounted at both `/api/auth/` and `/api/accounts/`) |
| Analytics Endpoints | 21 | Including unified `/api/analytics/dashboard/` assembler |
| Management Commands | 4 | Vector collection provisioning, profile indexing, RAG ingestion, index sync |
| Backend Python Files | 230 | Excluding migration and cache files (19,216 lines) |
| Backend Test Suites | 36 | 184 automated test methods across `ai_module`, `analytics`, `community`, `reports`, `resumes`, `notifications`, `accounts` |
| Frontend Source Files | 191 | JS, JSX, and CSS files under `frontend/src/` (30,743 lines) |
| Frontend Pages | 23 | Public, guest-only auth, protected feature pages, and error pages |
| Frontend JSX Components | 135 | Reusable UI, layout, feed, profile, AI, and chart components |
| Analytics Chart Components | 42 | Recharts visualizations across 4 dashboard categories (Overview: 9, Student: 11, Alumni: 11, Placement: 11) |
| Frontend Service Modules | 7 | Axios API wrappers with automatic JWT refresh queueing |
| Qdrant Vector Collections | 4 | `student_vectors`, `alumni_vectors`, `opportunity_post_vectors`, `knowledge_vectors` |
| Embedding Dimensions | 384 | L2-normalized vectors via `sentence-transformers/all-MiniLM-L6-v2` |

---

## Technology Stack

### Backend

| Layer | Technology | Purpose |
| --- | --- | --- |
| Web Framework | Django 5+ (`django>=5.0`) | Core ORM, signals, management commands, admin |
| API Layer | Django REST Framework (`>=3.15`) | Class-based APIViews, serialization, pagination (`PAGE_SIZE=20`) |
| Filtering & Docs | `django-filter>=24.2`, `drf-spectacular>=0.27` | Query filtering and OpenAPI 3 schema generation |
| Authentication | `djangorestframework-simplejwt>=5.3` | 15-min access tokens, 7-day rotating & blacklisted refresh tokens |
| CORS & Static | `django-cors-headers>=4.3`, `whitenoise>=6.6.0` | Cross-origin requests and compressed static asset serving |
| Database | MySQL / TiDB Cloud (`mysqlclient`, `pymysql`, `cryptography`) | Relational storage with `utf8mb4`, `CONN_MAX_AGE=600`, and TLS support |
| Email / OTP | Django SMTP (`smtp.gmail.com:587`, TLS) | Registration, password reset, and alumni email-change OTP delivery |
| Production Server | Gunicorn (`>=21.2.0`) | `gthread` worker (`workers=1`, `threads=4`, `timeout=120`) tuned for 512 MB RAM |

### AI, Search, and Document Processing

| Component | Technology | Purpose |
| --- | --- | --- |
| Embeddings | `sentence-transformers` (`all-MiniLM-L6-v2`) | 384-dim dense vectors cached for 24h in Django cache |
| Vector Database | Qdrant (`qdrant-client>=1.9.0`) | Cloud cluster via `QDRANT_URL` or local disk fallback (`storage/qdrant_data`) |
| LLM Providers | Google Gemini, Groq Cloud, Hugging Face | Auto-selected by env key with Gemini multi-model fallback chain |
| Resume Parsing | `pypdf>=4.0.0`, `python-docx>=1.1.0` | Text extraction and section segmentation for PDF and DOCX resumes |

### Frontend

| Layer | Technology | Purpose |
| --- | --- | --- |
| UI Framework | React `18.3.1` + Vite `5.4.11` | Fast SPA bundling and `/api` dev proxy to `127.0.0.1:8000` |
| Routing | `react-router-dom` `^6.28.0` | Role/auth route guards (`GuestRoute`, `ProtectedRoute`) |
| Styling | Tailwind CSS `^3.4.16`, PostCSS, Autoprefixer | Responsive layout and utility styling |
| Data Visualization | Recharts `^3.10.1` | 42 interactive analytics charts |
| HTTP Client | Axios `^1.7.9` | Centralized instance with concurrent 401 token-refresh queue |
| Icons & Toasts | `lucide-react` `^0.468.0`, `react-hot-toast` `^2.4.1` | UI iconography and user notifications |
| Hosting | Vercel (`frontend/vercel.json`) | SPA fallback rewrite rules (`/(.*) -> /index.html`) |

---

## System Architecture

```
+-----------------------+         HTTPS / JSON (JWT Bearer)        +-----------------------------+
|  React 18 + Vite SPA  | ---------------------------------------> |   Django 5 + DRF Backend    |
|  (Tailwind, Recharts) | <--------------------------------------- |   (15 Apps, Gunicorn)       |
+-----------------------+                                          +--------------+--------------+
                                                                                  |
                         +--------------------------------------------------------+-------------------------+
                         |                                                        |                         |
                         v                                                        v                         v
            +-------------------------+                             +--------------------------+  +--------------------+
            |   MySQL / TiDB Cloud    |                             |   Qdrant Vector Store    |  |   External LLM     |
            |   (36 Relational Tables)|                             |   (4 Collections, 384-d) |  | Gemini/Groq/HF API |
            +-------------------------+                             +--------------------------+  +--------------------+
```

---

## Database Schema and Models

The backend contains **15 Django apps** managing **36 database tables**:

| App | Models (Tables) | Count | Responsibility |
| --- | --- | --- | --- |
| `accounts` | `User`, `OTPVerification` | 2 | Custom email-login user model (`STUDENT`, `ALUMNI`, `PLACEMENT_CELL`, `ADMIN`) and 6-digit OTP verification (`REGISTRATION`, `PASSWORD_RESET`, `EMAIL_CHANGE`) |
| `university` | `UniversityIdentity`, `Department`, `Batch` | 3 | Official university identity registry, departments, and graduation batches |
| `profiles` | `StudentProfile`, `AlumniProfile`, `StudentPlacementRecord` | 3 | Role-specific academic, career, and placement outcome records |
| `skills` | `SkillCategory`, `Skill`, `UserSkill`, `SocialLink`, `UserAIUsage`, `MasterLearningPlatform`, `UserLearningResource` | 7 | Normalized skill taxonomy, proficiency levels, external profiles, AI usage tracking, and learning platforms |
| `community` | `Post`, `PostMedia`, `Comment`, `PostLike`, `Tag`, `PostTag`, `SavedPost` | 7 | Feed posts, media attachments, threaded/managed comments, likes, tags, and bookmarks |
| `companies` | `Company`, `CompanyRole` | 2 | Employer directory, tiers, industries, and standardized roles |
| `interviews` | `InterviewExperience`, `InterviewRound` | 2 | Candidate interview logs and round-level questions/outcomes |
| `opportunities` | `Opportunity`, `OpportunitySkill` | 2 | Job and internship postings linked to required skills and eligibility |
| `resources` | `ResourceCategory`, `Resource` | 2 | Curated study materials and preparation documents |
| `announcements` | `Announcement` | 1 | Official placement cell and administrative notices |
| `notifications` | `Notification` | 1 | User-targeted in-app alerts with read/unread state |
| `resumes` | `Resume`, `ResumeAnalysis` | 2 | Uploaded candidate resumes (with primary designation) and stored ATS analysis snapshots |
| `reports` | `Report` | 1 | Content and user moderation reports with status tracking |
| `ai_module` | `VectorIndexState` | 1 | Tracks Qdrant vector sync status (`PENDING`, `INDEXED`, `FAILED`) per entity (`ai_vector_index_state` table) |
| `analytics` | None (Aggregation layer) | 0 | Computes cross-table metrics, cohort readiness, skill gaps, and cached dashboard payloads |

---

## API Reference

All endpoints are rooted under `/api/` (plus `/admin/` for Django Admin). Authentication uses `Authorization: Bearer <access_token>`.

### Authentication and Accounts (`/api/auth/` and `/api/accounts/`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/student/register/` | Public | Register a student against university identity and issue registration OTP |
| `POST` | `/api/auth/alumni/register/` | Public | Register an alumnus and issue registration OTP |
| `POST` | `/api/auth/verify-otp/` | Public | Verify 6-digit registration OTP and activate account |
| `POST` | `/api/auth/login/` | Public | Authenticate with email/password and return JWT access + refresh tokens |
| `POST` | `/api/auth/refresh/` | Public | Rotate refresh token and obtain new access token |
| `POST` | `/api/auth/logout/` | Authenticated | Blacklist active refresh token |
| `POST` | `/api/auth/password/change/` | Authenticated | Change current account password |
| `POST` | `/api/auth/alumni/request-email-otp/` | Authenticated | Request OTP for alumni email update |
| `PATCH` | `/api/auth/alumni/change-email/` | Authenticated | Confirm OTP and update alumni email |
| `POST` | `/api/auth/password-reset/request/` | Public | Request password reset OTP via email |
| `POST` | `/api/auth/password-reset/verify-otp/` | Public | Validate password reset OTP |
| `POST` | `/api/auth/password-reset/confirm/` | Public | Set new password after OTP verification |

### Profiles and Directory (`/api/profiles/`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET`, `PATCH`, `DELETE` | `/api/profiles/me/` | Authenticated | View, update, or deactivate own profile, skills, and links |
| `GET` | `/api/profiles/options/` | Authenticated | Fetch dropdown options (departments, batches, skills, companies, platforms) |
| `POST` | `/api/profiles/avatar/` | Authenticated | Upload profile avatar image |
| `POST`, `DELETE` | `/api/profiles/cover/` | Authenticated | Upload or remove profile cover image |
| `GET` | `/api/profiles/users/search/` | Authenticated | Search platform members with filters |
| `GET` | `/api/profiles/user/me/` | Authenticated | Fetch own public-formatted profile payload |
| `GET` | `/api/profiles/user/<user_id>/` | Authenticated | Fetch member public profile (also at `/api/profiles/<int:user_id>/`) |
| `GET` | `/api/profiles/search/<model_type>/` | Authenticated | Typeahead search for reference models (skills, companies, etc.) |

### Community Feed (`/api/community/`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/community/feed/` | Authenticated | Paginated unified community feed |
| `GET`, `POST` | `/api/community/feed/search/` | Authenticated | Search and filter feed posts |
| `GET` | `/api/community/stats/` | Authenticated | Current user post, like, comment, and bookmark stats |
| `GET` | `/api/community/widgets/` | Authenticated | Sidebar summary widgets |
| `GET` | `/api/community/bookmarks/` | Authenticated | List user's saved posts |
| `GET` | `/api/community/posts/options/` | Authenticated | Fetch tags, categories, companies, and post creation metadata |
| `POST` | `/api/community/posts/upload-media/` | Authenticated | Upload post media (also at `/api/community/upload-media/`) |
| `POST` | `/api/community/posts/` | Authenticated | Create general, opportunity, interview, or resource post |
| `GET`, `PATCH`, `DELETE` | `/api/community/posts/<post_id>/` | Authenticated | Retrieve, edit, or delete a post |
| `GET`, `POST` | `/api/community/posts/<post_id>/comments/` | Authenticated | List or create comments on a post |
| `POST` | `/api/community/posts/<post_id>/toggle-like/` | Authenticated | Like or unlike a post |
| `POST` | `/api/community/posts/<post_id>/toggle-bookmark/` | Authenticated | Bookmark or unbookmark a post |
| `PATCH`, `DELETE` | `/api/community/comments/<comment_id>/` | Authenticated | Edit or delete a specific comment |

### Analytics (`/api/analytics/`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/analytics/landing-stats/` | Public | High-level platform counts for home landing page |
| `GET` | `/api/analytics/dashboard/` | Authenticated | Unified assembler supporting `view`, `sections`, `refresh=true`, and 16 query filters with 60s caching |
| `GET` | `/api/analytics/platform/overview/` | Authenticated | Platform-wide summary metrics |
| `GET` | `/api/analytics/community/` | Authenticated | Post engagement, tags, and activity trends |
| `GET` | `/api/analytics/resources-announcements/` | Authenticated | Resource usage and announcement metrics |
| `GET` | `/api/analytics/companies/overview/` | Authenticated | Employer landscape by industry and tier |
| `GET` | `/api/analytics/student-cohorts/` | Authenticated | Department and batch student cohort breakdowns |
| `GET` | `/api/analytics/placements/summary/` | Authenticated | Placement rates, packages, and offer distributions |
| `GET` | `/api/analytics/placements/companies/` | Authenticated | Company-wise hiring volume and compensation |
| `GET` | `/api/analytics/opportunities/` | Authenticated | Active job/internship market analytics |
| `GET` | `/api/analytics/placement-cell/readiness/` | Authenticated | Cohort placement readiness metrics |
| `GET` | `/api/analytics/skills/distribution/` | Authenticated | Top technical and soft skills across cohorts |
| `GET` | `/api/analytics/skills/market-gap/` | Authenticated | Demand vs. student skill supply gap analysis |
| `GET` | `/api/analytics/learning-ai/` | Authenticated | Learning platforms and AI tool adoption metrics |
| `GET` | `/api/analytics/alumni/careers/` | Authenticated | Alumni seniority, roles, and geographic footprint |
| `GET` | `/api/analytics/alumni/contributions/` | Authenticated | Alumni referrals, posts, and interview shares |
| `GET` | `/api/analytics/interviews/` | Authenticated | Interview difficulty, round breakdown, and outcomes |
| `GET` | `/api/analytics/resumes/me/` | Authenticated | Personal ATS score history and analysis metrics |
| `GET` | `/api/analytics/placement-cell/resume-readiness/` | Authenticated | Batch-level resume readiness scores |
| `GET` | `/api/analytics/placement-cell/platform-health/` | Authenticated | System activity and data completeness health |
| `GET` | `/api/analytics/admin/identity-otp/` | Authenticated | University identity verification and OTP audit metrics |

### AI Services (`/api/ai/`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/ai/health/` | Authenticated | Inspect Qdrant collection counts, embedder readiness, and LLM provider latency |
| `GET` | `/api/ai/recommendations/profiles/` | Authenticated | Hybrid vector + rule-based student/alumni mentor recommendations |
| `GET` | `/api/ai/resume/primary/` | Authenticated | Retrieve user's primary uploaded resume metadata and extracted text |
| `POST` | `/api/ai/resume/analyze/` | Authenticated | Run 5-dimension ATS scoring and optional LLM improvement suggestions |
| `POST` | `/api/ai/chat/` | Authenticated | RAG-grounded campus, placement, and interview prep chatbot |

### Resumes, Notifications, and Reports

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET`, `POST` | `/api/resumes/` | Authenticated | List uploaded resumes or upload a new PDF/DOCX resume |
| `GET`, `DELETE` | `/api/resumes/<resume_id>/` | Authenticated | Retrieve or delete a specific resume |
| `PATCH` | `/api/resumes/<resume_id>/set-primary/` | Authenticated | Mark a resume as the user's primary resume |
| `GET` | `/api/notifications/` | Authenticated | Paginated notifications (`LimitOffsetPagination`) |
| `PATCH` | `/api/notifications/<notification_id>/read/` | Authenticated | Mark a single notification as read |
| `POST` | `/api/notifications/read-all/` | Authenticated | Mark all notifications as read |
| `GET`, `POST` | `/api/reports/` | Authenticated | Submit a moderation report or list reports |
| `GET`, `PATCH` | `/api/reports/<report_id>/` | Authenticated | View or update moderation report status |

---

## AI Module Architecture

The `apps.ai_module` package implements three core pipelines backed by `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions) and Qdrant cosine similarity collections.

### 1. Vector Collections and Live Sync

- **Collections:** `student_vectors`, `alumni_vectors`, `opportunity_post_vectors`, `knowledge_vectors`.
- **Automatic Signal Sync:** Django `post_save` and `post_delete` signals on `User`, `StudentProfile`, `AlumniProfile`, and `UserSkill` schedule synchronization or soft-deactivation/deletion.
- **Reconciliation State:** `VectorIndexState` records `PENDING`, `INDEXED`, or `FAILED` states so failed updates can be retried via `python manage.py sync_vector_index`.

### 2. Hybrid Profile Recommendations (`/api/ai/recommendations/profiles/`)

Candidate recommendations combine Qdrant semantic similarity with structured relational scoring:

- **Semantic Vector Cosine Similarity:** 50%
- **Proficiency-Weighted Skill Jaccard Overlap:** 30% (with +0.05 bonus for shared `ADVANCED` skills)
- **Academic & Department Proximity:** 10%
- **Career Alignment & Seniority:** 10%

### 3. ATS Resume Scoring Engine (`/api/ai/resume/analyze/`)

Extracts text from PDF (`pypdf`) or DOCX (`python-docx`), segments standard sections (`summary`, `skills`, `experience`, `projects`, `education`), and computes a weighted 0–100 score:

| Dimension | Weight | Evaluation Method |
| --- | --- | --- |
| Semantic Similarity | 40% | Cosine similarity between resume and job description embeddings (Jaccard fallback) |
| Skills Match | 30% | Extracted hard/soft skill overlap reporting `matched_skills` and `missing_skills` |
| Experience Alignment | 15% | Seniority keyword matching, detected years, and quantified impact metrics |
| Education Alignment | 10% | Degree and discipline pattern matching |
| Format & Parseability | 5% | Section completeness, 1–2 page length target, and bullet formatting |

Ratings map to `STRONG_MATCH` (>= 80), `GOOD_MATCH` (>= 65), `MODERATE_MATCH` (>= 50), and `LOW_MATCH` (< 50).

### 4. Guarded RAG Chatbot (`/api/ai/chat/`)

- **Tier 1 Pre-Retrieval Guardrails:** Blocks empty queries, toxic/abusive inputs, individual PII queries (student/alumni phone, email, CGPA, salary), confidential admin queries, and out-of-domain prompts before embedding or LLM calls.
- **Retrieval:** Queries `knowledge_vectors` (categories: `NIRMA`, `PLACEMENT_CELL`, `INTERVIEW_PREP`, `INDUSTRY_TECH`) using Maximum Marginal Relevance (MMR, `lambda = 0.60`, `similarity_threshold = 0.15`).
- **Generation & Tier 2 Sanitization:** Auto-routes to `GEMINI` (with multi-model fallback across `gemini-flash-lite-latest`, `gemini-2.5-flash`, `gemini-flash-latest`, `gemini-2.5-flash-lite`, `gemini-2.5-pro`), `GROQ` (`llama-3.3-70b-versatile`), or `HUGGINGFACE` (`Qwen/Qwen2.5-7B-Instruct`), then scrubs accidental emails, phone numbers, internal file links, and raw citation markers.

---

## Frontend Structure and Dashboards

Key routes defined in `frontend/src/routes/AppRoutes.jsx`:

- **Public:** `/` (`HomePage`), plus error views (`/401`, `/403`, `/404`, `/500`, `/503`, `/offline`).
- **Guest-Only Auth:** `/login`, `/register`, `/verify-otp`, `/forgot-password`, `/reset-password`.
- **Protected Modules:**
  - `/analytics` (`overview`, `student`, `alumni`, `placement` views powered by 42 Recharts components)
  - `/community` (`/feed`, `/create`, `/my-posts`, `/manage`, `/saved`, `/discover`)
  - `/ai` (RAG Chatbot, Mentor Recommendations, Resume ATS Analyzer)
  - `/profile` and `/profile/settings`
  - `/notifications`

---

## Step-by-Step Local Setup

### Prerequisites

- Python `3.10+`
- Node.js `18+` and `npm`
- MySQL `8.0+` (local) or a TiDB Cloud cluster
- Optional: Qdrant Cloud cluster (if omitted, Qdrant automatically stores vectors locally at `backend/storage/qdrant_data`)
- At least one free LLM API key (`GEMINI_API_KEY`, `GROQ_API_KEY`, or `HUGGINGFACE_API_KEY`) for AI chat and resume suggestions

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### Step 2: Configure the Backend Environment

1. Navigate to `backend/` and create a virtual environment:

   ```bash
   cd backend
   python -m venv venv
   ```

2. Activate the virtual environment:

   - **Windows (PowerShell):**
     ```powershell
     .\venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     source venv/bin/activate
     ```

3. Install Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create `backend/.env` based on `backend/.env.example`:

   ```env
   # Django
   DJANGO_SECRET_KEY=replace-with-a-secure-random-secret-key
   DEBUG=True

   # MySQL / TiDB Database
   DB_NAME=alumni_platform
   DB_USER=root
   DB_PASSWORD=your_mysql_password
   DB_HOST=127.0.0.1
   DB_PORT=3306
   # Set DB_SSL=True if using a remote TLS database (enabled automatically for *.tidbcloud.com)

   # Email SMTP (for OTP verification and password resets)
   EMAIL_HOST_USER=your_email@gmail.com
   EMAIL_HOST_PASSWORD=your_gmail_app_password

   # AI / LLM Configuration (GEMINI, GROQ, or HUGGINGFACE)
   LLM_PROVIDER=GEMINI
   LLM_MODEL_NAME=gemini-1.5-flash
   GEMINI_API_KEY=your_gemini_api_key
   GROQ_API_KEY=
   HUGGINGFACE_API_KEY=

   # Qdrant Vector Store (leave blank for local disk mode at backend/storage/qdrant_data)
   QDRANT_URL=
   QDRANT_API_KEY=
   ```

### Step 3: Initialize the Database

1. Create the MySQL database if running locally:

   ```sql
   CREATE DATABASE alumni_platform CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. Run Django database migrations:

   ```bash
   python manage.py migrate
   ```

3. Create an admin superuser (optional):

   ```bash
   python manage.py createsuperuser
   ```

### Step 4: Provision Qdrant Vector Collections and Indexes

Initialize the 4 Qdrant collections and payload indexes:

```bash
python manage.py create_ai_collections
```

Index existing student and alumni profiles (if database records already exist):

```bash
python manage.py index_profiles
```

Index RAG knowledge documents (from `backend/data/rag_knowledge` or configured `RAG_DATA_DIR`):

```bash
python manage.py index_rag_knowledge
```

To reconcile any pending or failed profile syncs later:

```bash
python manage.py sync_vector_index
```

### Step 5: Start the Backend Server

```bash
python manage.py runserver
```

The backend API will listen on `http://127.0.0.1:8000`.

### Step 6: Configure and Start the Frontend

1. Open a new terminal in `frontend/`:

   ```bash
   cd frontend
   npm install
   ```

2. (Optional) Create `frontend/.env` if your backend runs on a non-default URL (defaults to `http://127.0.0.1:8000/api` with Vite dev proxy for `/api`):

   ```env
   VITE_API_BASE_URL=http://127.0.0.1:8000/api
   VITE_BACKEND_URL=http://127.0.0.1:8000
   VITE_BACKEND_MEDIA_URL=http://127.0.0.1:8000
   ```

3. Start the Vite development server:

   ```bash
   npm run dev
   ```

4. Open `http://localhost:5173` in your browser.

---

## Running Tests

### Backend Tests

Run the entire Django test suite or target individual modules from `backend/`:

```bash
python manage.py test
```

Run tests for specific apps:

```bash
python manage.py test apps.ai_module
python manage.py test apps.analytics
python manage.py test apps.community apps.reports apps.resumes apps.notifications apps.accounts
```

### Frontend Production Build Check

Verify the Vite bundle builds cleanly from `frontend/`:

```bash
npm run build
```

---

## Production Deployment

The repository includes configuration templates for split cloud hosting:

### Backend (Render / Gunicorn + TiDB Cloud + Qdrant Cloud)

1. Set `DEBUG=False`, a strong `DJANGO_SECRET_KEY`, TiDB Cloud credentials (`DB_HOST`, `DB_PORT=4000`), and `QDRANT_URL` / `QDRANT_API_KEY`.
2. Collect static files for WhiteNoise serving:
   ```bash
   python manage.py collectstatic --noinput
   ```
3. Start the server using `backend/gunicorn.conf.py` (`workers = 1`, `threads = 4`, `worker_class = "gthread"`, `timeout = 120`, `max_requests = 500`):
   ```bash
   gunicorn config.wsgi:application -c gunicorn.conf.py
   ```
4. For production security, replace `CORS_ALLOW_ALL_ORIGINS = True` in `backend/config/settings.py` with your deployed frontend domain in `CORS_ALLOWED_ORIGINS`.

### Frontend (Vercel)

1. Set environment variables in Vercel matching `frontend/.env.production.example`:
   - `VITE_API_BASE_URL`
   - `VITE_BACKEND_URL`
   - `VITE_BACKEND_MEDIA_URL`
2. Build command: `npm run build`, Output directory: `dist`.
3. `frontend/vercel.json` handles client-side React Router fallback rewrites to `/index.html`.
