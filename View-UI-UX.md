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
<img src="Exported%20Figma/Map.png" alt="Map Screen" width="320" />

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

## 3) Design Decisions

- Map-first home screen: prioritizes immediate social-study awareness.
- Tab-based information architecture: separates map context, social actions, and account settings.
- Step-by-step session setup: reduces scheduling complexity.
- Contextual AR entry: only appears when relevant, reducing UI clutter.
- Visible Ghost Mode toggle: makes privacy control explicit and easy to access.

## 4) Usability Testing Note

Formal pilot video and quantitative usability results are not included in this final documentation update.
The current page reflects the final mockup flow and the team’s design rationale.

## 5) Artifacts

- Figma Prototype: https://www.figma.com/proto/R3Ktz8ZWc99JyA2NyiGh21/StudyConnect?node-id=0-1&t=pzHOVgk4fgBAZd90-1
- Tools used: Google Slides, Figma
