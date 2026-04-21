# Model and Engine

## Story Map
![Story Map Diagram](Story-Map.png)

## Engine Architecture (Block Diagram)
![Engine Architecture Diagram](Engine-Architecture.png)

## Log In / Identity Management
![StudyConnect Story Map](LogIn.png)

### User Authentication
StudyConnect uses Google Sign-In SDK for OAuth 2.0 authentication with Supabase as the auth backend. The iOS app calls Google Sign-In to obtain an ID token (JWT), which is then exchanged with Supabase via `signInWithIdToken()` to create an authenticated session. On first login, a database trigger (`handle_new_user()`, defined in [`20260324205259_friend table, private sessions.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260324205259_friend%20table%2C%20private%20sessions.sql)) auto-creates a `public.users` profile row with an email-derived display name.

**Code references:**
- iOS auth flow: [`SupabaseManager.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/SupabaseManager.swift) -- `signInWithGoogle()` handles Google OAuth to Supabase token exchange, `ensureUserRowExists()` creates/updates the user profile, `linkDeviceToUser()` associates device IDs.
- Google Client ID config: [`Info.plist`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Info.plist) -- contains `GIDClientID` and `GIDServerClientID`.

### Data Model and User Persistence
User data persists in PostgreSQL (via Supabase) using the Supabase auth UID as the primary key. The schema is defined across multiple migrations in [`supabase/migrations/`](https://github.com/Shota-Gen/cherry-pie/tree/main/supabase/migrations).

Core tables:
- `public.users`: profile metadata (user_id, display_name, email, profile_image, study_spot, major, university_year, device_id, is_invisible, last_known_lat/lng, altitude, created_at). Schema: [`20260223064036_init_core_identity.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260223064036_init_core_identity.sql)
- `public.friends`: bidirectional friendship join table with dual-entry model (each accepted friendship = 2 rows) and pending/accepted status. Schema: [`20260323000000_create_friends_table.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260323000000_create_friends_table.sql), updated in [`20260414300000_fix_friends_dual_entry.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260414300000_fix_friends_dual_entry.sql)
- `public.sessions` + `public.session_members`: study session metadata and per-user invite status (pending/accepted/declined). Schema: [`20260223064036_init_core_identity.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260223064036_init_core_identity.sql), extended in [`20260315025100_add_private_sessions.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260315025100_add_private_sessions.sql)
- `public.external_auth_tokens`: encrypted Google OAuth tokens for Calendar API access, keyed by (user_id, provider). Schema: [`20260405230000_update_external_auth_tokens.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260405230000_update_external_auth_tokens.sql)

**iOS model code:**
- [`UserProfile.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Models/UserProfile.swift) -- UI-facing user model with computed `distanceMiles`
- [`SupabaseUserRow.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Models/SupabaseUserRow.swift) -- Codable mirror of `public.users` with snake_case CodingKeys and bidirectional conversion

## Social Discovery & Visibility Logic
StudyConnect implements a dual-entry friendship model plus ghost mode (invisible mode) for privacy. The `friends` table stores two rows per accepted friendship (A->B and B->A) to enable efficient bidirectional queries. Friend requests go through a pending -> accepted flow managed by [`FriendRequestService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/FriendRequestService.swift).

Visibility filtering happens at the database level: the `get_users_in_study_spots(current_user_id)` RPC function (defined in [`20260325164842_update_active_users_rpc_for_friends.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260325164842_update_active_users_rpc_for_friends.sql)) JOINs on the `friends` table and filters out users with `is_invisible = true` (ghost mode). Only accepted friends who are not in ghost mode appear on the map.

**Code references:**
- Friend management: [`FriendsService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/FriendsService.swift) -- `getFriendsList()`, `addFriend()`, `deleteFriends()`, `getFriendsInSameStudySpot()`
- Friend requests: [`FriendRequestService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/FriendRequestService.swift) -- `sendRequest()`, `getIncomingRequests()`, `acceptRequest()`, `rejectRequest()`
- Ghost mode toggle: [`ProfileService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/ProfileService.swift) -- `updateGhostMode()` writes `is_invisible` to Supabase

## Study Spots

### Study Spot Data Model
Study spots are stored in `public.study_spots` as PostGIS `GEOGRAPHY(Polygon, 4326)` geofences. Five U-M Ann Arbor campus buildings are seeded: UGLI (Shapiro Library), The Fishbowl (Mason Hall), Law Library, Duderstadt Center, and Hatcher Graduate Library. Each spot has a spatial index for efficient containment queries.

**Code references:**
- Study spot schema + PostGIS: [`20260223062651_add_study_spots.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260223062651_add_study_spots.sql)
- Seeded campus data: [`20260322233934_seed_production_study_spots.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260322233934_seed_production_study_spots.sql)
- iOS model: [`StudySpot.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Models/StudySpot.swift) -- parses polygon coordinate arrays into `CLLocationCoordinate2D` for MapKit overlays

### Detecting When You Are Studying
The app uses CoreLocation via [`LocationManager.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/LocationManager.swift) (using iOS 17+ `CLLocationUpdate.liveUpdates()`) to continuously track the user's position. Every location update pushes lat/lng to Supabase via `SupabaseManager.updateLocation()`. A database trigger (`trg_update_user_study_spot`, defined in [`20260414300001_auto_update_study_spot.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260414300001_auto_update_study_spot.sql)) automatically runs `update_user_study_spot()` on every location change, using PostGIS `ST_Contains` to set the user's `study_spot` column to whichever geofenced spot they are inside (or NULL if none).

