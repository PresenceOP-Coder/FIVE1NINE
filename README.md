# EXECUTION: AI-Powered Mission Operations Platform

EXECUTION is a project management and tracking platform built for hackathons and fast-moving teams. It transforms meeting discussions, transcripts, and audio recordings into actionable operations, tracking progress until completion.

Unlike traditional project-management platforms, EXECUTION uses an **Intelligence Operations / Mission Control** theme.

## 📡 The Product Narrative

To fit the theme, all project management terminology is translated into intelligence and mission-control terms:

| Standard Term | Mission Operations Term | Purpose |
|---|---|---|
| **Meeting** | Mission Briefing | The entry point where transcripts/audio are analyzed |
| **Task** | Operation | The actionable item assigned to a owner with a deadline |
| **Risk** | Threat | Potential blockers, delays, or issues that compromise success |
| **Project** | Mission | The overarching objective comprising multiple operations |
| **Dashboard** | Command Center | The central interface displaying active operations and threat levels |
| **Insights** | Command Analysis | AI-generated project status summaries and recommendations |

---

## ⚙️ Core Workflow

```
[Meeting Audio / Transcript / Notes]
                │
                ▼
      [Mission Intake (AI Analysis)]
                │
                ▼
     [Mission Briefing Generated]
    ┌───────────┼───────────┐
    ▼           ▼           ▼
[Operations] [Threats] [Owners/Deadlines]
    │           │
    └─────┬─────┘
          ▼
   [Command Center] <─── [Command Analysis (AI Insights)]
```

1. **Mission Intake**: Upload transcripts, audio, or meeting notes.
2. **AI Extraction**: The AI analyzes the input to extract Operations, Threats, Owners, and Deadlines.
3. **Briefing Creation**: A structured Mission Brief is created.
4. **Command Center Tracking**: Operations are tracked to completion, and Threats (blockers, delays) are monitored.
5. **Command Analysis**: AI monitors delays and risk factors, generating execution insights and mitigation recommendations.

---

## 🖥️ Main Screens

1. **Command Center**: Provides a high-level view of mission readiness, active operations, threat assessments, and a live team activity feed.
2. **Mission Intake**: The portal to upload transcripts, notes, or audio recordings to start AI analysis.
3. **Mission Briefings**: A repository of analyzed meetings, storing historical decisions, operations, and identified threats.
4. **Operations Center**: The operational board to track tasks, manage statuses, adjust deadlines, and verify ownership.
5. **Command Analysis**: An intelligence dashboard providing AI-generated recommendations, risk reports, and execution summaries.

---

## 📂 Repository Structure

The project is structured into two main subdirectories:

* **[frontend/](./frontend)**: The client application built using Flutter.
* **[backend/](./backend)**: The server application providing AI analysis and database storage.

---

## 🚀 Getting Started

### Prerequisites
* [Flutter SDK](https://docs.flutter.dev/get-started/install) (v3.9.2 or higher)
* [Dart SDK](https://dart.dev/get-started) (v3.9.2 or higher)
* Backend runtime (to be configured based on backend stack choice)

### Local Development Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd FIVE1NINE
   ```

2. **Configure Environment Variables**:
   Create a `.env` file at the root of the project with the following configuration:
   ```env
   PORT=5000
   DATABASE_URL=postgresql://postgres:password@localhost:5432/execution_db
   GEMINI_API_KEY=your_gemini_api_key_here
   JWT_SECRET=your_jwt_secret_key
   ```

3. **Initialize Frontend**:
   Navigate to the frontend directory, fetch dependencies, and start the app:
   ```bash
   cd frontend
   flutter pub get
   flutter run -d chrome
   ```

4. **Initialize Backend**:
   *(Instructions will be updated once the backend stack is initialized in the `backend/` directory).*
