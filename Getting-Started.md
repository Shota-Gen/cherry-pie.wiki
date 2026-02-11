# Getting Started

## Overview
This page lists all direct third‑party tools, libraries, SDKs, and APIs StudyConnect will rely on. Build/run steps will be added once the stack is finalized.

## Prerequisites
- macOS (for iOS development)
- Xcode (iOS build + simulator)

## Front-End Dependencies (Direct)
- Apple CoreLocation
	Link: https://developer.apple.com/documentation/corelocation
	Purpose: location updates + geofencing for study spots

- Apple MapKit
	Link: https://developer.apple.com/documentation/mapkit
	Purpose: map rendering, annotations, study spot overlays

- Apple Nearby Interaction
	Link: https://developer.apple.com/documentation/nearbyinteraction
	Purpose: UWB‑based precise location between devices

- Apple ARKit
	Link: https://developer.apple.com/documentation/arkit
	Purpose: AR navigation and scene reconstruction

- Google Sign‑In SDK
	Link: https://developers.google.com/identity/sign-in/ios
	Purpose: OAuth 2.0 authentication and ID token acquisition

## Back-End Dependencies (Direct)
- PostgreSQL
	Link: https://www.postgresql.org/
	Purpose: persistent storage for users, friendships, study spots, sessions

## External Services / APIs (Direct)
- Google OAuth 2.0 / OpenID Connect
	Link: https://developers.google.com/identity/protocols/oauth2
	Purpose: identity verification and token exchange

- Google Calendar API
	Link: https://developers.google.com/calendar/api
	Purpose: scheduling, FreeBusy queries, event creation

## Build and Run (Draft)
1. Install Xcode and open the iOS project.
2. Configure Google Sign‑In and Calendar API credentials.
3. Start the backend server and database (details TBD).
4. Run the iOS app on simulator or device.

## TODO (Assignment Requirements)
- Confirm final backend stack and hosting provider.
- Add exact build/run steps and environment setup.