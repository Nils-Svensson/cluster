Vendored from upstream's own release asset, not installed via Helm — see
https://github.com/kubernetes-sigs/agent-sandbox/releases/tag/v1.0.4
("Standard Install ... Recommended for most users and GitOps engines").
The chart in `helm/` isn't published as a packaged/OCI artifact yet
(tracked upstream), so this is the path upstream itself recommends for
ArgoCD/Config Sync/kustomize.

`resources/sandbox-with-extensions.yaml` is an exact copy of:
https://github.com/kubernetes-sigs/agent-sandbox/releases/download/v1.0.4/sandbox-with-extensions.yaml
(sha256: 8cbe7f4c252463667e2286993bd735cb33bb2e47d7f304b92aa2ca97f57052c0)

To upgrade: download the new release's `sandbox-with-extensions.yaml` over
this one, verify its digest against the GitHub release, update this
README's version/digest, commit. Don't let ArgoCD track upstream `main`
directly — this should stay a deliberate, reviewed version bump.

Must land on the cluster before `rbaccontroller` and
`alert-investigator-agent` (both depend on these CRDs) and before
`discord-alert-bridge` (depends on `alert-investigator-agent`'s
SandboxWarmPool).
