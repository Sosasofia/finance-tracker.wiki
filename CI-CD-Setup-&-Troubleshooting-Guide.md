# CI/CD Setup & Troubleshooting Guide

This document outlines the CI/CD setup for this repository and the key troubleshooting steps taken to resolve build failures.

## 1. .NET / C# Backend (`dotnet-ci.yml`)

This workflow validates the .NET backend. It runs on pushes and pull requests to `main` and `dev`.

- **File:** `.github/workflows/dotnet-ci.yml`
- **Purpose:** Builds, formats, and tests the .NET 8 solution.

### Problem 1 (Root Cause): .NET SDK Version Conflict

- **Symptom:** The CI build failed the `dotnet format` check, but the command passed locally with "0 files formatted." We also saw strange CI logs where `setup-dotnet` would install .NET 8, but the `dotnet format` step would run using .NET 9.
- **Diagnosis:**
    1. The GitHub CI runner (`ubuntu-latest`) has multiple .NET SDKs pre-installed (including .NET 8 and .NET 9).
    2. By default, the `dotnet` command on the runner was defaulting to the newest SDK available (**.NET 9**).
    3. Our `setup-dotnet` step (using `dotnet-version: 8.0.x`) was correctly installing a .NET 8 SDK, but the subsequent `dotnet format` step was *ignoring* it and using the .NET 9 default.
    4. Our local machines also had both .NET 8 and .NET 9, and were also defaulting to .NET 9, causing confusion.
    5. The formatting rules between the .NET 8 SDK (used in our project) and the .NET 9 SDK (used by the runner) are different, causing the CI check to fail.
- **Solution (The Definitive Fix):**
    1. **`global.json` File:** A `global.json` file was added to the repository root. This file is a strict command that *forces* all .NET environments (both local and in the CI) to use the .NET 8 SDK for this project, ignoring any .NET 9 installation.
    2. **Updated `dotnet-ci.yml`:** The `setup-dotnet` step was changed from `dotnet-version: 8.0.x` to `global-json-file: global.json`. This tells the CI to read our `global.json` file and install the .NET 8 SDK that it specifies.

This two-part fix ensures that both the local and CI environments use the **exact same .NET 8 SDK**, resolving the conflict permanently.

### Problem 2: Line Ending (EOL) Conflict

- **Symptom:** The `dotnet format` check in the CI pipeline failed with thousands of errors: `error ENDOFLINE: Fix end of line marker. Replace...`
- **Diagnosis:** The project's `.editorconfig` file was configured to enforce Windows-style line endings (`CRLF`). However, when Git checked out the files on the Linux-based CI runner, it used Linux-style endings (`LF`). The formatter saw this mismatch and failed.
- **Solution:**
    1. **`.gitattributes` File:** A `.gitattributes` file was added to the repository root.
    2. **Configuration:** The file was configured with `text=auto eol=crlf`. This tells Git to *always* check out text files using the Windows-style `CRLF` endings, even on a Linux machine.
    3. **Local Fix:** We ran `dotnet format` locally to apply the `CRLF` endings to all files, then committed these changes.

Now, the files in the repository, the files on the CI runner, and the `.editorconfig` rules all agree on `CRLF`, so the format check passes.

## 2. Angular / TypeScript Frontend (`angular-ci.yml`)

This workflow validates the Angular frontend. It runs on pushes and pull requests to `main` and `dev`.

- **File:** `.github/workflows/angular-ci.yml`
- **Purpose:** Installs dependencies, lints, tests, and builds the Angular application.

### Problem 1: Angular Project Path

- **Symptom:** `npm` commands failed with "file not found" errors.
- **Diagnosis:** The Angular project is not in the repository root; it is in a subfolder (`financetracker.client`). The CI workflow was trying to run `npm` commands in the root.
- **Solution:**
    1. **`working-directory`:** Added `working-directory: ./financetracker.client` to all `npm` steps in the `angular-ci.yml` file.
    2. **`cache-dependency-path`:** Updated the `setup-node` step to point to the correct `package-lock.json` path for caching: `cache-dependency-path: financetracker.client/package-lock.json`.

### Problem 2: Headless Browser Testing

- **Symptom:** The `npm run test` step failed with `ERROR [launcher]: Cannot start Chrome` and `Missing X server or $DISPLAY`.
- **Diagnosis:** The CI runner is a "headless" server with no screen. The default Angular test command (`ng test`) tries to open a full, visual Chrome browser, which crashes without a display.
- **Solution:**
    1. **Updated `angular-ci.yml`:** Modified the test command to run Chrome in "headless" mode.
    2. **Command:** `npm run test -- --watch=false --browsers=ChromeHeadless`

## 3. Deployment Cleanup (`cleanup-deployments.yml`)

This workflow helps keep the GitHub "Environments" tab clean.

- **File:** `.github/workflows/cleanup-deployments.yml`
- **Purpose:** Automatically deletes old deployment records from GitHub.
- **Triggers:**
    1. **On Merge:** When a Pull Request is merged into `main`.
    2. **On Schedule:** Runs automatically every night (3:00 AM UTC).
    3. **Manually:** Can be triggered manually from the "Actions" tab (`workflow_dispatch`).
- **Action:** For the `production` and `development` environments, it keeps the 2 most recent deployment records and deletes all older ones.