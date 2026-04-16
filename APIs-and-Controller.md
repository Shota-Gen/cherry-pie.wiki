# APIs and Controller

StudyConnect's front end (iOS app) communicates with two backends: **Supabase** (directly, for auth, profiles, friends, location) and a **FastAPI backend** (for sessions, study spot queries, and smart scheduling). The app also calls OS subsystems (CoreLocation, MapKit, ARKit, Nearby Interaction) and Google APIs (OAuth, Calendar).

## Architecture Overview

```
iOS App (Swift 6, SwiftUI)
    |
    |--[direct]--> Supabase PostgreSQL/PostGIS
    |                |-- Auth (Google Sign-In token exchange)
    |                |-- users table (profiles, location, ghost mode)
    |                |-- friends table (dual-entry friendships)
    |                |-- session_members table (invite queries)
    |                |-- RPC functions (spatial queries)
    |
    |--[HTTP]----> FastAPI Backend (Railway)
    |                |-- /studyspots/* (study spot + active user queries)
    |                |-- /sessions/* (session CRUD + invite responses)
    |                |-- /scheduler/* (OAuth tokens, smart scheduling)
    |
    |--[P2P]-----> MultipeerConnectivity + NearbyInteraction (UWB)
                     |-- AR navigation between nearby peers
```

**Key insight:** The iOS app talks to Supabase **both directly** (for auth, profiles, friends, location) **and** through the FastAPI backend (for sessions and study spot queries). The backend uses the service role key (bypasses RLS).

---

## 1) Identity & Session (Google Sign-In + Supabase Auth)

Authentication is handled entirely client-side via Google Sign-In SDK + Supabase token exchange. There is no custom auth endpoint on the backend.

### 1.1 Google Sign-In Flow (iOS-side)
- **Implementation:** [`SupabaseManager.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/SupabaseManager.swift)
- **Flow:**
  1. User taps "Sign in with Google" on [`LoginView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Core/LoginView.swift)
  2. Google Sign-In SDK returns an ID token + server auth code (with calendar scopes)
  3. `SupabaseManager.signInWithGoogle()` exchanges the ID token with Supabase via `signInWithIdToken()`
  4. Supabase creates/returns an auth session
  5. `ensureUserRowExists()` upserts a row in `public.users` with display name and email
  6. `linkDeviceToUser()` associates the device ID with the user

### 1.2 Profile CRUD (iOS-side, direct Supabase)
- **Implementation:** [`ProfileService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/ProfileService.swift)
- **Methods:**
  - `fetchMyProfile()` -- reads user row from `public.users`
  - `updateProfile(displayName, major, universityYear)` -- updates profile fields
  - `updateGhostMode(isInvisible)` -- toggles `is_invisible` flag
- **UI:** [`ProfileView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Tabs/ProfileView.swift), [`EditProfileView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Profile/EditProfileView.swift)

---

## 2) Friendship & Social (iOS-side, direct Supabase)

Friendships are managed directly via the Supabase client. The `friends` table uses a dual-entry model: each accepted friendship creates two rows (A->B and B->A).

### 2.1 Friend Requests
- **Implementation:** [`FriendRequestService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/FriendRequestService.swift)
- **Methods:**
  - `sendRequest(toUserId)` -- inserts a row in `friends` with `status = "pending"`
  - `getIncomingRequests()` -- queries `friends` where `friend_id = currentUser` and `status = "pending"`, hydrates sender profiles
  - `acceptRequest(fromUserId)` -- updates status to "accepted" and inserts the reverse row
  - `rejectRequest(fromUserId)` -- deletes the pending request row
- **UI:** [`AddFriendView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Friends/AddFriendView.swift), [`FriendRequestRowView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/FriendRequestRowView.swift)

