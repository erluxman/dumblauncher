# DumbLauncher (Focus Launcher)

A minimalist, distraction-free native Android launcher built with **Kotlin** and **Jetpack Compose**. Designed to replace doom-scrolling with intentional app access, breathing/intervention pauses, focus timers, and local-first journaling.

## Highlights

- **Minimalist Home & App Drawer:** Intentional launcher surface (`MinimalHome`, `MinimalMenu`, `OneThing`) with low-friction daily focus cues.
- **Mindful Interventions & Focus Tools:** Breathing screens, boredom & intervention prompts, focus timers, sleep-window/caffeine/mortality/compound-curve cards, mood pings, and habit/discipline tiles.
- **Local-First Persistence:** Offline **Room** SQLite database (`AppDatabase`) with DAOs for journals, projects, and todos (`JournalDao`, `ProjectDao`, `TodoDao`), plus runtime **Feature Flags** (`FeatureFlagsRepository`).
- **Optional Cloud Backend:** Gracefully runs 100% offline; Firebase (`BackendProvider`) activates only when `google-services.json` is provided.
- **UI Test Coverage:** 25+ Jetpack Compose instrumented tests (`app/src/androidTest`) covering onboarding, interventions, timers, cards, and launcher navigation.

## Tech Stack

- **Language & UI:** Kotlin, Jetpack Compose, Material 3
- **Architecture:** KSP, Room (`AppDatabase`), Feature Flags, optional Firebase backend
- **Android SDK:** `minSdk 26`, `compileSdk 35`, `targetSdk 35`

## Build & Test

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
./gradlew connectedDebugAndroidTest
```
