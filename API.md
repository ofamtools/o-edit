# ofam.dev/o-edit — API Reference

Generated stripped-down Go API summary for agents (`apidoc`).

## `ofam.dev/o-edit/modal` (`package modal`)

Package modal is a Vim-style text editor without a screen: text, cursor, modes, operators, registers and undo.

### Types
#### `type Binding`
Binding is one row of the key table.
```go
type Binding struct {
	Mode	string	`json:"mode"`
	Keys	string	`json:"keys"`
	Command	string	`json:"command"`
}
```
- `func DefaultBindings() []Binding` — DefaultBindings are the keys that an Editor starts with.

#### `type CommandInfo`
CommandInfo describes a command that a Binding can name.
```go
type CommandInfo struct {
	Name, About string
}
```
- `func Commands() []CommandInfo` — Commands lists all commands by name.

#### `type Edit`
Edit replaces the bytes from Start up to End of the whole text.
```go
type Edit struct {
	Start, End	int
	Text		string
}
```

#### `type Editor`
Editor is one text with one cursor.
```go
type Editor struct {
	// contains filtered or unexported fields
}
```
- `func New(text string, opts Options) *Editor` — New makes an Editor with the cursor on the first character.
- `func (e *Editor) At(offset int) Pos`
- `func (e *Editor) Bind(extra []Binding)` — Bind changes the keys: those of DefaultBindings with these on top.
- `func (e *Editor) Clip(r rune) string`
- `func (e *Editor) Cursor() Pos`
- `func (e *Editor) Edit(edits ...Edit)` — Edit changes the text at several places at once, as one undo step. The edits count from the text as it is now and must not overlap. The cursor stays on the text it was on.
- `func (e *Editor) Execute(line string) Outcome` — Execute runs a command line, without its colon: a line number, s/old/new/g, d, y, or one of w, wq, x, q and e, which come back as events for the host.
- `func (e *Editor) Go(p Pos)` — Go moves the cursor.
- `func (e *Editor) Line(i int) string`
- `func (e *Editor) LineLen(i int) int`
- `func (e *Editor) Lines() int`
- `func (e *Editor) Matches(line int) [][2]int` — Matches are the matches in a line, as columns from and to.
- `func (e *Editor) Mode() Mode`
- `func (e *Editor) Offset(p Pos) int`
- `func (e *Editor) Press(k Key) Outcome` — Press is one key.
- `func (e *Editor) Put(register rune, text string)` — Put keeps a text in a register, where p and P find it.
- `func (e *Editor) Readline(op string) Outcome` — Readline does a line editing operation by its name: start, end, left, right, word-left, word-right, backspace, delete, kill-word, kill-next, kill-start, kill-end, yank, transpos...
- `func (e *Editor) Redo() bool`
- `func (e *Editor) Replace(back int, text string) Outcome` — Replace puts text in place of the back characters before the cursor, on its line. It belongs to the change that is being typed, so one undo takes back all of it.
- `func (e *Editor) Revision() int` — Revision names the content. Undo brings back the number that the content had, so a host can keep the number of what it saved and compare.
- `func (e *Editor) Scroll(lines int)` — Scroll moves the view, and the cursor only if it would be left behind.
- `func (e *Editor) Search(text string)` — Search sets what n and N look for. Empty stops it.
- `func (e *Editor) SearchFrom(p Pos) bool` — SearchFrom goes to the first match at or after p, for a search that is still being typed.
- `func (e *Editor) Searching() string` — Searching is the text of the search.
- `func (e *Editor) Selecting() bool`
- `func (e *Editor) Selection() (from, to Pos, ok bool)` — Selection is the selected text, up to but without its end.
- `func (e *Editor) Settle(height, margin int, rows func(line int) int) int` — Settle brings the cursor into a view of height rows and returns its first line.
- `func (e *Editor) Text() string`
- `func (e *Editor) Top() int` — Top is the first line of the view.
- `func (e *Editor) Type(text string) Outcome` — Type is text that goes in as it is, such as a paste. Outside of insert it goes in before the cursor.
- `func (e *Editor) Typed() string` — Typed is the unfinished command, such as 2d.
- `func (e *Editor) Undo() bool` — Undo and Redo are u and ctrl+r for a host that has other ways to say it.

