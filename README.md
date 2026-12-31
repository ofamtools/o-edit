<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="o-edit" src="assets/banner-light.svg" width="760">
  </picture>
  <br>
  <a href="https://github.com/ofamtools/o-edit/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/ofamtools/o-edit"></a>
  <a href="https://pkg.go.dev/ofam.dev/o-edit"><img alt="Go Reference" src="https://pkg.go.dev/badge/ofam.dev/o-edit.svg"></a>
  <a href="go.mod"><img alt="Go version" src="https://img.shields.io/github/go-mod/go-version/ofamtools/o-edit"></a>
  <a href="https://ofam.dev/o-edit/"><img alt="ofam.dev" src="https://img.shields.io/badge/ofam.dev-o--edit-ffb43a?labelColor=2a1a12"></a>
</p>

<p align="center">
  <strong>o-edit</strong> delivers standalone, screen-free text and structured-document editing primitives for Go — headless Vim modal editing, format-preserving JSON/CSV/Markdown splicing, and a Readline + Vim input buffer.
</p>

Every editor keeps zero terminal dependencies so the same buffer, splice engine, and undo history power TUIs, CLIs, tests, and multi-lens file editors alike.

Module `ofam.dev/o-edit` · requires Go 1.26 or newer · [API Reference](API.md).

## Install

```sh
go get ofam.dev/o-edit@latest
```

## Package Map

`o-edit` ships **3** focused Go packages:

| Package | Responsibility |
| --- | --- |
| `ofam.dev/o-edit/modal` | Headless Vim-style modal text editor (`Normal`, `Insert`, `Visual`, `VisualLines`, motions, text objects, registers, Ex command line, Readline ops, and undo/redo; stdlib-only) |
| `ofam.dev/o-edit/structdoc` | Format-preserving JSON, JSON Lines, CSV/TSV, and Markdown outline parser and byte-`Splice` generator (`ParseJSON`, `ParseTable`, `ParseOutline`, `Apply`; stdlib-only) |
| `ofam.dev/o-edit/textedit` | Strictly encapsulated single/multi-line input `Buffer` combining GNU Readline bindings, normal-mode Vim motions, undo snapshots, and visual-line wrapping (`RuneCellWidth`) |

## Architecture

```mermaid
flowchart LR
  M["modal (Headless Vim Editor)"] -->|"modal.Edit / Text"| HOST["Host Editor or TUI"]
  SD["structdoc (JSON, CSV, Markdown Splices)"] -->|"[]structdoc.Splice"| M
  SD -->|"structdoc.Apply"| HOST
  TE["textedit (Readline + Vim Buffer)"] -->|"Wrapped Input State"| HOST
```

## Quick Start

```go
package main

import (
	"fmt"

	"ofam.dev/o-edit/modal"
	"ofam.dev/o-edit/structdoc"
	"ofam.dev/o-edit/textedit"
)

func main() {
	// 1. Headless Vim-style modal editing.
	ed := modal.New("hello world", modal.Options{})
	ed.Press(modal.Key{Name: "w"})
	ed.Press(modal.Key{Name: "c"})
	ed.Press(modal.Key{Name: "w"})
	ed.Type("o-edit")
	ed.Press(modal.Key{Name: "esc"})
	fmt.Println("modal:", ed.Text())

	// 2. Format-preserving JSON splice edit (preserves whitespace and key order).
	raw := "{\n  \"name\": \"draft\",\n  \"ready\": false\n}\n"
	doc, _ := structdoc.ParseJSON(raw, false)
	splices, _ := doc.Set(doc.Root().Child("ready"), "true")
	fmt.Print("structdoc:\n" + structdoc.Apply(raw, splices))

	// 3. GNU Readline + Vim input buffer with undo.
	buf := textedit.New("ship it now")
	buf.ApplyReadline("kill-word")
	fmt.Println("textedit:", buf.String())
	buf.Undo()
	fmt.Println("after undo:", buf.String())
}
```

## Design Principles & Testing

- **Minimal dependencies & pure logic:** `modal` and `structdoc` use only the Go standard library; `textedit` adds only `go-runewidth` for exact wide-character cell width.
- **Format preservation & strict encapsulation:** Structural edits emit minimal non-overlapping byte `Splice` slices so comments, indentation, and key ordering stay intact, with encapsulation enforced by [`ofam.dev/o-archtest`](https://ofam.dev/o-archtest/).
- **Run the test suite:**

```sh
go test -race ./...
```

## In the o-family

Part of the [ofam.dev](https://ofam.dev/) stack powering [mabuchii](https://ofam.dev/mabuchii/) — alongside [`o-tui`](https://ofam.dev/o-tui/), [`o-term`](https://ofam.dev/o-term/), [`o-agentkit`](https://ofam.dev/o-agentkit/), [`o-hostkit`](https://ofam.dev/o-hostkit/), and [`o-archtest`](https://ofam.dev/o-archtest/).
