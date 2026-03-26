# LLM Rules and Prompts

## LLM Usage Declaration
- Status:
	- **Option B: We have used LLMs for this project (list below).**

## LLMs Used
- **LLM Name:** GitHub Copilot (Gemini 3.1 Pro Preview / GPT-4o)
	**Provider:** GitHub / Google / OpenAI
	**Purpose:** Used as an intelligent programming assistant in VS Code for code generation, refactoring, writing documentation, debugging, and analyzing codebase (e.g. Swift/SwiftUI app and Python/FastAPI backend).

- **LLM Name:** ChatGPT / Claude
	**Provider:** OpenAI / Anthropic
	**Purpose:** Ideation, architectural discussions, formatting rules, and brainstorming.

## Rule File
- **Link to rule file:** [ios-app/studyconnect/RULES.md](RULES.md)
- **Summary of key rules:**
  - **Modern Swift & SwiftUI conventions only** (Swift 5.9+, prefer Swift 6.2).
  - **State Management:** Use `@Observable` over `ObservableObject`; prefer `@State` and `@Environment` instead of `@StateObject`, `@ObservedObject`, `@EnvironmentObject`, and `@Published`.
  - **Concurrency:** Prefer structured concurrency (`async/await`, `Task`) over Grand Central Dispatch (`DispatchQueue`).
  - **Layout:** Avoid `ZStack` and `GeometryReader` unless accompanied by a comment justifying their essential need.
  - **Code Generation:** Output must be simple, minimal, and idiomatic, without unnecessary architecture or abstractions.

## Prompt Log
Organize prompts by date or by task area.

### Prompts for Documentation
- **Date:** March 2026
	**Task:** Fleshing out backend API docs and GitHub Wiki.
	**Prompt:** "Analyze the backend-api/routers and write a comprehensive API documentation in Markdown format."
	**Output Summary:** Generated the initial draft of the `APIs-and-Controller.md` with endpoints for study spots, users, and presence.
	
- **Date:** March 2026
	**Task:** Completing LLM Rules and Prompts Wiki.
	**Prompt:** "analyze the code base and fill out this wiki file in the style of the other wikis, do your best"
	**Output Summary:** Analyzed the `RULES.md` and repository structure to auto-complete this LLM usage declaration and rules wiki page.

### Prompts for Implementation

- **Date:** February 2026
	**Task:** Initial database schema and PostGIS setup.
	**Prompt:** "Create Supabase migration files for the core identity tables (users, sessions, session_members) and enable PostGIS for spatial study spot geofences."
	**Output Summary:** Generated `20260223062651_add_study_spots.sql` (PostGIS extension + `study_spots` table with GEOGRAPHY Polygon) and `20260223064036_init_core_identity.sql` (users, sessions, session_members, external_auth_tokens tables).

- **Date:** February - March 2026
	**Task:** Scaffolding the FastAPI backend and database schemas.
	**Prompt:** "Create a Supabase migration file to seed production study spots around campus."
	**Output Summary:** Generated a SQL script with spatial data (PostGIS) for the various library hubs in `20260322233934_seed_production_study_spots.sql`. Seeded 5 U-M Ann Arbor buildings: UGLI, The Fishbowl, Law Library, Duderstadt Center, and Hatcher Graduate Library with WGS84 polygon coordinates.

- **Date:** March 2026
	**Task:** Setting up Supabase Authentication in iOS.
	**Prompt:** "Implement a SupabaseManager in Swift using async/await to handle user session management and Apple/Google sign-in."
	**Output Summary:** Generated `SupabaseManager.swift` using modern Swift concurrency features. Includes Google OAuth flow with nonce, `ensureUserRowExists()` for first-login profile creation, `linkDeviceToUser()`, and `updateLocation()` for real-time lat/lng updates. Configured for local Supabase on simulator and production on device.

- **Date:** March 2026
	**Task:** Building the login and tab navigation shell.
	**Prompt:** "Create the root ContentView with tab navigation (Map, Friends, Profile) and a LoginView with Google sign-in."
	**Output Summary:** Produced `ContentView.swift` (TabView with 3 tabs gated behind auth) and `LoginView.swift` (branded sign-in screen calling `SupabaseManager.signInWithGoogle()`). Entry point `studyconnectApp.swift` injects `SupabaseManager` via environment.

- **Date:** March 2026
	**Task:** Translating UI mockups into SwiftUI views.
	**Prompt:** "Create an ARCameraView in SwiftUI following our project rules (no ZStack without justification, use modern @Observable)."
	**Output Summary:** Produced the initial `ARCameraView.swift` (RealityKit stub) and the AR navigation flow: `ARNavigationView.swift`, `ARNavigationSelectFriendView.swift`, and `ARNavigationFriendRowView.swift` for selecting a friend to navigate to via AR.