#### `type Event`
Event is something for the host to do.
```go
type Event struct {
	Kind		EventKind
	Text		string
	Register	rune
	Failed		bool
	Force		bool
}
```

#### `type EventKind`
EventKind says what an Event is about.
```go
type EventKind string
```

#### `type Key`
Key is one key press. Name is "a", "G", "enter", "esc", "space" or "ctrl+r", and Rune the character that it types, if it types one.
```go
type Key struct {
	Name	string
	Rune	rune
}
```

#### `type Mode`
Mode is what keys mean now.
```go
type Mode string
```

#### `type Options`
Options are the choices of a host. The zero value is a plain Vim.
```go
type Options struct {
	Bindings	[]Binding
	Indent		string
	KeepIndent	bool
	KeepLists	bool
}
```

#### `type Outcome`
Outcome is what came of a call. Unused are the keys that mean nothing here, in order.
```go
type Outcome struct {
	Events	[]Event
	Unused	[]Key
}
```

#### `type Pos`
Pos is a place in the text: a line and a character in it, both from 0.
```go
type Pos struct {
	Line, Col int
}
```
- `func (p Pos) Before(q Pos) bool` — Before is whether p comes before q in the text.


## `ofam.dev/o-edit/structdoc` (`package structdoc`)

Package structdoc finds the structure in the text of a JSON, JSON Lines, CSV, TSV or Markdown file, and says how the text has to change to change that structure.

### Functions
- `func Apply(text string, splices []Splice) string` — Apply gives the text with the splices in it. They count from the text as it is and do not overlap.
- `func Compare(a, b string) int` — Compare puts numbers in the order of numbers, and before other text.
- `func Format(raw, indent, prefix string) (string, error)` — Format writes a JSON value with an indent, or on one line without. Order and numbers stay as they are. Prefix is the indent that the lines after the first one have already.
- `func HasLines(name string) bool` — HasLines is whether a file of that name holds a JSON value on each line.
- `func Literal(typed string) string` — Literal reads what somebody typed as a value: JSON if it is JSON, or else a string.
- `func Quote(s string) string` — Quote writes a text as a JSON string, with no more escapes than it needs.
- `func Separator(name, text string) byte` — Separator is what stands between the cells: a tab in a .tsv, and in other files the one of comma, semicolon, tab and bar that the first line has most of.

### Types
#### `type JSON`
JSON is a JSON text with its structure. In JSON Lines each line is a value, and the root is an array of them that is not in the text itself.
```go
type JSON struct {
	// contains filtered or unexported fields
}
```
- `func ParseJSON(text string, lines bool) (*JSON, error)` — ParseJSON reads a JSON text, or JSON Lines. The error is a *SyntaxError.
- `func (j *JSON) At(offset int) *Node` — At is the innermost value at a byte of the text.
- `func (j *JSON) Indent() string` — Indent is what the text uses for one level, or "" if all is on one line.
- `func (j *JSON) Insert(parent *Node, index int, key, raw string) ([]Splice, error)` — Insert puts a value, written as JSON, into parent so that it is the one with that index. An object needs a key for it.
- `func (j *JSON) Lines() bool`
- `func (j *JSON) Move(n *Node, step int) ([]Splice, int)` — Move changes places with the sibling that is step further, and says at which index the value is then.
- `func (j *JSON) Query(query string) ([]*Node, error)` — Query finds values. It takes the paths that Path writes and more:
- `func (j *JSON) Raw(n *Node) string` — Raw is a value as it stands in the text.
- `func (j *JSON) Reformat(indent string) []Splice` — Reformat writes the whole text with an indent, or without one on as few lines as it can.
- `func (j *JSON) Remove(first, last *Node) ([]Splice, error)` — Remove takes values out: those from first to last, which have the same parent.
- `func (j *JSON) Rename(n *Node, key string) ([]Splice, error)` — Rename gives a value another key.
- `func (j *JSON) Root() *Node`
- `func (j *JSON) Set(n *Node, raw string) ([]Splice, error)` — Set gives a value a new one, written as JSON.
- `func (j *JSON) Sort(n *Node, key string, down bool) []Splice` — Sort puts the keys of an object in order, or the values of an array. With a key it goes by that key of each value.
- `func (j *JSON) Value(n *Node) string` — Value is a value for people: a string without its quotes, and anything else as it stands.

