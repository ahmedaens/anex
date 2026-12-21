# Anex Later Layers: Infrastructure, Cloud and AI Systems

**Status: Planned direction only; not part of the initial Linux milestone.**

## Infrastructure and virtualization
Potential coverage:
- Hypervisors and virtual machines.
- Containers and workloads.
- Host/container boundaries.
- Runtime and configuration changes.
- Image and artifact provenance.

Security focus:
- Least privilege and capability restriction.
- Trusted images and signed artifacts.
- Restricted mounts and host access.
- Workload identity and network boundaries.

## Cloud
Potential coverage:
- Cloud identities and permissions.
- Compute, storage and network configuration.
- Control-plane audit events.
- Managed services and cloud workloads.

Security focus:
- Least-privilege IAM.
- Short-lived credentials.
- Protected secrets.
- Storage/network policy validation.
- Audit and configuration-drift visibility.

## AI models
Potential coverage:
- Model-serving endpoints.
- Model artifacts and deployment pipeline.
- Access controls and model usage telemetry.

Security focus:
- Authenticate and authorize model endpoints.
- Protect artifacts and deployment credentials.
- Treat model outputs as untrusted.
- Monitor data leakage and abuse.

## Data / RAG
Potential coverage:
- Source documents and ingestion.
- Chunking, embeddings and indexes.
- Retrieval access and provenance.

Security focus:
- Enforce authorization at retrieval time.
- Preserve source provenance.
- Protect indexes and backups.
- Treat retrieved content as data, not instructions.
- Test tenant and user isolation.

## AI agents
Potential coverage:
- Agent identity and lifecycle.
- Tool access and permissions.
- Memory and retrieval.
- Execution traces and actions.

Security focus:
- Narrow tool allowlists.
- Isolated execution.
- Bounded resources and network access.
- Human approval for high-impact actions.
- Auditable tool calls.
- Test prompt injection and tool misuse.

These layers should be introduced only when the earlier foundations and a concrete product requirement justify them.
