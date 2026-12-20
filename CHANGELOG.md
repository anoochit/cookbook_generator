# Changelog

## 0.1.3
- Restored hardcoded `toc-depth=2` in `src/main.rs` for EPUB build.
- Bumped crate version to `0.1.3`.

## 0.1.2
- Removed hardcoded `toc-depth` from `src/main.rs`; `epub.yaml` now controls TOC depth.
- Removed dead dependencies: `regex`, `walkdir`, `glob`.
- Added `version` subcommand.