- **Date:** March 2026
	**Task:** User profile management and editing.
	**Prompt:** "Implement profile viewing and editing — users should be able to update their name, major, and year, toggle ghost mode, and sign out."
	**Output Summary:** Generated `ProfileView.swift` (avatar, display name, ghost mode toggle, sign-out), `EditProfileView.swift` (editable fields for name/major/year with save action), and `ProfileService.swift` (Supabase CRUD for user profiles including `fetchMyProfile`, `updateProfile`, `updateGhostMode`).

- **Date:** March 2026
	**Task:** Implementing the data models for the iOS app.
	**Prompt:** "Create Swift models matching our Supabase schema — UserProfile, StudySpot with GeoJSON polygon coordinates, SessionInvite, SessionConfig, ActiveStudyUser, and TimeSlot."
	**Output Summary:** Generated all models under `Models/`: `UserProfile.swift` (mirrors `public.users`), `StudySpot.swift` (GeoJSON coordinate parsing to `CLLocationCoordinate2D`), `SessionInvite.swift` (with relative time formatting), `SessionConfig.swift` (session parameters bundle), `ActiveStudyUser.swift` (user inside study zone), `TimeSlot.swift` (availability slots with friend status), `FriendsRoute.swift` (navigation enum), and `SupabaseUserRow.swift` (Codable Supabase row with snake_case mapping).

- **Date:** March 2026
	**Task:** Location tracking and presence updates.
	**Prompt:** "Add a LocationManager that continuously tracks the user's location and pushes updates to Supabase."
	**Output Summary:** Created `LocationManager.swift` using `CLLocationManagerDelegate` with `kCLLocationAccuracyBest`. On each location update, calls `SupabaseManager.updateLocation()` to write lat/lng to the user's Supabase row in real time.

- **Date:** March 2026
	**Task:** Reusable UI components for the app.
	**Prompt:** "Build reusable SwiftUI components: an avatar view with initials fallback, friend row views, session invite row, and a session accepted modal."
	**Output Summary:** Created `AvatarView.swift` (remote image or deterministic color avatar with initials from an 8-color palette), `FriendRowView.swift`, `DeleteFriendRowView.swift`, `SessionInviteRowView.swift`, and `SessionAcceptedModal.swift` under `Views/Components/`.

- **Date:** March 15, 2026
	**Task:** Adding private session support to the database.
	**Prompt:** "Add session_type, title, and description columns to the sessions table so we can support private study sessions."
	**Output Summary:** Generated `20260315025100_add_private_sessions.sql` adding `session_type` ENUM (public/private), `title`, and `description` columns to `sessions`, plus an index on private sessions by creator.

- **Date:** March 22, 2026
	**Task:** PostGIS RPC functions for spatial queries.
	**Prompt:** "Create Supabase RPC functions for: getting study spots containing a point, returning all spots with polygon coordinates as JSON, finding all visible users inside spots, and checking which spot a specific user is in."
	**Output Summary:** Generated `20260322233501_add_study_spot_rpc_functions.sql` with four PostGIS-powered functions: `get_surrounding_study_spots()`, `get_study_spots_with_coordinates()`, `get_users_in_study_spots()`, and `get_user_study_spot()` using `ST_Contains`, `ST_MakePoint`, and `ST_DumpPoints`.

- **Date:** March 22, 2026
	**Task:** Implementing study zones instead of hardcoded ones.
	**Prompt:** "Instead of the one hardcoded marker in MapView.swift, use the GET API call to display all the study spots we have."
	**Output Summary:** Updated `MapView.swift` to dynamically fetch study zone polygons on load via `StudySpotService.getStudySpots()` (which calls `GET /studyspots/v1/public/`), replacing the single hardcoded marker with blue polygon overlays and centroid labels for all spots from the Supabase database. Created `StudySpotService.swift` with adaptive endpoint URLs for simulator vs device.

- **Date:** March 22, 2026
	**Task:** Implementing location sharing only in zones.
	**Prompt:** "Now, I want to implement the logic that shows all other user locations, but only when they're in the study zone polygons."
	**Output Summary:** Created a new `GET /studyspots/v1/active-users/{userId}` backend endpoint backed by the `get_users_in_study_spots()` RPC, which joins users with study spots based on coordinates (excluding ghost mode users). Updated `MapView.swift` to display active friends as green person icons via `StudySpotService.getActiveUsers()`, with a 30-second auto-refresh timer. Created `ActiveStudyUser.swift` model to represent users currently inside a study zone.

