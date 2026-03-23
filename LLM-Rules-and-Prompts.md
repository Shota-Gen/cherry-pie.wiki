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
- **Link to rule file:** [ios-app/studyconnect/RULES.md](../ios-app/studyconnect/RULES.md) (or similar relative path depending on wiki setup)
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
- **Date:** February - March 2026
	**Task:** Scaffolding the FastAPI backend and database schemas.
	**Prompt:** "Create a Supabase migration file to seed production study spots around campus."
	**Output Summary:** Generated a SQL script with spatial data (PostGIS) for the various library hubs in `20260322233934_seed_production_study_spots.sql`.

- **Date:** March 2026
	**Task:** Translating UI mockups into SwiftUI views.
	**Prompt:** "Create an ARCameraView in SwiftUI following our project rules (no ZStack without justification, use modern @Observable)."
	**Output Summary:** Produced the initial `ARCameraView.swift` and `ARNavigationView.swift` enforcing the rules from `RULES.md`.

- **Date:** March 2026
	**Task:** Setting up Supabase Authentication in iOS.
	**Prompt:** "Implement a SupabaseManager in Swift using async/await to handle user session management and Apple/Google sign-in."
	**Output Summary:** Generated `SupabaseManager.swift` using modern Swift concurrency features.