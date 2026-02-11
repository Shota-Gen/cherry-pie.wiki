# APIs and Controller

StudyConnect’s front end (iOS app) communicates with the StudyConnect engine via a REST API (hosted backend) for identity/session, friendship/visibility, study spot persistence, presence (“studying” status), scheduling sessions, and UWB tracking orchestration. The app also calls OS subsystems (CoreLocation, MapKit, ARKit, Nearby Interaction) and Google APIs (OAuth, Calendar) as part of the engine.

## Conventions
- Base URL: https://api.studyconnect.app
- Auth: Bearer token (Authorization: Bearer <sessionToken>)
- Content‑Type: application/json unless noted (multipart)
- Error format:
  ```json
  { "error": { "code": "INVALID_PARAMS", "message": "..." } }
  ```

## 1) Identity & Session APIs (OAuth + persistence)

### 1.1 Create Session (Login)
Validates Google ID token (JWT) and creates an app session.

- Endpoint: POST /auth/google
- Request Body (JSON):
  - idToken (string) – Google Sign‑In ID token (JWT)
  - deviceId (string) – per‑device identifier
- Response (200):
  ```json
  {
    "sessionToken": "sc_sess_abc123",
    "user": {
      "uid": "google_uid_456",
      "displayName": "John Doe",
      "email": "john.doe@example.com",
      "profilePhotoUrl": "https://..."
    }
  }
  ```
- Response Codes: 200 success, 401 invalid token, 500 server error

Notes (Controller logic):
- Backend `IdentityManager` verifies the JWT against Google public keys.
- On success, backend upserts user profile into `UserDB` keyed by Google UID.
- Backend issues `sessionToken` used for all future requests.

### 1.2 Get Current User
- Endpoint: GET /me
- Response (200): returns cached profile + settings (visibility mode, etc.)

### 1.3 Logout / Revoke Session
- Endpoint: POST /auth/logout
- Request Body: optional { "deviceId": "..." }
- Response: 200 success

## 2) Friendship + Visibility (handshake + granular sharing)

### 2.1 Send Friend Request
- Endpoint: POST /friends/requests
- Request Body:
  - toUid (string) OR toEmail (string)
- Response (200):
  ```json
  { "requestId": "fr_123", "status": "PENDING" }
  ```
- Codes: 200, 404 user not found, 409 already exists

### 2.2 Respond to Friend Request
- Endpoint: POST /friends/requests/{requestId}/respond
- Request Body:
  - action (string) – "ACCEPT" | "DECLINE"
- Response (200): { "status": "ACCEPTED" }

### 2.3 Set Visibility Tier (Close Friends / Friends / Hidden)
- Endpoint: PUT /friends/{friendUid}/visibility
- Request Body:
  - tier (string) – "CLOSE" | "FRIENDS" | "HIDDEN"

Notes:
- Engine checks `FriendshipDB` mutual accepted status before allowing any sharing.
- Tier influences what detail is returned in friend location queries.

## 3) StudySpot CRUD (user‑defined rectangles on MapKit)

### 3.1 Create StudySpot
- Endpoint: POST /studyspots
- Request Body:
  ```json
  {
    "name": "Fishbowl",
    "corner1": { "lat": 42.277, "lng": -83.743 },
    "corner2": { "lat": 42.283, "lng": -83.754 }
  }
  ```
- Response (200):
  ```json
  {
    "id": "spot_123",
    "createdBy": "google_uid_456",
    "createdAt": "2026-02-01T18:32:27Z"
  }
  ```

### 3.2 List My StudySpots
- Endpoint: GET /studyspots
- Response: array of spots for the user

### 3.3 Update / Delete StudySpot
- Endpoint: PUT /studyspots/{spotId}
- Endpoint: DELETE /studyspots/{spotId}

## 4) Presence Engine (Detect “studying” + share appropriately)

### How it works (front‑end + engine)
- The iOS app uses CoreLocation to get location updates.
- The app checks whether the user is inside any saved StudySpot rectangle (local quick check).
- The app sends “presence pings” to the backend; backend applies friendship + tier filters when serving friend views.

### 4.1 Update My Presence (Ping)
- Endpoint: POST /presence/ping
- Request Body:
  ```json
  {
    "lat": 42.2808,
    "lng": -83.7430,
    "isStudying": true,
    "spotId": "spot_123",
    "invisibleMode": false,
    "clientTimestamp": "2026-02-11T21:05:00Z"
  }
  ```
- Response (200):
  ```json
  { "ok": true, "serverTimestamp": "2026-02-11T21:05:01Z" }
  ```

Notes (engine logic):
- Backend stores last‑seen presence for each user (fast lookup table / cache).
- If `invisibleMode = true`, backend stores minimal state but suppresses friend visibility.

### 4.2 Get Friends Studying (Map View Feed)
- Endpoint: GET /presence/friends
- Query Params: optional viewport bounds to reduce payload
- Response (200):
  ```json
  {
    "friends": [
      {
        "uid": "google_uid_999",
        "displayName": "John Doe",
        "profilePhotoUrl": "https://...",
        "isStudying": true,
        "visibility": "CLOSE",
        "spot": { "id": "spot_123", "name": "Fishbowl" },
        "location": { "lat": 42.2810, "lng": -83.7428 }
      }
    ]
  }
  ```

