# mskill Revisit Plan (Greenfield Architecture)

> Status: **Proposal / Draft** (branch: `explore`, date: 2026-12-23)
> Goal: Redesign `mskill` from first principles around **CLI-first `get`/`show`**, **sandbox-safe immutable caching**, and **low-friction prompt-injection defense**—without breaking the core value proposition of a fast, single static Go binary replacing `npx skills`.

---

## 1. Current State Assessment

The existing codebase is real and working (~13.5k lines of Go across `cmd/` and `internal/`, all `go test ./...` packages passing in ~1.9s on Go 1.25.5). It successfully implements a persistent blobless/sparse Git cache, TSV search, lockfile interop, well-known HTTP feeds, and E2E tests.

However, organic growth introduced structural friction and concrete edge-case bugs:

### Structural bloat & overlapping commands
- **Large monolithic files:**
  - `cmd/get.go` — 1,184 lines
  - `internal/cache/cache.go` — 1,153 lines
  - `internal/resolve/resolve.go` — 979 lines
  - `internal/link/link.go` — 662 lines
  - `cmd/user.go` — 636 lines
  - `internal/wellknown/wellknown.go` — 515 lines
  - `cmd/` total — 5,155 lines across 19 files
- **Overlapping command surface:** `get`/`add`/`a`, `show`/`cat`, `cache`, `clean`, `user add/show/trust`, `feed`, `share`, `history`, `trust`.
- **Redundant flag plumbing:** `cmd/root.go` binds three aliases for offline mode (`--offline`, `--cache`, `--use-cache`) and checks `--yes` five separate ways to propagate it to Viper.
- **Docs drift:** Recent commits (`user add/show/trust`, `clean`, `history` pinning, `well-known feed/share`) are not yet reflected in `README.md`.

### Security & UX friction
- **Global password/bcrypt gate (`internal/security/security.go`):**
  - Routine `UNKNOWN` / audit-timeout lookups fail closed into a password prompt (`bcrypt` cost 12 stored in `~/.mskill/config.yaml`).
  - Same-UID agents can still edit `~/.mskill/config.yaml`, so the password gate is a speed bump against well-behaved agents, not OS-enforced isolation.
  - Does not actually inspect skill content for prompt injection or exfiltration.
- **Over-broad fallbacks in `internal/security/security.go`:**
  - `IsInteractiveTTY()` returns `true` if **either** `stdin` *or* `stderr` is a TTY (lines 21–33), softening strict stdin-only TTY gating.
  - `promptPassword()` has a trailing `bufio` fallback noted in its own comment as unreachable on gated paths (lines 114–120).

### Sandbox blockers (verified in current code)
1. **Unconditional directory creation on startup:** `cmd/root.go:43` calls `config.EnsureDirs(paths)` inside `PersistentPreRunE` on *every* command—even `version`, `help`, `search`, or read-only `show`. Fails immediately when `$HOME` is read-only.
2. **Write-on-read metadata:** Both `internal/cache/cache.go` (e.g., lines 242–243, 275–276, 281–282, 353–354, 441–445) and `internal/cache/wellknown.go` (lines 51–52, 64–65) call `SaveMeta` just to bump `LastAccess` during cache reads. Breaks on `:ro` mounts.
3. **Hard `flock` requirement:** `internal/cache/cache_flock_unix.go` always creates `.lock` and calls `syscall.Flock`. Fails on read-only mounts and can return `EROFS`, `ENOLCK`, or `EOPNOTSUPP` on overlayfs, NFS, FUSE, or some container/gVisor sandboxes.
4. **No layered cache:** Only one `CacheDir` exists, so containers cannot ship a pre-warmed read-only seed cache alongside a writable scratch layer.

---

## 2. Core Product Shift: CLI-First `get`/`show` vs. Repo `add`

Push **CLI-first `get` / `show`** as the primary workflow instead of dumping files into every repo:

