# Anex Authentication, Authorization and Isolation

**Status: Designed direction; exact implementation choices and policy matrix remain open.**

These are related but different controls:

- **Authentication:** Who or what are you?
- **Authorization:** What are you allowed to do?
- **Isolation:** What can you access if you are compromised?
- **Audit:** What happened, and can the record be trusted?
- **Secrets management:** How are credentials and keys protected?

## 1. Identity and authentication
- Remote agents should have individual machine identities.
- Use mutual TLS (mTLS) for remote agent-to-central communication when that communication crosses a network trust boundary.
- Certificates must be individually issued and revocable; do not share one agent private key across every machine.
- Local services can use dedicated Linux service accounts and Unix-domain sockets with filesystem permissions and peer-credential checks.
- API users require established authentication mechanisms.
- If Anex stores passwords, use a suitable password-hashing scheme such as Argon2id; never store plaintext passwords.
- Enterprise OIDC/SAML integration can be deferred until needed.

## 2. Authorization
Use application-level role-based access control initially, with deny-by-default behavior and resource-level checks where needed.

Possible roles to refine:
- Viewer
- Analyst
- Security Engineer
- Administrator
- Linux Collector (machine identity with narrowly scoped event-submission permission)

Authentication does not imply authorization. A valid agent identity should not automatically permit administrative actions or arbitrary database access.

## 3. Isolation
Use operating-system enforcement:
- Dedicated service accounts.
- File and directory permissions.
- systemd sandboxing.
- Linux capabilities instead of broad root privileges where possible.
- Unix-domain socket access controls.
- Process separation for higher-risk functions.
- Network restrictions.

Containers/namespaces and stronger isolation can be introduced when the deployment model requires them.

## 4. Audit
Record security-sensitive events such as:
- Authentication successes and failures.
- Permission and role changes.
- Agent registration and revocation.
- Rule and configuration changes.
- Sensitive data access.
- Administrative actions.

Protect audit records against unauthorized alteration or deletion. The exact append-only/tamper-evidence design remains to be specified.

## 5. Secrets and key management
Protect agent private keys, TLS certificates, database encryption keys, API tokens and signing keys. Define generation, storage, access, rotation, revocation and recovery. Protected key files may be acceptable for an isolated V1 lab; production may require stronger platform-backed or managed key storage.

## Initial direction
A practical V1 direction is mTLS for remote agents, Linux service accounts and Unix sockets locally, application RBAC, systemd isolation, protected secret files, and authenticated/authorized FastAPI endpoints. Do not build several independent identity frameworks.
