# View UI/UX

This page documents the StudyConnect user interface, the SwiftUI view hierarchy, UX design rationale, and usability testing findings.

## 1) Final UI/UX Summary

StudyConnect is built around two core tasks:
1. **See which friends are actively studying nearby** -- instantly, on a map.
2. **Coordinate study sessions** -- find mutual availability and send invites with minimal friction.

The app structure is intentionally simple, using a tab-based information architecture:
- **Map** (default home): live campus map with study spot zones and friend locations
- **Friends**: social management, friend requests, and session invites
- **Profile**: identity, privacy controls (Ghost Mode), and account settings

Secondary flows branch from these tabs:
- **Session creation flow** (from Friends tab): multi-step wizard for scheduling private study sessions
- **AR navigation** (from Map tab): peer-to-peer friend-finding using UWB + AR

### Why These Choices

**Map-first home screen:** The primary user intent is "where are my friends studying right now?" Making the map the default tab eliminates extra taps and delivers immediate context. In usability testing, location-driven tasks had 100% success rates, validating this decision.

**Tab-based navigation over drawer/hamburger:** Tabs keep all primary features one tap away. University students use the app in quick bursts between classes, so reducing navigation depth is critical. The three-tab structure (Map, Friends, Profile) maps directly to the three user intents: see friends, manage relationships, manage self.

**Minimal tab count:** We deliberately limited to 3 tabs rather than adding separate tabs for Sessions or AR. Sessions are accessed from the Friends tab (where the user is already thinking about people), and AR is triggered contextually from the map (where the user is already thinking about location). This avoids empty-state tabs and keeps the interface focused.

Flow map:

<img src="FlowMap.png" alt="StudyConnect UI/UX Flow Map" width="520" />

---

## 2) View Hierarchy and Implementation

### App Entry and Authentication
| View | File | Description |
|------|------|-------------|
| App Entry | [`studyconnectApp.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/studyconnectApp.swift) | Injects `SupabaseManager` into environment |
| Content Router | [`ContentView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Core/ContentView.swift) | Shows `TabView` if authenticated, `LoginView` if not |
| Login | [`LoginView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Core/LoginView.swift) | Branded Google Sign-In screen with app logo |

**Design rationale:** Login uses Google Sign-In at app entry (not deep in the session flow) so the Calendar OAuth scopes are acquired upfront. This was a direct change from usability testing -- previously, users had to authenticate again inside the session creation flow, causing confusion. Single sign-in eliminates duplicate auth friction.

### Tab Navigation (Main Screens)
| View | File | Description |
|------|------|-------------|
| Map | [`MapView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Tabs/MapView.swift) | MapKit map with study spot polygons (blue overlays + centroid labels), active friend annotations (green person icons), user location dot, AR navigation banner |
| Friends | [`FriendsView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Tabs/FriendsView.swift) | Incoming friend requests (accept/decline), "Create Session" button, pending session invites, sorted friend list |
| Profile | [`ProfileView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Tabs/ProfileView.swift) | Avatar, display name, UID (copy-to-clipboard for friend adding), Edit Profile link, Ghost Mode toggle, Sign Out |

**Map design rationale:** The map renders study spot geofences as semi-transparent blue polygons so users can see building boundaries at a glance. Friend annotations use a distinct green person icon (not the same blue as spots) for visual separation. The map auto-refreshes every 30 seconds to keep the view live without excessive network usage. The AR navigation banner appears at the top of the map when friends are nearby, providing a contextual entry point rather than a permanent button.

**Friends tab design rationale:** The Friends tab intentionally consolidates three related features: friend requests, session invites, and the friend list. This follows the "people-centric" grouping principle -- if a user is thinking about friends, they likely want to manage requests, see invites, and browse their list in one place. The "Create New Private Session" button is placed prominently at the top because session creation is a high-value action that starts with selecting friends.

**Profile design rationale:** The UID is displayed with a copy-to-clipboard button because the current friend-adding flow uses UIDs (not search). This reduces friction for the manual sharing step. Ghost Mode is given a prominent toggle (not buried in settings) because privacy control should be immediately accessible when entering a study spot.

