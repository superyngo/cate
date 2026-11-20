# Glossary

**Encoding detection**:
The priority order `cate` uses to decide a file's text encoding: BOM/UTF-8 first (if the file has
a BOM or is valid UTF-8), then the encoding passed with `-e/--encoding`, then the system default
encoding as a last resort. Implemented by `detect_encoding` in `encoder.rs`.
_Avoid_: Encoding autodetection, charset detection.

**Theme**:
A `syntect` color scheme applied to highlighted output, selected with `--theme <THEME>` (default
`base16-eighties.dark`). The full set is enumerable at any time with `--list-themes`.
_Avoid_: Color scheme, style.

**Syntax**:
A language's highlighting definition, auto-detected from the file extension or set explicitly
with `-l/--language`. The full set is enumerable at any time with `--list-syntaxes`.
_Avoid_: Language (used interchangeably in the CLI help text, but prefer Syntax here), grammar.

**Line numbers**:
The optional `-n/--number` display mode that prefixes each output line with its line number.
_Avoid_: Line numbering, gutter.

**Debug mode**:
The `--debug` flag, which prints the encoding-detection steps that led to the chosen encoding
instead of (or alongside) the file contents.
_Avoid_: Verbose mode, trace mode.
