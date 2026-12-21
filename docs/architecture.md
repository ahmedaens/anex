# Anex — System Architecture

## 1. Overview

Anex is a modular security platform designed to provide visibility, security monitoring, detection, authorized security assessment and eventually controlled red-team operations.

Its architecture is designed to grow incrementally, beginning with Linux security and networking before expanding into infrastructure, cloud, applications and AI systems.

The initial implementation will use a modular monolith rather than premature microservices or distributed infrastructure.

## 2. Main Security Domains

Anex is intended to contain three distinct security domains:

### 2.1 Defensive Security
- System and asset discovery.
- Telemetry collection.
- Event processing and normalization.
- Security detection.
- Findings management.
- Monitoring and visibility.

### 2.2 Security Assessment
- Authorized target discovery.
- Vulnerability and configuration assessment.
- Scanner integrations.
- Evidence collection.
- Security evaluation.

### 2.3 Authorized Red Team Operations
- Explicit authorization and scope.
- Isolated adversarial simulations.
- Controlled execution.
- Evidence collection.
- Detection coverage evaluation.

These domains must remain architecturally separated. Red-team execution must not become part of the normal defensive collection pipeline.

## 3. Technology Layers

Anex will progressively support:

1. Linux / Operating Systems
2. Networking
3. Infrastructure and Virtualization
4. Cloud
5. Applications
6. Databases
7. AI Models
8. Data and RAG
9. AI Agents

Physical AI may be considered as a future extension.

Each layer will have its own collection adapters, relevant data sources, detection capabilities and security requirements while using shared platform interfaces where appropriate.

## 4. High-Level Architecture

### Defensive Security

System Sources → Collectors → Ingestion → Validation → Normalization → Enrichment → Detection → Findings → Storage → API

### Security Assessment

Authorized Scope → Assessment Orchestrator → Scanner Adapters → Execution → Evidence → Findings

### Red Team

Authorization and Scope → Isolated Execution → Controlled Simulation → Evidence → Detection Coverage Evaluation

## 5. Core Components

| Component | Responsibility |
|---|---|
| Collectors | Gather observations from monitored systems |
| Ingestion | Receive incoming observations |
| Validation | Verify incoming data |
| Normalization | Convert source-specific data into common formats |
| Enrichment | Add useful contextual information |
| Detection | Evaluate events against security rules |
| Findings | Represent actionable security observations |
| Storage | Persist events, results and findings |
| API | Expose authorized platform functionality |
| Assessment | Execute authorized security evaluations |
| Red Team | Execute isolated, authorized simulations |

## 6. Initial Technology Stack

- Python 3.11+
- Pydantic v2
- FastAPI
- SQLite
- YAML configuration
- pytest
- Linux systemd

The initial architecture will avoid unnecessary distributed systems, message brokers, microservices and machine-learning detection.

## 7. Initial Deployment Architecture

During development:

- The developer's laptop hosts the Anex central service.
- An Ubuntu Server virtual machine acts as the monitored target.
- The collector gathers Linux telemetry.
- The central service processes and stores observations.
- The API exposes events, findings and health information.

This is a development environment, not a production availability architecture.

Later, Anex will support multiple remote agents communicating securely with a central server.

## 8. Security Architecture

Anex must protect itself while providing security capabilities.

Its self-security architecture includes:

- Authentication.
- Authorization.
- Least privilege.
- Process and service isolation.
- Secure communication.
- Cryptographic protection.
- Secrets and key management.
- Audit logging.
- Secure software updates.
- Testing and security validation.

The central service must not have unrestricted root access to monitored systems. A compromised collector must not automatically compromise central services, databases, credentials or administrative functions.

## 9. Development Philosophy

Anex will be developed incrementally:

1. Build a functional component.
2. Understand its implementation and dependencies.
3. Identify its attack surface.
4. Apply the relevant security controls.
5. Test functionality and security boundaries.
6. Document behavior and limitations.
7. Integrate it into the wider platform.

The objective is to build a working, defensible system without introducing unnecessary complexity.

## 10. Initial Development Milestone

The first milestone is a Linux defensive monitoring loop:

- Process inventory and parent-child relationships.
- Listening ports and owning processes.
- Failed authentication events.
- Common normalized event representation.
- At least five deterministic detection rules.
- SQLite persistence.
- FastAPI health, events and findings endpoints.
- systemd-managed service.
- Collector health reporting.

After completing and securing the Linux foundation, networking becomes the next major layer.

## 11. Architecture Documentation

Detailed architecture documents:

- `architecture/overview.md`
- `architecture/data-flow.md`
- `architecture/detection-pipeline.md`
- `architecture/storage-architecture.md`

Security documentation:

- `security/universal-security-baseline.md`
- `security/authentication-authorization-isolation.md`
- `security/cryptography.md`
- `security/layer-specific-security.md`

Layer documentation:

- `layers/linux.md`
- `layers/networking.md`
- `layers/infrastructure-cloud-ai.md`

Development documentation:

- `development/development-workflow.md`
- `development/testing-strategy.md`
- `development/roadmap.md`

## 12. Current Architecture Status

This document describes the intended architecture and agreed direction.

It does not imply that all components have been implemented, tested or secured. Implementation status, test evidence, unresolved design questions and known limitations must be documented separately.
