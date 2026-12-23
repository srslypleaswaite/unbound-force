# Feature Specification: Artifact Envelope Contract — version provenance, schema consistency, and validated reads

**Feature Branch**: `speckit/039-artifact-envelope-contract`
**Created**: 2026-12-23
**Status**: Draft
**Issues**: [#556](https://github.com/unbound-force/unbound-force/issues/556),
[#557](https://github.com/unbound-force/unbound-force/issues/557),
[#561](https://github.com/unbound-force/unbound-force/issues/561)
**Contract**: `schemas/envelope/v1.0.0.schema.json`

## Background

Unbound Force heroes communicate through JSON artifact envelopes
(`internal/artifacts`). A cross-hero audit found the envelope layer
structurally sound but weaker than the contract it declares, in three
linked ways:

1. **#556 — Static producer version.** Every envelope is stamped with
   the hardcoded package constant `Version = "1.0.0"`
   (`internal/artifacts/artifacts.go`). The envelope `version` field
   names the *hero binary* that produced the artifact (schema:
   "Hero version (semver)"), so all envelopes from every hero claim
   to come from "1.0.0". Gaze already emits its real runtime version
   in its own metadata; the envelope layer does not.
   Constitution Principle I (Autonomous Collaboration) requires
   artifacts to carry **producer identity, version, timestamp,
   artifact type** — identity, timestamp, and type are dynamic; the
   version is theater.

2. **#557 — Schema requires `context`, writer omits it.** The envelope
   schema lists `context` as **required**, but the Go `Envelope`
   struct tags it `json:"context,omitempty"` and `WriteArtifact`
   calls `WriteArtifactWithContext(..., nil)`, so envelopes written
   via the primary API are schema-invalid against the project's own
   schema — they would fail `ValidateArtifact`. `context` is
   workflow-optional metadata by construction (it is populated only
   by workflow runtimes that have branch/commit/backlog context).

3. **#561 — Reads are not validated; paths are not checked.**
   `ReadEnvelope` unmarshals without validating against the schema
   even though validation infrastructure exists
   (`internal/schemas/validate.go`) and is exercised in CI. Invalid
   envelopes flow silently into cross-agent consumers
   (`internal/metrics/collect_divisor.go`, `collect_mutimind.go`,
   `collect_gaze.go`). Separately, `internal/gateway/gateway.go`
   builds a log-file path from `opts.ProjectDir` — a config/CLI
   input — with no path-traversal validation (`..`, symlink escapes,
   or outside-tree targets are all accepted).

The three issues are interdependent: **#561 cannot enable validation
until #557 is resolved** — enforcing the current schema would reject
every envelope written by the primary write path.

## Scope

### In scope

- Version provenance for the envelope `version` field (#556).
- Schema/writer contract reconciliation for `context` (#557), as the
  prerequisite for read-side validation (#561).
- Read-side schema validation in `ReadEnvelope` and its callers'
  behavior on invalid artifacts (#561).
- Path-traversal validation for `ProjectDir` in the gateway (#561).

### Out of scope

- **#560** (mutable tags in base images / CI workflows) — a
  release-pipeline pinning issue, not an envelope issue; tracked
  separately.
- Schema versioning/migration of already-written envelopes on disk;
  the optional-context decision keeps existing artifacts valid, so no
  migration is required.
- The artifact payload schemas per hero (`quality-report`,
  `feedback-triage`, …) — only the envelope contract changes here.

## Design decisions (recorded)

1. **`context` becomes optional in the schema** (not mandatory in the
   writer). Rationale: `context` is inherently workflow-optional;
   `WriteArtifact` is the primary API and legitimately has no
   context at call time. Requiring producers to synthesize context
   they do not have (empty branch/commit) would violate "no
   misleading provenance" worse than omitting it. This matches
   `omitempty` and keeps existing on-disk artifacts valid.
2. **`schema_version` stays `1.0.0`.** The envelope format itself is
   unchanged; the schema file is amended in place with the required-
   array relaxation. Relaxing a `required` array is a backward-
   compatible schema change (everything valid before remains valid).
3. **Validation becomes part of the read path** (`ReadEnvelope`),
   not an opt-in — the envelope is the inter-agent contract; an
   unvalidated envelope is an untrusted input (Constitution V).
4. **Writers stay permissive on payload type** (`interface{}`);
   validation is enforced at read.
5. **`FindArtifacts` keeps skipping unparseable/invalid artifacts,
   and additionally the count of skipped files MUST be observable**
   (return or log), so a directory full of corrupt envelopes cannot
   masquerade as an empty result set.

## User stories

### As a hero maintainer
I need the envelope `version` to name the binary that produced the
artifact, so I can tell which release of `uf`, `gaze`, or a hero
emitted it when auditing cross-hero artifacts.

### As an operator auditing artifact provenance
I need every envelope written by any hero to validate against the
declared envelope schema, so schema-checking tooling can reject bad
envelopes instead of silently accepting them.

### As a consumer of artifacts
I need `ReadEnvelope` to reject envelopes that do not validate, so
corrupt or hostile artifacts never propagate into cross-agent
processing.

### As a security reviewer
I need paths derived from configuration inputs (the gateway's
`ProjectDir`) to be validated for traversal, so a crafted config
cannot write files outside the intended project directory.

## Acceptance criteria

- **SC-001** Envelopes produced through `WriteArtifact` and
  `WriteArtifactWithContext` validate against
  `schemas/envelope/v1.0.0.schema.json` (CI-enforced roundtrip test,
  both call paths).
- **SC-002** The emitted `version` equals the producer binary's
  build-time version (`-ldflags -X …` injection wired in the
  `uf`/hero build path), or `dev` when unavailable; a test pins a
  non-default injected value through a real write.
- **SC-003** Envelopes without `context` remain valid (schema
  relaxation); envelopes with `context` validate with the same
  schema; CI pins both cases.
- **SC-004** `ReadEnvelope` returns a validation error for an
  envelope that fails schema validation; callers receive the error
  (no silent partial acceptance).
- **SC-005** `FindArtifacts` / `FindArtifactsByHero` continue to
  return only valid artifacts, and report/log the number of skipped
  invalid files (observable, not silently zero).
- **SC-006** `gateway.Start` (or equivalent) rejects a `ProjectDir`
  that escapes the intended tree (`..` components, symlink escapes,
  non-directory targets) before constructing any file path.
- **SC-007** Envelope validation is wired into the runtime read
  path such that no cross-agent consumer can consume an unvalidated
  envelope (call sites enumerated; compile-time or test-verified
  wiring where feasible).
- **SC-008** No regression for existing on-disk artifacts:
  artifacts written by the previous writer remain readable and
  valid under the relaxed schema.
- **SC-009** No changes to hero payload schemas or hero-specific
  writers; only the envelope contract and its read/write paths.

## Functional requirements

### Version provenance (#556)

- **FR-001** The envelope `version` field MUST carry the producing
  binary's build version, wired from the build-time version variable
  (ldflags injection or equivalent), not a package constant.
- **FR-002** When no build version is injected, the value MUST be a
  clearly marked non-release sentinel (`dev`), never a fake released
  version.
- **FR-003** The build path (Makefile/goreleaser/spec) MUST inject
  the real version into the module containing the envelope writer
  (or into a shared version package both import), covering the
  `uf` binary and any hero binaries that write envelopes.
- **FR-004** The schema MUST remain valid input for existing
  envelope-validation tooling; no `version` format change is
  required beyond "must be a valid semver string or the `dev`
  sentinel" (the latter permitted in practice; document it in the
  schema description).

### Schema consistency (#557)

- **FR-005** `schemas/envelope/v1.0.0.schema.json` MUST make
  `context` optional (remove from `required`), keeping `additionalProperties: false`
  and the existing `context` property shape unchanged.
- **FR-006** The writer MUST continue to emit `context` only when a
  non-nil `ArtifactContext` is provided (no empty-object emission),
  and the schema MUST accept both shapes.
- **FR-007** CI MUST pin the roundtrip: `WriteArtifact(...)` output
  validates; `WriteArtifactWithContext(..., ctx)` output validates;
  an envelope with no context validates (backward compatibility).
- **FR-008** `schema_version` stays `1.0.0`; the schema file change
  is a single-file, backward-compatible relaxation.

### Validated reads (#561)

- **FR-009** `ReadEnvelope` MUST validate the artifact against the
  envelope schema before unmarshaling the payload, returning a
  descriptive error on mismatch (wrap: `validate artifact %q: %w`).
- **FR-010** `FindArtifacts` and `FindArtifactsByHero` MUST skip
  artifacts that fail validation and MUST surface (log or return)
  the count of skipped invalid files, so a directory of corrupt
  envelopes is distinguishable from an empty one.
- **FR-011** Cross-agent consumers of envelopes (`internal/metrics/collect_divisor.go`,
  `internal/metrics/collect_mutimind.go`, `internal/metrics/collect_gaze.go`,
  any other `ReadEnvelope` callers) MUST receive the validation
  error and fail closed for the affected artifact rather than
  consuming it.
- **FR-012** Validation failures MUST NOT panic and MUST NOT write
  partial/repaired envelopes.

### Gateway path traversal (#561)

- **FR-013** The gateway MUST validate `opts.ProjectDir` (and any
  derived path components) before joining: reject `..` components,
  resolve symlinks, and require the result to exist and be a
  directory. Reuse the `metrics/security.go` `ValidateProjectPath`
  pattern or extract a shared helper; do not duplicate divergent
  implementations.
- **FR-014** The validation MUST run before any path is constructed
  for file writes (log file, and any same-pattern paths in the
  gateway), not after.

## Risks

- **Read-path strictness could break existing consumers** that today
  tolerate malformed envelopes. Mitigation: FR-011 requires
  fail-closed per artifact, not abort-per-run; consumers keep other
  artifacts.
- **`FindArtifacts` skip semantics could mask corruption** if the
  skipped-count signal is ignored. Mitigation: FR-010 makes it
  observable; callers decide.
- **Version wiring breadth** — heroes other than `uf` also write
  envelopes; injecting everywhere is out of proportion for this
  change. Mitigation: FR-003 requires the shared write path to
  receive it, with hero-specific wiring incremental; `dev` sentinel
  is safe for anything not yet wired.

## Clarifications

None required — the three issues fully specify the defects; the
design decisions above are recorded rationale, not open questions.
