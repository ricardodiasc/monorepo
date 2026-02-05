# Gemini Project Context: Java Monorepo

## Project Overview

This is a **Java Monorepo** managed by **Gradle**. It demonstrates a multi-project build structure designed for modularity and shared build logic.

### Module Structure

The project is divided into the following modules:

*   **`app`**: The main consumer application. It relies on the libraries to perform its logic.
    *   **Type:** Application
    *   **Entry Point:** `org.example.app.App`
*   **`utilities`**: A library module providing helper functions (string manipulation).
    *   **Type:** Library
    *   **Dependencies:** Depends on `list`.
*   **`list`**: A foundational library module, likely implementing data structures (e.g., `LinkedList`).
    *   **Type:** Library
*   **`buildSrc`**: Contains shared build logic and convention plugins written in Kotlin. This ensures consistent build configurations across all modules.

## Building and Running

The project uses the Gradle Wrapper (`./gradlew`) for all build operations.

### Key Commands

| Action | Command | Description |
| :--- | :--- | :--- |
| **Build Project** | `./gradlew build` | Compiles and tests all modules. |
| **Run App** | `./gradlew :app:run` | Executes the main application. |
| **Run Tests** | `./gradlew test` | Runs unit tests for all modules. |
| **Run Specific Test** | `./gradlew :list:test` | Runs tests only for the `list` module. |
| **Clean** | `./gradlew clean` | Removes build artifacts. |

## Development Conventions

### Technology Stack
*   **Language:** Java 21 (defined in toolchain conventions).
*   **Build System:** Gradle (Kotlin DSL).
*   **Testing:** JUnit 5 (Jupiter).

### Code Organization
*   **Source Code:** `src/main/java`
*   **Tests:** `src/test/java`
*   **Build Scripts:** `build.gradle.kts` files in each module root.

### Build Logic (`buildSrc`)
Common build configurations are abstracted into convention plugins located in `buildSrc/src/main/kotlin`:
*   `buildlogic.java-common-conventions`: Applied to all Java projects. Sets up Java toolchain (v21), repositories (Maven Central), and testing framework (JUnit 5).
*   `buildlogic.java-library-conventions`: Applied to library modules (`list`, `utilities`).
*   `buildlogic.java-application-conventions`: Applied to the application module (`app`).

### Dependencies
*   **Management:** Versions are managed centrally, with some constraints (e.g., `commons-text`) defined in common conventions.
*   **External Libs:** `org.apache.commons:commons-text`.
