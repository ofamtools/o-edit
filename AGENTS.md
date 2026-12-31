# o-edit — Agent Instructions

Module: `ofam.dev/o-edit` (Go 1.26+)

## 1. What This Package Owns (vs `mabuchii` & Sibling `o-*` Libraries)

`o-edit` owns standalone, screen-free text and structured-document editing primitives across its 3 packages:
- `ofam.dev/o-edit/modal` — Headless Vim-style modal text editor (`Normal`, `Insert`, `Visual`, `VisualLines`, motions, text objects, registers, Ex command line, Readline ops, undo/redo; stdlib-only)
- `ofam.dev/o-edit/structdoc` — Format-preserving JSON, JSON Lines, CSV/TSV, and Markdown outline parser and byte-`Splice` generator (`ParseJSON`, `ParseTable`, `ParseOutline`, `Apply`; stdlib-only)
- `ofam.dev/o-edit/textedit` — Strictly encapsulated single/multi-line input `Buffer` combining GNU Readline bindings, normal-mode Vim motions, undo snapshots, and visual-line wrapping

**Dependency & ownership boundaries:**
- Keep `modal` and `structdoc` Go standard-library-only; `textedit` may use `github.com/mattn/go-runewidth`; `o-archtest` is used for architecture tests.
- **Zero terminal/screen or circular dependencies:** never import `o-tui`, `o-term`, or `mabuchii`.
- **Keep domain work in its owner:** TUI rendering, key decoding, and visual editor panes belong in `o-tui` (`o-tui/editor`, `o-tui/input`, `o-tui/composer`); Mabuchii record forms and storage belong in `mabuchii`. Reusable headless editing, Vim motions, and structured byte-splice logic belong HERE first, then get bumped in `o-tui` and `mabuchii`.

## 2. Constitutional Laws & Architectural Principles (Zero Exceptions)

Every change in `o-edit` MUST uphold the o-family foundations:
1. **Complete Transparency:** Zero hidden state, hidden fields, or hidden behavior. Never add hiding/omission props (`FormHidden`, `Hidden`, `OmitFrom*`, `HideIn*`, `SkipIn*`, `InternalOnly`).
2. **The Enabling Principle:** Expose editing primitives and inspection hooks cleanly; never impose arbitrary read-only locks or artificial editing restrictions.
3. **The Only Exception Is No Exceptions (Instances Are Data, Code Is Only the System):** Keep bindings, commands, and structured-document operations data-driven and uniform — no special-case bridges for specific callers or file names.
4. **Stop Looking for Limitations:** Never invent limitations or workarounds out of standard editor assumptions. If you hit an apparent limitation, stop and document it for the owner before writing code.
- **Data-From-Behavior:** Pure state transitions producing immutable snapshots/splices with zero terminal I/O, zero filesystem coupling, and zero UI chrome.
- **3-Bucket Rule:** Never hardcode magic policy numbers (undo depth, wrap widths, search limits) without configurable options/defaults; never embed hardcoded UI key hints or prose labels.
- **Strict Encapsulation:** Zero exported mutable state fields on stateful structs, zero cross-receiver private field access, method-only boundaries (enforced by `archtest_test.go`).

## 3. Reviewer Mandate

Reviewers (human or agent) MUST actively audit every diff for:
- Constitutional Law violations (hidden/omitted state, invented restrictions, caller-specific special cases, unapproved limitations)
- Principle regressions (terminal/UI/filesystem leakage into pure editing logic, magic policy numbers without configuration, Data-From-Behavior leaks)
- Encapsulation leaks or dependency-boundary violations (importing `o-tui`, `o-term`, or `mabuchii`; adding third-party deps to `modal`/`structdoc`)
- Misplaced ownership (UI chrome pushed into `o-edit`, or reusable Vim/textedit/structdoc logic duplicated in `o-tui` or `mabuchii/internal/`)

Flag any violation as **`REVISE`** with file, line, violated rule, and required fix.

## 4. Build, Test & Release Convention

```bash
gofmt -l .   # must print nothing
GOWORK=off GOFLAGS=-trimpath ~/bin/heavy bash -c 'go vet ./... && go test -race -count=1 ./...'
```

- Regenerate `API.md` when exported APIs change: `go run ofam.dev/o-archtest/cmd/apidoc@latest -root . -out API.md`.
- Commit cleanly on `main`, tag semver (`vX.Y.Z`), push `main` and the tag, then bump `ofam.dev/o-edit` in `~/proj/o-tui` and `~/proj/mabuchii`.