#### `type Kind`
Kind is what a JSON value is.
```go
type Kind string
```

#### `type Node`
Node is one value of a JSON text, with the key or the place that it has in its parent.
```go
type Node struct {
	// contains filtered or unexported fields
}
```
- `func (n *Node) Child(key string) *Node` — Child is the value of a key, or nil. Of two with the same key it is the last one, as for other programs.
- `func (n *Node) Children() []*Node`
- `func (n *Node) Holds() bool`
- `func (n *Node) Index() int`
- `func (n *Node) Key() string`
- `func (n *Node) Keyed() bool`
- `func (n *Node) Kind() Kind`
- `func (n *Node) Parent() *Node`
- `func (n *Node) Path() string` — Path is where a value is, as in orders[0].memo or ["odd key"]. The whole text is $.
- `func (n *Node) Span() Span`

#### `type Outline`
Outline is the headings of a Markdown text.
```go
type Outline struct {
	// contains filtered or unexported fields
}
```
- `func ParseOutline(text string) *Outline` — ParseOutline finds the headings, but not those in code blocks.
- `func (o *Outline) Move(i, step int) ([]Splice, int)` — Move changes places with the next section of the same level, or with the one before with -1, and says which section it is then.
- `func (o *Outline) Sections() []Section`
- `func (o *Outline) Shift(i, by int) ([]Splice, error)` — Shift moves a section with all below it to a deeper level, or to a higher one with -1.

#### `type Section`
Section is a heading of a Markdown text with all up to the next heading of its level or a higher one.
```go
type Section struct {
	// contains filtered or unexported fields
}
```
- `func (s Section) Level() int`
- `func (s Section) Line() int`
- `func (s Section) Span() Span`
- `func (s Section) Title() string`

#### `type Span`
Span is a part of the text, in bytes, up to but without End.
```go
type Span struct {
	Start, End int
}
```
- `func (s Span) Of(text string) string` — Of is that part of the text.

#### `type Splice`
Splice puts Text in place of the bytes from Start up to End.
```go
type Splice struct {
	Start, End	int
	Text		string
}
```
- `func ToggleBox(text string, line int) []Splice` — ToggleBox checks the box of a list item such as "- [ ] milk" and takes the check away again. It is nil if the line has no box.

#### `type SyntaxError`
SyntaxError says where a text stops making sense.
```go
type SyntaxError struct {
	Offset	int
	What	string
}
```
- `func (e *SyntaxError) Error() string`

#### `type Table`
Table is a CSV or TSV text with its cells. Row 0 is the first line, which mostly holds the names of the columns.
```go
type Table struct {
	// contains filtered or unexported fields
}
```
- `func ParseTable(text string, comma byte) (*Table, error)` — ParseTable reads the cells of a text. The error is a *SyntaxError.
- `func (t *Table) At(offset int) (row, col int)` — At is the cell at a byte of the text.
- `func (t *Table) Cell(row, col int) string` — Cell is the text of a cell. A row can be shorter than the others; the rest of it is empty.
- `func (t *Table) Columns() int`
- `func (t *Table) InsertColumn(index int, name string) []Splice` — InsertColumn puts a column in so that it is the one with that index, with name in row 0.
- `func (t *Table) InsertRow(index int, values []string) []Splice` — InsertRow puts a row in so that it is the one with that index.
- `func (t *Table) MoveColumn(col, step int) ([]Splice, int)` — MoveColumn changes places with the column that is step further, and says where it is then.
- `func (t *Table) MoveRow(row, step, first int) ([]Splice, int)` — MoveRow changes places with the rows up to step further, and says where the row is then.
- `func (t *Table) Offset(row, col int) int` — Offset is where a cell starts in the text.
- `func (t *Table) RemoveColumn(col int) []Splice` — RemoveColumn takes a column out.
- `func (t *Table) RemoveRows(first, last int) []Splice` — RemoveRows takes out the rows from first to last.
- `func (t *Table) Rows() int`
- `func (t *Table) Separator() byte`
- `func (t *Table) Set(row, col int, value string) []Splice` — Set changes a cell. A row that is too short gets the cells up to it.
- `func (t *Table) SortRows(first, col int, down bool) []Splice` — SortRows puts the rows from first on in the order of a column.
- `func (t *Table) Values(row int) []string` — Values are the cells of a row.


