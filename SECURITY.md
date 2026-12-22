# Security

## Version scope

The maintained source baseline is the patch series and immutable pins in
[`upstream.env`](upstream.env): currently server 12.2.1, Calls source 1.12.8
(bundle 1000.12.8) and transcriber commit c09a9a3. Check that file at the release
tag you deploy for full commits and the matching server image digest. Older
builds and other upstream combinations are not covered by the current CI gate.
Monitor upstream advisories as well as this repository's releases; a passing
build is not a security audit or an end-to-end certification.

## Reporting

If private vulnerability reporting is enabled on the repository hosting the
build you use, open its **Security > Advisories > Report a vulnerability** form.
Do not put credentials, tokens, private keys, personal data or sensitive exploit
details in public issues. If that form is unavailable, request a private
reporting channel without disclosing the vulnerability publicly. This document
does not promise a response time or remediation deadline.

Include the release/source revision, image digest, affected component,
configuration with secrets removed, impact, reproduction steps and sanitized
logs. State whether you reproduced against the pinned source and whether a
workaround is known. Do not send production data when a minimal fixture works.

## Operator boundaries

- **Maintenance credentials:** use only the dedicated `maintenance` GitHub
  environment, restricted to the reviewed default branch. Do not duplicate model
  or publisher credentials into repository-wide secrets exposed to ordinary
  build jobs. See [maintenance setup](docs/maintenance.md#secrets-and-permissions).
- **OIDC migration:** test a backup restore and rollback, and verify a local
  administrator recovery account before changing SSO. `DiscoveryEndpoint` must
  identify the exact issuer (including a trailing slash) or its matching
  standard discovery URL. Discovery overrides manual endpoints, including
  legacy Google/Microsoft defaults; endpoint-only configurations are rejected.
- **OIDC identity:** an ID token with a string `sub` and valid `iss`, `aud`,
  `azp` where required, `exp` and `iat` is required. UserInfo must return exactly
  the same subject and boolean `email_verified: true`. Missing, null, false,
  string or numeric values are rejected, with no verified-email fallback from
  the ID token. Accounts are not linked by email automatically.
- **OIDC transport:** authentication relies on the server-side HTTPS code
  exchange, not cryptographic JWS/JWKS signature verification. Global
  `EnableInsecureOutgoingConnections` cannot disable TLS verification for this
  flow. Private identity providers need a trusted CA and narrowly scoped
  `AllowedUntrustedInternalConnections` entries, not an insecure-TLS workaround.
- **Plugin trust:** unsigned local prepackaged bundles are trusted with the
  server image at startup, for marketplace installs selecting that exact local
  bundle, and for transitional persistence. A present invalid signature is
  rejected; custom `SignaturePublicKeyFiles` remain supported. Remote uploads,
  marketplace downloads, URL installs and filestore/cluster reads keep their
  existing signature and authorization rules. Local trust does not follow an
  unsigned bundle copied into a remote install path.
- **Job service:** Docker socket access is effectively host-root access. Keep
  the offloader API private, especially when self-registration is enabled. Use
  a trusted registry namespace containing the allowed `calls-recorder` and
  `calls-transcriber` images with semantic version tags; do not enable
  `DEV_MODE` to bypass its allowlist.
- **Recording and transcription:** automatic recording is off by default and
  explicit recording/transcription opt-outs are honored. Participant notices
  remain visible. Remote transcription is opt-in and sends audio to the
  configured endpoint; review consent, data handling and provider behavior
  before enabling it. Local Whisper is the default.

## Automated maintenance

[vibeci-freehand](docs/maintenance.md) maintains this repository from an
external host. The agent runs in a container with no GitHub credentials, and
the model endpoint receives source code, patches and task context. Changes
reach `main` only through a PR that passes the required Build checks.
Upstream commits are screened for obvious malice before integration, but that
LLM review is best-effort. The host, its GitHub App key and the model provider
remain trusted.

If a credential is ever exposed, promptly revoke or rotate it, review access and
repository history, and restrict or remove affected logs/artifacts. Removing a
file or adding an ignore rule does not revoke a credential or erase copies.
Report suspected exposure privately without repeating the value. This guidance
does not assert that any previous leak has been observed.