### Session Creation Flow
| View | File | Description |
|------|------|-------------|
| Select Friends | [`SelectFriendsView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Session/SelectFriendsView.swift) | Multi-select checkmarks on friend list, "Session Details" button |
| Session Details | [`SessionDetailsView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Session/SessionDetailsView.swift) | Custom calendar date range picker, duration slider (1-8h), earliest start / latest end time pickers |
| Find Availability | [`FindAvailabilityView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Session/FindAvailabilityView.swift) | Calls Smart Scheduler API, shows loading/error states, displays AI-ranked time slots grouped by day with availability badges, slot selection, "Send Invites" button |

**Session flow design rationale:** The session creation flow is deliberately multi-step (select friends -> set constraints -> view suggestions -> confirm) rather than a single dense form. This step-by-step wizard approach was chosen because:
1. **Cognitive load:** Scheduling involves multiple decisions (who, when, how long). Breaking it into steps lets users focus on one decision at a time.
2. **Progressive disclosure:** Users only see availability data after they have defined constraints, preventing information overload.
3. **Error recovery:** Each step has a clear back button, letting users revise previous decisions without losing later ones.

The Find Availability screen shows AI-powered vs Quick badges to indicate whether slots came from the Gemini smart scheduler (analyzing real Google Calendar data) or the local fallback algorithm. Time slots are grouped by day and show per-friend availability indicators (green checkmark = free, red X = busy), giving users full transparency into the suggestion reasoning.

### Friends Management
| View | File | Description |
|------|------|-------------|
| Add Friend | [`AddFriendView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Friends/AddFriendView.swift) | Text field for UID entry, sends friend request, success confirmation modal |
| Delete Friends | [`DeleteFriendsView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Friends/DeleteFriendsView.swift) | Multi-select friend list with red deletion UI, confirmation before delete |

**Friend management design rationale:** Add Friend uses UID-based entry (rather than search) to preserve privacy -- users can only add friends they have explicitly shared their UID with. The success modal provides clear feedback that the request was sent. Delete Friends uses a multi-select pattern (rather than swipe-to-delete) because users may want to remove multiple friends at once, and the confirmation step prevents accidental deletions.

### Profile Editing
| View | File | Description |
|------|------|-------------|
| Edit Profile | [`EditProfileView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Profile/EditProfileView.swift) | Editable fields for display name, major, university year; profile image (visual-only photo picker); Save button persists to Supabase |