## `ofam.dev/o-edit/textedit` (`package textedit`)

### Functions
- `func RuneCellWidth(r rune) int`

### Types
#### `type Buffer`
Buffer is a strictly encapsulated text editor supporting full GNU Readline bindings in insert/input modes, Vim motions in normal mode, and an undo stack so accidental deletions ...
```go
type Buffer struct {
	// contains filtered or unexported fields
}
```
- `func New(initial string) *Buffer` — New creates a Buffer initialized with text and cursor at the end.
- `func (b *Buffer) ApplyReadline(op string) bool` — ApplyReadline applies a semantic editing operation to this buffer.
- `func (b *Buffer) CanUndo() bool` — CanUndo reports whether the buffer has a recorded undo snapshot.
- `func (b *Buffer) ClampNormal()` — ClampNormal ensures cursor sits on a valid rune in Vim normal mode (0..Len-1).
- `func (b *Buffer) Clear()` — Clear empties the buffer and resets the cursor to 0.
- `func (b *Buffer) Cursor() int` — Cursor returns the current rune cursor position (0..Len()).
- `func (b *Buffer) HandleReadline(k Key) bool` — HandleReadline is the standalone buffer entry point. Application input resolves live user bindings before calling ApplyReadline directly.
- `func (b *Buffer) HandleVimMotion(keyName string, count int) (bool, bool)` — HandleVimMotion executes horizontal Vim motions and single-key edits on the buffer when outside insert mode. Returns (consumed, enterInsert).
- `func (b *Buffer) InsertText(s string)` — InsertText inserts arbitrary text (including pasted text or newlines) at the cursor.
- `func (b *Buffer) Len() int` — Len returns the number of runes in the buffer.
- `func (b *Buffer) ReplaceBeforeCaret(back int, s string)` — ReplaceBeforeCaret atomically replaces back runes immediately before the cursor with s, recording a single undo snapshot so prefix completions and register pastes undo cleanly.
- `func (b *Buffer) Set(s string)` — Set replaces the buffer content and places the cursor at the end.
- `func (b *Buffer) SetCursor(pos int)` — SetCursor moves the cursor to rune index pos, clamped to [0, Len()].
- `func (b *Buffer) SetVisualLines(enabled bool)` — SetVisualLines enables or disables visual-line scoping for Readline line operations (opt-out for ui.readline_visual_lines=false).
- `func (b *Buffer) SetWrapMode(mode WrapMode)` — SetWrapMode selects how visual lines are wrapped when WrapWidth() > 0.
- `func (b *Buffer) SetWrapWidth(w int)` — SetWrapWidth records the rendered text width in columns for visual-line Readline operations. Values <= 0 disable visual wrapping (logical lines only).
- `func (b *Buffer) String() string` — String returns the current text content.
- `func (b *Buffer) TypeRune(r rune)` — TypeRune inserts one typed character. A run of typing shares one undo step.
- `func (b *Buffer) Undo() bool` — Undo restores the previous buffer state from the undo stack.
- `func (b *Buffer) VisualLines() bool` — VisualLines reports whether visual-line scoping is enabled (default true).
- `func (b *Buffer) WrapMode() WrapMode` — WrapMode returns the active visual-line wrap mode.
- `func (b *Buffer) WrapWidth() int` — WrapWidth returns the configured visual-line wrap width (0 means unwrapped).

#### `type Key`
Key is a key as it was pressed: its name, such as ctrl+a, and the character that it types, or 0.
```go
type Key interface {
	Pressed() (name string, char rune)
}
```

#### `type WrapMode`
WrapMode selects the screen wrapping algorithm used to determine visual line boundaries for line-scoped Readline operations (start, end, kill-start, kill-end).
```go
type WrapMode uint8
```