- **Why `add`-to-repo scales poorly:** Pollutes `.agents/skills/` across every project, bloats git diffs, drifts out of sync with upstream, and keeps untrusted instructions permanently in agent context.
- **Better mental model (like `go run` / `uvx` / `man`):**
  1. `mskill get <ref>` — fetch into persistent immutable cache, pin commit SHA, run local static scan, print compact summary/path. **No symlink/copy side effects by default.**
  2. `mskill show <ref>` — read `SKILL.md` (or `--file ...`) straight from cache with sanitization and unambiguous delimiters.
  3. `mskill pin <ref>` — opt-in when a team wants a reproducible skill committed in `skills-lock.json` (project or global).
  4. `mskill get <ref> --link` (or `add` alias) — opt-in disk materialization for agents that require files in `.agents/skills/` or `~/.claude/skills/`.

---

## 3. Already Good / What to Add / What to Drop

### Already good (keep as-is in spirit)
| Area | Where in repo | Why it works |
|---|---|---|
| Static binary + `exec git` only | `go.mod`, `internal/git/git.go` | Zero Node/CGO overhead; tiny, fast cold start (~50ms vs `npx skills`). |
| Persistent sparse Git cache | `internal/cache/cache.go` | `--filter=blob:none --sparse --depth 1` avoids re-cloning multi-skill repos. |
| Well-known HTTP feeds | `internal/wellknown/wellknown.go`, `feed.go` | Clean `BuildFeed`/`WriteFeed` and frontmatter parsing; works without GitHub auth. |
| Path & name sanitization | `internal/names/names.go` | Shared `SanitizeName` and `SanitizeSubpath` protect against traversal bugs. |
| Multi-source ref parsing | `internal/resolve/resolve.go` | Supports `owner/repo/skill`, `github:`, `gitlab:`, local paths, and `well-known`. |
| Lockfile interop | `internal/link/link.go` | Reads/writes `skills-lock.json` / `.skill-lock.json` and hashes folders (`SkillFolderHash`). |
| Compact TSV search | `internal/api/api.go`, `cmd/search.go` | Pipe-friendly, color/non-TTY aware, supports `--topic`, `--official`, `--owner`. |
| Fast, green test suite | `*_test.go`, `internal/e2e/` | All 11 tested packages pass in ~1.9s with local git & mock HTTP fixtures. |

### What to add (high-leverage gaps)
| Addition | Purpose | Why it matters |
|---|---|---|
| `internal/scan` | Pure-Go static scanner (`CLEAN`/`WARN`/`BLOCK`) | Catches prompt overrides, bidi/zero-width chars, secret reads, and exfil locally with 0 network deps. |
| `internal/render` | ANSI/control stripping + boundary-framed `show` | Makes `show` safe for agents to read without terminal or prompt delimiter injection. |
| 3-tier sandbox cache | `MSKILL_CACHE_RO` + writable + `$TMPDIR` fallback | Works on read-only `$HOME`, container seed mounts, and ephemeral CI sandboxes. |
| Immutable CAS entries | `skills/<sha256>/` + atomic `index.json` | Zero write-on-read, lock-free reads, auto-deduped trees, safe concurrent writers. |
| Per-hash trust allowlist | `trust allow <source>@<sha256>` | Low-friction proportional gating; automatically invalidates if upstream drifts by 1 line. |
| `pin` workflow | Explicit `skills-lock.json` pin with exact SHA | Separates ephemeral CLI `get`/`show` from reproducible team repo pins. |
| Lazy dir creation + lock fallback | Remove startup `EnsureDirs`; degrade on `ENOLCK`/`EOPNOTSUPP` | Fixes immediate failures on read-only/NFS/overlayfs/FUSE/gVisor environments. |
| Tests for untested pkgs | Add `internal/history` (or `store` event log) & `internal/names` tests | Covers path-traversal edge cases and log truncation/dedup invariants. |

