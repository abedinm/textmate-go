# textmate-go

VS Code's syntax highlighting engine in pure Go.

`textmate-go` is a port of Microsoft's
[`vscode-textmate`](https://github.com/microsoft/vscode-textmate). It reads the
same TextMate grammars that VS Code, Shiki, and Sublime Text use, and produces
the same tokens and scopes. Use it to highlight code in an editor, a terminal
UI, a static site generator, a game engine, or anything else written in Go.

- **Exact output.** Token text and scope stacks are continuously checked
  against vscode-textmate.
- **Built for editors.** `Document` re-tokenizes only what an edit changed and
  stops as soon as the state converges with the old text.
- **124 languages included, or none.** The optional `grammars` package embeds
  license-reviewed grammars. Skip it and load your own `.tmLanguage.json`
  files instead.
- **No CGO.** No Oniguruma, no WebAssembly. `CGO_ENABLED=0` builds work
  everywhere Go does.
- **Safe on hostile input.** Size and time limits bound work on minified or
  generated files.

Go 1.25 or newer is required. The API may still change before a stable
release.

## Contents

- [Installation](#installation)
- [Quick start](#quick-start)
- [Core concepts](#core-concepts)
- [Recipes](#recipes)
  - [Highlight a file in the terminal](#highlight-a-file-in-the-terminal)
  - [Choose a grammar](#choose-a-grammar)
  - [Bring your own grammar](#bring-your-own-grammar)
  - [Highlight an editable buffer](#highlight-an-editable-buffer)
  - [Style tokens](#style-tokens)
  - [Limit work on untrusted input](#limit-work-on-untrusted-input)
  - [Inspect regex diagnostics](#inspect-regex-diagnostics)
- [Concurrency](#concurrency)
- [Binary size](#binary-size)
- [Embedded grammars](#embedded-grammars)
- [Used by](#used-by)
- [Regex compatibility](#regex-compatibility)
- [Performance](#performance)
- [Verification](#verification)
- [Development](#development)

## Installation

```sh
go get github.com/eugenioenko/textmate-go@latest
```

## Quick start

```go
package main

import (
	"log"

	textmate "github.com/eugenioenko/textmate-go"
	"github.com/eugenioenko/textmate-go/grammars"
)

func main() {
	registry := textmate.NewRegistry(textmate.RegistryOptions{
		LoadGrammar: grammars.Load,
	})
	defer registry.Dispose()

	grammar, err := registry.LoadGrammar(grammars.ScopeForFilename("main.go"))
	if err != nil {
		log.Fatal(err)
	}

	var state *textmate.StateStack
	for _, line := range []string{"package main", `const message = "hello"`} {
		result := grammar.TokenizeLine(line, state)
		for _, token := range result.Tokens {
			log.Printf("%d:%d %s %v", token.Start, token.End, token.Category(), token.Scopes)
		}
		state = result.RuleStack
	}
}
```

Output for the first line:

```text
0:7 keyword [source.go keyword.package.go]
7:8 plain [source.go]
8:12 type [source.go entity.name.type.package.go]
```

## Core concepts

| Type | What it is |
| --- | --- |
| `Registry` | Loads grammars by scope name through your `LoadGrammar` callback and resolves the grammars they include, such as CSS and JavaScript inside HTML. Create one per application. |
| `Grammar` | A compiled grammar. Rules and regexes compile lazily on first use. |
| `StateStack` | The tokenizer state at the end of a line. Pass `nil` for the first line, then pass each line's `RuleStack` into the next. Immutable and reusable. |
| `Token` | One span of a line. `Start` and `End` are **rune offsets**, not byte offsets. `Scopes` runs from the root scope to the most specific. |
| `Document` | An editable list of lines that keeps states and tokens cached across edits. |
| `TokenCategory` | A coarse, theme-neutral class (comment, string, keyword, and so on) derived from a token's scopes. |

Tokens always cover the whole line with no gaps, so concatenating
`line[token.Start:token.End]` over the tokens rebuilds the line. Because offsets
count runes, slice a `[]rune` of the line, not the string.

## Recipes

### Highlight a file in the terminal

A complete program that prints a file with ANSI colors. It reads one line at a
time and carries the state forward, which is all a one-pass highlighter needs.

```go
package main

import (
	"bufio"
	"fmt"
	"log"
	"os"

	textmate "github.com/eugenioenko/textmate-go"
	"github.com/eugenioenko/textmate-go/grammars"
)

var colors = map[textmate.TokenCategory]string{
	textmate.TokenCategoryComment:  "\x1b[90m",
	textmate.TokenCategoryString:   "\x1b[32m",
	textmate.TokenCategoryNumber:   "\x1b[35m",
	textmate.TokenCategoryKeyword:  "\x1b[34m",
	textmate.TokenCategoryFunction: "\x1b[33m",
	textmate.TokenCategoryType:     "\x1b[36m",
}

func main() {
	path := os.Args[1]
	file, err := os.Open(path)
	if err != nil {
		log.Fatal(err)
	}
	defer file.Close()

	registry := textmate.NewRegistry(textmate.RegistryOptions{LoadGrammar: grammars.Load})
	defer registry.Dispose()

	scope := grammars.ScopeForFilename(path)
	if scope == "" {
		log.Fatalf("no grammar for %s", path)
	}
	grammar, err := registry.LoadGrammar(scope)
	if err != nil {
		log.Fatal(err)
	}

	var state *textmate.StateStack
	scanner := bufio.NewScanner(file)
	for scanner.Scan() {
		line := []rune(scanner.Text())
		result := grammar.TokenizeLine(string(line), state)
		for _, token := range result.Tokens {
			text := string(line[token.Start:token.End])
			if color, ok := colors[token.Category()]; ok {
				fmt.Print(color, text, "\x1b[0m")
			} else {
				fmt.Print(text)
			}
		}
		fmt.Println()
		state = result.RuleStack
	}
	if err := scanner.Err(); err != nil {
		log.Fatal(err)
	}
}
```

### Choose a grammar

The `grammars` package maps file names, language IDs, and Markdown code fence
labels to scope names:

```go
grammars.ScopeForFilename("main.go")   // "source.go"
grammars.ScopeForFilename("Makefile")  // "source.makefile"
grammars.ScopeForFilename("notes.xyz") // "" (no grammar)

info, ok := grammars.InfoForAlias("py") // a code fence label: ```py
if ok {
	grammar, err := registry.LoadGrammar(info.ScopeName) // "source.python"
	_ = grammar
	_ = err
}
```

`InfoForID`, `InfoForScope`, and `InfoForFilename` return the same
`GrammarInfo`, with the display name, aliases, and file types. `Infos()` lists
every embedded grammar, which is handy for a language picker.

`Registry.LoadGrammar` returns an error when no grammar exists for a scope, so
check for an empty scope name first when the file type may be unknown.

### Bring your own grammar

The engine does not depend on the `grammars` package. If you need one or two
languages, or grammars that are not bundled, load them yourself and the 124
embedded grammars stay out of your binary:

```go
files := map[string]string{
	"source.lua": "lua.tmLanguage.json",
}

registry := textmate.NewRegistry(textmate.RegistryOptions{
	LoadGrammar: func(scopeName string) (*textmate.RawGrammar, error) {
		path, ok := files[scopeName]
		if !ok {
			return nil, nil
		}
		data, err := os.ReadFile(path)
		if err != nil {
			return nil, err
		}
		return textmate.ParseRawGrammar(data)
	},
})
defer registry.Dispose()

grammar, err := registry.LoadGrammar("source.lua")
```

The loader receives a scope name and returns the parsed grammar, or `nil, nil`
when it has none. Grammars that include other languages, such as Markdown code
blocks or `<script>` in HTML, ask the loader for those scopes too. A missing
included grammar is not an error: that region is simply left unhighlighted.
Grammars can come from disk, `embed.FS`, a network fetch, or a VS Code
extension's `syntaxes/` folder. `ParseRawGrammar` accepts the JSON form of a
TextMate grammar.

To add your own grammars on top of the bundled set, fall back to
`grammars.Load`:

```go
LoadGrammar: func(scopeName string) (*textmate.RawGrammar, error) {
	if path, ok := files[scopeName]; ok {
		data, err := os.ReadFile(path)
		if err != nil {
			return nil, err
		}
		return textmate.ParseRawGrammar(data)
	}
	return grammars.Load(scopeName)
},
```

### Highlight an editable buffer

Re-tokenizing a whole file after every keystroke is too slow for large files.
`Document` keeps the state of every line, re-tokenizes from the first edited
line, and stops once the new state matches the old one. Tokenization is lazy:
`Line(i)` only does the work needed to reach line `i`.

```go
document := textmate.NewDocument(grammar, textmate.DocumentOptions{})
document.SetLines([]string{
	`def greet(name):`,
	`    return "hello " + name`,
})

// Replace lines [0, 1) with two lines. Opening a docstring turns
// everything after it into a string.
if err := document.ReplaceLines(0, 1, []string{`'''`, `def greet(name):`}); err != nil {
	log.Fatal(err)
}

for i := 0; i < document.Len(); i++ {
	line, _ := document.Line(i)
	for _, token := range line.Tokens {
		fmt.Printf("line %d [%d,%d) %s\n", i, token.Start, token.End, token.Category())
	}
}
```

Ranges are half-open, so `ReplaceLines(3, 3, lines)` inserts before line 3 and
`ReplaceLines(3, 5, nil)` deletes lines 3 and 4. When rendering, ask only for
the visible lines. Returned results are read-only and stay valid after later
edits.

The [usage guide](docs/usage.md#editable-documents) covers the cache, state
identity, and time-limited retries.

### Style tokens

textmate-go produces scopes, not colors. There are two ways to turn them into
styles:

- **Categories.** `token.Category()` returns one of about 20 classes, such as
  `TokenCategoryComment`, `TokenCategoryString`, `TokenCategoryKeyword`,
  `TokenCategoryFunction`, `TokenCategoryType`, `TokenCategoryInserted`, and
  `TokenCategoryDeleted`. Map each to a style in your own theme. This is what
  most terminal UIs need. `textmate.ClassifyScopes` classifies a raw scope
  list the same way.
- **Your own theme resolver.** For VS Code themes, match `token.Scopes`
  against the theme's scope selectors. textmate-go does not include a theme
  resolver.

Either way, cache the result per scope stack. Equal scope lists from one
grammar share a single `*ScopeStack` pointer, so it works as a map key without
hashing strings:

```go
styles := map[*textmate.ScopeStack]Style{}

style, ok := styles[token.ScopeStack]
if !ok {
	style = resolve(token.Scopes)
	styles[token.ScopeStack] = style
}
```

`Style` and `resolve` stand for your own types. Treat `token.Scopes` as
read-only, because tokens share it.

### Limit work on untrusted input

A minified bundle or a generated file can have a single line many megabytes
long. Set limits so one line cannot stall your program:

```go
result := grammar.TokenizeLineWithOptions(line, state, textmate.TokenizeOptions{
	MaxLineBytes: 20_000,
	TimeLimit:    5 * time.Millisecond,
})
if result.Stopped {
	log.Printf("stopped at rune %d: %s", result.StoppedAt, result.StoppedReason)
}
```

A line over a size limit is not parsed: it gets one token with the incoming
scopes, and the state passes through unchanged. A line that runs out of time
keeps the tokens found so far, and the rest of the line becomes one token with
the scopes in effect at that point. `DocumentOptions.TokenizeOptions`
applies the same limits to a `Document`. See
[tokenization limits](docs/usage.md#tokenization-limits) for the details.

### Inspect regex diagnostics

Some grammars use Oniguruma regex syntax that has no Go equivalent. A pattern
that fails to compile, panics, or times out is skipped instead of breaking the
whole grammar. To find out which ones:

```go
for _, diagnostic := range grammar.Diagnostics() {
	log.Printf("%+v", diagnostic)
}
```

Compilation is lazy, so diagnostics appear only after the affected rules have
been used. A few skipped patterns are normal, even in embedded grammars; check
them when a grammar you added highlights something wrong.

## Concurrency

- `Registry` is safe for concurrent use. Share one per application.
- `Grammar` is safe for concurrent use, but calls are serialized because
  compiled rules keep scanner caches. To tokenize in parallel, use one
  `Registry` per goroutine.
- `Document` methods are safe for concurrent use.
- `StateStack`, `ScopeStack`, and returned line results are immutable.
- States belong to the grammar that produced them. Never pass a state from one
  grammar to another.

## Binary size

Measured with `CGO_ENABLED=0 go build -trimpath -ldflags='-s -w'` on
Linux/amd64:

| Program | Stripped size | Added |
| --- | ---: | ---: |
| Hello world | 1.5 MB | |
| Engine with one inline grammar | 3.2 MB | +1.7 MB |
| Engine plus the `grammars` package | 4.0 MB | +0.8 MB |

Grammars are stored gzipped and decompressed on first use, so unused languages
cost only disk space, not memory.

## Embedded grammars

The optional `grammars` package embeds 124 license-reviewed grammar roots plus
one MIT support grammar used for Markdown's inline HTML.

- **A-D:** ActionScript, AutoHotkey, Angular HTML, Assembly, AWK, Ballerina,
  Batch File, BibTeX, Bicep, C, C3, Chapel, Clojure, CMake, COBOL,
  CoffeeScript, Common Lisp, Rocq, C++, Crystal, C#, CSS, CSV, D, Dart,
  Desktop, Diff, Dockerfile, and dotEnv.
- **E-H:** Elixir, Elm, Erlang, Fennel, Fish, F#, GDScript,
  Gherkin, Git Commit, Gleam, Go, GraphQL, Groovy, Handlebars, Haskell,
  Haxe, HashiCorp HCL, HLSL, HTML, HTTP, and Hy.
- **I-M:** INI, Java, JavaScript, Jinja, JSON, JSON with Comments, Jsonnet,
  JSX, Julia, KDL, Kotlin, Lean 4, Less, Lua, Makefile, Markdown, Mojo, and
  MoonBit.
- **N-R:** Nix, nushell, Objective-C, Objective-C++, OCaml, Odin, OpenSCAD,
  Pascal, Perl, PHP, PL/SQL, PowerQuery, PowerShell, Protocol Buffer 3, Puppet,
  Python, QML, R, Windows Registry Script, reStructuredText, Ruby, and Rust.
- **S-Z:** SAS, Sass, Scala, Scheme, SCSS, Shell, Shell Session, GNU Smalltalk,
  Solidity, SQL, Stylus, Svelte, Swift, SystemVerilog, Systemd Units,
  Terraform, TeX, TOML, TSX, Twig, TypeScript, Typst, V, Vala, Visual Basic,
  Verilog, VHDL, Vim Script, Vue, WebAssembly, WGSL, XML, YAML, and Zig.

Canonical IDs, aliases, filename mappings, scopes, source revisions, and
licenses are listed in [`grammars/MANIFEST.md`](grammars/MANIFEST.md).
[`grammars/README.md`](grammars/README.md) explains how the set was chosen and
how to regenerate it. GPL-licensed grammars are excluded.

## Used by

- [ttt](https://github.com/eugenioenko/ttt), a terminal text editor
- [vl](https://github.com/foursmith/vl), a terminal code viewer and editor
- [Onix](https://github.com/onix-engine/onix), a 2D and 3D game engine
- [Pencode](https://github.com/pencode-labs/pencode), a desktop code editor
  built on Onix

Using textmate-go? Open a pull request to add your project.

## Regex compatibility

TextMate grammars need lookbehind, backreferences, and position-sensitive
anchors that Go's RE2-based `regexp` package cannot provide. textmate-go uses
`github.com/eugenioenko/regexp2/v2`, a maintained fork of
[`regexp2`](https://github.com/dlclark/regexp2) with a text-free capture-index
API and TextMate-oriented search optimizations. It has its own module path, so
you get it as a normal dependency with no `replace` directive.

Oniguruma-only syntax is translated before compilation. Anything that still
cannot compile is reported through `grammar.Diagnostics()` instead of failing.

## Performance

Warm line-by-line tokenization from `make bench-compare-extended`, in
microseconds per line, using the fastest of five Linux/amd64 runs with Go
1.25.1 on an AMD Ryzen 7 6800H. The textmate-go column was measured on
2026-10-06 with regexp2 v2.8.2; the vscode-textmate and Chroma columns are from
2026-09-25 on the same machine. Ratios below 1 mean textmate-go is faster.

Chroma starts each line from its root state, so its column is a throughput
reference rather than an equivalent incremental result.

| Case | textmate-go | allocs/line | vscode-textmate | Chroma | vs JS | vs Chroma |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TSX | 19.8 | 24.0 | 20.8 | 17.1 | 0.95x | 1.16x |
| HTML | 19.7 | 37.4 | 26.0 | 5.2 | 0.76x | 3.78x |
| Go | 8.0 | 17.9 | 14.0 | 20.3 | 0.57x | 0.39x |
| Markdown | 15.0 | 19.3 | 15.3 | 19.1 | 0.98x | 0.79x |
| TypeScript | 60.1 | 36.6 | 58.2 | 26.3 | 1.03x | 2.29x |
| JavaScript | 52.2 | 36.2 | 64.3 | 26.7 | 0.81x | 1.95x |
| CSS | 23.3 | 31.9 | 74.0 | 11.2 | 0.31x | 2.08x |
| JSON | 7.9 | 29.4 | 7.6 | 9.3 | 1.04x | 0.85x |
| Python | 34.1 | 34.2 | 48.4 | 53.6 | 0.70x | 0.64x |
| Rust | 17.2 | 26.5 | 31.2 | 29.7 | 0.55x | 0.58x |
| Java | 42.0 | 30.8 | 38.9 | 35.5 | 1.08x | 1.18x |
| C++ | 164.1 | 67.8 | 158.0 | 45.0 | 1.04x | 3.65x |
| Ruby | 25.2 | 25.9 | 59.0 | 62.6 | 0.43x | 0.40x |
| Shell | 25.1 | 42.7 | 31.8 | 23.0 | 0.79x | 1.09x |
| C# | 24.3 | 24.7 | 24.9 | 14.1 | 0.98x | 1.73x |
| PHP | 13.1 | 18.6 | 24.6 | 10.9 | 0.53x | 1.20x |
| SQL | 11.8 | 15.2 | 41.9 | 25.5 | 0.28x | 0.46x |
| YAML | 8.2 | 17.8 | 11.2 | 7.7 | 0.73x | 1.07x |
| Haskell | 6.3 | 15.2 | 9.0 | 7.2 | 0.70x | 0.88x |
| Vue | 21.0 | 31.2 | 28.6 | 14.9 | 0.74x | 1.41x |

textmate-go is faster than vscode-textmate in sixteen of the twenty cases and
within 8% in the other four: TypeScript, JSON, Java, and C++. See
[`benchmarks/README.md`](benchmarks/README.md) for the method and corpus, and
[`docs/performance-baseline.md`](docs/performance-baseline.md) for the earlier
Phase 4 baseline.

## Verification

The GitHub Actions merge gate runs on pull requests, `main`, version tags, and
manual dispatches. A green required check covers:

- formatting, vet, lint, generated-file cleanliness, pure-Go builds, unit
  tests, race tests, and a bounded fuzz run;
- all 101 upstream tokenization tests against vscode-textmate and textmate-go;
- exact differential tokenization across the real-file corpus and deterministic
  edit, splice, and UTF-8 fuzz cases;
- upstream theme tests, 72 theme scope differentials, and 72 isolated golden
  fixtures across 14 themes;
- standalone tokenization of all 166 embedded corpus files, plus parsing and
  loading all 260 pinned source grammars and scanning their 34,698 regex fields;
- base-versus-PR performance results for all 20 benchmark cases, posted as one
  updated PR comment.

Benchmark timing is informational because shared runners are noisy. Correctness,
corpus, and benchmark execution failures block the merge.

See [`conformance/README.md`](conformance/README.md) for commands and oracle
behavior, [`grammars/README.md`](grammars/README.md) for updating the grammar
report golden file, and [`benchmarks/README.md`](benchmarks/README.md) for local
benchmark reproduction and CI comment behavior.

## Development

```sh
make test
make bench
make bench-compare
make bench-compare-extended
make lint
CGO_ENABLED=0 go build ./...
```

`make bench-compare` needs a compiled vscode-textmate checkout and the
conformance harness dependencies. See
[`benchmarks/README.md`](benchmarks/README.md) for setup and options.

Pinned revisions used by development and conformance testing:

- `vscode-textmate`: `fbe49961ab8077e587fdf5282019655ae69e5f9e`
- `textmate-grammars-themes`: `37edd1b26f18838050661d912334aba0ca7f4931`
- `gopher-textmate`: `ce2b42e5386c93ae781add9df2e6328338b06f9e`
- `regexp2`: maintained fork `github.com/eugenioenko/regexp2/v2`, release
  `v2.8.1`, based on upstream v2.8.0 commit
  `9d0d2ffe88a8b90012f7979ec85424e46d5ef48f`

See [`plan.md`](plan.md) for implementation phases and conformance goals.

## Acknowledgments and thanks

This project would not exist without Microsoft's
[`vscode-textmate`](https://github.com/microsoft/vscode-textmate), whose
implementation defines the behavior that this Go port follows, and Shiki's
[`textmate-grammars-themes`](https://github.com/shikijs/textmate-grammars-themes),
which provides the pinned grammar corpus, source provenance, and license
metadata used to build the optional embedded grammar package. Thanks also to
the language-extension and grammar authors whose work is collected there.

The tokenizer relies on the work behind
[`regexp2`](https://github.com/dlclark/regexp2) for the regular-expression
features TextMate grammars require. Microsoft's
[`vscode-oniguruma`](https://github.com/microsoft/vscode-oniguruma) provides an
essential compatibility oracle. We are grateful to all of these projects and
their contributors.

The Microsoft MIT license for vscode-textmate is reproduced in
[`THIRD_PARTY_NOTICES`](THIRD_PARTY_NOTICES).

## License

MIT. See [`LICENSE`](LICENSE).