- **Date:** March 23, 2026
	**Task:** Implementing the friends system.
	**Prompt:** "Create a friends table in Supabase and build the full friends flow in the iOS app — list friends, add by UID, delete friends, and show them in the Friends tab."
	**Output Summary:** Generated `20260323000000_create_friends_table.sql` (bidirectional `friends` table with composite PK and no-self-friend constraint). Built `FriendsService.swift` (bidirectional add/delete, fetch with profile hydration), `FriendsView.swift` (friends list sorted by distance, pending invites, create session button), `AddFriendView.swift` (add by UID), and `DeleteFriendsView.swift` (multi-select removal).

- **Date:** March 23, 2026
	**Task:** Seeding mock users for testing.
	**Prompt:** "Seed some test users into the database so we can test the friends and active users features."
	**Output Summary:** Generated `20260323000022_seed_production_mock_users.sql` inserting 5 test users (Alice Johnson, Bob Smith, Carol Davis, Dave Wilson, Eve Martinez) with `@umich.edu` emails, various study spot locations, and one user (Carol) set to ghost mode.

- **Date:** March 2026
	**Task:** Private study session creation and scheduling flow.
	**Prompt:** "Build the full session creation flow — select friends, configure date/time/duration, find available time slots, and send invites."
	**Output Summary:** Created the multi-step session flow: `SelectFriendsView.swift` (multi-select friends), `SessionDetailsView.swift` (configure date range, duration 1–8h, earliest start/latest end with validation), `FindAvailabilityView.swift` (displays suggested time slots grouped by day with friend availability, send invites with confetti). Built `SessionService.swift` with `getSuggestedSlots()` (stub slot generation at 30-min granularity) and `createSession()` (POST to `/sessions/private`).

- **Date:** March 2026
	**Task:** Backend sessions API and invite emails.
	**Prompt:** "Create the backend endpoint for private session creation that inserts the session, adds members, and sends invite emails."
	**Output Summary:** Built `sessions.py` router with `POST /sessions/private` (creates session, inserts `session_members` rows, sends best-effort invite emails). Created `email.py` service (stub that formats and prints invite emails to stdout, with TODO for SendGrid integration). Added Pydantic models for session create/response/invite actions.

- **Date:** March 2026
	**Task:** Session invitations — fetching and responding.
	**Prompt:** "Implement session invite handling: fetch pending invites for the current user, and allow them to accept or decline."
	**Output Summary:** Created `SessionInviteService.swift` with `getPendingInvites()` (queries `session_members` where status=pending, hydrates session and creator data) and `acceptInvite()`/`declineInvite()` (PATCH `/sessions/{id}/respond`). Integrated invite cards into `FriendsView.swift` with accept/decline actions and a `SessionAcceptedModal`.

- **Date:** March 24, 2026
	**Task:** Auto-creating user profile rows and updating friends/sessions schema.
	**Prompt:** "Add a database trigger so new auth users automatically get a profile row, and make sure the friends table and private session columns are in place."
	**Output Summary:** Generated `20260324205259_friend table, private sessions.sql` creating a `handle_new_user()` trigger function on `auth.users` INSERT that auto-inserts a `public.users` row with an email-derived display name.

- **Date:** March 25, 2026
	**Task:** Filtering active users to friends only.
	**Prompt:** "Update the active users RPC to only return users who are friends with the current user, not all visible users."
	**Output Summary:** Generated `20260325164842_update_active_users_rpc_for_friends.sql` which modifies `get_users_in_study_spots(current_user_id)` to add a JOIN on the `friends` table, so only the current user's friends appear as active users on the map.

- **Date:** March 2026
	**Task:** Docker and deployment configuration.
	**Prompt:** "Set up Docker Compose for the backend API and a relay service, and create Dockerfiles for each."
	**Output Summary:** Created `docker-compose.yml` with the `api` service (Python FastAPI on port 8080 with Supabase env vars) and a commented-out `relay` service (UDP port 5000 for sensor data). Created `backend-api/Dockerfile` (Python 3.12-slim, uvicorn) and `backend-relay/Dockerfile` (multi-stage Swift 6.0 build) with `fly.toml` for Fly.io deployment.

- **Date:** March 2026
	**Task:** Backend user creation endpoint.
	**Prompt:** "Create a POST /users endpoint that registers a new user in Supabase auth and inserts their profile row."
	**Output Summary:** Built `users.py` router with `POST /users` — creates a Supabase auth user (auto-confirmed), inserts a `public.users` row with display name, email, and optional device ID. Includes Pydantic `UserCreate` and `UserResponse` models.

- **Date:** March 2026
	**Task:** AR camera permission handling.
	**Prompt:** "Add a service to track whether the user has granted AR camera permission, storing it locally and stubbing a backend call."
	**Output Summary:** Created `ARCameraPermissionService.swift` with `hasGrantedPermissionPreviously()` (checks UserDefaults) and `recordPermissionGranted()` (saves locally + calls a stub backend method).