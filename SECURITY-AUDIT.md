# Security Audit

- **Last audit:** 2026-12-09 (AI-assisted, Claude, iterative loop)
- **Audited commit:** 23cf277f35869439e52afc3f821cbfeb678aefb4
- **Result:** clean after 2 passes
- **Method:** see AUDIT-PROMPT.md template (checklist + fix-until-clean loop)

## Findings fixed
| # | Severity | Area | Summary | Fix commit |
|---|----------|------|---------|------------|
| 1 | Medium | Supply chain | Ruffle (WebAssembly player, runs untrusted SWF input in the page) loaded from unpkg with no integrity. Added SRI + crossorigin to the script tag. | 23cf277 |
| 2 | Low | CI | update-ruffle.yml now computes the SRI hash when it bumps the version, passes the npm version through an env var and validates it as semver before use in sed/shell (was interpolated via `${{ }}` into `run:`). | 23cf277 |
| 3 | Low | Hardening | nginx.conf (docker-compose deployment) gained X-Content-Type-Options, Referrer-Policy and X-Frame-Options. | 23cf277 |

## Accepted risks (do not re-raise)
- The weekly updater still auto-adopts the newest Ruffle release from npm onto main without review (owner design); SRI is computed at update time, so it protects against CDN tampering after the bump, not a malicious upstream release.
- No CSP: Ruffle needs wasm/worker/blob and arbitrary SWF network access; GitHub Pages cannot set headers. Ruffle runs with openUrlMode "deny".

## Owner action required
- None.

## History
| Date | Commit | Passes | Result |
|------|--------|--------|--------|
| 2026-12-09 | 23cf277 | 2 | clean after 2 passes |