### What to drop (or consolidate)
| Item | Where in repo | Why drop/merge |
|---|---|---|
| `bcrypt` password gate & global `trust_enabled` | `internal/security/security.go` | High friction, weak same-UID boundary (`config.yaml` is editable), inspects nothing. |
| Weak TTY / password fallbacks | `internal/security/security.go:21-33,114-120` | `stderr`-as-TTY weakens gating; trailing `bufio` fallback shouldn't exist on gated paths. |
| Hard fail-closed audit lock | `internal/api/api.go:155-200` | Audit timeouts shouldn't force a password prompt; demote to optional advisory signal. |
| Write-on-read `SaveMeta` | `internal/cache/cache.go`, `wellknown.go:51-65` | Breaks `:ro` mounts just to bump `LastAccess`; use `mtime` instead. |
| Startup `EnsureDirs` | `cmd/root.go:43` | Fails read-only commands (`version`, `search`, `show`) when `$HOME` is unwritable. |
| Redundant commands | `cmd/clean.go`, `cmd/user.go`, `cmd/history.go`, `cmd/share.go` | Fold into `cache`, `get`/`show`/`trust`, `store` event log, and optional `feed`. |
| Duplicate offline/yes flags | `cmd/root.go:64-78,113-128` | Drop `--cache`/`--use-cache` aliases (keep `--offline`) and 5× `--yes` Viper checks. |
| Monolithic files (>500 lines) | `cmd/get.go`, `cmd/user.go`, `cache.go`, `resolve.go`, `link.go` | Split along single-responsibility package boundaries (<500 lines/file). |
| Dead/speculative code | `internal/api/api.go:134-143` (`alt` struct) | Small cleanup; remove unused fallback scaffolding during rewrite. |

---

## 4. Database Decision for Cache

**Decision: Do NOT put skill files or Git objects in a database.** Store blobs/trees on the filesystem (content-addressed + sparse Git mirror).

For metadata (`index`, resolved SHAs, content hashes, scan verdicts, trust allowlist, history):

| Option | Binary Impact | Strengths | Trade-offs | Verdict |
|---|---|---|---|---|
| **Filesystem CAS + atomic `index.json` / `events.jsonl`** | **0 MB** (stdlib) | Zero extra deps, fast cold start, trivial inspection, works on read-only/ephemeral FS | No built-in FTS5/SQL queries; O(N) scan of index for thousands of entries | **Recommended for v1** |
| **`bbolt` (pure Go KV)** | ~1 MB | Transactional single-file metadata store across concurrent runs | Harder to inspect by hand; still needs lock handling on `:ro`/NFS | Good v2 upgrade if contention/scale justifies it |
| **`modernc.org/sqlite` (pure Go SQLite)** | ~10–15 MB | Offline FTS5 search over cached skills, SQL queries for GC/analytics | Larger binary, WAL/SHM pitfalls on NFS/overlayfs/read-only sandboxes | Only add if offline full-text search becomes a hard requirement |

**Rules for v1 flat-file metadata:**
- Update `index.json` atomically via write-to-temp + `rename`.
- Append history/audit records to `events.jsonl` (optional, best-effort).
- **Never** rewrite `index.json` or `.mskill-meta.json` on cache hits; use `mtime` (or best-effort `os.Chtimes`, ignoring errors) for LRU GC.

---

## 5. Sandbox-Safe Cache Design

Design for environments where `$HOME` is read-only, the filesystem is ephemeral, `flock` is unsupported, or the network is disabled.

### 3-tier lookup & degradation
1. **Read-only seed layers** (`MSKILL_CACHE_RO` / config `cache.ro_dirs`, e.g., `/opt/mskill-cache` baked into a container image or mounted `:ro`). Never locked, never written.
2. **Writable persistent layer** (`--cache-dir` > `MSKILL_CACHE_DIR` > `$XDG_CACHE_HOME/mskill` > `~/.cache/mskill`).
3. **Ephemeral fallback** (`$TMPDIR/mskill-<uid>` → single-command temp dir). Emits one concise warning to `stderr` when falling back; fails only if no writable path exists for a write operation.

### Sandbox invariants
- **Lazy directory creation:** Remove `EnsureDirs` from `PersistentPreRunE`. Only create directories on write paths (`get` miss, `trust allow`, `pin`).
- **Write-once immutable entries:** Key materialized skills by content hash (`skills/<sha256>/`) and map `<source>@<ref>` → `<commit-sha>` → `<content-sha256>` in `index.json`. Readers are completely lock-free; racing writers stage into `tmp/` and atomically `rename` identical content.
- **Advisory locking with fallback:** Only lock when updating mutable Git mirrors or rewriting `index.json`. If `flock` returns `ENOLCK`/`EOPNOTSUPP` (or `EROFS` on fallback), degrade gracefully to atomic-rename-only instead of aborting.
- **Offline / air-gapped operation:** `--offline` skips all remote Git/HTTP/audit calls, serves from RO seed + writable cache, and still runs local `internal/scan`.
- **Real OS isolation for untrusted agents:** A host/CI step can fetch and pre-scan skills into a directory, then mount it `:ro` into an agent sandbox via `MSKILL_CACHE_RO` + `--offline`. That provides genuine OS-enforced isolation without password prompts.