### AR Navigation
| View | File | Description |
|------|------|-------------|
| Select Friend for AR | [`ARNavigationSelectFriendView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/AR/ARNavigationSelectFriendView.swift) | Lists friends within discovery range, handles camera permission prompt, starts AR navigation |
| AR Camera View | [`ARNavigationView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/AR/ARNavigationView.swift) | Full-screen AR camera featuring both a 3D target beacon (a dynamically scaling sphere placed in the real world) and a 2D compass UI (directional arrow, distance pill, off-screen indicator). |
| Friend Row | [`ARNavigationFriendRowView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/AR/ARNavigationFriendRowView.swift) | Row component for friend selection list |

**AR navigation design rationale:** The AR view combines 3D spatial rendering with a 2D fallback UI to provide optimal guidance under all conditions. In the 3D space, a colored sphere (dynamically sized based on distance, pulsing faster as you get closer) is anchored exactly at the target's real-world location. This gives immediate visual confirmation of depth. However, because 3D tracking can sometimes drift or the target might be out of frame, we paired it with a robust 2D UI layer: a responsive on-screen compass arrow that always points directly toward the friend, a distance pill providing precise numeric feedback, and an "off-screen" indicator commanding users to pan their camera when the target isn't visible.

### Reusable Components
| Component | File | Purpose |
|-----------|------|---------|
| AvatarView | [`AvatarView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/AvatarView.swift) | Circular avatar with remote image loading or deterministic-color initials fallback (8-color palette seeded by user ID) |
| FriendRowView | [`FriendRowView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/FriendRowView.swift) | Friend list row: avatar, display name, current study spot, distance, optional checkmark for selection |
| FriendRequestRowView | [`FriendRequestRowView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/FriendRequestRowView.swift) | Friend request card with sender info and accept/decline buttons |
| SessionInviteRowView | [`SessionInviteRowView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/SessionInviteRowView.swift) | Session invite card showing sender, time range, accept/decline buttons |
| SessionAcceptedModal | [`SessionAcceptedModal.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/SessionAcceptedModal.swift) | Confirmation modal after accepting a session invite |
| DeleteFriendRowView | [`DeleteFriendRowView.swift`](https://github.com/Shota-Gen/cherry-pie/blob/main/ios-app/studyconnect/studyconnect/Views/Components/DeleteFriendRowView.swift) | Friend row with red circle selection for batch deletion |

---

## 3) Final UI Screens

### Map Home
<img src="Exported%20Figma/Map.png" alt="Map Screen" width="230" />

The map is the default landing screen. Study spot polygons are rendered as blue overlays matching their real campus boundaries. Active friends appear as green person annotations at their actual coordinates. The AR navigation banner appears at the top when friends are in the same building.

### Friends and Friend Actions
<table>
	<tr>
		<td><img src="Exported%20Figma/Friends.png" alt="Friends Screen" width="230" /></td>
		<td><img src="Exported%20Figma/Add%20Friend.png" alt="Add Friend" width="230" /></td>
		<td><img src="Exported%20Figma/Delete%20Friend.png" alt="Delete Friend" width="230" /></td>
	</tr>
</table>

The Friends screen consolidates social management into a single scrollable view. At the top: incoming friend requests with accept/decline buttons. Below: the "Create New Private Session" button as a prominent call-to-action. Then: pending session invites with time details. Finally: the sorted friend list showing each friend's current study spot and distance. Add Friend (center) uses a simple UID text field. Delete Friend (right) uses multi-select with red indicators for clear destructive action affordance.

### Session Creation Flow
<table>
	<tr>
		<td><img src="Exported%20Figma/Session_%20Select%20Friends.png" alt="Select Friends for Session" width="230" /></td>
		<td><img src="Exported%20Figma/Session%20Details 1.png" alt="Session Details" width="230" /></td>
		<td><img src="Exported%20Figma/Session%20Details 2.png" alt="Session Details" width="230" /></td>
		<td><img src="Exported%20Figma/Find%20Availability.png" alt="Find Availability" width="230" /></td>
	</tr>
</table>

The session flow progresses left to right: (1) select friends with checkmarks, (2) configure date range and duration constraints, (3) view AI-suggested time slots ranked by score with per-friend availability. The "Send Invites" button at the bottom of the availability screen only activates after selecting a slot, preventing empty submissions.

### Profile and Privacy
<table>
	<tr>
		<td><img src="Exported%20Figma/Profile.png" alt="Profile Screen" width="230" /></td>
		<td><img src="Exported%20Figma/Settings.png" alt="Settings Screen" width="230" /></td>
		<td><img src="Exported%20Figma/Settings%20-%20ghost%20mode%20on.png" alt="Ghost Mode Enabled" width="230" /></td>
	</tr>
</table>

The Profile screen leads with the user's avatar and name for identity confirmation. The UID is shown with a copy button for easy sharing. Ghost Mode uses a prominent toggle switch: when enabled (right screenshot), the user's location is hidden from all friends on the map. The visual feedback (toggle color change) provides immediate confirmation that the privacy state changed.

### AR Navigation
<table>
	<tr>
		<td><img src="Exported%20Figma/AR%20Navigation%20Popup.png" alt="AR Navigation Popup" width="230" /></td>
		<td><img src="Exported%20Figma/AR%20Navigation_%20Select%20Friends.png" alt="AR Friend Selection" width="230" /></td>
		<td><img src="Exported%20Figma/AR%20Camera.png" alt="AR Camera View" width="230" /></td>
	</tr>
</table>

AR navigation is triggered contextually: (1) a banner appears on the map when friends are nearby, (2) the user selects which friend to navigate to, (3) the AR camera view launches. The camera view projects a 3D sphere into the physical space marking the friend's exact location, growing and pulsing dynamically to indicate proximity as the user gets closer. Simultaneously, a 2D compass arrow and distance readout continuously guide the user, ensuring navigation remains seamless even if the 3D anchor is off-screen.

---

## 4) Design Decisions and Justification

| Decision | Rationale | Usability Evidence |
|----------|-----------|-------------------|
| Map-first home screen | Reduces time-to-context for "where are my friends studying?" | Location tasks: 100% success rate |
| Tab-based IA (3 tabs) | One tap to any primary feature; matches quick-burst student usage | All navigation-driven tasks completed within target interaction budget |
| Step-by-step session wizard | Reduces cognitive load for multi-parameter scheduling | Session flows completable, though lower success exposed friction (see below) |
| Contextual AR trigger | AR appears only when proximity conditions are met, avoiding dead-end UI | AR task: 100% success rate |
| Prominent Ghost Mode toggle | Privacy control must be immediately accessible, not buried | Ghost Mode task: 100% success rate |
| UID-based friend adding | Preserves privacy; users share IDs intentionally | Add Friend: 100% success rate |
| Dual-purpose Friends tab | Consolidates requests, invites, and list under "people" mental model | Reduces tab count; avoids empty-state screens |
| Google Sign-In at entry | Calendar scopes acquired upfront; eliminates re-auth inside session flow | Post-testing change that removed user confusion |

---

## 5) Mockup Usability Test Results

### Test Setup
- 7 mockup usability sessions conducted
- Evaluation target for each task: <= 20 seconds and <= 4 clicks
- Participants: university students unfamiliar with the app

### Quantitative Results

| Task | Success Rate | Notes |
| --- | --- | --- |
| Add a friend | 100% | UID entry was straightforward; copy-paste flow worked well |
| Delete a friend | 100% | Multi-select pattern was intuitive |
| Invite to a study session | 57% | Main friction point; users struggled to find the session creation entry point |
| Accept a study session invite | 85% | Some users missed the invite cards in the Friends tab |
| Enable Ghost Mode | 100% | Toggle placement in Profile was immediately discoverable |
| Find friend via AR navigation | 100% | Contextual banner on map was clear |

### Qualitative Findings
- Most tasks were intuitive and completed successfully within the target time/click budget.
- **Session invite creation** was the most difficult flow. Users were unsure where to start -- some looked for a "Sessions" tab or tried to initiate from a friend's profile row. The solution was making the "Create New Private Session" button more prominent in the Friends tab.
- **Accepting session invites** was the second friction point. Some users scrolled past the invite cards without recognizing them as actionable. The solution was adding more visual weight (card styling, colored accept/decline buttons) to invite rows.
- Participants suggested:
  - A way to start a session directly from a friend row (tap friend -> "Start session")
  - A dedicated section or badge for active/upcoming sessions
  - Friend search capability (in addition to UID-based adding)

---

## 6) Changes Made from Testing

1. **Removed duplicate Google authentication** -- Previously, users had to connect their Google account again inside the session creation area. Now, Google Sign-In at app entry requests calendar scopes upfront, eliminating the second auth step.
2. **Enhanced session invite visibility** -- Added visual weight to session invite cards (colored buttons, card-style background) to make them more noticeable in the Friends tab.
3. **Prominent session creation CTA** -- The "Create New Private Session" button was moved to a more prominent position in the Friends tab with stronger visual styling.

---

## 7) Artifacts

- Figma Design: https://www.figma.com/design/R3Ktz8ZWc99JyA2NyiGh21/StudyConnect?node-id=0-1&t=y0OeNM751RjnK83V-1
- Figma Prototype: https://www.figma.com/proto/R3Ktz8ZWc99JyA2NyiGh21/StudyConnect?node-id=1-1404&p=f&t=LLNQBFSTiFDECEla-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A1404&show-proto-sidebar=1
- Tools used: Google Slides, Figma