### Displaying Studying Friends
When the map opens, [`MapView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Tabs/MapView.swift) fetches study spot polygons via `StudySpotService.getStudySpots()` (calls `GET /studyspots/v1/public/`) and renders them as blue polygon overlays with centroid labels. Active friends are fetched via `StudySpotService.getActiveUsers()` (calls `GET /studyspots/v1/active-users/{userId}`) and displayed as green person icon annotations. The map auto-refreshes every 30 seconds.

**Code references:**
- Study spot API: [`StudySpotService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/StudySpotService.swift)
- Backend endpoints: [`studyspots.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/routers/studyspots.py) -- proxies to PostGIS RPC functions
- RPC functions: [`20260322233501_add_study_spot_rpc_functions.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260322233501_add_study_spot_rpc_functions.sql)
- Active user model: [`ActiveStudyUser.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Models/ActiveStudyUser.swift)

## GCal / Scheduling

The scheduling engine is a multi-step pipeline that starts with Google OAuth, queries calendar availability, and uses an LLM to suggest optimal meeting times.

### Google Calendar OAuth
When a user creates a study session, the iOS app requests Google Calendar scopes during sign-in (configured in [`SupabaseManager.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/SupabaseManager.swift) with `calendar.readonly` and `calendar.events` scopes). The server auth code is sent to `POST /scheduler/store-token`, where the backend exchanges it for access + refresh tokens and stores them in `external_auth_tokens`.

**Code references:**
- Token storage endpoint: [`scheduler.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/routers/scheduler.py) -- `store_token()`
- Token table schema: [`20260405230000_update_external_auth_tokens.sql`](https://github.com/Shota-Gen/cherry-pie/blob/main/supabase/migrations/20260405230000_update_external_auth_tokens.sql)
- iOS token submission: [`SessionService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionService.swift) -- `storeGoogleToken()`

### Smart Scheduler (LLM-Assisted)
The user provides a date range and desired session duration. The backend:
1. Fetches Google OAuth tokens for all participants from `external_auth_tokens`
2. Queries Google Calendar FreeBusy API via [`google_calendar.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/google_calendar.py) -- `fetch_participant_availability()` returns busy blocks for each participant
3. Passes the availability data to Gemini 2.5 Flash via [`gemini_scheduler.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/gemini_scheduler.py) -- `suggest_times()` uses function calling to produce structured time slot suggestions
4. Returns up to 5 ranked time slots, each with a score (0-100), reasoning, and lists of available/busy participants

