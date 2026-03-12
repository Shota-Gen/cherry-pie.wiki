# View UI/UX

This page documents the final StudyConnect UI/UX, why the interface was designed this way, and what we learned from mockup usability testing.

## 1) Final UI/UX Overview

StudyConnect is designed around one core promise: make it fast to answer two questions on campus:
1. "Where are my friends studying right now?"
2. "How do I get to them quickly?"

To support that goal, the product uses a simple bottom-tab architecture with four main areas:
- Map (default home): live social-study context
- Friends: friend management + session invites
- Session flow: create private study sessions based on availability
- Profile/Settings: identity and privacy controls (including Ghost Mode)

The end-to-end flow map is shown below.

![StudyConnect UI/UX Flow Map](FlowMap.png)

## 2) Key Screens (Final Mockups)

### Login and First Entry
Google sign-in is the first gate so user identity is stable across friends, sessions, and calendar-based scheduling.

![Login Screen](LogIn.png)

### Map-First Home Experience
The app opens to the map because location and proximity are the main value of StudyConnect. Friends nearby and study zones are visible immediately without extra navigation.

![Map Screen](Exported%20Figma/Map.png)

### Friends List and Social Actions
The Friends tab centralizes social actions (view nearby friends, add by UID, remove friends, and see pending session activity).

![Friends Screen](Exported%20Figma/Friends.png)
![Add Friend](Exported%20Figma/Add%20Friend.png)
![Delete Friend](Exported%20Figma/Delete%20Friend.png)

### Private Session Creation
Private session creation is broken into lightweight steps so users can complete scheduling quickly:
1. Select friends
2. Pick date/time constraints
3. Review candidate availability and confirm

![Select Friends for Session](Exported%20Figma/Session_%20Select%20Friends.png)
![Find Availability](Exported%20Figma/Find%20Availability.png)
![Session Details](Exported%20Figma/Session%20Details.png)

### Profile and Privacy Controls
Settings are placed in Profile for predictable access. Ghost Mode is intentionally prominent because visibility control is a trust-critical feature.

![Profile Screen](Exported%20Figma/Profile.png)
![Settings Screen](Exported%20Figma/Settings.png)
![Ghost Mode Enabled](Exported%20Figma/Settings%20-%20ghost%20mode%20on.png)

### AR Entry and Navigation
AR mode appears contextually (only when nearby enough) to reduce accidental use and avoid cluttering the main map UI.

![AR Navigation Popup](Exported%20Figma/AR%20Navigation%20Popup.png)
![AR Friend Selection](Exported%20Figma/AR%20Navigation_%20Select%20Friends.png)
![AR Camera View](Exported%20Figma/AR%20Camera.png)

## 3) Design Decisions and Justification

### Decision A: Map as the default home
Why:
- Fastest path to "who is studying near me"
- Reduces cognitive load by putting primary context first

Evidence from mockup testing:
- Test users navigated to friend-location context without needing onboarding prompts.

### Decision B: Keep actions grouped by mental model (Map, Friends, Profile)
Why:
- Separates real-time context (Map) from relationship management (Friends) and account controls (Profile)
- Makes navigation learnable with minimal taps

Evidence from mockup testing:
- Participants consistently found add/delete friend actions in the Friends tab and privacy toggles in Settings.

### Decision C: Multi-step session creation instead of one dense form
Why:
- Breaks a complex scheduling task into smaller, understandable steps
- Improves completion confidence for invite creation

Evidence from mockup testing:
- Users were able to follow the invite flow in sequence (select friends -> choose constraints -> review).

### Decision D: Contextual AR trigger
Why:
- AR is powerful but situational, so it is shown only when relevant
- Prevents UI noise and preserves focus on map tasks

Evidence from mockup testing:
- Users recognized the AR popup as an action cue when in proximity and could transition into navigation mode.

### Decision E: High-visibility privacy toggle (Ghost Mode)
Why:
- Social-location apps require explicit, easy-to-find privacy control
- Increases user trust and perceived safety

Evidence from mockup testing:
- Users were able to find and toggle Ghost Mode in Settings without additional guidance.

## 4) Mockup Usability Test Results

### Test setup used
- Scripted task-based usability testing (pilot run)
- Success benchmark: each tested task should be completed in <= 20 seconds and <= 4 clicks
- Primary evaluated flows in mockup:
	- Add friend
	- Broadcast/create study intent via session flow
	- Accept session invite
	- Toggle Ghost Mode
	- Enter AR mode when near a friend

### What we observed (pilot run)
- Core navigation was intuitive: participants understood tab destinations quickly.
- Friend management actions were discoverable in the Friends view.
- Session creation sequence was understandable with step-by-step progression.
- Ghost Mode was easy to locate and toggle in Settings.
- AR entry was understandable once the proximity popup appeared.

### Known scope limitations during mockup testing
- "Find if friends are in study zones" and "Create a new Study Zone" were listed in research questions but were not represented in this mockup set, so those tasks were not fully evaluated in the pilot.

## 5) Iterations Applied After Testing

Based on pilot feedback, we kept and reinforced:
- Clear tab-based separation of tasks
- Contextual AR entry instead of always-on AR controls
- Strong privacy affordances (Ghost Mode visibility)

Planned follow-up iterations for implementation/future tests:
- Add explicit study-zone discovery/create flow in UI
- Add clearer status indicators for pending/accepted session invites
- Collect larger-sample timing and click-count metrics for all target tasks

## 6) Artifacts and Links

- Figma Mockups: add your final share link here
- Usability Pilot Video: add your final recording link here
- Tools used: Google Slides, Figma

If you share the final Figma URL, pilot video URL, and any recorded timing/click counts, this page can be finalized with a quantitative results table.
