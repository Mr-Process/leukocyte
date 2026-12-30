<div align="center">

<img src="docs/banner.svg" alt="leukocyte — Eight Blood idioms and the rule each stands for." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-facc15?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-facc15?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-facc15?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-facc15?style=flat-square)](https://novaterraventures.digital/leukocyte/)

**Eight Blood idioms and the rule each stands for.**

Site: https://novaterraventures.digital/leukocyte/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

An indexed catalog of Blood idioms you can search by name or by the rule behind it.

![leukocyte running in a terminal](docs/screenshot.png)

## What it does

- `catalog()` holds eight idioms, from `one-writer` to `solve-with-std`, each with a one-line rule.
- `search(query)` returns entries whose name or rule contains the query; an empty query returns all eight.
- `main()` takes an optional query argument and prints one line per hit.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ ./blood_idioms writer
one-writer: one writer or many readers; no lifetime syntax

$ ./blood_idioms
one-writer: one writer or many readers; no lifetime syntax
clone-ladder: copy with .clone() only when the checker asks
...
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=2 passed=2 failed=0 skipped=0 refused=0`

## Originality

The only searchable Blood idiom index that pairs each phrase with the rule behind it.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/leukocyte/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
