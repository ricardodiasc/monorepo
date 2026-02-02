# Project Overview

This is a Java monorepo project structured to demonstrate a multi-module architecture. It supports dual build systems: **Gradle** (the original build system) and **Bazel** (recently added).

The project consists of three main modules:
*   **`app`**: The main application module containing the entry point. It depends on `utilities` and external libraries.
*   **`list`**: A library module implementing a `LinkedList`.
*   **`utilities`**: A utility library that provides string manipulation helpers. It depends on `list`.

## Key Technologies

*   **Language**: Java (Targeting Java 21)
*   **Build Systems**:
    *   Gradle (Wrapper available)
    *   Bazel (using Bzlmod)
*   **Libraries**:
    *   `org.apache.commons:commons-text`: Used for text processing in the app.
*   **Testing**:
    *   JUnit 5 (Jupiter): Used for unit testing across all modules.

## Architecture & Modules

### `app`
*   **Path**: `app/`
*   **Type**: Application / Binary
*   **Entry Point**: `org.example.app.App`
*   **Dependencies**: `//utilities`, `org.apache.commons:commons-text`

### `list`
*   **Path**: `list/`
*   **Type**: Library
*   **Description**: Provides data structure implementations (LinkedList).

### `utilities`
*   **Path**: `utilities/`
*   **Type**: Library
*   **Description**: String manipulation utilities (`JoinUtils`, `SplitUtils`, `StringUtils`).
*   **Dependencies**: `//list`

# Building and Running

You can work with this project using either Gradle or Bazel.

## Using Bazel

**Prerequisites**: Bazel 9.x+ (Project uses Bzlmod).

*   **Build everything**:
    ```bash
    bazel build //...
    ```

*   **Run tests**:
    ```bash
    bazel test //...
    ```

*   **Run the application**:
    ```bash
    bazel run //app:app
    ```
    Output should be: `Hello World!`

*   **Bazel Configuration**:
    *   `MODULE.bazel`: Defines external dependencies and toolchains.
    *   `.bazelrc`: Enforces Java 21 toolchain and runtime to ensure compatibility.
    *   `BUILD` files: Located in `app/`, `list/`, and `utilities/` defining the targets.

## Using Gradle

*   **Build project**:
    ```bash
    ./gradlew build
    ```

*   **Run application**:
    ```bash
    ./gradlew :app:run
    ```

# Development Conventions

*   **Directory Structure**: Follows the standard Maven/Gradle directory layout:
    *   Sources: `src/main/java`
    *   Tests: `src/test/java`
    *   Resources: `src/main/resources`
*   **Testing**:
    *   All tests are written using JUnit 5.
    *   Bazel uses `contrib_rules_jvm`'s `java_junit5_test` macro for running tests.
*   **Dependency Management**:
    *   **Gradle**: Managed via `gradle/libs.versions.toml` (Version Catalog).
    *   **Bazel**: Managed via `MODULE.bazel` using `rules_jvm_external`.
