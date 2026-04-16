# Getting Started

## Overview
This page lists all direct third‑party tools, libraries, SDKs, and APIs StudyConnect relies on, along with LLM and MCP tooling used during development. Build and run steps are included below.

## Prerequisites
- macOS (for iOS development)
- Xcode 15+ (iOS build + simulator, Swift 5.9+ / Swift 6.2-compatible)
- Python 3.12+ (backend API)
- Docker & Docker Compose (backend containerization)
- Supabase CLI (`supabase`) (database migrations and local dev)
- Node.js (for Supabase CLI, if not installed via Homebrew)

## Front-End Dependencies (iOS — Swift / SwiftUI)
- **Apple CoreLocation**
	Link: https://developer.apple.com/documentation/corelocation
	Purpose: continuous location tracking; pushes lat/lng to Supabase for presence detection inside PostGIS study spot polygons.

- **Apple MapKit**
	Link: https://developer.apple.com/documentation/mapkit
	Purpose: renders campus map with dynamic study spot polygon overlays, centroid labels, and active friend annotations (green markers).

- **Apple Nearby Interaction (UWB)**
	Link: https://developer.apple.com/documentation/nearbyinteraction
	Purpose: peer-to-peer UWB ranging for precise distance and direction between devices during AR navigation.

- **Apple MultipeerConnectivity**
	Link: https://developer.apple.com/documentation/multipeerconnectivity
	Purpose: peer-to-peer discovery and data exchange for sharing NearbyInteraction discovery tokens between devices.

- **Apple ARKit + RealityKit**
	Link: https://developer.apple.com/documentation/arkit
	Purpose: AR world tracking, LiDAR scene reconstruction, and 3D beacon rendering for friend navigation.

- **Apple CoreMotion**
	Link: https://developer.apple.com/documentation/coremotion
	Purpose: barometer altitude readings for vertical calibration during AR navigation.

- **Google Sign‑In SDK (iOS)**
	Link: https://developers.google.com/identity/sign-in/ios
	Purpose: OAuth 2.0 authentication with Google Calendar scopes; ID token exchanged with Supabase for session creation.

- **Supabase Swift SDK**
	Link: https://github.com/supabase/supabase-swift
	Purpose: direct client for auth, real-time database reads/writes (profiles, friends, session invites, location updates).

## Back-End Dependencies (Python / FastAPI)
- **FastAPI 0.134**
	Link: https://fastapi.tiangolo.com/
	Purpose: REST API framework serving study spot queries, session CRUD, and the smart scheduler.

- **Uvicorn**
	Link: https://www.uvicorn.org/
	Purpose: ASGI server running the FastAPI app on port 8080.

- **Supabase Python SDK**
	Link: https://github.com/supabase/supabase-py
	Purpose: server-side Supabase client using the service role key (bypasses RLS) for session and token management.

- **PostgreSQL + PostGIS**
	Link: https://www.postgresql.org/ / https://postgis.net/
	Purpose: persistent storage with spatial queries — `ST_Contains`, `ST_MakePoint`, `ST_DumpPoints` for geofence-based presence detection.

- **Pydantic + pydantic-settings**
	Link: https://docs.pydantic.dev/
	Purpose: request/response validation and environment-based configuration.

- **Google API Python Client + google-auth-oauthlib**
	Link: https://github.com/googleapis/google-api-python-client
	Purpose: Google Calendar FreeBusy queries and calendar event creation for session invites.

- **Google GenAI SDK (Gemini)**
	Link: https://ai.google.dev/
	Purpose: Gemini 2.5 Flash LLM with function calling for AI-powered smart scheduling (ranked time slot suggestions).

## External Services / APIs
- **Google OAuth 2.0 / OpenID Connect**
	Link: https://developers.google.com/identity/protocols/oauth2
	Purpose: identity verification; iOS app obtains Google ID token, exchanged with Supabase for app auth.

- **Google Calendar API**
	Link: https://developers.google.com/calendar/api
	Purpose: FreeBusy queries for mutual availability, calendar event creation with attendee invites.

- **Google Gemini 2.5 Flash**
	Link: https://ai.google.dev/gemini-api
	Purpose: LLM-assisted scheduling — analyzes participant availability and suggests optimal study session times with scores and reasoning.

- **Supabase (Hosted)**
	Link: https://supabase.com/
	Purpose: managed PostgreSQL + PostGIS database, authentication (Google Sign-In token exchange), and real-time subscriptions.

- **Railway**
	Link: https://railway.app/
	Purpose: production hosting for the FastAPI backend API.

- **Fly.io**
	Link: https://fly.io/
	Purpose: planned hosting for the UDP relay server (peer-to-peer sensor data).

## LLM and MCP Tool Usage
- **GitHub Copilot (VS Code)**
	Models used: Gemini 2.5 Pro, GPT-4o, Claude Sonnet 4
	Purpose: code generation, refactoring, debugging, documentation writing, and codebase analysis across Swift/SwiftUI and Python/FastAPI.
	Link to rules: [RULES.md](https://github.com/your-repo/wiki/RULES.md) — enforces modern Swift patterns (@Observable, async/await, no legacy wrappers).

- **ChatGPT / Claude (standalone)**
	Purpose: ideation, architectural discussions, brainstorming, and formatting.

- **Gemini 2.5 Flash (in-app, backend)**
	Purpose: production LLM integrated into the smart scheduler backend service. Uses function calling to suggest ranked study session time slots based on Google Calendar FreeBusy data.
	Code: [`backend-api/services/gemini_scheduler.py`](https://github.com/your-repo/blob/main/backend-api/services/gemini_scheduler.py)

## Build and Run

### 1. Clone and set up environment
```bash
git clone <repo-url>
cd cherry-pie
```

### 2. Set up the backend
```bash
cd backend-api
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in `backend-api/` with:
```
SUPABASE_URL=<your-supabase-url>
SUPABASE_KEY=<your-service-role-key>
GOOGLE_CLIENT_ID=<your-google-client-id>
GOOGLE_CLIENT_SECRET=<your-google-client-secret>
GEMINI_API_KEY=<your-gemini-api-key>
```

### 3. Run the backend (Docker)
```bash
docker compose up --build
```
The API will be available at `http://localhost:8080`.

### 4. Database setup (Supabase)
```bash
supabase link --project-ref <your-project-ref>
supabase db push --include-all
```
This applies all 14 migrations (PostGIS, users, study spots, sessions, friends, auth tokens, RPC functions, triggers).

### 5. Run the iOS app
1. Open `ios-app/studyconnect/studyconnect.xcodeproj` in Xcode.
2. Ensure the Google Client ID is set in `Info.plist` (`GIDClientID` and `GIDServerClientID`).
3. Select a simulator or physical device target.
4. Build and run (⌘R).

**Note:** The app uses localhost Supabase on the simulator and the production Supabase URL on physical devices (configured in `SupabaseManager.swift`).