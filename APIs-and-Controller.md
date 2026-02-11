# APIs and Controller

## Overview
StudyConnect uses a hybrid architecture. The mobile front end (iOS) communicates with a back-end service over REST for identity, social graph, study spot persistence, session scheduling, and precise‑location handshakes. The front end also calls platform SDKs directly (Google Sign‑In, CoreLocation, MapKit, Nearby Interaction, ARKit) for device‑local capabilities. This section lists the planned APIs and the controllers that orchestrate them.

## API List (Initial Design)

### Auth & Identity
- API Name: Google OAuth Exchange
  Method: POST
  Route: /auth/google
  Request: { authCode }
  Response: { jwt, userProfile }
  Purpose: Exchange Google OAuth auth code for a backend JWT and user profile.

- API Name: Session Validate
  Method: POST
  Route: /auth/validate
  Request: { jwt }
  Response: { valid, userProfile }
  Purpose: Validate JWT against Google public keys and refresh session.

### User Profile & Social Graph
- API Name: Get User Profile
  Method: GET
  Route: /users/{userId}
  Request: (path param)
  Response: { userId, displayName, email, studySpots, visibilitySettings }
  Purpose: Fetch profile and configuration.

- API Name: Update User Profile
  Method: PATCH
  Route: /users/{userId}
  Request: { displayName?, visibilitySettings?, studySpots? }
  Response: { userId, updatedAt }
  Purpose: Update profile and visibility settings.

- API Name: Friend Request
  Method: POST
  Route: /friends/requests
  Request: { fromUserId, toUserId }
  Response: { requestId, status }
  Purpose: Create a handshake request.

- API Name: Respond to Friend Request
  Method: POST
  Route: /friends/requests/{requestId}/respond
  Request: { status: "accepted" | "declined" }
  Response: { requestId, status }
  Purpose: Accept or decline a handshake.

- API Name: List Friends
  Method: GET
  Route: /friends
  Request: (auth)
  Response: { friends: [ { userId, displayName, visibilityTier } ] }
  Purpose: Fetch user’s social graph and visibility tiers.

### Study Spots
- API Name: Create Study Spot
  Method: POST
  Route: /study-spots
  Request: { name, corner1: { lat, lng }, corner2: { lat, lng } }
  Response: { id, createdAt }
  Purpose: Persist custom study spot geometry.

- API Name: List Study Spots
  Method: GET
  Route: /study-spots
  Request: (auth)
  Response: { studySpots: [ { id, name, corner1, corner2, createdBy } ] }
  Purpose: Fetch user’s personal study spots.

- API Name: Update Study Spot
  Method: PATCH
  Route: /study-spots/{id}
  Request: { name?, corner1?, corner2? }
  Response: { id, updatedAt }
  Purpose: Edit study spot metadata/geometry.

- API Name: Delete Study Spot
  Method: DELETE
  Route: /study-spots/{id}
  Request: (auth)
  Response: { id, deletedAt }
  Purpose: Remove a study spot.

### Presence & Visibility
- API Name: Update Presence
  Method: POST
  Route: /presence
  Request: { studying: boolean, studySpotId?, location?: { lat, lng }, invisibleMode?: boolean }
  Response: { updatedAt }
  Purpose: Update whether user is studying and their current study spot.

- API Name: Get Friends Presence
  Method: GET
  Route: /presence/friends
  Request: (auth)
  Response: { friends: [ { userId, displayName, studySpotId?, location?, visibilityTier } ] }
  Purpose: Fetch friends who are studying with visibility filtering.

### Scheduling (Google Calendar)
- API Name: Calendar OAuth Start
  Method: GET
  Route: /gcal/oauth/start
  Request: (auth)
  Response: { authUrl }
  Purpose: Start Google Calendar OAuth flow.

- API Name: Calendar OAuth Callback
  Method: POST
  Route: /gcal/oauth/callback
  Request: { authCode, deviceId }
  Response: { linked: true }
  Purpose: Exchange auth code for access/refresh tokens and store encrypted.