### 2.2 Friends List & Management
- **Implementation:** [`FriendsService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/FriendsService.swift)
- **Methods:**
  - `getFriendsList()` -- queries accepted friends with profile hydration and study spot info via RPC
  - `addFriend(userId)` -- inserts bidirectional friend rows
  - `deleteFriends([userIds])` -- removes both directions of the friendship
  - `getFriendsInSameStudySpot()` -- calls `get_friends_in_same_study_spot` RPC (PostGIS query)
- **UI:** [`FriendsView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Tabs/FriendsView.swift), [`DeleteFriendsView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Friends/DeleteFriendsView.swift)

---

## 3) Study Spot Queries (FastAPI Backend)

Study spot data lives in Supabase (PostGIS geofences), but queries are routed through the FastAPI backend which calls Supabase RPC functions.

**Router:** [`backend-api/routers/studyspots.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/routers/studyspots.py) (prefix: `/studyspots`)

### 3.1 List All Study Spots
- **Endpoint:** `GET /studyspots/v1/public/`
- **Backend logic:** Calls `get_study_spots_with_coordinates()` RPC, returns all spots with polygon coordinates as JSON arrays
- **Response (200):**
  ```json
  [
    {
      "spot_id": "uuid",
      "name": "UGLI (Shapiro Library)",
      "is_active": true,
      "coordinates": [[[-83.7381, 42.2753], [-83.7377, 42.2753], ...]]
    }
  ]
  ```
- **iOS caller:** [`StudySpotService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/StudySpotService.swift) -- `getStudySpots()`

### 3.2 Get User's Current Study Spot
- **Endpoint:** `GET /studyspots/v1/user-spot/{user_id}`
- **Backend logic:** Calls `get_user_study_spot(target_user_id)` RPC using PostGIS `ST_Contains`
- **Response (200):** study spot object or null if user is not inside any spot

### 3.3 Get Active Friends in Study Spots
- **Endpoint:** `GET /studyspots/v1/active-users/{user_id}`
- **Backend logic:** Calls `get_users_in_study_spots(current_user_id)` RPC, which JOINs `users` with `friends` and `study_spots`, filters out ghost mode users
- **Response (200):**
  ```json
  [
    {
      "user_id": "uuid",
      "display_name": "Alice Johnson",
      "last_known_lat": 42.2753,
      "last_known_lng": -83.7381,
      "spot_name": "UGLI (Shapiro Library)"
    }
  ]
  ```
- **iOS caller:** [`StudySpotService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/StudySpotService.swift) -- `getActiveUsers(userId)`

---

## 4) Presence Engine (CoreLocation + Supabase Trigger)

### How It Works
1. [`LocationManager.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/LocationManager.swift) uses iOS 17+ `CLLocationUpdate.liveUpdates()` for continuous location tracking
2. Each update calls `SupabaseManager.updateLocation()`, which writes `last_known_lat`, `last_known_lng`, and `altitude` to the user's row in `public.users`
3. A PostgreSQL trigger (`trg_update_user_study_spot`, defined in [`20260414300001_auto_update_study_spot.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260414300001_auto_update_study_spot.sql)) fires on every location update and calls `update_user_study_spot()` -- a PostGIS function that uses `ST_Contains` to auto-set the `study_spot` column to whichever geofenced spot contains the user's coordinates (or NULL if none)

### Map View Display
[`MapView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Tabs/MapView.swift) renders study spots as blue polygon overlays with centroid labels, and shows active friends as green person icon annotations. Auto-refreshes every 30 seconds.

---

## 5) Private Study Sessions (FastAPI Backend)

**Router:** [`backend-api/routers/sessions.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/routers/sessions.py) (prefix: `/sessions`)

### 5.1 Create Private Session
- **Endpoint:** `POST /sessions/private`
- **Request Body:**
  ```json
  {
    "created_by": "user-uuid",
    "title": "Study Session",
    "starts_at": "2026-04-15T14:00:00Z",
    "ends_at": "2026-04-15T16:00:00Z",
    "invitees": ["user-uuid-1", "user-uuid-2"],
    "study_spot_id": "spot-uuid"
  }
  ```
