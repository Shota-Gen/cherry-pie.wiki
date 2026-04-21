# Team Roster

## Members (Full Names)
- Shota — Project Manager, UI/UX, DevOps, Backend
- Ayah — Frontend, AR
- Jawad — Frontend, AR
- Josh — Precise Location
- David — Google Sign-In, Profile Data Management
- Jeffrey — Precise Location
- Anant — Sessions: (Google Calendar Integration, LLM Smart Scheduler)

## Contribution Notes

### Shota
As the originator of the StudyConnect concept and the team's Product Manager, Shota provided the foundational vision and structured execution that drove the project to completion. He designed the entire UI/UX interface from scratch and charted all major implementation details and user flows. In his management capacity, he led weekly meetings, coordinated task delegation, maintained tight cross-functional momentum to meet every deadline, and kept the team adaptable, remaining flexible when technical constraints required the group to pivot. Shota also served as the lead DevOps engineer, managing local Docker environments, complex Supabase migrations, and live backend deployments. As a full-stack developer, he engineered the social graph for the "friends" feature and contributed key architecture to the "sessions" scheduling flow. Throughout development, Shota spearheaded end-to-end QA testing, demonstrating an unwavering commitment to the platform's stability and user experience.

### David
David’s primary contribution to StudyConnect was on architecting the app’s identity and data infrastructure. He worked on integrating Supabase as the backend as a service and developed the SupabaseManager singleton to centralize authentication  and session persistence. This connected to the Google Cloud Console for OAuth and a secure login flow with SHA-256 nonce verification. He also worked on the automated user provisioning system and the profile views and services to manage CRUD operations for student metadata. David also worked on regression testing and bug fixes for other teammate’s work as well, for example, modernizing legacy delegates in the Location Update to use the live updates API. Outside of the app, most of the video editing and a large part of video shooting was also done by David to showcase app functionality.

### Jeffrey
Jeffrey worked on testing and researching how to use iPhone Ultra-Wideband (UWB) sensor to calculate a target’s position for our precise location feature. A big part of what Jeffrey did was looking into how we can estimate position using only distance information when we don’t have direction, specifically trying out triangulation methods and seeing what works and what doesn’t. Jeffrey also helped integrate the precise location feature into our app and tested it to see how well it performed and where its limits were. On top of coding and testing, Jeffrey also helped with usability testing and also helped record and edit the Skeletal Product demo showcase.

### Jawad
Jawad established the foundation of StudyConnect's frontend, setting up the initial SwiftUI project structure, navigation scaffolding, and the stub views that the rest of the team built their features on top of. Working from Shota's Figma designs, he translated the UI/UX into SwiftUI, building out the screens and components so the app matched the intended look and feel as more features came online. On the AR side, while Ayah led the core implementation, Jawad partnered closely on testing the AR compass and precise location experiences across real-world conditions, contributing code where needed to refine the feature and surface issues early. Jawad also owned the team's documentation effort, authoring the project wiki, including the Getting Started guide, architecture write-ups, team roster, and other reference pages that capture how StudyConnect is built and how the team operates.