- API Name: Create Study Session
  Method: POST
  Route: /sessions
  Request: { title, dateRange, durationMinutes, invitees: [email], notes? }
  Response: { sessionId, status }
  Purpose: Initialize a study session and participant list.

- API Name: Compute Availability
  Method: POST
  Route: /sessions/{sessionId}/availability
  Request: { dateRange, durationMinutes }
  Response: { candidateSlots: [ { start, end } ] }
  Purpose: Use GCal FreeBusy to compute mutually free slots.

- API Name: Confirm Session Time
  Method: POST
  Route: /sessions/{sessionId}/confirm
  Request: { start, end }
  Response: { eventId, status }
  Purpose: Create/update GCal event and notify invitees.

- API Name: Sync Participant Status
  Method: POST
  Route: /sessions/{sessionId}/sync
  Request: { source: "gcal" | "app" }
  Response: { participants: [ { email, status } ] }
  Purpose: Keep in‑app status in sync with GCal responses.

### Precise Location (UWB Handshake)
- API Name: Request Precise Tracking
  Method: POST
  Route: /uwb/request
  Request: { trackerId, targetId }
  Response: { trackerToken, targetToken }
  Purpose: Begin secure UWB tracking handshake.

- API Name: End Precise Tracking
  Method: POST
  Route: /uwb/stop
  Request: { trackerToken, targetToken }
  Response: { stopped: true }
  Purpose: Terminate UWB tracking session and update status.

## Controllers and Client‑Side Orchestration

### IdentityManager
- Validates Google JWTs, manages session lifecycle, and writes user identity to UserDB.

### UserAccountController
- Maintains a local cache of user profiles and study spots for offline and quick access.

### SocialVisibilityController
- Applies visibility rules based on FriendshipDB status and visibility tiers.

### StudySpotController
- Handles creation, update, and deletion of study spots; interfaces with CoreLocation to detect in‑spot status.

### PresenceController
- Updates studying status, location sharing, and invisible mode.

### MapViewController
- Renders friends on MapKit using presence data and visibility filters.

### SchedulingController
- Coordinates GCal OAuth, FreeBusy queries, and session creation/confirmation.

### UWBSessionController
- Manages token exchange with the server and starts Nearby Interaction sessions.

### ARNavigationController
- Starts ARKit session, renders beacon, and manages sensor fusion loop.

## Data Models (Initial)
- UserDB
  Fields: googleUid, displayName, email, studySpots[], visibilitySettings, createdAt, updatedAt

- FriendshipDB
  Fields: requesterId, addresseeId, status (pending/accepted/declined), visibilityTier, updatedAt

- StudySpot
  Fields: id, name, corner1 { lat, lng }, corner2 { lat, lng }, createdBy, createdAt

- Presence
  Fields: userId, studying, studySpotId, location { lat, lng }, invisibleMode, updatedAt

- Session
  Fields: sessionId, ownerId, title, dateRange, durationMinutes, participants[], eventId, status

## Error Handling (Draft)
- 400 Bad Request: invalid geometry, missing parameters, invalid state transitions
- 401 Unauthorized: missing/invalid JWT or OAuth session
- 403 Forbidden: visibility rules prevent access
- 404 Not Found: unknown user/spot/session
- 409 Conflict: concurrent session updates
- 429 Too Many Requests: presence update throttling

## Security and Auth
- OAuth 2.0 with Google Sign‑In for identity
- Backend‑signed JWT for session access
- Encrypted storage for Google Calendar access/refresh tokens
- UWB session tokens signed by server for tracker/target pairing

## Third‑Party SDKs and OS Subsystems
- Google Sign‑In SDK (OAuth 2.0)
- CoreLocation (geofencing + location updates)
- MapKit (map rendering and pins)
- Nearby Interaction (UWB precise location)
- ARKit + Scene Reconstruction (AR navigation)
- Google Calendar API (FreeBusy + Events)

## TODO (Assignment Requirements)
- Replace placeholders with final routes, parameters, and schemas.
- Align controller names and responsibilities with final codebase.
- Confirm which APIs are server‑hosted vs on‑device only.