- **Backend logic:**
  1. Inserts row into `sessions` table
  2. Inserts `session_members` rows (status: pending) for each invitee
  3. Sends Google Calendar invites (best-effort) via [`google_calendar_invite.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/google_calendar_invite.py)
- **Response (200):** session object with member list
- **iOS caller:** [`SessionService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionService.swift) -- `createSession()`

### 5.2 Get Session by ID
- **Endpoint:** `GET /sessions/{session_id}`
- **Response:** session object with all members and their statuses

### 5.3 Get User's Sessions
- **Endpoint:** `GET /sessions/user/{user_id}`
- **Response:** lightweight list of sessions the user belongs to

### 5.4 Respond to Invite (Accept/Decline)
- **Endpoint:** `PATCH /sessions/{session_id}/respond`
- **Request Body:**
  ```json
  { "user_id": "uuid", "action": "accept" }
  ```
- **Backend logic:** Updates `session_members` status and `responded_at` timestamp
- **Response:** updated status confirmation
- **iOS caller:** [`SessionInviteService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionInviteService.swift) -- `acceptInvite()`, `declineInvite()`

---

## 6) Smart Scheduling (FastAPI Backend + Gemini LLM)

**Router:** [`backend-api/routers/scheduler.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/routers/scheduler.py) (prefix: `/scheduler`)

### 6.1 Store Google Calendar Token
- **Endpoint:** `POST /scheduler/store-token`
- **Request Body:**
  ```json
  {
    "user_id": "uuid",
    "server_auth_code": "4/0AbcDef...",
    "email": "user@umich.edu"
  }
  ```
- **Backend logic:** Exchanges the server auth code for access + refresh tokens via Google OAuth, upserts into `external_auth_tokens` table
- **Response:** `{ "stored": true }`
- **iOS caller:** [`SessionService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionService.swift) -- `storeGoogleToken()`

### 6.2 Check Calendar Connection Status
- **Endpoint:** `POST /scheduler/calendar-status`
- **Request Body:** `{ "participant_ids": ["uuid1", "uuid2"] }`
- **Response:**
  ```json
  {
    "statuses": [
      { "user_id": "uuid1", "connected": true, "email": "user1@umich.edu" },
      { "user_id": "uuid2", "connected": false, "email": null }
    ]
  }
  ```

### 6.3 Suggest Times (AI-Powered)
- **Endpoint:** `POST /scheduler/suggest-times`
- **Request Body:**
  ```json
  {
    "host_user_id": "uuid",
    "participant_ids": ["uuid1", "uuid2"],
    "date_range_start": "2026-04-15",
    "date_range_end": "2026-04-18",
    "duration_hours": 2,
    "earliest_start_hour": 9,
    "latest_end_hour": 21
  }
  ```
- **Backend logic:**
  1. Fetches stored OAuth tokens from `external_auth_tokens` for all participants
  2. Queries Google Calendar FreeBusy API via [`google_calendar.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/google_calendar.py) to get busy blocks
  3. Calls Gemini 2.5 Flash via [`gemini_scheduler.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/gemini_scheduler.py) with function calling (`suggest_study_slots` tool) to analyze availability and rank time slots
  4. Returns up to 5 AI-ranked time slot suggestions
- **Response (200):**
  ```json
  {
    "slots": [
      {
        "start": "2026-04-16T14:00:00Z",
        "end": "2026-04-16T16:00:00Z",
        "available_participants": ["uuid1", "uuid2"],
        "busy_participants": [],
        "score": 95,
        "reason": "All participants are free; afternoon slot preferred"
      }
    ],
    "source": "ai"
  }
  ```
- **iOS caller:** [`SessionService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionService.swift) -- `getSuggestedSlots()` with `getSuggestedSlotsLocal()` as offline fallback

---

## 7) Session Invite Handling (iOS-side, direct Supabase + Backend)

