# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic
Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 0.8.0 - 12-09-2026

### Added

- Code lens support for tasks/workflows without inputs ([#44](https://github.com/stjude-rust-labs/sprocket-vscode/pull/44)).
- Added WDL 1.4 `validation` block support to the TextMate grammar ([#47](https://github.com/stjude-rust-labs/sprocket-vscode/pull/47)).
- Added the WDL 1.4 import forms (`import * from`, `import { ... } from`, and symbolic module paths such as `import openwdl/csvkit`) and the `from` keyword to the TextMate grammar ([#48](https://github.com/stjude-rust-labs/sprocket-vscode/pull/48)).
- Added operator highlighting, including the WDL 1.4 postfix unwrap operator (`x!`), to the TextMate grammar ([#48](https://github.com/stjude-rust-labs/sprocket-vscode/pull/48)).

### Fixed

- Fixed doc comment matching in the WDL TextMate grammar ([#43](https://github.com/stjude-rust-labs/sprocket-vscode/pull/43)).
- Fixed shell code highlighting in the WDL TextMate grammar ([#43](https://github.com/stjude-rust-labs/sprocket-vscode/pull/43)).
- Fixed numeric literal highlighting in the WDL TextMate grammar for hex, `0o` octal, `0b` binary, exponent, and leading- or trailing-dot forms. A leading `-` is now an operator, not part of the literal ([#48](https://github.com/stjude-rust-labs/sprocket-vscode/pull/48)).
- Fixed reserved keywords used as keys or member names (for example, `meta { output: ... }` or `task.meta.import`) being highlighted as keywords or starting a section in the WDL TextMate grammar ([#48](https://github.com/stjude-rust-labs/sprocket-vscode/pull/48)).

## 0.7.0 - 04-02-2026

### Added

- Added support for config reloading without server restarts ([#42](https://github.com/stjude-rust-labs/sprocket-vscode/pull/42)).
- Added `Info`, `Warn`, and `Trace` log levels.

### Changed

- Renamed the following config keys:
  - `sprocket.server.checkForUpdates` -> `sprocket.extension.checkForUpdates`
  - `sprocket.server.maxRetries` -> `sprocket.extension.maxRetries`
  - `sprocket.server.outputLevel` -> `sprocket.server.logLevel`
  - `sprocket.server.lint` -> `sprocket.server.lint.enabled`
- Renamed the `Quiet` log level to `Error`.
- Renamed the `Information` log level to `Debug`.

## 0.6.0 - 01-13-2026

### Added

- Added `enum` keyword support to the TextMate grammar for WDL 1.3+.

## 0.5.0 - 09-26-2025

### Added

- Added option to configure maximum retries for restarting `analyzer`.
- Added bash textmate grammar rules.
- Added comment wrapping document and preamble comments.

## 0.4.0 - 08-12-2025

### Added

- Added automatic retry for Sprocket language server on unexpected termination.

### Fixed

- Rolls back syntax highlighting in `command` blocks to represent multi-line
  template strings
  ([#32](https://github.com/stjude-rust-labs/sprocket-vscode/pull/32))

## 0.3.0 - 10-22-2024

### Added

- Added a feature to automatically install and update `sprocket` from GitHub
  ([#7](https://github.com/stjude-rust-labs/sprocket-vscode/pull/7)).

## 0.2.0 - 08-16-2024

### Revise

- Greatly improves the WDL TextMate grammar
  ([#4](https://github.com/stjude-rust-labs/sprocket-vscode/pull/4)).
- Changes indentation in snippets from spaces to tabs
  ([#5](https://github.com/stjude-rust-labs/sprocket-vscode/pull/5)).

### Documentation

- Multiple updates to the `README.md` and instructions on how to get set up
  using the Sprocket VS Code extension
  ([`295f100`](https://github.com/stjude-rust-labs/sprocket-vscode/commit/295f100194dc577daf044978b562a60ab5e728ae)
  and
  [`c65a65f`](https://github.com/stjude-rust-labs/sprocket-vscode/commit/c65a65f2fd1768d12ae6c6814b6daf29a60311a7)).

## 0.1.0 - 07-29-2024

### Added

- Add the initial implementation of the Sprocket extension
  ([#1](https://github.com/stjude-rust-labs/sprocket-vscode/pull/1)).
