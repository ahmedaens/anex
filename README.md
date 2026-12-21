# Anex Documentation Pack — Discussed Scope

**Status:** Consolidated discussion draft  
**Purpose:** Preserve the architecture and security decisions discussed so far. This is not a claim that the described system has been implemented or tested.

## Status vocabulary
- **Designed:** The intended architecture or decision has been discussed.
- **Planned:** Intended for a later milestone; details may still change.
- **Implemented:** Exists in the repository and has been verified.
- **Tested:** Evidence exists that the implementation passed defined tests.

Unless explicitly stated otherwise, content in this pack is **Designed** or **Planned**, not Implemented or Tested.

## Contents
- `architecture/overview.md` — product boundaries and high-level architecture.
- `architecture/data-flow.md` — defensive event-processing flow and separate assessment/red-team flows.
- `architecture/storage-architecture.md` — SQLite and persistence responsibilities.
- `security/universal-security-baseline.md` — baseline for Anex protecting itself.
- `security/authentication-authorization-isolation.md` — identity, permissions, isolation, audit and secrets.
- `security/cryptography.md` — cryptographic roles and deployment rules.
- `security/layer-specific-security.md` — security objectives and controls by layer.
- `development/testing-strategy.md` — tests, fixtures and controlled simulations.
- `development/development-workflow.md` — incremental build-and-secure workflow.
- `development/roadmap.md` — agreed near-term sequence and deferred scope.
- `layers/linux.md` — first implementation layer.
- `layers/networking.md` — next layer after Linux.
- `layers/infrastructure-cloud-ai.md` — later layer intentions and boundaries.

## Important boundary
Two different things must not be confused:
1. **Anex self-security:** controls that protect Anex, its services, data, credentials and infrastructure.
2. **Anex security capabilities:** features Anex provides to authorized customers, such as discovery, assessment and detection.

This pack primarily documents the first and the architecture that supports the second.

## Not finalized yet
The following topics were identified for further design before calling the architecture complete:
- Exact event, detection-result and finding schemas and versioning.
- Collector lifecycle, scheduling, buffering, retry and health behavior.
- Pipeline error handling, ordering, deduplication and rejected-event handling.
- Detection rule format, loading, versioning and tuning.
- Complete database schema, migrations, retention, backup and restore procedures.
- Asset inventory model and finding/incident lifecycle.
- Exact module interfaces and error contracts.
- Detailed operational security and deployment acceptance criteria.

Do not treat these unresolved details as settled merely because a related topic appears in this pack.