- **Implementation:** [`SessionInviteService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionInviteService.swift)
- **Methods:**
  - `getPendingInvites()` -- queries `session_members` (where status=pending for current user), hydrates session details and creator profiles from Supabase
  - `acceptInvite(sessionId)` -- calls `PATCH /sessions/{id}/respond` with action "accept"
  - `declineInvite(sessionId)` -- calls `PATCH /sessions/{id}/respond` with action "decline"
- **UI:** [`SessionInviteRowView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/SessionInviteRowView.swift), [`SessionAcceptedModal.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/SessionAcceptedModal.swift)

---

## 8) AR Navigation (Peer-to-Peer, Client-Side)

AR navigation is entirely peer-to-peer using Apple frameworks. No backend coordination is needed.

- **Implementation:** [`NearbyNavigationService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/NearbyNavigationService.swift) (~500 lines)
- **Pipeline:**
  1. MultipeerConnectivity discovers nearby peers and establishes a data channel
  2. Both devices exchange NearbyInteraction discovery tokens
  3. NearbyInteraction starts UWB ranging (sub-meter distance + direction)
  4. CoreMotion provides barometer altitude for vertical calibration
  5. AR view renders compass arrow, distance pill, and off-screen indicator
- **Navigation Modes:** UWB Direct, UWB Multilateration, GPS Fallback
- **State Machine:** Inactive -> Broadcasting -> Searching -> Discovered -> Navigating
- **UI:** [`ARNavigationSelectFriendView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/AR/ARNavigationSelectFriendView.swift), [`ARNavigationView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/AR/ARNavigationView.swift)

---

## Third-Party / OS Subsystems

- **Google Sign-In SDK** (OAuth 2.0 / OpenID Connect)
  - Client obtains: ID token (JWT) + server auth code (with calendar scopes)
  - Supabase verifies: JWT and creates auth session
  - Purpose: secure identity without storing passwords

- **Supabase Swift SDK** (direct database access)
  - Reads/writes: users, friends, session_members
  - Calls: RPC functions for spatial queries
  - Auth: Google token exchange

- **CoreLocation** (iOS)
  - Uses `CLLocationUpdate.liveUpdates()` (iOS 17+) for continuous tracking
  - Pushes lat/lng/altitude to Supabase on each update

- **MapKit** (iOS)
  - Renders map with study spot polygon overlays + centroid labels
  - Shows active friends as green person icon annotations

- **Google Calendar API**
  - FreeBusy: queries participant availability
  - Events: creates calendar events with attendee invites

- **Google Gemini 2.5 Flash** (AI scheduling)
  - Function calling with `suggest_study_slots` tool
  - Analyzes availability and returns ranked time slots

- **MultipeerConnectivity + Nearby Interaction** (iOS, UWB)
  - Peer-to-peer discovery and data exchange
  - UWB ranging for sub-meter distance + direction

- **ARKit + RealityKit** (iOS)
  - World tracking and LiDAR scene reconstruction
  - Compass arrow and distance pill rendering

- **CoreMotion** (iOS)
  - Barometer altitude for vertical calibration during AR navigation

---

## Quick "API Visual" Narrative
1. User opens app -> Google Sign-In returns ID token -> Supabase `signInWithIdToken()` -> session created.
2. CoreLocation starts tracking -> updates pushed to `public.users` -> trigger auto-sets `study_spot` via PostGIS.
3. Map opens -> `GET /studyspots/v1/public/` -> polygon overlays rendered. `GET /studyspots/v1/active-users/{id}` -> friend annotations rendered.
4. User creates session -> selects friends -> configures date/duration -> `POST /scheduler/suggest-times` -> Gemini AI returns ranked slots -> user picks one -> `POST /sessions/private` -> session created + Calendar invites sent.
5. Friend sees invite in Friends tab -> taps accept -> `PATCH /sessions/{id}/respond` -> status updated.
6. AR navigation: MultipeerConnectivity discovers peer -> NearbyInteraction starts UWB -> ARKit renders compass arrow.
