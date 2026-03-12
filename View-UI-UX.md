# View UI/UX

This page summarizes the final StudyConnect interface and key UX decisions.

## 1) Final UI/UX Summary

StudyConnect is built to make two tasks fast:
1. See which friends are actively studying nearby.
2. Navigate to a friend with minimal friction.

The app structure is intentionally simple:
- Map: default home for live location and study context
- Friends: social management and session invites
- Session flow: availability-based private session creation
- Profile/Settings: profile edits and privacy controls (Ghost Mode)

Flow map:

<img src="FlowMap.png" alt="StudyConnect UI/UX Flow Map" width="520" />

## 2) Final Mockup Screens

### Map Home
<img src="Exported%20Figma/Map.png" alt="Map Screen" width="230" />

### Friends and Friend Actions
<table>
	<tr>
		<td><img src="Exported%20Figma/Friends.png" alt="Friends Screen" width="230" /></td>
		<td><img src="Exported%20Figma/Add%20Friend.png" alt="Add Friend" width="230" /></td>
		<td><img src="Exported%20Figma/Delete%20Friend.png" alt="Delete Friend" width="230" /></td>
	</tr>
</table>

### Session Creation Flow
<table>
	<tr>
		<td><img src="Exported%20Figma/Session_%20Select%20Friends.png" alt="Select Friends for Session" width="230" /></td>
		<td><img src="Exported%20Figma/Find%20Availability.png" alt="Find Availability" width="230" /></td>
		<td><img src="Exported%20Figma/Session%20Details.png" alt="Session Details" width="230" /></td>
	</tr>
</table>

### Profile and Privacy
<table>
	<tr>
		<td><img src="Exported%20Figma/Profile.png" alt="Profile Screen" width="230" /></td>
		<td><img src="Exported%20Figma/Settings.png" alt="Settings Screen" width="230" /></td>
		<td><img src="Exported%20Figma/Settings%20-%20ghost%20mode%20on.png" alt="Ghost Mode Enabled" width="230" /></td>
	</tr>
</table>

### AR Navigation
<table>
	<tr>
		<td><img src="Exported%20Figma/AR%20Navigation%20Popup.png" alt="AR Navigation Popup" width="230" /></td>
		<td><img src="Exported%20Figma/AR%20Navigation_%20Select%20Friends.png" alt="AR Friend Selection" width="230" /></td>
		<td><img src="Exported%20Figma/AR%20Camera.png" alt="AR Camera View" width="230" /></td>
	</tr>
</table>

## 3) Design Decisions and Justification

- Map-first home screen: chosen to reduce time-to-context for "where are my friends studying?".
	Support: high task success for fast social/location tasks (Add Friend 100%, AR Navigation 100%).
- Tab-based information architecture: map, friends, sessions, and settings are separated by intent.
	Support: users consistently completed navigation-driven tasks within the target interaction budget.
- Step-by-step session flow: complex scheduling was split into smaller steps (select friends, choose constraints, confirm).
	Support: users could complete session flows, but lower success rates exposed friction points for invitation and acceptance.
- Contextual AR trigger: AR entry appears only when proximity conditions are met.
	Support: AR task completion was strong (100%), suggesting clear discoverability when contextually shown.
- Visible privacy control (Ghost Mode): privacy toggle is surfaced in settings.
	Support: Ghost Mode task achieved 100% success.

## 4) Mockup Usability Test Results

### Test setup
- 7 mockup usability sessions
- Evaluation target for each task: <= 20 seconds and <= 4 clicks

### Quantitative results

| Task | Success Rate |
| --- | --- |
| Add a friend | 100% |
| Delete a friend | 100% |
| Invite to a study session | 57% |
| Accept a study session invite | 85% |
| Enable Ghost Mode | 100% |
| Find friend via AR navigation | 100% |

### Qualitative findings
- Most tasks were intuitive and completed successfully.
- The most difficult flow was inviting friends to a study session.
- Accepting session invites was the second main friction point.
- Participants suggested easier invite entry points (for example, starting from a friend row or clearer session action area).
- Participants requested a dedicated page for active/joined study sessions and a friend search capability.

## 5) Changes Made from Testing

- Removed the extra "connect to Google account" step inside the session area.
- Switched to Google login at app entry so users do not authenticate twice.
- This reduced session-flow friction and improved clarity of where study session actions begin.

## 6) Artifacts

- Figma Design: https://www.figma.com/design/R3Ktz8ZWc99JyA2NyiGh21/StudyConnect?node-id=0-1&t=y0OeNM751RjnK83V-1
- Figma Prototype: https://www.figma.com/proto/R3Ktz8ZWc99JyA2NyiGh21/StudyConnect?node-id=1-1404&p=f&t=LLNQBFSTiFDECEla-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A1404&show-proto-sidebar=1
- Tools used: Google Slides, Figma