**Code references:**
- Scheduler orchestration endpoint: [`scheduler.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/routers/scheduler.py) -- `suggest_times()` endpoint
- FreeBusy queries: [`google_calendar.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/google_calendar.py)
- Gemini LLM integration: [`gemini_scheduler.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/gemini_scheduler.py)
- iOS scheduling flow: [`SessionService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionService.swift) -- `getSuggestedSlots()` calls the backend, with `getSuggestedSlotsLocal()` as offline fallback
- Session creation: `POST /sessions/private` inserts the session + members and sends Google Calendar invites via [`google_calendar_invite.py`](https://github.com/Shota-Gen/cherry-pie/blob/main/backend-api/services/google_calendar_invite.py)

### Session Invite Flow
After a session is created, invitees see pending session invites in the Friends tab. They can accept or decline via [`SessionInviteService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/SessionInviteService.swift), which calls `PATCH /sessions/{id}/respond`. The backend updates the `session_members` status accordingly.

![Calendar Integration](GCal.png)

## Precise Location

Precise location begins when a user taps the AR navigation banner on the map. The [`NearbyNavigationService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/NearbyNavigationService.swift) (~500 lines) manages the complete peer-to-peer navigation pipeline:

1. **Discovery:** Uses MultipeerConnectivity to discover nearby peers and establish a data channel.
2. **Token Exchange:** Both devices share their NearbyInteraction discovery tokens over the MultipeerConnectivity channel.
3. **UWB Ranging:** NearbyInteraction provides sub-meter distance and direction (azimuth/elevation) between devices.
4. **Navigation Modes:** Supports four modes depending on hardware capability:
   - UWB Direct: precise distance + direction from NearbyInteraction
   - UWB Multilateration: position estimation from multiple UWB distance readings
   - UWB Distance Only: distance from multiple UWB distance readings
   - GPS Fallback: uses CoreLocation coordinates when UWB is unavailable
5. **State Machine:** Inactive -> Broadcasting -> Searching -> Discovered -> Navigating

Both devices stream barometer readings via CoreMotion for altitude calibration. The navigation state machine handles connection drops, peer departure, and mode transitions.

## AR Navigation Engine

Once the `MultipeerConnectivity` service establishes a token exchange, the AR engine spins up using an `ARWorldTrackingConfiguration` aligned to `gravityAndHeading`. The `ARNavigationView` acts as a host for the `ARBeaconViewContainer`, directly binding reality rendering cycles to Apple's native frameworks.

**Code references:**
- AR friend selection: [`ARNavigationSelectFriendView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/AR/ARNavigationSelectFriendView.swift) -- shows friends within discovery range, handles camera permission
- AR navigation view: [`ARNavigationView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/AR/ARNavigationView.swift) -- full-screen AR camera with compass arrow overlay, distance pill, off-screen indicator, and debug label showing navigation source (UWB vs GPS)
- Camera permission: [`ARCameraPermissionService.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Services/ARCameraPermissionService.swift) -- tracks permission state via UserDefaults

### Location Estimation & Multilateration
While the camera tracks local space, the `NearbyNavigationService` continuously recalculates the best hypothesis of the target's position. It relies primarily on direct UWB distance and direction via `NINearbyObject`. However, when direction drops out but distance remains, it falls back to a spatial multilateration algorithm:
1. **Validation**: It buffers the last 5 `ARCamera` coordinates alongside their corresponding UWB distances. It mathematically validates these points to ensure they form a proper 3D tetrahedron (via dot-product cross checks), ensuring noise hasn't produced a flat mathematical plane.
2. **Least-Squares Solver**: Once validated, it structures an `A` and `y` matrix and computes a Least-Squares inversion (`invGram * At * y`) to solve the peer's relative coordinate in space.

### Beacon Rendering & Animation
The AR scene generation is entirely programmatic. When the session begins, it generates an `AnchorEntity` populated with two `MeshResource.generateSphere` spheres: a solid inner beacon and a translucent outer ring. The base color is calculated deterministically by hashing the target friend's username unicode scalars to randomly select from a unified palette.

To animate the beacon, `ARNavigationView` subscribes to RealityKit's `SceneEvents.Update`:
- **Exponential Smoothing**: The 3D anchor position doesn't teleport; it interpolates smoothly along a vector (`currentPos + (targetWorldPos - currentPos) * 0.15`) to damp raw UWB stuttering.
- **Dynamic Scale & Pulsation**: The scale of both spheres is inversely proportional to distance. The translucent outer ring incorporates a sine wave modifier `(sin(self.pulsePhase) + 1.0) / 2.0`, causing the ring to pulse more frantically as the user converges on the target.

### Off-Screen Projection & Compass Bearing Math
To determine if the user needs to turn their phone, the AR frame's camera matrix calls `projectPoint` to cast the 3D target coordinate onto the 2D bounding rect of the iOS screen. If the projected point falls outside the view frustum bounds, the Swift environment bindings trigger the "Look around" off-screen UI component.

When UWB degrades completely and forces a GPS fallback, the UI compass arrow calculates its rotation by deriving a true-north bearing via continuous great-circle formulas between the user's `CLLocation` and the peer's `targetGPS`. It aligns the result seamlessly against `LocationManager.trueHeading` to guarantee the drawn arrow acts as a true localized compass.
