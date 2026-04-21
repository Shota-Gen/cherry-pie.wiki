# Getting Started

This guide provides everything you need to clone, build, and run the StudyConnect project. After following these instructions you should have the FastAPI backend running locally (via Docker) and the iOS app building in Xcode.

---

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| macOS | Sequoia 15+ | Required for iOS development |
| Xcode | 16+ | iOS build, simulator, Swift 6 toolchain |
| Python | 3.12+ | Backend API development (local/non-Docker runs) |
| Docker & Docker Compose | Latest | Backend containerization |
| Supabase CLI | Latest | Database migrations & local Supabase stack |
| Git | Latest | Version control |

### Installing prerequisites not covered in course tutorials

- **Docker**: Install [OrbStack](https://orbstack.dev/download) (recommended lightweight Docker runtime for macOS) or [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/).
- **Supabase CLI**: Install via Homebrew:
  ```bash
  brew install supabase/tap/supabase
  ```
  See the [Supabase CLI installation guide](https://supabase.com/docs/guides/local-development/cli/getting-started#installing-the-supabase-cli) for other install methods.

---

## Third-Party Dependencies

### iOS App — Swift Packages (installed automatically by Xcode SPM)

The Xcode project uses **Swift Package Manager**. These two packages are declared as direct dependencies in the `.xcodeproj` and are resolved automatically when you open the project in Xcode (no manual install required):

| Package | Version | Repository | Purpose |
|---------|---------|------------|---------|
| **Google Sign-In for iOS** | 9.1.0 | [GoogleSignIn-iOS](https://github.com/google/GoogleSignIn-iOS) | OAuth 2.0 authentication with Google; ID token exchange with Supabase for session creation; requests Google Calendar scopes for Smart Scheduler |
| **Supabase Swift SDK** | 2.41.1 | [supabase-swift](https://github.com/supabase-community/supabase-swift) | Client for Supabase Auth, real-time database reads/writes (profiles, friends, session invites, location updates) |

These packages and all of their transitive dependencies are automatically fetched by Xcode when you open the project. No manual `swift package resolve` is needed.

#### Apple First-Party Frameworks (no installation required)

The app also uses these Apple frameworks which ship with the iOS SDK — no third-party install needed:

| Framework | Purpose |
|-----------|---------|
| CoreLocation | Continuous location tracking; pushes lat/lng to Supabase for study spot presence detection |
| MapKit | Campus map with study spot polygon overlays, centroid labels, and friend annotations |
| NearbyInteraction (UWB) | Peer-to-peer UWB ranging for precise distance/direction between devices during AR navigation |
| MultipeerConnectivity | Peer-to-peer discovery and data exchange for sharing NearbyInteraction discovery tokens |
| ARKit + RealityKit | AR world tracking, LiDAR scene reconstruction, and 3D beacon rendering for friend navigation |
| CoreMotion | Barometer altitude readings for vertical calibration during AR navigation |
| CryptoKit | SHA-256 nonce hashing for Google Sign-In security |

---

### Backend API — Python Packages (installed via `pip`)

All backend Python dependencies are listed in `backend-api/requirements.txt` and installed automatically by Docker during build, or manually via `pip install -r requirements.txt`.

| Package | Version | PyPI | Purpose |
|---------|---------|------|---------|
| **FastAPI** | 0.134.0 | [fastapi](https://pypi.org/project/fastapi/) | REST API framework serving study spots, sessions, and the smart scheduler |
| **Uvicorn** | 0.41.0 | [uvicorn](https://pypi.org/project/uvicorn/) | ASGI server running the FastAPI app |
| **Supabase Python SDK** | 2.28.0 | [supabase](https://pypi.org/project/supabase/) | Server-side Supabase client (service role key, bypasses RLS) |
| **psycopg2-binary** | 2.9.11 | [psycopg2-binary](https://pypi.org/project/psycopg2-binary/) | PostgreSQL adapter for direct DB access |
| **Pydantic** | 2.12.5 | [pydantic](https://pypi.org/project/pydantic/) | Request/response validation models |
| **pydantic-settings** | 2.13.1 | [pydantic-settings](https://pypi.org/project/pydantic-settings/) | Environment-based configuration |
| **email-validator** | 2.2.0 | [email-validator](https://pypi.org/project/email-validator/) | Email format validation for Pydantic |
| **google-api-python-client** | 2.190.0 | [google-api-python-client](https://pypi.org/project/google-api-python-client/) | Google Calendar FreeBusy queries and event creation |
| **google-auth-oauthlib** | 1.3.0 | [google-auth-oauthlib](https://pypi.org/project/google-auth-oauthlib/) | Google OAuth credential management and token refresh |
| **httpx** | ≥0.27.0 | [httpx](https://pypi.org/project/httpx/) | Async HTTP client |
| **google-genai** | ≥1.0.0 | [google-genai](https://pypi.org/project/google-genai/) | Google Gemini GenAI SDK for AI-powered smart scheduling (function calling) |

---

### External Services & APIs

| Service | Purpose | Setup |
|---------|---------|-------|
| **Supabase** (hosted) | Managed PostgreSQL + PostGIS database, authentication (Google token exchange), real-time subscriptions | See [Backend Setup — Supabase](#3-supabase-database-setup) below |
| **Google Cloud — OAuth 2.0** | Identity verification; iOS app obtains Google ID token, exchanged with Supabase for app auth | See [Backend Setup — Google Cloud](#4-google-cloud-project-setup) below |
| **Google Calendar API** | FreeBusy queries for mutual availability; calendar event creation with attendee invites | Enabled in same Google Cloud project |
| **Google Gemini API** | LLM-assisted scheduling via Gemini 2.5 Flash — analyzes participant availability and suggests optimal times | See [Backend Setup — Gemini](#4-google-cloud-project-setup) below |
| **Railway** | Production hosting for the FastAPI backend (auto-deploys from `main` branch) | Not required for local development |

---

## Build and Run Instructions

### 1. Clone the repository

```bash
git clone <repo-url>
cd cherry-pie
```

---

### 2. Backend API setup

#### Option A: Docker (recommended)

Create a `.env` file in the **project root** (`cherry-pie/`) with the following variables:

```env
SUPABASE_URL=<your-supabase-project-url>
SUPABASE_SERVICE_ROLE_KEY=<your-service-role-key>
SUPABASE_URI=<your-postgres-connection-string>
GOOGLE_CLIENT_ID=<your-google-oauth-client-id>
GOOGLE_CLIENT_SECRET=<your-google-oauth-client-secret>
GEMINI_API_KEY=<your-gemini-api-key>
```

Then build and run:

```bash
docker compose up --build
```

The API will be available at **http://localhost:8080**. Verify with:

```bash
curl http://localhost:8080/health
```

#### Option B: Python virtual environment (without Docker)

```bash
cd backend-api
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set the environment variables listed above (export them in your shell or create a `.env` in `backend-api/`), then:

```bash
uvicorn main:app --host 0.0.0.0 --port 8080
```

---

### 3. Supabase database setup

StudyConnect uses [Supabase](https://supabase.com/) as its managed PostgreSQL + PostGIS database with built-in auth and real-time subscriptions. Setup involves both a hosted Supabase project and (optionally) a local Supabase stack for development.

#### Creating a Supabase project

1. Create a free account at [supabase.com](https://supabase.com/).
2. Create a new project. Note the **Project URL**, **anon key**, **service role key**, and **database connection string** from **Settings → API** and **Settings → Database**.
3. Enable the **Google** auth provider under **Authentication → Providers → Google** and enter your Google OAuth Client ID and Secret (see [Step 4](#4-google-cloud-project-setup)).

#### Running Supabase locally (optional, for simulator development)

```bash
supabase start
```

This spins up a full local Supabase stack (Postgres, Auth, Realtime, Studio). Local services:

| Service | URL |
|---------|-----|
| Supabase API | http://localhost:54321 |
| Supabase Studio (DB GUI) | http://localhost:54323 |
| PostgreSQL | localhost:54322 |

#### Applying database migrations

Link your local CLI to the remote project, then push all migrations:

```bash
supabase link --project-ref <your-project-ref>
supabase db push --include-all
```

This applies all 17 migrations (PostGIS extension, users, study spots with spatial data, sessions, friends, auth tokens, RPC functions, triggers, etc.).

To reset and re-seed a local database:

```bash
supabase db reset
```

For full Supabase CLI documentation, see the [Supabase Local Development guide](https://supabase.com/docs/guides/local-development).

---

### 4. Google Cloud project setup

StudyConnect uses three Google APIs: **OAuth 2.0** (sign-in), **Calendar API** (FreeBusy + event creation), and **Gemini API** (smart scheduling). All are configured through the Google Cloud Console.

#### OAuth 2.0 credentials

1. Go to [Google Cloud Console → APIs & Services → Credentials](https://console.cloud.google.com/apis/credentials).
2. Create an **OAuth 2.0 Client ID**:
   - Create one client of type **iOS** (for the iOS app). Set the bundle ID to match the Xcode project.
   - Create one client of type **Web application** (for the backend server). Note the **Client ID** and **Client Secret**.
3. Configure the **OAuth consent screen** under [APIs & Services → OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent) and add the scopes:
   - `https://www.googleapis.com/auth/calendar.freebusy`
   - `https://www.googleapis.com/auth/calendar.events`

For step-by-step instructions, see [Google's guide to setting up OAuth 2.0](https://support.google.com/cloud/answer/6158849).

#### Enabling Google Calendar API

1. Go to [APIs & Services → Library](https://console.cloud.google.com/apis/library).
2. Search for **Google Calendar API** and click **Enable**.

See the [Google Calendar API quickstart](https://developers.google.com/calendar/api/quickstart/python#enable_the_api) for details.

#### Gemini API key

1. Go to [Google AI Studio](https://aistudio.google.com/apikey).
2. Click **Create API Key** and select your Google Cloud project.
3. Copy the key and set it as `GEMINI_API_KEY` in your `.env`.

See the [Gemini API quickstart](https://ai.google.dev/gemini-api/docs/quickstart) for details.

---

### 5. Run the iOS app

1. Open **`ios-app/studyconnect/studyconnect.xcodeproj`** in Xcode.
2. Xcode will automatically resolve Swift Package Manager dependencies (Google Sign-In SDK and Supabase Swift SDK). Wait for package resolution to complete (visible in the project navigator under **Package Dependencies**).
3. Verify the Google Client IDs are set in **`Info.plist`**:
   - `GIDClientID` — the iOS OAuth Client ID (reversed format is also set in `CFBundleURLSchemes`)
   - `GIDServerClientID` — the Web OAuth Client ID (used to obtain server auth codes for backend token exchange)
4. Select a simulator or physical device target.
5. Build and run (**⌘R**).

> **Note:** The app uses the **local Supabase** instance (`http://localhost:54321`) when running on the Simulator, and the **production Supabase** URL on physical devices. This is configured via conditional compilation in `SupabaseManager.swift`. If running on the Simulator, make sure `supabase start` is running first.

> **Note:** UWB / NearbyInteraction and AR features require a physical iPhone 11+ with a U1 or U2 chip. These features do not work in the Xcode Simulator.

---

## Project Structure

```
cherry-pie/
├── ios-app/                    # iOS client
│   └── studyconnect/
│       ├── studyconnect.xcodeproj
│       └── studyconnect/
│           ├── Models/         # Data models
│           ├── Services/       # API clients, location, navigation
│           ├── Views/          # SwiftUI views
│           ├── SupabaseManager.swift
│           └── Info.plist
├── backend-api/                # FastAPI backend
│   ├── main.py                 # App entrypoint + router registration
│   ├── config.py               # Settings & Supabase client dependency
│   ├── routers/                # API route handlers (study spots, sessions, scheduler)
│   ├── services/               # Business logic (Google Calendar, Gemini scheduler)
│   ├── requirements.txt        # Python dependencies
│   └── Dockerfile
├── supabase/                   # Database
│   ├── config.toml             # Local Supabase configuration
│   ├── migrations/             # 17 SQL migration files
│   └── seed.sql                # Test/seed data
├── docker-compose.yml          # Orchestrates the backend API container
├── .env                        # Environment variables (not committed)
└── README.md
```

---

## Environment Variables Reference

| Variable | Used By | Description |
|----------|---------|-------------|
| `SUPABASE_URL` | Backend | Supabase project URL (e.g. `https://xxxx.supabase.co`) |
| `SUPABASE_SERVICE_ROLE_KEY` | Backend | Supabase service role key (bypasses RLS, **keep secret**) |
| `SUPABASE_URI` | Backend | Direct PostgreSQL connection string |
| `GOOGLE_CLIENT_ID` | Backend | Google OAuth **Web** Client ID |
| `GOOGLE_CLIENT_SECRET` | Backend | Google OAuth Web Client Secret |
| `GEMINI_API_KEY` | Backend | Google Gemini API key for the smart scheduler |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Xcode SPM packages not resolving | **File → Packages → Resolve Package Versions** in Xcode |
| Port 54322 already in use | Run `supabase stop` first, or stop local PostgreSQL: `brew services stop postgresql` |
| `supabase start` failing | Make sure Docker is running. Try `supabase stop && supabase start` |
| Docker build failing | Run `docker compose down && docker system prune -f`, then rebuild |
| API can't connect to database | Ensure `supabase start` is running before `docker compose up` |
| UWB / AR not working in Simulator | These features require a physical iPhone 11+ device |
| Google Sign-In redirect not working | Verify `CFBundleURLSchemes` in `Info.plist` matches the reversed iOS Client ID |