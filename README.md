# ANEX

**A modular security platform for infrastructure and AI systems.**

Anex is an ongoing security engineering project focused on collecting, processing, analyzing, and detecting security-relevant activity across technology environments.

The project is being developed incrementally, beginning with Linux security monitoring.

## Current Development Stage

**Linux Security Foundations**

The current priority is building the Linux security backend, one topic at a time.

Each security topic will have its own self-contained Python script responsible for its complete processing lifecycle:

1. Data collection
2. Raw data ingestion
3. Raw data storage
4. Data normalization
5. Data enrichment
6. Event creation and storage
7. Security detection
8. Finding generation and storage

This approach keeps topic-specific logic together and avoids introducing unnecessary abstractions before they are needed.

## Architecture

The initial architecture follows a topic-oriented structure.

```text
src/
└── anex/
    └── backend/
        └── linux/
            ├── boot.py
            ├── processes.py
            ├── memory.py
            ├── filesystem.py
            ├── authentication.py
            └── networking.py
```

Each script owns its respective security topic and its end-to-end processing pipeline.

Shared infrastructure may be introduced when genuine reuse or maintenance requirements justify it.

## Development Priorities

- Linux system visibility and telemetry collection.
- Reliable raw data ingestion and storage.
- Topic-specific normalization and enrichment.
- Structured security event generation.
- Deterministic security detection.
- Actionable security findings.
- Testing and validation.
- Secure implementation and least-privilege operation.

## Security Principles

Anex development follows these principles:

- Least privilege.
- Secure-by-design implementation.
- Input validation.
- Safe system interaction.
- Reliable data handling.
- Clear error handling.
- Evidence-based detection.
- Separation of authorized defensive and assessment activities.

## Future Direction

After establishing the Linux foundation, Anex is intended to expand into additional technology environments:

- Networking
- Infrastructure and virtualization
- Cloud infrastructure
- Applications
- AI systems

The broader vision includes three security domains:

- Defensive Security
- Security Assessment
- Authorized Red Team Operations

These are long-term objectives, not claims of currently implemented functionality.

## Development Philosophy

Anex follows an incremental engineering approach:

**Build → Understand → Test → Secure → Validate → Improve**

The architecture should evolve through actual implementation experience rather than premature abstraction.

The initial focus is on building reliable security functionality before developing dashboards, visualization, APIs, and other user-facing operational features.

## Status

Anex is currently in its early development and architectural stage.

The Linux security foundation is the first development milestone.


