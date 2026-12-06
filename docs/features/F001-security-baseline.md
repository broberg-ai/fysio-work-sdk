# F001 — Security gate baseline

## Why
The fleet security gate (cardmem F427, components' security-gate engine) runs in this repo on every push, every PR and nightly. Its newest run on main is RED. Owner, 20 Nov 2026: «Intet skal ud af huset der ikke er hermetisk lukket». Security is enforced centrally (D-db0927); the fixes are this repo's own.

Measured 6 Dec 2026 by cardmem (F427.3 baseline, cardmem_security_status): run https://github.com/broberg-ai/fysio-work-sdk/actions/runs/47630677630 — failed checks: workflows.

## Findings (from the run log, read with cardmem_ci_log)
```
### security / workflows
workflows       RED   blocking 6 · acknowledged 0
##[error][workflows] unpinned-uses .github/workflows/publish.yml:20 — unpinned action reference
##[error][workflows] unpinned-uses .github/workflows/publish.yml:21 — unpinned action reference
##[error][workflows] unpinned-uses .github/workflows/publish.yml:40 — unpinned action reference
##[error][workflows] unpinned-uses .github/workflows/publish.yml:41 — unpinned action reference
##[error][workflows] cache-poisoning .github/workflows/publish.yml:7 — runtime artifacts potentially vulnerable to a cache poisoning attack
##[error][workflows] cache-poisoning .github/workflows/publish.yml:7 — runtime artifacts potentially vulnerable to a cache poisoning attack
##[warning][workflows] 3 lower-severity zizmor finding(s) — reported, not blocking
##[error]Process completed with exit code 1.
```

## How to fix
- deps: lift the vulnerable package to a fixed version (the OSV id names it). A breaking major is its own decision — say so on this card.
- sast: fix the code Semgrep points at; a provable false positive is waived only in the gate's own config with the reason written there.
- workflows: zizmor — pin actions by SHA, narrow permissions, never interpolate untrusted input in run:.
- install / sbom: a frozen, committed lockfile that installs with scripts disabled.
Never a disabled check, never an exclusion of .github/ or a lockfile. An acknowledgement is .github/security-ack.json with id, reason (≥10 chars) and an expiry date.

## Re-measure
cardmem_security_status({ project: "fysio-work-sdk" }) — green on main is the only proof.
