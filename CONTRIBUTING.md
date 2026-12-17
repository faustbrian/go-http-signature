# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run standalone Go tests in the affected module.
3. Identify dependants among this repository's modules (`.`, `benchmarks/comparison`, `differential/shared-corpus`).
4. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected [stable decision entries](docs/specification-decisions.md), and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Mutation testing is optional and local, not a required PR status.

Do not add machine-specific paths, bypass flags, or aggregate quality metrics
that hide a failing package.

## Verification

Use Go 1.27.2 for development and CI; module minima remain Go 1.27.0. Root
tests need no sibling checkout or ecosystem ledger:

```bash
GOWORK=off go test ./...
```

Ordinary tests run deterministic fuzz seeds and saved corpus regressions, not
active exploration. The owned comparison and shared-corpus modules remain
separate non-releasable public-dependency harnesses. No module declares services
or test/build tags. External corpus qualification still requires its pinned
inputs; an ordinary test pass does not prove fetched source identity.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race` (the
root module; the harness modules run without `-race`), the glippy lint
configured in `.glippy.toml`, govulncheck and gosec, for every module. Tool
versions are pinned in `tools/go.mod`, so the Go toolchain is the only
prerequisite. Run one step with `scripts/check.sh test` (or `vet`, `lint`,
`vuln`, `gosec`). `API_BASE=<commit> scripts/check.sh api` fails on
incompatible API changes in the root module since that commit; CI runs it
against the pull request's base.

CI also runs the supplemental checks (replay race count 100, deterministic
sign/expiry count 1000, fault refusals and verifier lifecycle race count 20),
`scripts/check-clean-consumer.sh`, `scripts/check-docs.sh`, the conformance
check (`scripts/check-conformance.sh` and the RFC tests), the
interoperability check (`scripts/check-interoperability.sh`, which fetches the
pinned peer revisions) and a 10000-execution fuzz smoke for each fuzz target.
Signature/base/digest/parser, body/transport, cryptographic, replay, resolver
and redaction changes retain their affected refusal and conformance
assertions. Public API changes retain compatibility and directly affected
public consumers.

CI does not fetch the authoritative sources. Run
`scripts/check-spec-sources.sh` when reviewing a source or lock change: it
downloads the RFC texts, errata records, IANA registries and corpora named in
`spec/sources.lock.json` and fails when any SHA-256 digest or recorded
inventory differs. A difference needs a reviewed lock refresh before behavior
changes.

Select one target for longer active exploration:

```bash
GOMAXPROCS=2 GOWORK=off go test -run '^$' -fuzz '^FuzzParseSignatureInputs$' -fuzztime=2s -parallel=1 -timeout=2m .
```

Report unavailable, skipped and failed boundaries honestly.

glippy accepts the existing findings recorded in each module's
`.glippy-baseline.json`; new findings fail. Fix a finding, or suppress it
inline with `//glippy:ignore <rule> <reason>`. Regenerate a module's baseline
after fixing findings from its directory with:

```bash
GOWORK=off go tool -modfile="$(git rev-parse --show-toplevel)/tools/go.mod" glippy lint --config="$(git rev-parse --show-toplevel)/.glippy.toml" --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
