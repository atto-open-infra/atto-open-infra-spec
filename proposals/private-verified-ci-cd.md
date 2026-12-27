# Private, verified CI/CD (proposal)

GitHub remains source control and collaboration; Atto owns execution, evidence and independently authorized deployment. Support ephemeral GitHub Actions runners first, then external GitHub App checks, then native pipelines. Rust first, Atto AOT later; no interpreter requirement. Existing branch protections remain authoritative.

Trust boundaries: authenticate webhook signatures, deduplicate delivery IDs, bind jobs and checks to repository ID and immutable commit SHA, use narrowly scoped short-lived installation tokens. Run untrusted native builds in disposable VM/microVM workers with denied-by-default egress, no production credentials and no host socket. Keep private source, logs, caches and artifacts customer-controlled; send only approved check summaries to GitHub. Cache keys include trust domain, toolchain, inputs and policy; untrusted jobs cannot publish trusted cache entries. Separate build, verification and release identities. Release authorization binds artifact digest, revision, target, policy version and expiry; enforce replay protection and fencing at deployment. Durable state supports idempotent retries and cancellation, not exactly-once external effects. Never treat a green check as deployment authorization.

## Component architecture

Reuse atto-workflow-engine.rs, atto-scheduler.rs, atto-policy-engine.rs, atto-secrets-engine.rs, atto-cache-engine.rs, atto-object-store.rs, atto-eventlog.rs, atto-fencing.rs and atto-infra-reconciler.rs. Proposed new boundaries: atto-ci.rs, atto-ci-github.rs, atto-ci-runner.rs, atto-ci-provenance.rs and atto-ci-release-authority.rs; validate overlap before creating repos. Keep release authority separately administered.
