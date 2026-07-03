# Research: `rebus`'s public client-package contract — the cross-repo Go API `bateau` imports

**Status:** Complete — the shared shape `rebus`'s client package follows is
recorded; the exact method list is finalized in `rebus`'s own feature item.
**Date:** 2026-07-03
**Owner:** mona

## Problem Statement

`rebus` (the chat backend, `github.com/monamaret/rebus`) publishes a public
(not `internal/`) Go client package that `bateau` imports at compile time.
This is a cross-repo *compile-time* dependency: the Go toolchain forbids
importing an `internal/` package across module boundaries (Web Citations),
which is exactly why this must be a **public** package — and a public
package is an API contract that, once `bateau` imports it, is expensive to
change silently. This doc defines the **shape** of that package: the method
set convention, wire types, error contract, and versioning discipline.

This doc was originally written as part of skipper's platform-wide research
covering both `pocket` (a separate backend, `kingfish`'s stash view) and
`rebus`; the `pocket`/`kingfish` half has been pruned here since it is out of
scope for `bateau` — the shared *shape* both backends' packages follow is
preserved because `rebus`'s package (the one `bateau` actually imports)
follows the same convention.

- **Goal:** Define the common structure, error contract, sync-method shape,
  and versioning discipline `rebus`'s public client package follows — enough
  to specify `bateau` against a known surface.
- **In scope:** Package layout and import path; the `Client` surface shape;
  wire-type placement; the exported error contract; the incremental-sync
  method shape; auth injection; SemVer/compatibility rules.
- **Out of scope:** The exact, complete method list (belongs in `rebus`'s own
  feature item, since the operations are `rebus`'s to define); the RPC wire
  format/framing itself (an implementation detail below the client's Go
  surface).
- **Success criteria:** A confirmed client-package contract `bateau`'s
  implementation can be specified against.
- **Non-goals:** A shared client *library* `bateau` and `rebus` both depend
  on — `rebus` owns and publishes its own package; this doc standardizes its
  *shape*, not a shared dependency.

## Background & Context

- **Relevant prior work (from skipper's platform-wide research, preserved
  here for traceability since `bateau` is now its own repo):**
  - The stateless-client + RPC/HTTPS pattern (rook/sight); SSH-key-signed
    challenge auth, no long-lived credential leaves the client.
  - `rebus`'s "one shared, public Go package for wire types/RPC calls,
    imported by both the owner's TUI view and the guest's standalone
    client" — clients never touch Firestore directly (backend-RPC-mediated
    only).
  - `sight`'s `NoteService.SyncNotes(ctx, customerID, since time.Time)` — the
    concrete incremental-sync method shape this contract reuses.
- **Domain assumption:** `bateau` is (today) the only external consumer of
  `rebus`'s client package, owner-controlled — but they are separate
  repos/modules, so the package is a real cross-repo contract regardless of
  single ownership.
- **Stakeholders:** mona (owns both `rebus` and `bateau`).

## Libraries & Stack

Not a new-library evaluation — this standardizes a Go package *shape* using
the stdlib + the transport `rebus` already uses (RPC/HTTPS). The one
external fact that constrains the design is the Go toolchain's `internal/`
cross-module rule (Web Citations): a package imported by another repository
**must not** live under `internal/`, so this is an ordinary public package,
versioned by Go modules.

**Selected shape:** `rebus` publishes one public package (e.g.
`github.com/monamaret/rebus/client`) containing both the `Client` and the
wire types, versioned by `rebus`'s own SemVer tags.
**Rejected:** a separate shared `github.com/monamaret/<x>-clientkit` module —
premature shared dependency with no second backend that actually shares
operations with `rebus`.

## Architecture Patterns

- **Package layout — one public package, wire types co-located.**
  `github.com/monamaret/rebus/client` (name illustrative; `rebus`'s own
  feature item confirms it). The package exports the `Client`, its
  constructor, the request/response wire types, and the error sentinels.
  Not under `internal/` (cross-repo import would fail to compile — Web
  Citations).
- **`Client` surface — a concrete constructor + one method per backend op.**

  ```go
  package client

  type Client struct { /* unexported: http client, base URL, auth */ }

  func New(cfg Config) (*Client, error)   // cfg carries base URL + an Authenticator

  // one method per rebus RPC, e.g.:
  //   func (c *Client) History(ctx context.Context, in HistoryInput) (HistoryOutput, error)
  //   func (c *Client) Send(ctx, SendInput) (SendOutput, error)
  //   func (c *Client) Sync(ctx, since time.Time) (SyncOutput, error)
  ```

  Every method takes `context.Context` first and returns
  `(TypedOutput, error)`. The concrete method list is defined in `rebus`'s
  own feature item, not here — this doc fixes the *shape* (ctx-first, typed
  in/out, error last), not the roster.
- **Auth is injected, not baked in.** `Config` carries an `Authenticator`
  interface the caller supplies, so the package serves `bateau` (guest's SSH
  key, resolved SSH-agent-first per
  [001-guest-chat-client-scope-and-auth-ux.md](001-guest-chat-client-scope-and-auth-ux.md))
  without the package knowing which. The package signs challenges via the
  injected `Authenticator`, it never stores a key.
- **Incremental sync is a first-class method, `sight`-shaped.** A
  `Sync(ctx, since time.Time)` (or equivalent) returning everything modified
  at/after `since`, mirroring `sight`'s `SyncNotes(ctx, customerID, since)`.
  `bateau` drives its `updatedAt`-incremental refresh through this method —
  it is part of the public contract, not an internal detail, because
  `bateau` depends on it directly.
- **Error contract — exported sentinels, not string-matching.** The package
  exports typed sentinel errors (at minimum `ErrNotFound`, `ErrUnauthorized`,
  `ErrConflict`) that `bateau` matches with `errors.Is`, so it branches on
  outcome without parsing message strings. Transport/unknown errors wrap the
  underlying error (`fmt.Errorf("...: %w", err)`) so callers can still
  inspect them.
- **Versioning — Go module SemVer; additive by default.** `rebus` tags
  releases; `bateau` pins a version in `go.mod`. Backward-compatible changes
  (new methods, new optional fields on wire structs) are minor/patch; a
  breaking surface change is a new major version (new module path suffix
  per Go's rules), never a silent break — because `bateau` is a separate
  repo, a silent break would surface only at its next build.
- **Tradeoffs:** None specific to `bateau`'s half of this contract — the
  shape is enforced by this doc + review, not by a compiler.
- **Integration points:** `rebus`↔`bateau` only, in this repo's scope.
  (`rebus` also serves an owner-side embedded chat view in skipper's
  `kingfish` repo, following the same contract shape — out of scope here.)
- **Data model implications:** wire types are `rebus`'s *public* API types,
  deliberately distinct from its internal Firestore/GCS storage models —
  `bateau` never sees storage shapes.

## Existing Codebase Evaluation

No `rebus` or `bateau` code exists yet. `sight`'s wire-type-package +
`SyncNotes` boundary and `rook-reference`'s local-first client are the
reference shapes; neither is vendored or forked.

## Security & Compliance

- **No credential storage in the package.** Auth is via the injected
  `Authenticator` (SSH-key-signed challenge); the package holds no key and
  no long-lived token — session material is `bateau`'s own concern,
  in-memory only.
- **Least-surface public API.** Only the operations `bateau` actually needs
  are exported; nothing exposes `rebus`'s storage model or admin internals.
  `rebus`'s admin operations are gated at its own backend adapter layer and
  are **not** part of `bateau`'s consumable surface even though `bateau`
  imports the same package — the package can expose admin methods that
  `rebus` authorizes only for the owner's key, never the guest's.

## Performance, Reliability & Operations

- Thin client over `rebus`'s RPC/HTTPS — performance is `rebus`'s concern;
  the package adds only marshaling + auth-header attachment.
- The `Sync(since)` method's incremental contract (return only what changed)
  is what keeps `bateau`'s refresh cheap; a full-list fallback exists for
  first sync (empty `since`).

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| A breaking change to a public wire type silently breaks `bateau` at its next build | Medium | Medium | SemVer discipline: breaking = new major (module path suffix); `bateau` pins a version in `go.mod` | mona |
| `rebus` accidentally publishes client types under `internal/`, making `bateau`'s import fail to compile | Low | Medium | Explicit: the package is public (not `internal/`) — the whole point of the cross-repo boundary (Web Citations) | mona |

## Open Questions

- [ ] Final package **name/path** (`.../client` vs `.../<name>`) — `rebus`'s
  own feature item confirms it; convention only, not a blocker for `bateau`.
  — owner: mona

## Decision Log

- **2026-07-03** — **`rebus` publishes one public (not `internal/`) Go
  package containing its `Client`, wire types, and error sentinels,
  versioned by `rebus`'s own SemVer; no shared client module with any other
  backend.** — Rationale: the Go toolchain forbids cross-repo `internal/`
  imports (Web Citations), so the consumer-facing package must be public. —
  Decided by: mona.
- **2026-07-03** — **Standard surface: `New(cfg) (*Client, error)`; every op
  is `func(ctx, TypedInput) (TypedOutput, error)`, ctx-first; auth via an
  injected `Authenticator` in `cfg`; a `sight`-shaped `Sync(ctx, since)`
  incremental method is part of the public contract.** — Rationale: matches
  the rook/sight stateless-client pattern; injected auth lets the package
  serve `bateau` without embedding key handling. — Decided by: mona.
- **2026-07-03** — **Error contract is exported typed sentinels
  (`ErrNotFound`/`ErrUnauthorized`/`ErrConflict`, matched via `errors.Is`),
  with transport errors wrapped (`%w`); `bateau` never string-matches.** —
  Rationale: a stable, machine-checkable error surface is part of a public
  API contract across repos; string-matching would silently break on
  message changes. — Decided by: mona.
- **2026-07-03** — **Breaking changes to the public surface require a new
  major module version; additive changes are minor/patch.** — Rationale:
  `bateau` pins a version — SemVer is the only thing preventing a silent
  cross-repo break at its next build. — Decided by: mona.

## Internal References

- [001-guest-chat-client-scope-and-auth-ux.md](001-guest-chat-client-scope-and-auth-ux.md) — `bateau`'s SSH-agent-first auth, injected via the `Authenticator`
- `github.com/monamaret/rebus` (not yet created) — publishes the client package this doc specifies
- `github.com/monamaret/skipper` — the platform repo whose research (`R-002`, `R-006`, `R-011`, `R-013`, `R-018`, `R-023`) this doc was originally part of, before being pruned to `bateau`'s half of the contract

## Web Citations

| Title | URL | Accessed | Relevance |
| --- | --- | --- | --- |
| Go command — Internal Directories | https://pkg.go.dev/cmd/go#hdr-Internal_Directories | 2026-07-03 | The Go toolchain forbids importing an `internal/` package from outside its parent module — so a package imported across repos (as `bateau` imports `rebus`) must be public, which is what makes it a real, stability-bound API contract. |

## Appendix

None yet.
