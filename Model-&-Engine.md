# Model and Engine

## Story Map
- Insert Story Map image or link here.

## Engine Architecture Overview
Our StudyConnect engine architecture is a unified server-client infrastructure that synchronizes high-frequency hardware data with social and scheduling logic. The iOS Front End utilizes CoreLocation and NearbyInteraction to manage geofencing and precise peer-to-peer UWB tracking, which is then smoothed via a Sensor Fusion loop and visualized through an ARKit-powered "X-ray" navigation system. This hardware layer ties into a Unified Server Infrastructure where an API Gateway manages identity via Google OAuth JWTs, a PostgreSQL database persists social handshakes and study zones, and a Real-time UDP Relay facilitates low-latency GPS streaming. Coordination is further enhanced by an LLM Tool Call Handler, which automates complex Google Calendar scheduling by aggregating participant "FreeBusy" data into optimal session intervals.

## Component List
- Component: 
	Responsibility: 
	Key Inputs/Outputs: 

## Data and Control Flow
- Block diagram (image or embedded diagram)
- Description of data flow between components

## Implementation Notes Per Block
- Block: 
	Planned implementation approach: 

## If No Custom Engine
- Describe platform or third‑party SDKs and how they are used.

## TODO (Assignment Requirements)
- Add Story Map copy.
- Add engine architecture diagram and explanations.
- Describe each block’s functionality and implementation plan.