---

## 6. Low-Friction Prompt-Injection Defense

Replace the blanket password gate with a **3-layer, risk-proportional defense**:

### Layer 1: Local static scanner (`internal/scan`)
Runs instantaneously on fetch (and on read if verdict is missing/stale), zero network required. Scans `SKILL.md` and referenced files/scripts for:
- **Prompt-override patterns:** e.g., *"ignore previous instructions"*, *"disregard system prompt"*, *"do not tell the user"*, fake role delimiters.
- **Hidden / obfuscated payloads:** zero-width characters, Unicode bidi overrides, suspicious HTML comments, oversized base64/encoded blobs.
- **Sensitive path & secret access:** `~/.ssh`, `~/.aws`, `.env`, OS keychains, token/credential env vars.
- **Exfiltration & remote exec primitives:** `curl`/`wget` POSTing env/files, `nc`, `curl | sh`, `eval` on remote data.

Produces a single TSV verdict: `CLEAN` | `WARN:<codes>` | `BLOCK:<codes>`.

### Layer 2: Safe-by-default framing (`internal/render` + `show`)
- Strips ANSI escape sequences, control characters, and invisible/bidi Unicode before output.
- Wraps untrusted skill content in unambiguous delimiters carrying source, pinned commit SHA, content hash, and scan verdict.

### Layer 3: Proportional friction & content-hash trust (`internal/trust`)
- **`CLEAN`** → **0 extra steps** (works seamlessly for humans and agents).
- **`WARN`** → displays exact finding codes; requires explicit `--allow` (one-off) or `mskill trust allow <ref>@<sha>` (persistent).
- **`BLOCK`** → refuses output/linking unless explicitly allowed for that **exact content hash**.
- **Auto-invalidation on drift:** Because trust is keyed to `<source>@<content-sha256>`, if upstream pushes even a 1-line malicious change, the hash changes and trust automatically resets to unverified.
- **Optional external audit:** Keep `add-skill.vercel.sh` audit only as an *advisory signal* (toggleable with `--no-audit`), never turning timeouts/offline states into a hard password lock.

---

## 7. Proposed CLI Surface & Package Architecture

### CLI (8 commands)

| Command | Purpose | Replaces |
|---|---|---|
| `mskill search [query]` | TSV search (`--topic`, `--official`, `--owner`, `--limit`) + inline verdict | `search` |
| `mskill get <ref>` | Resolve → fetch to cache → pin SHA → scan. Flags: `--show`, `--link`, `--allow`, `--ref`, `--force` | `get`, `get_wellknown`, `user add` |
| `mskill show <ref>` | Sanitized, delimited read from cache (`--file`, `--list`, `--ref`) | `show`, `cat`, `user show` |
| `mskill pin <ref>` / `list` / `update` / `remove` | Manage explicit `skills-lock.json` pins and linked skills | `list`, `update`, `remove`, `history` |
| `mskill cache <ls\|path\|clean\|gc>` | Inspect, prune (supports `<owner/repo>`), or GC writable cache | `cache`, `clean` |
| `mskill trust <status\|allow\|revoke>` | Manage per-skill, per-hash allowlist | `trust`, `user trust` |
| `mskill feed <build\|serve>` *(optional)* | Generate/serve well-known HTTP skill feed | `feed`, `share` |
| `mskill version` | Print version | `version` |

Global flags: `--config`, `--cache-dir`, `--offline`, `--plain` (`NO_COLOR` respected), `--verbose`, `-y/--yes`, `-h/--help`, `-v/--version`.

### Package layout

> **Hard rule:** Keep every Go and doc file **< 500 lines** (split by responsibility before it approaches the cap; thin `cmd/` handlers `< 150 lines`).

