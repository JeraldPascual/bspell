<p align="center">
  <img src="./assets/logo.svg" width="96" height="96" alt="bspell logo"> 
</p>

<h1 align="center">bspell <a href="https://builtwithblood.com/p/JeraldPascual/bspell">
  <img src="https://builtwithblood.com/badge/JeraldPascual/bspell" alt="Listed on Built with Blood" />
</a>
</h1>

<p align="center">
  A zero-GC source-code and Markdown spell checker written in <a href="https://blood-lang.org">Blood</a>, inspired by <code>cspell</code>. 
 
</p>

<p align="center">
  <img src="./assets/demo.gif" width="760" alt="bspell terminal demo showing camelCase code spell checking and suggestions">
</p>

> **Early pre-alpha notice:** Blood itself is early pre-alpha (`v0.0.25`) with breaking changes before 1.0.

## Features

- **Code-aware tokenizer:** splits `camelCase`, `PascalCase`, `snake_case`, `kebab-case`, and acronym boundaries (`HTMLParser` -> `HTML`, `Parser`) with exact 1-based `file:line:col` reporting.
- **Noise filtering:** skips URLs, hex literals (`0x...`), binary files, build folders (`.git`, `node_modules`, `dist`, `out`, `.next`, `target`), and optional Markdown fenced code blocks (`--skip-code-blocks`).
- **`cspell.json` / `bspell.json` compatibility:** auto-loads `words`, `ignoreWords`, and `ignorePaths`, plus inline `cspell:ignore`, `cspell:disable-next-line`, and `cspell:disable` / `cspell:enable` comments.
- **Edit-distance suggestions:** `--suggest` computes closest dictionary words via Levenshtein distance (`<= 2`).
- **Multiple output modes:** default `cspell`-style text, `--words-only` sorted list, or `--format json`.
- **Minimal Blood capabilities:** declares `caps: [.Env, .Fs, .Stdio]` only (zero network, zero subprocesses, zero database access).

## Commands & Flags

### CLI Options

| Flag | Default | Description |
| --- | --- | --- |
| `[PATHS]...` | *(stdin)* | Files or directories to check |
| `-c, --config <PATH>` | auto | Path to `bspell.json` or `cspell.json` config file |
| `--words-file <PATH>` | `""` | Newline-separated extra dictionary file (`#` comments allowed) |
| `-w, --word <WORDS>` | `""` | Comma-separated extra allowed words |
| `-f, --format <FMT>` | `text` | Output format: `text` or `json` |
| `--suggest` | `false` | Include up to 3 closest suggestions (`[did you mean: ...]`) |
| `--words-only` | `false` | Print only unique unknown words, sorted alphabetically |
| `--min-length <N>` | `3` | Minimum token length to check |
| `--skip-code-blocks` | `false` | Skip Markdown fenced code blocks (`` ``` ``) |
| `-h, --help` | | Show help message |
| `-V, --version` | | Show version (`0.1.0`) |

### Environment Variables

| Variable | Description |
| --- | --- |
| `BSPELL_DICT` | Optional path to a default English word list (e.g. `dictionaries/en.txt`). Also auto-loads `./dictionaries/en.txt` when run from a folder containing it. |

### Inline Directives

- `// cspell:ignore foo bar` (or `bspell:ignore`)
- `// cspell:disable-next-line` (or `bspell:disable-next-line`)
- `// cspell:disable` / `// cspell:enable` (or `bspell:disable` / `bspell:enable`)

### Exit Codes

- `0` — no unknown words found
- `1` — one or more unknown words found
- `2` — usage, I/O, UTF-8, or JSON config error

### Development Commands

```sh
blood check                  # type, ownership, and capability check
blood lint                   # style and trap checks
blood test --engine vm       # run unit & pipeline tests in the VM
blood build -o bspell.exe    # build native Windows binary (omit .exe on POSIX)
```

## Benchmark (Measured Locally)

Tested on Windows x86-64 (`blood 0.0.25`, Clang/LLD 22.1.3), native `bspell.exe` (**840.5 KB**) with `dictionaries/en.txt` (9,894 common English words, MIT):

| Workload | Result |
| --- | --- |
| `bspell README.md src --skip-code-blocks --words-only` (small web repo) | **31.6 ms** median (5 runs, incl. dictionary load + process startup) |

## Usage

```sh
# Check files or directories
bspell src/ README.md

# Include suggestions and skip Markdown code fences
bspell README.md --suggest --skip-code-blocks

# Print unique unknown words for seeding cspell.json
bspell src/ --words-only

# JSON output for CI scripts
bspell src/ --format json
```
