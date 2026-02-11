# Model and Engine

## Story Map
![StudyConnect Story Map](LogIn.png)

## Engine Architecture (Block Diagram)
![Engine Architecture Diagram](Engine-Architecture.png)

## Log In / Identity Management (Owner: John Doe)

### User Authentication
StudyConnect uses Google Sign‑In SDK for OAuth 2.0 authentication and a PostgreSQL database for identity/session persistence. The app interfaces with Google Sign‑In to authenticate a user and obtain a secure JSON Web Token (JWT). The JWT is passed to the backend `IdentityManager`, which validates it against Google’s public keys. On success, the session is created and persisted to PostgreSQL.

### Data Model and User Persistence
User data persists in PostgreSQL using the Google UID as the primary key across the app’s infrastructure.

- `UserDB`: profile metadata (Google UID, display name, verified email, StudySpots)
- `FriendshipDB`: relationship join table managing handshake status between users

To improve performance, the app maintains a local cache via `UserAccountController` for quick access to user data and study spots.

## Social Discovery & Visibility Logic
StudyConnect implements a handshake protocol plus granular visibility. The engine checks that a mutual “Accepted” status exists in `FriendshipDB` before sharing location pings. A filtering algorithm determines the level of detail returned based on visibility tier. Close friends can see exact study‑spot detail, while other tiers receive coarse or hidden information.

## Study Spots (Owner: John Doe)

### Adding Your Own Study Spots
StudyConnect allows the user to create custom study spots by dragging a rectangle on the map. Once created, it is uploaded to the database under the user’s `StudySpots`.

Example StudySpot upload:
```json
{
  "id": "spot_123",
  "name": "Fishbowl",
  "corner1": { "lat": 42.277, "lng": -83.743 },
  "corner2": { "lat": 42.283, "lng": -83.754 },
  "createdBy": "user_456",
  "createdAt": "2026-02-01T18:32:27Z"
}
```

### Detecting When You Are Studying
The app uses CoreLocation to determine whether a user is within a StudySpot rectangle. If inside, the presence status is updated with the StudySpot and location. If not, the user is marked as not studying. If “invisible mode” is enabled, location is not shared.

### Displaying Studying Friends
When the map opens, StudyConnect queries the backend for friends who are studying and renders profile pictures + usernames using MapKit annotations.

## GCal / Scheduling (Owner: John Doe)

The GCal integration begins with Google OAuth, where the app requests calendar scopes and receives an authorization code. The code is exchanged for access/refresh tokens, which are encrypted and stored in the database tied to the user’s device ID. This enables persistent, permissioned access to the user’s Google Calendar.

Once authenticated, the user can create a private study session. The backend initializes a new row in the `SessionDB`, storing metadata and an empty participant list. Invitees are added with a default “pending” status.

When session setup begins, an LLM‑assisted tool call constructs a Google Calendar event draft. The user provides a date range and desired duration. The system calls the GCal FreeBusy API to retrieve busy blocks, aggregates them, and proposes candidate time intervals. After user confirmation, the event is created/updated and invites are sent. Participant status is synchronized via webhooks or polling, and a final update can add location/description/Meet link.

![Calendar Integration](GCal.png)

## Precise Location (Owner: John Doe)

Precise location begins when a user decides to track another user in a study spot. The request is submitted to the server via a REST endpoint. The server signs and returns a token to the tracker and a corresponding token to the tracked device. These tokens authorize the Nearby Interaction session.

The tracker uses Apple’s Nearby Interaction framework to start UWB tracking. Round‑trip time and angle data compute relative distance and direction, which is relayed to the AR component. Both devices stream barometer readings for altitude calibration. When users are within ~1 meter, tracking stops and the tracker submits its token to end the session.

## AR Navigation (Owner: John Doe)

Once UWB tracking is activated, the app prompts the user to start AR navigation. After a friend is selected, an AR session initializes.

- ARKit World Tracking maps the environment.
- Scene Reconstruction (LiDAR devices) generates a mesh of walls and floors.
- A semi‑transparent “ghost” shader is applied to allow safe navigation while preserving spatial context.
- A 3D beacon is rendered at coordinates derived from UWB + barometer data.

### Depth Handling (X‑ray Effect)
To ensure the beacon is always visible, depth‑testing is disabled for the beacon material while the ghost walls write depth. This forces the beacon to render on top of the mesh.

### Sensor Fusion Loop
A 60 Hz sensor fusion loop interpolates UWB with accelerometer + gyroscope data (Kalman‑style) to reduce jitter and keep the beacon stable. As distance decreases, the beacon scales or pulses to indicate arrival. At 1–1.5 meters, the app triggers haptic feedback and ends the UWB session.

### Scene Reconstruction Shader (Implementation Notes)
1. **Mesh Generation**: LiDAR provides a per‑pixel depth map, generating a live mesh.
2. **Shader Logic**:
	- Fresnel edge highlights to keep walls visible at boundaries.
	- Alpha blending for semi‑transparency (e.g., alpha = 0.2).
	- Optional wireframe overlay for a scanning aesthetic.
3. **Render Order**:
	- Camera feed
	- Ghost walls (depth‑write ON)
	- Beacon (depth‑test OFF)

### Sensor Fusion (Conceptual)
1. Prediction: motion model projects where the beacon should be.
2. Observation: UWB provides a noisy measurement.
3. Fusion: the filter blends them, damping spikes.
4. Result: a smooth, stable beacon.