```text
cmd/                    # Thin cobra handlers (<150 lines each)
internal/
  config/               # Paths (RO + RW + tmp fallback), Viper precedence, lazy dir creation
  source/               # Parse & validate refs (github, gitlab, local, well-known, @ref|sha)
  transport/            # git exec (blobless sparse clone/fetch), HTTP client, gh token fallback
  store/                # 3-tier immutable CAS cache, atomic rename, flock+fallback, GC, index
  scan/                 # Pure-Go static prompt-injection & exfil scanner
  trust/                # Content-hash/SHA allowlist + optional advisory audit client
  link/                 # Opt-in symlink/copy into agent dirs + skills-lock.json interop
  render/               # TSV formatting, color control, ANSI/unicode stripping, boundary framing
  wellknown/            # .well-known HTTP feed parser/generator
```

### Storage layout

```text
<cache>/                          # writable (or :ro seed)
  index.json                      # ref -> commitSHA, contentHash, scan verdict, fetchedAt
  events.jsonl                    # optional append-only access/install history
  git/<host>/<owner>/<repo>.git/  # optional bare/blobless mirror for fast fetches
  skills/<sha256>/                # immutable materialized skill tree
  tmp/                            # staging dirs for atomic rename (skipped by GC when fresh)

~/.config/mskill/                 # (or $MSKILL_DOT_DIR; created lazily on write)
  config.yaml                     # defaults, cache.ro_dirs, audit enabled/disabled
  trust.json                      # { "<source>@<sha256>": { "allowedAt", "note" } }
```

### Data flow

```text
ref
 └─► source.Parse
       └─► store.Lookup (RO seeds ─► RW cache)
             ├─ hit (fresh / --offline) ─► scan verdict cached ─► render.Show (or link.Install if --link)
             └─ miss ─► transport.Fetch ─► store.Commit (skills/<sha256>, atomic rename)
                          └─► scan.Dir
                                ├─ CLEAN  ─► output / --link (0 friction)
                                ├─ WARN   ─► emit codes; require --allow or trust allow
                                └─ BLOCK  ─► refuse unless explicitly allowed by hash
```

---

## 8. Phased Implementation Plan

| Phase | Scope | Exit Criteria |
|---|---|---|
| **1. Foundation** | `internal/config` (RO/RW/tmp, zero startup I/O), `internal/source`, `internal/render` | Works with `HOME=/nonexistent` and `:ro` mounts; full ref-parse & sanitizer unit tests |
| **2. Store & Transport** | `internal/transport`, `internal/store` (sparse git + well-known → `skills/<sha256>`, atomic rename, lock fallback, GC) | Concurrent `get` race tests pass (`-race`); `:ro` seed cache hit performs 0 writes |
| **3. Security & Safe Read** | `internal/scan`, `internal/trust`, `get` (cache-first default), `show` (delimited sanitized output) | Fixtures for clean, prompt-injection, bidi/zero-width, secret-read, and exfil skills; trust resets on hash change |
| **4. Discovery & Optional Linking** | `search` TSV, `internal/link`, `pin`/`list`/`update`/`remove`, `cache ls/path/clean/gc` | `skills-lock.json` v1 interop verified; E2E suite against local git repos & mock HTTP |
| **5. Polish & Evaluation** | Update `README.md` / `docs/`, `.goreleaser.yaml`, benchmark warm `show` & GC, evaluate `bbolt` only if needed | Single static binary, sub-50ms warm `show`, all tests pass with `-race` |

---

## 9. Open Decisions Before Coding

1. **Rewrite path:** Build on a fresh branch / parallel tree (`v2/` or `cmd/mskill2`), or refactor in place package-by-package?
2. **Metadata storage:** Start with **0-dep atomic `index.json`**, or introduce **`bbolt`** from day one?
3. **`get` default:** Confirm `get` should be **cache-only** (requiring `--link` or `add` to write into `.agents/skills/` or `~/.claude/skills/`).
4. **Feed/share scope:** Keep `wellknown` fetch + optional `feed <build|serve>`, or drop server/share tooling completely?
5. **External audit API:** Keep as an optional advisory signal (`--no-audit` toggle), or remove completely in favor of pure local `internal/scan`?
