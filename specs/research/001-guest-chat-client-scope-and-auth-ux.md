# Research: `bateau` — feature scope, auth mechanism, and session-state UX

**Status:** Complete — all three flagged follow-ups resolved directly from established Go SSH-tooling patterns and existing precedents; ready to guide `bateau`'s implementation.
**Date:** 2026-06-24
**Owner:** mona

## Problem Statement

This doc originated as a follow-up in skipper's platform-wide chat research
(`monamaret/skipper`, research doc `006-private-chat-application.md`), which
flagged three related, unresolved follow-ups about the invited outside-domain
participant's standalone client — since named **`bateau`**, living at
`github.com/monamaret/bateau` (this repo): (1) the UX when the SSH signing
key/agent isn't available at auth time, (2) whether SSH-key auth is still the
right fit specifically for this client, and (3) the client's full feature
scope (commands/screens/distribution). All three are about the same client,
so this doc resolves them together.

- **Goal:** A concrete design for `bateau` — its full command/screen
  surface, distribution story, and auth/session-state UX.
- **In scope:** `bateau`'s commands/screens, distribution mechanism,
  config storage, SSH-agent-vs-key-file auth fallback behavior, and a
  scoped re-check of whether SSH-key auth is still right for this
  specific client.
- **Out of scope:** `rebus`'s own backend implementation (a separate repo,
  `github.com/monamaret/rebus`) and the owner's own TUI client design
  (lives in skipper's `kingfish` repo) — neither is reconsidered here.
- **Success criteria:** All three flagged follow-ups resolved (directly,
  or via owner decision) and recorded in this doc's Decision Log.
- **Non-goals:** Designing the owner's invite-issuing flow — that lives in
  the owner's TUI-embedded view, a different repo; this doc is about
  `bateau`'s side of that exchange only.

## Background & Context

- **Relevant prior work (from skipper's platform-wide research, preserved
  here for traceability since `bateau` is now its own repo):**
  - Skipper's chat-app decision log named this client `bateau`
    (`github.com/monamaret/bateau`) and the backend `rebus`
    (`github.com/monamaret/rebus`), each its own repo; `bateau` imports
    `rebus`'s published client package as an external Go module
    dependency, not an `internal/` package. See
    [002-rebus-client-package-contract.md](002-rebus-client-package-contract.md)
    for that contract's shape.
  - Skipper's hybrid-TUI-layer research established the platform-wide
    identity baseline this doc's auth re-check is measured against:
    SSH-public-key-based provisioning, no IdP dependency, no long-lived
    credentials leave the client.
  - Skipper's CLI-command-mapping research confirmed `bateau` has no admin
    role; this doc's command surface must not include any admin operation.
  - `github.com/monamaret/biblio`'s own distribution decision — GitHub
    Releases via `goreleaser` as the primary install path, `go install` as
    the alternative for those with a Go toolchain — the direct precedent
    for this doc's distribution question.
  - `github.com/monamaret/rook-reference`'s config-path convention
    (`$XDG_CONFIG_HOME/rook/config.json`, with an env var override) — the
    direct precedent for this doc's config-storage question.
- **Domain assumption:** The realistic guest for a private, terminal-
  based, SSH-key-authenticated chat app is a technically-inclined person
  (most likely another developer) who either already has an SSH keypair
  or can generate one trivially — this is not a general-consumer-facing
  product. This assumption directly shapes the auth-mechanism re-check
  below.
- **Stakeholders:** mona (the admin/owner) and whichever specific person
  is invited as a guest participant.

## Libraries & Stack

| Candidate | Purpose | License | Maturity | Maintenance | Fit | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `golang.org/x/crypto/ssh/agent` | Sign the auth challenge via a running SSH agent, if available | BSD-3-Clause | Mature, official Go extended-stdlib | Actively maintained by the Go team | High | Standard library for talking to an agent over `SSH_AUTH_SOCK` — already implicitly assumed by the platform-wide "SSH private key signs an auth challenge" pattern; this doc just makes the *fallback* behavior explicit. |
| `golang.org/x/crypto/ssh` (`ParsePrivateKeyWithPassphrase`/`ParseRawPrivateKeyWithPassphrase`) | Sign the challenge directly from a key file when no agent is available, prompting for a passphrase if the key is encrypted | BSD-3-Clause | Mature | Actively maintained by the Go team | High | Confirmed via Go's own package docs (see Web Citations): built-in support for both PEM-encrypted and OpenSSH-native encrypted private keys — no third-party dependency needed for the fallback path. |
| `golang.org/x/term` | Securely read a passphrase from the terminal (no echo) | BSD-3-Clause | Mature, official Go extended-stdlib | Actively maintained by the Go team | High | The standard, already-idiomatic way to prompt for a hidden passphrase in a Go CLI — no new dependency class introduced. |

**Selected:** Try the SSH agent first (if `SSH_AUTH_SOCK` is set and the
configured key is loaded); fall back to reading the private key file
directly, prompting for a passphrase via `golang.org/x/term` if it's
encrypted. This is a confirmed, real pattern (see Web Citations: "if
ssh-agent auth socket is present... used as primary authentication
method with fallback to private keys") — not a novel design, just
applying an established Go CLI convention to `bateau`.
**Rejected (with reason):** None — no credible alternative library was
needed; this is a small amount of glue code over the standard
`x/crypto/ssh` ecosystem.
**Open questions:** none for this section — resolved directly from the
established Go SSH-tooling pattern, not an owner preference call.

## Architecture Patterns

### Auth/session-state UX (resolves follow-up 1)

- **Resolution order**: (1) if `SSH_AUTH_SOCK` is set, query the agent
  for the configured identity's public key and request a signature from
  it; (2) if no agent, or the agent doesn't have the key loaded, read the
  private key file directly (`--identity`/`BATEAU_IDENTITY`, defaulting
  to `~/.ssh/id_ed25519`, mirroring `bbb-le`'s own `--identity`/`-i` flag
  convention); (3) if the key file is encrypted, prompt for its
  passphrase via `golang.org/x/term` (no echo); (4) if no key is found at
  all, exit immediately with a clear, actionable error naming the path
  checked and the flag/env var to override it — never a generic "auth
  failed."
- This mirrors the exact fallback behavior already established as a
  real-world Go CLI pattern (see Web Citations) — not a new invention.

### Auth mechanism re-check (resolves follow-up 2)

- **SSH-key auth remains the right mechanism for `bateau` too — not a
  different one.** The original concern was that asking a non-technical
  guest to manage an SSH keypair is a real UX burden. But this platform's
  actual guest profile (per the domain assumption above) is a
  technically-inclined person for whom generating or already having an
  SSH key is a near-zero-friction step — and every alternative considered
  either reintroduces a second identity system (breaking the "one
  identity, no IdP" principle) or loses the durable, revocable identity
  an ongoing async conversation actually needs (a one-time link/ephemeral
  token has no story for "the guest comes back next week"). The genuine
  fix needed isn't a different mechanism, it's a **smoother bootstrap**: a
  documented one-liner (`ssh-keygen -t ed25519`) for a guest who doesn't
  already have a key, and a clear, copy-pasteable way to hand the
  resulting public key to the admin out-of-band (email, Signal, etc. —
  the invite *exchange* itself is explicitly outside any platform
  identity, by design).

### `bateau`'s full feature scope (resolves follow-up 3)

- **Distribution**: GitHub Releases via `goreleaser` from
  `github.com/monamaret/bateau` as the primary install path (prebuilt
  binaries), `go install github.com/monamaret/bateau` as the alternative
  for guests with a Go toolchain — directly reusing biblio's own
  already-established distribution precedent rather than inventing a new
  one.
- **Commands** (Cobra, mirroring bbb-le's CLI conventions —
  `<noun> <verb>` pattern, `--host`/`--identity` global flags, `--json`
  on list/history commands):
  - *(no subcommand)* — opens the interactive Bubble Tea TUI, the single
    conversation view (send/read/hide only — no admin operations).
  - `bateau history [--limit N] [--since TIMESTAMP] [--json]` —
    non-interactive, scriptable message history (mirrors bbb-le's
    `dm history` shape).
  - `bateau send <message>` — non-interactive send, for scripting.
- **Config storage**: `$XDG_CONFIG_HOME/bateau/config.json` (or platform
  default `~/.config/bateau/...` fallback), with a `BATEAU_CONFIG` env
  var override — directly reusing rook-cli's own XDG config-path
  convention.
- **First-run flow**: on first launch with no config present, prompt for
  the identity path (or accept the `~/.ssh/id_ed25519` default), validate
  it can sign the auth challenge against `rebus` (failing clearly per the
  auth/session-state UX above if it can't), then perform an initial sync
  to populate the local cache before opening the TUI.

**Tradeoffs:** None significant beyond what's already accepted
platform-wide (SSH-key-based identity's setup cost vs. its IdP-free
durability) — this doc resolves UX/scope gaps, not a new tradeoff.
**Integration points:** `bateau`'s commands are thin wrappers over the
public Go client package published from `rebus`
(`github.com/monamaret/rebus/client` — see
[002-rebus-client-package-contract.md](002-rebus-client-package-contract.md))
— no new client-side logic beyond the auth fallback and the Cobra command
surface itself. `bateau` imports this as an external dependency, since
`rebus` and `bateau` are separate repos/modules.
**Data model implications:** none — this doc is entirely about the
client side; `rebus`'s backend schema is unaffected.

## Existing Codebase Evaluation

No `bateau` code exists yet. `bbb-le`'s CLI conventions (`<noun> <verb>`,
`--host`/`--identity` globals, `--json` on list/history) and `rook-cli`'s
XDG config-path convention are the direct precedents reused above.

## Security & Compliance

- No long-lived credential is newly introduced — the agent-then-key-file
  fallback still never transmits the private key itself, consistent with
  the platform-wide posture already required.
- The passphrase prompt (when needed) happens entirely client-side via
  `golang.org/x/term` — never sent anywhere, never logged.

## Performance, Reliability & Operations

Not applicable beyond what's already covered by `rebus`'s own backend
research — this doc is about client UX/scope, not a new runtime
characteristic.

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| A guest with no existing SSH key finds the bootstrap step (`ssh-keygen`) confusing despite being "technical enough" by assumption | Low–Medium | Low | The first-run flow's error message (when no key is found) should name the exact command to run, not just state that no key was found | mona |
| The agent-fallback logic silently picks the wrong key if multiple identities are loaded in the agent | Low | Low–Medium | Match the agent's loaded keys against the specific public key registered for this guest (already known from the invite), not just "the first key the agent offers" | mona |

## Open Questions

None — all three follow-ups are resolved directly above, from
established Go SSH-tooling patterns and already-cited precedents
(biblio's distribution choice, rook-cli's config convention, bbb-le's
CLI shape), not an owner preference call.

## Decision Log

- **2026-06-24** — **Auth resolution order: SSH agent first (if
  `SSH_AUTH_SOCK` is set and the key is loaded), falling back to reading
  the private key file directly (prompting for a passphrase via
  `golang.org/x/term` if encrypted); a missing key exits with a clear,
  actionable error.** — Rationale: a confirmed, real-world Go CLI
  pattern, not a novel design; gives a graceful degradation path instead
  of an opaque auth failure. — Decided by: mona.
- **2026-06-24** — **SSH-key auth remains the correct mechanism for
  `bateau` — not replaced with a different one.** — Rationale: the
  realistic guest profile makes key setup low-friction; every alternative
  considered either breaks the platform's one-identity-system principle
  or loses durable, revocable identity. The actual fix is a smoother
  bootstrap, not a different mechanism. — Decided by: mona.
- **2026-06-24** — **`bateau`'s distribution: GitHub Releases via
  `goreleaser` (primary), `go install` (alternative), both from
  `github.com/monamaret/bateau`** — directly reusing biblio's own
  already-decided distribution precedent. — Decided by: mona.
- **2026-06-24** — **`bateau`'s commands: an interactive TUI by default,
  plus `history` and `send` non-interactive commands; config at
  `$XDG_CONFIG_HOME/bateau/config.json`** — directly reusing bbb-le's
  CLI shape and rook-cli's config-path convention. — Decided by: mona.
- **2026-06-24** — **`rebus`/`bateau` split originates from skipper's
  platform-wide chat research** — the chat application's two components
  (backend `rebus` and guest client `bateau`) live in their own separate
  repositories, neither inside `skipper`'s own repo; `skipper`'s repo
  holds only the scaffold/deployment configuration that targets them.
  This is the first concrete instance of skipper's repo-separation
  principle being realized with real names. — Decided by: mona.

## Internal References

- [002-rebus-client-package-contract.md](002-rebus-client-package-contract.md) — the public client-package contract `bateau` imports from `rebus`
- `github.com/monamaret/biblio` — distribution precedent (GitHub Releases via `goreleaser`, `go install` alternative)
- `github.com/monamaret/rook-reference`, `github.com/monamaret/bbb-le` — config-path and CLI-shape precedents
- `github.com/monamaret/rebus` (not yet created) — publishes the client package `bateau` imports
- `github.com/monamaret/skipper` — the platform repo whose research (`006`, `013`, `002-hybrid-tui-layer`, `023`) originated the `rebus`/`bateau` split and the identity/privilege baseline this doc builds on

## Web Citations

| Title | URL | Accessed | Relevance |
| --- | --- | --- | --- |
| `golang.org/x/crypto/ssh/agent` package docs | https://pkg.go.dev/golang.org/x/crypto/ssh/agent | 2026-06-24 | Confirms the standard library for SSH-agent-based signing this doc's primary auth path uses. |
| Web search — Go SSH agent fallback to private key file pattern | (search query, no single URL) | 2026-06-24 | Confirms the agent-first, key-file-fallback pattern as an established real-world Go CLI convention ("if ssh-agent auth socket is present... used as primary authentication method with fallback to private keys"), and that `golang.org/x/crypto/ssh` natively supports both PEM- and OpenSSH-encrypted private keys via `ParsePrivateKeyWithPassphrase`/`ParseRawPrivateKeyWithPassphrase` — basis for needing no third-party dependency for the fallback path. |

## Appendix

None yet.
