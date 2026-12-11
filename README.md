# Sparklight Estate — Mobile Application Showcase

A mobile estate visitor-access and resident services prototype built with React Native and Expo.

## Application demonstration

[![Watch the application walkthrough](https://img.youtube.com/vi/VlQIVqcNQFY/0.jpg)](https://youtube.com/shorts/VlQIVqcNQFY)

[Watch the screen recording on YouTube](https://youtube.com/shorts/VlQIVqcNQFY)

## Features

- Resident registration and separate security sign-in
- Visitor pass creation, cancellation and time-limited single-use verification
- Gate verification and visitor admission workflows
- Resident profile and simulated maintenance payments

## Technology stack

| Layer | Technologies |
|---|---|
| Mobile | React Native, Expo, TypeScript, Expo Router |
| API | Python, FastAPI, REST/JSON |
| Database | PostgreSQL, Alembic |
| Quality tooling | ESLint, TypeScript checks, Pytest, Ruff |
| Hosting configuration | Render, Neon |

## High-level architecture

```mermaid
flowchart TD
    R[Resident interface] --> A[FastAPI REST backend]
    S[Security interface] --> A
    A --> D[(PostgreSQL)]
```

## Engineering focus

The application separates resident and gate-security workflows, uses a shared API for data persistence, and distinguishes checking a visitor pass from consuming it during admission. The mobile app uses reusable components and secure session storage.

## Project status

This is a prototype, not a production estate access-control system. Payment flows are simulated. The source code is maintained in a private repository; this showcase contains product documentation and a demonstration only.

Developed by [Ayodeji Ajayi](https://github.com/bilegyr06).
