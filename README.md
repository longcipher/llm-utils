# llm-utils

[![DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/longcipher/llm-utils)
[![Context7](https://img.shields.io/badge/Website-context7.com-blue)](https://context7.com/longcipher/llm-utils)

![llm-utils](https://socialify.git.ci/longcipher/llm-utils/image?font=Source+Code+Pro&language=1&name=1&owner=1&pattern=Circuit+Board&theme=Auto)

Rust utilities for LLM text processing. Workspace provides shared libraries for cleaning, splitting, and extracting content from text and HTML for use with large language models.

## Pre-commit Hooks

This repository ships a [prek](https://github.com/j178/prek) configuration in
`.pre-commit-config.yaml` for fast, commit-sized checks. It runs:

- file hygiene: trailing whitespace, final newline, merge conflicts, large
  files, YAML/TOML/JSON syntax, broken symlinks, and private keys
- [Kingfisher](https://github.com/mongodb/kingfisher) secret scanning on the
  staged files, with `--no-validate --redact` so the hook stays offline and
  never prints a detected secret
- `typos`, `rumdl`, `cargo fmt --check`, and `cargo clippy -D warnings`

Tests are deliberately excluded: `cargo test` stays in `just test` and CI.
The first Kingfisher run downloads and caches the pinned binary; later runs
reuse it. The auto-download hook needs `bash`, `curl`, and `tar` (`unzip` on
Windows); on Windows use the Bash shipped with Git for Windows.

The hooks call `typos`, `rumdl`, and the project toolchain directly, so run
`just setup` once first. Then install the Git hook once per clone (install
prek with `brew install prek`, `uv tool install prek`, or
`cargo install --locked prek`):

```bash
prek install
```

Run every hook on every tracked file:

```bash
just hooks
```

`repo: builtin` is a prek extension, so this configuration is meant to be
run with prek rather than upstream pre-commit.

## Crates

| Crate | Description |
|-------|-------------|
| [llm-text](crates/llm-text) | Text cleaning, HTML-to-text extraction, URL extraction, and text splitting |
| [opml-protocol](crates/opml-protocol) | OPML 2.0 parsing and generation with serde support |

## llm-text

- **Text Cleaning**: Normalize whitespace, remove citations, strip non-ASCII
- **HTML Extraction**: Convert HTML to structured text using readability algorithms
- **URL Extraction**: Extract and deduplicate URLs from text
- **Text Splitting**: Sentence-level and recursive splitting for chunking

## opml-protocol

- **OPML 2.0 Parsing**: Deserialize OPML XML to Rust structs via `quick-xml` + `serde`
- **OPML 2.0 Generation**: Serialize OPML documents back to XML
- **Builder Pattern**: Ergonomic document construction with `derive_builder`
- **Feed Extraction**: Extract RSS feeds grouped by folder hierarchy

## Usage

### llm-text

```rust
use llm_text::text::TextCleaner;
use llm_text::links::extract_urls;
use llm_text::html::clean_html;

// Clean text
let cleaner = TextCleaner::new().reduce_newlines_to_double_newline();
let clean = cleaner.run("Hello\r\n\r\n\r\nWorld!");

// Extract URLs
let urls = extract_urls("Visit https://example.com or https://rust-lang.org");

// HTML to clean text
let text = clean_html("<html><body><h1>Title</h1><p>Content</p></body></html>")?;
```

### opml-protocol

```rust
use opml_protocol::{Opml, OutlineBuilder};
use std::str::FromStr;

// Parse OPML
let opml = Opml::from_str("<opml version=\"2.0\">...</opml>")?;

// Build OPML
let outline = OutlineBuilder::default()
    .text("Feed".to_string())
    .type_(Some("rss".to_string()))
    .xml_url(Some("https://example.com/feed.xml".to_string()))
    .build()?;
```

## Development

```bash
just format
just lint
just test
just publish-check
```

## License

Apache-2.0