Notes:
- Returned location precision depends on relationship tier:
  - CLOSE: exact point
  - FRIENDS: snapped to spot center / coarse location
  - HIDDEN: omitted

## 5) Scheduling + Google Calendar Integration

### 5.1 Connect Google Calendar (OAuth)
- Endpoint: POST /calendar/oauth/start
- Response: { "authUrl": "https://accounts.google.com/o/oauth2/..." }
- Client: opens `authUrl` in an in‑app browser

### 5.2 OAuth Callback Exchange
- Endpoint: POST /calendar/oauth/exchange
- Request Body: { "authCode": "...", "deviceId": "..." }
- Response: { "connected": true }

Notes:
- Backend exchanges auth code for access + refresh tokens.
- Tokens are encrypted at rest and associated with user + device.

### 5.3 Create Study Session (internal object)
- Endpoint: POST /sessions
- Request Body:
  ```json
  {
    "title": "Study Session",
    "dateRangeStart": "2026-02-12",
    "dateRangeEnd": "2026-02-14",
    "durationMinutes": 90,
    "invitees": ["john.doe@example.com", "jane.doe@example.com"],
    "preferredSpots": ["spot_123"]
  }
  ```
- Response (200): { "sessionId": "sess_abc", "status": "DRAFT" }

### 5.4 Compute Mutual Availability (FreeBusy)
- Endpoint: POST /sessions/{sessionId}/availability
- Response (200):
  ```json
  {
    "candidates": [
      { "start": "2026-02-12T18:00:00-05:00", "end": "2026-02-12T19:30:00-05:00" }
    ]
  }
  ```

Notes:
- Backend calls Google Calendar FreeBusy API for users who granted permission.
- Engine merges busy blocks and returns candidate intervals.

### 5.5 Finalize + Create Calendar Event
- Endpoint: POST /sessions/{sessionId}/finalize
- Request Body: { "chosenStart": "...", "chosenEnd": "...", "locationText": "Fishbowl" }
- Response (200): { "status": "SCHEDULED", "gcalEventId": "evt_123" }

## 6) Precise Location Orchestration (UWB Nearby Interaction)

Key idea: UWB can’t be “done on the server,” but the server can coordinate who is allowed to track whom, issue short‑lived tokens, and record tracking state.

### 6.1 Request Tracking Permission + Session Tokens
- Endpoint: POST /tracking/request
- Request Body:
  ```json
  { "targetUid": "google_uid_999", "reason": "AR_NAV" }
  ```
- Response (200):
  ```json
  {
    "trackingSessionId": "trk_123",
    "trackerToken": "trk_tok_tracker_abc",
    "targetToken": "trk_tok_target_xyz",
    "expiresAt": "2026-02-11T21:30:00Z"
  }
  ```

Notes:
- Backend validates friendship + visibility tier + “isStudying” state.
- Issues signed tokens for both devices to start Nearby Interaction handshake.

### 6.2 Update Tracking State (Start / Stop)
- Endpoint: POST /tracking/{trackingSessionId}/state
- Request Body: { "state": "STARTED" } or { "state": "STOPPED" }
- Response: { "ok": true }

## 7) AR Navigation (Client‑Side Engine with ARKit)

AR rendering is local to the device; the “engine” part is a combination of:
- UWB relative pose (Nearby Interaction)
- Optional altitude calibration (barometer)
- ARKit world tracking + mesh reconstruction (LiDAR devices)

### 7.1 (Optional) Report AR Quality Metrics (debug/telemetry)
- Endpoint: POST /telemetry/ar
- Request Body: jitter stats, device model, session length, etc.
- Use: helps tune sensor fusion later; not required for MVP

## Third‑Party / OS Subsystems
- Google Sign‑In SDK (OAuth 2.0 / OpenID Connect)
  - Client obtains: ID token (JWT)
  - Backend verifies: JWT signature using Google public keys
  - Purpose: secure identity without storing passwords

- CoreLocation (iOS)
  - Provides location updates to compute “in StudySpot rectangle?”
  - App sends pings to backend; backend applies visibility rules

- MapKit (iOS)
  - Renders map + annotations for friends
  - Displays StudySpot rectangles + friend markers

- Google Calendar API
  - OAuth scopes requested for calendar access
  - FreeBusy used to compute mutual availability
  - Event create/update for invites

- Nearby Interaction (iOS, UWB)
  - Provides relative distance + direction between two devices
  - Token + session orchestration controlled by backend

- ARKit + Scene Reconstruction (iOS)
  - Local mesh + rendering tricks (depth testing off for beacon, semi‑transparent walls)
  - Sensor fusion loop smooths UWB jitter (Kalman‑style approach)

## Quick “API Visual” Narrative
1) User logs in → Google Sign‑In returns `idToken` → POST /auth/google → session token issued.
2) User creates StudySpot by dragging rectangle → POST /studyspots.
3) Presence engine runs: CoreLocation updates → local “inside rectangle” check → POST /presence/ping.
4) Map opens → GET /presence/friends → backend filters by friendship + tier → MapKit renders markers.
5) Scheduling: create session → availability → finalize → backend creates Calendar event + updates participant states.
6) Precise AR tracking: POST /tracking/request → tokens → Nearby Interaction handshake → ARKit beacon renders.
