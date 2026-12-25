# Android AI Agent

An exploratory repository for an AI-agent project spanning an Android client, a Python backend, and learning/research labs.

> **Current state:** The repository currently contains a top-level scaffold and short area-specific README files. This document describes the checked-in structure; it does not claim that an end-to-end agent, API, or Android application is already implemented.

## Repository layout

| Path | Purpose indicated by the project scaffold |
| --- | --- |
| `android/` | Android client work (Kotlin) |
| `backend/` | Backend work (FastAPI) |
| `labs/` | Earlier learning and experiment notes |

## Getting started

The repository does not yet document complete build or run commands for the Android app or backend. Start with the README in the relevant directory and inspect its source/build files as they are added.

### Android

See [android/README.md](android/README.md). The area is identified as a Kotlin Android app; SDK, Gradle tasks, application package, and implemented screens still need to be documented from the project source.

### Backend

See [backend/README.md](backend/README.md). The area is identified as a FastAPI backend; Python version, dependency manager, API routes, configuration, and run commands still need to be documented from implementation files.

### Labs

See [labs/README.md](labs/README.md) for the learning/experiment area.

## Development notes

When implementation is added, keep this README synchronized with:
- the agent's actual architecture and supported workflows;
- Android and backend setup instructions;
- environment variables and safe example configuration (never commit secrets);
- API contracts, tests, and validation commands;
- screenshots or short demonstrations of working features.

## Project status

This is an active scaffold/early-stage project rather than a documented release. Treat implementation details and capabilities as unverified until they are present in source code and tests.
