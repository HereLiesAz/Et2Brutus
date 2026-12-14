## Workflow outcomes and events

Before polling GitHub, read what the repo already records.

- **Where to look:** `.github/workflows/README.md` has a table with one outcome badge per workflow (Execution: Central or Local). Each badge URL on `workflows.hereliesaz.workers.dev` returns the latest outcome. Append `&view=run` for the run itself.
- **Logs:** per-run `outcome.json` and `logs.zip` live on the `workflow-outcomes` branch under `runs/<run-id>/<attempt>/`. Fetch the branch and read them before guessing why a run failed. Central hand-off runs are trackers, not execution.
- **Hooking in:** do not poll or sleep. Subscribe to the PR (`subscribe_pr_activity`). CI results, reviews and comments arrive as events. When nothing is left to do, end your turn. An event wakes you.
- **Bots:** summaries and "review unavailable" notices are information, not tasks. Act only on a finding you have verified.
- **Honesty:** if you could not run a check, say so. A pending check is not a passing one.

# Et2Brutus Agent Guide

This document provides guidance for AI agents working on the Et2Brutus project.

## Project Overview

Et2Brutus is an Android application that uses an Accessibility Service to automate tasks on the screen.

## Architecture

The project is an Android application built with Gradle. It has a single sub-project named `:app`.

The application is written in Kotlin and uses the following technologies:

-   **Jetpack Compose**: For building the user interface.
-   **Dagger Hilt**: For dependency injection.
-   **DataStore**: For persisting user settings and profiles.
-   **Kotlinx Serialization**: For serializing and deserializing data.
-   **AzNavRail**: The floating controller UI is built using the `AzNavRail` library (integrated locally in `com.hereliesaz.et2bruteforce.ui.aznavrail`).

## Development Conventions

### Building the Project

To build the project, you will need to create a `local.properties` file in the `app` directory with the following content:

```
sdk.dir=<path to your Android SDK>
```

### Running Tests

The project has unit tests in the `app` module. To run them, use the following command from the root of the project:

```bash
./gradlew :app:test
```

### Version Catalogs

The project uses a Gradle Version Catalog (`gradle/libs.versions.toml`) to manage dependencies. All dependencies should be added to this file.
