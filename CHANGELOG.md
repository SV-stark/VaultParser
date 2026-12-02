# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.0] - 2026-12-02

### Fixed
- **Multi-Page Manual Edits & Row Deletions**: Fixed `saveLocalCellEdit` and `deleteRow` in the Web UI (`static/app.js`) to key overrides by `row.page` rather than `currentPage`, so editing or deleting rows from any page in the preview table applies accurately.
- **Header-Only Bank Preset Detection**: Restricted `detect_preset_from_doc` to the top 35% of page 1 so bank names appearing in transaction narrations do not trigger false-positive preset matches.
- **Whole-Token Footer Filtering**: Updated `is_footer_like` in `extract_from_file` to match whole tokens (`"page"`, `"continued"`, `"b/f"`, `"c/f"`) and multi-word phrases (`"carried forward"`, `"brought forward"`), preventing continuation narrations containing substrings like `"webpage"` from being dropped before multi-line merging.
- **Extended Date Parsing**: Added `%d.%m.%Y`, `%d-%B-%Y`, and `%d %B %Y` support to `config::parse_date` for consistent date-range filtering.

### Changed
- **Parser Hot-Loop Optimizations**: Added running `y_sum` to `GroupedRow` for $O(1)$ Y-mean updates, backward early-break row clustering on Y-sorted words, and per-page `bounds` allocation in `extract_from_file`.
- **Parallel Batch Extraction (`vpcli`)**: Parallelized `run_batch_extraction` across up to 8 worker threads using `std::thread::scope` while preserving deterministic output order.
- **Debounced & Abortable Web UI Conversions**: Added `buildConversionFormData` and `debouncedTriggerConversion` (with `AbortController`) in `static/app.js` to avoid redundant `/api/convert` uploads during slider and guide drags.

### Security
- **Web API Error Mapping & Safe Downloads**: Mapped client/input errors (`InvalidConfig`, `PasswordError`, `ScannedPdf`, `JsonError`) to HTTP `422 Unprocessable Entity` in `src/main.rs`, and sanitized/quoted `Content-Disposition` filenames.
- **XSS-Safe Table Headers & Blob Cleanup**: Replaced `innerHTML` interpolation of `colMappings` in `renderPreviewTable` with `document.createTextNode` / `textContent`, and revoked `URL.createObjectURL` handles after downloads.

## [0.5.2] - 2026-11-13

### Added
- **Single-Pass Layout Detection API**: Added `detect_layout_from_file`, `detect_layout_from_bytes`, and `DetectedLayout` to detect bank presets, column guides, header mappings, and trim parameters in a single PDF parse pass (avoiding opening and decrypting encrypted statements three separate times in `/api/detect` and `vpcli` `auto` mode).
- **Single-Column `Amount` + `Dr/Cr` Reconciliation & Export**: Added `detect_drcr_indicator` and `extract_row_debit_credit` to support running-balance reconciliation, QIF export, and CLI statement summaries for single-amount-column bank statements (such as Kotak Mahindra Bank, indusind/federal variants, or statements using a separate `Dr/Cr` indicator column or inline `Cr`/`Dr` suffixes).
- **Web UI Parity Controls**:
  - Added **Auto-Categorize** toggle (`categorize`), **Date Range** filters (`from_date` / `to_date`), and **PDF Password** input directly in the Web UI sidebar.
  - Added **Save Preset** and **Load Preset** buttons in the Web UI to export or import custom `ExtractionConfig` JSON preset files.
  - Added **JSON** ledger download button (`format = "json_export"`) to the Web UI alongside `.xlsx`, `.csv`, `.tsv`, and `.qif`.
  - Added `Dr / Cr` (`dr_cr`) column mapping option in the Web UI and automatic header inference in `detect_column_mappings`.

### Changed
- **Integer-Paise Monetary Arithmetic**: Updated `compute_column_totals`, `reconcile_running_balance`, and `vpcli` summary totals to accumulate currency amounts in integer paise (`i64`, `(val * 100.0).round() as i64`) to eliminate IEEE-754 floating-point drift on long multi-page ledgers.
- **Unified Running Balance Check**: Consolidated the duplicate chronological-only balance continuity check in `extract_from_file` with `exporter::reconcile_running_balance`, and updated out-of-sequence date diagnostics to auto-detect chronological vs. reverse-chronological statement ordering.
- **Single-Pass Word Extraction per Page**: Eliminated redundant per-page `extract_words` scan in `extract_from_file`.
- **Dynamic CLI Preset Menu**: Updated the interactive `vpcli` wizard and error hints to build preset lists dynamically from `BankPreset::all()` so all 22 built-in bank presets are selectable.
- **Complete `/api/presets` Payload**: Extended `/api/presets` and `/api/detect` to return `y_tolerance`, `y_top_trim`, `y_bottom_trim`, `merge_multi_line`, `filter_only_date`, and `filter_only_amount` so selecting a preset in the Web UI applies its vertical clustering tolerance and trim parameters.
- Migrated `ExtractorError` to `thiserror = "2"`.

### Fixed
- **100% Offline Web UI**: Removed external Google Fonts stylesheet requests from `static/index.html` so the Web UI loads with zero external network calls in offline environments.

### Security
- Redacted `pdf_password` in `ExtractionConfig`'s `std::fmt::Debug` implementation to prevent accidental credential leakage in logs.
- Scoped temporary decrypted PDF files to a dedicated `vaultparser` temp subdirectory with restrictive `0600` file permissions on Unix systems and explicit multipart error handling in the Web UI server.

## [0.5.1] - 2026-10-26

### Fixed
- Declared `rust-version = "1.88"` in `Cargo.toml` so MSRV-aware dependency resolution skips newer `aes`/`pdfsink-rs` releases that require Rust 1.89+/1.97+. This allows `cargo install`/`cargo binstall` (without `--locked`) to resolve to the MSRV-compatible dependency set already recorded in `Cargo.lock`.

## [0.5.0] - 2026-10-26

### Added
- **Running Balance Reconciliation Engine**: Automated audit check validating the ledger formula ($\text{Balance}_n = \text{Balance}_{n-1} - \text{Debit}_n + \text{Credit}_n$) across consecutive transaction rows with auto-detection of chronological vs reverse-chronological ordering.
- **5 New Indian Bank Presets**: Out-of-the-box column boundaries and mappings for Federal Bank (`federal`), Central Bank of India (`cbi`), Bandhan Bank (`bandhan`), RBL Bank (`rbl`), and Punjab & Sind Bank (`psb`).
- **QIF (Quicken Interchange Format) Exporter**: Direct `.qif` export support across library, CLI, and Web UI for importing into personal finance software (GnuCash, Firefly III, YNAB).
- **In-Memory Byte Layout Extraction**: Added `detect_column_guides_from_bytes`, `detect_preset_from_bytes`, and `detect_column_mappings_from_bytes` for zero-disk-I/O in-memory processing.
- **Scanned PDF Detection**: Early detection and error reporting (`ExtractorError::ScannedPdf`) when a multi-page PDF contains no selectable text characters.
- **Real-Time Web UI Search & Audit Badging**: Live text search filter across preview rows and visual balance reconciliation audit badges with smooth scroll-to-mismatch navigation.
- **CLI Statement Summary Report**: Summary box output in `vpcli` displaying date range, total debit/credit sums, transaction counts, and balance audit statistics.
- **Stale Temp File Cleanup**: Automated cleanup of orphaned temporary PDF files on server startup.

### Changed
- Aligned dependency versions in `Cargo.lock` with MSRV requirements.
- Formatted entire repository with `cargo fmt`.

## [0.4.0] - 2026-10-14

### Added
- Added dedicated `Ujjivan` (Ujjivan Small Finance Bank) preset, wired into CLI wizard, `FromStr`, preset listing, and bank-name auto-detection.
- Added `detect_column_mappings()` to infer column semantics (date, value date, description, debit, credit, balance) for unknown statements.
- Added automatic table-header and page-footer row detection during extraction.
- Added non-fatal diagnostics: balance continuity mismatches, out-of-sequence dates, and possible duplicate rows.
- Added support for `Sept`/`Sept.` month tokens, ordinal date suffixes (`1st`, `2nd`, ...), and extra date formats.

### Fixed
- Fixed `y_top_trim` removing the top half of every page for bank templates whose transaction tables start near the top of the page (major under-extraction fix).
- Fixed date-range filtering silently dropping rows whose dates could not be parsed.
- Fixed column assignment to use horizontal overlap with column bands instead of midpoint only.
- Fixed PDF decryption fallback so blank/scanned documents no longer trigger unnecessary `lopdf` decryption.
- Fixed cross-page transaction narration carryover for continuation-only rows.
- Fixed amount parsing for Indian/European decimal conventions, trailing minus signs, and common zero spellings (`Nil`, `N/A`, `-`).
- Fixed row clustering so clustered rows keep their vertical span within `y_tolerance`, preventing adjacent-line absorption.
- Fixed CI: the RKS fixture-dependent test now skips when the PDF is absent, and CodeQL SARIF upload was upgraded to `github/codeql-action/upload-sarif@v4`.

### Changed
- Unknown-bank `auto` mode now uses header-text column mapping inference and date-first defaults.
- Cell normalization removes control characters and collapses whitespace runs.
- Updated `.gitignore` to ignore PDFs, XLSX, TSV, CSV, and Python cache artifacts.

## [0.3.9] - 2026-10-14

### Changed
- Updated dependencies via `cargo update`, including `pdfsink-rs 0.2.20` / `clark-pdf-extract 0.12.1`.
- Improved row clustering to keep each clustered row's vertical span within `y_tolerance`.
- Improved cell normalization by removing control characters and collapsing whitespace runs.
- Improved unknown-bank auto mode by inferring column mappings from first-page header text.
- Improved date parsing for ordinal suffixes and additional formats.
- Improved amount parsing for Indian/European decimal conventions and common zero spellings.
- Added lightweight header/footer-row detection during extraction.
- Added balance continuity, out-of-sequence date, and duplicate-row diagnostics.

### Fixed
- Fixed date-range filtering so rows with unparsable dates are retained rather than silently dropped.
- Fixed month normalization for `Sept` / `Sept.`.
- Fixed column assignment to use horizontal overlap rather than midpoint alone.
- Fixed encryption fallback so blank/scanned PDFs do not trigger unnecessary `lopdf` decryption.
- Fixed cross-page transaction narration carryover for continuation-only rows.

## [0.3.8] - 2026-10-04

### Fixed
- Fixed the web dashboard's **Copy TSV** button throwing `ReferenceError: pdfPassword is not defined`. `pdfPassword` was read but never declared, and `app.js` runs as an ES module (implicit strict mode), so the handler aborted before ever calling the backend.
- Fixed the web dashboard forwarding **no PDF password** on live preview (`/api/convert` JSON) and on CSV/TSV/XLSX export, so encrypted statements rendered but could not be previewed or exported. Password is now sent on every conversion request.
- Fixed **preset drift between the Rust backend and the web UI**: `yes` (last guide `0.86` → `0.85`), `idfc` (guides were a duplicate of the `yes` set → `[0.11, 0.40, 0.54, 0.68, 0.82]`), and `indusind` (guides `[0.10, 0.22, 0.55, 0.68, 0.80]` → `[0.12, 0.44, 0.56, 0.70, 0.84]`, plus `chq_no`/`description` mapping order corrected). The UI silently mis-parsed these three banks while the CLI stayed correct.
- Fixed `tracing_subscriber` logging to **stdout**, which corrupted binary payloads. `vpcli <pdf> <bank> --format xlsx` without an output path failed with `Utf8Error: invalid utf-8 sequence`, and even after the encoding fix the leading log lines made the redirect an invalid ZIP. Both `vaultparser` and `vpcli` now write diagnostics to stderr.
- Fixed row clustering in `extract_from_file` to attach each word to the **nearest** row anchor within `y_tolerance` instead of the first anchor found in insertion order. Previously a word was pulled into the preceding row whenever two consecutive anchors sat closer together than `y_tolerance` (e.g. anchors at 100 and 106 with tolerance 6 stole a word at y=105.5). Verified byte-identical output on the bundled HDFC and HPGB statements.
- Fixed the interactive wizard advertising `Select option (1-17)` while offering 18 choices.

### Changed
- The web UI now hydrates its preset table from the native `GET /api/presets` endpoint at startup, so the Rust `BankPreset` definitions are the single source of truth and can no longer silently drift.
- Hoisted `from_date`/`to_date` parsing out of the per-row filter loop in `extract_from_file`, removing two redundant `chrono` parses for every row on every page.
- Emit a warning when `from_date`/`to_date` are supplied but no column is mapped to `date`, instead of silently ignoring the filter.
- Documented `exporter::export_to_csv` correctly. Its rustdoc and doctest were attached to the private `compute_column_totals` helper, leaving the public `export_to_csv` undocumented on docs.rs.
- Declared browser globals in `.oxlintrc.json` (`env: browser, es2024`). ~130 `no-undef` false positives on `document`/`fetch`/`FormData`/etc. were drowning out the genuine `pdfPassword` defect.
- Updated dependencies in `Cargo.lock` to latest semver-compatible versions.
- Ran `cargo fmt`.

## [0.3.7] - 2026-09-12

### Added
- Implemented `std::fmt::Display`, `Hash`, `PartialOrd`, and `Ord` traits for `BankPreset`.
- Implemented `PartialEq` and `#[serde(default)]` on all optional fields for `ExtractionConfig`.
- Implemented `std::error::Error::source` on `ExtractorError` to preserve nested I/O error source chains.
- Added release profile optimizations (`lto = "thin"`, `codegen-units = 1`, `panic = "abort"`, `strip = true`) in `Cargo.toml`.

### Changed
- Refactored `parse_amount` to perform single-pass zero-redundant-allocation string parsing, replacing repeated `.replace()` allocations.
- Optimized word extraction and row clustering in `parser.rs` to consume words and grouped rows by value via `into_iter()`, eliminating unnecessary word cloning.
- Pre-calculated summary totals in exporters in a single $O(\text{Rows})$ pass, eliminating nested $O(\text{Cols} \times \text{Rows})$ re-parsing loops.
- Deduplicated CSV and TSV exporter logic into a shared `export_delimited` function.
- Replaced partial float comparisons with `f64::total_cmp` for reliable, NaN-safe sorting across column guides and coordinate clustering.
- Replaced `.parse().unwrap()` runtime MIME string parsing with compile-time verified `HeaderValue::from_static`.
- Replaced `std::process::exit(1)` in CLI subroutines and unwrapped panics in server `main()` with graceful error propagation.

## [0.3.6] - 2026-09-03

### Added
- Implemented `std::str::FromStr` for `BankPreset`.
- Configurable server address via `HOST` and `PORT` environment variables in web server.
- Added comprehensive validation for `ExtractionConfig` covering date order (`from_date` <= `to_date`), column guide boundaries/ordering, and `y_tolerance`.
- Added trailing negative sign handling (e.g. `1,234.50-`) and currency-wrapped negative parenthesized numbers in `parse_amount`.

### Fixed
- Fixed column totals in exporters (CSV, XLSX, TSV) to exclude `BALANCE` column from being aggregated into total transaction volume.
- Fixed summary row indexing and width calculation in XLSX exporter.
- Added RAII `TempFileGuard` to guarantee automatic temporary file cleanup on drop during PDF detection.
- Fixed boundary-check safety in line continuation merging and categorization indexing.
- Fixed TSV export button parameters and crop percentages in the web UI.

## [0.3.5] - 2026-08-22

### Security
- Server binds to loopback (`127.0.0.1:8000`) rather than `0.0.0.0:8000` to prevent unintended LAN exposure.
- Added Axum `DefaultBodyLimit` (50 MB) to guard against unbounded multipart memory usage.
- Stored decrypted statements and temporary parsing files in OS temporary directory (`std::env::temp_dir()`) with unique process ID and timestamp suffixes, eliminating disk pollution beside source files and preventing concurrent collision.
- Offloaded CPU-bound PDF extraction and layout parsing to `tokio::task::spawn_blocking` to prevent reactor thread starvation.

### Fixed
- Fixed manual cell edits and row deletions drift by using stable, deterministic index-based row IDs (`row-{page}-{idx}`) with backwards-compatible coordinate fallback.
- Enhanced amount recognition (`is_possible_amount` and `parse_amount`) to properly parse accounting negative numbers formatted in parentheses like `(1,234.50)` as negative floats.
- Expanded date recognition (`is_possible_date` and `standardize_date`) to support full month names (e.g. "30 September 2025") and short date strings (`1/1/25`).
- Fixed error classification so PDF structural corruption / Xref errors are correctly surfaced as `PdfOpenError` rather than misattributed as `PasswordError`.
- Cleaned up redundant manual file deletion in `detect_column_guides`.

### Added
- Added `/api/presets` HTTP endpoint serving native bank statement presets dynamically.
- Added missing column mapping dropdown choices (`value_date`, `chq_no`, `s_no`) and preset definitions (`axis`, `bob`, `yes`, `idfc`, `indusind`) in Web UI.
- Upgraded CI workflow with `dtolnay/rust-toolchain@stable`, automated `cargo test --all-features`, and strict Clippy lint checks.
- Cleaned up `.oxlintrc.json` for vanilla JavaScript.
- Added unit tests covering accounting numbers, extended date formats, and export formatting.

## [0.3.4] - 2026-08-06

### Added
- Added native Bank Statement Preset for **Himachal Pradesh Gramin Bank** (`hpgb`) with fine-tuned column boundaries (`date`, `reference`, `description`, `debit`, `credit`, `balance`).
- Added automatic detection for Himachal Pradesh Gramin Bank statements in PDF analyzer.

## [0.3.2] - 2026-07-30

### Added
- Added automated **Summary & Totals Row** in `.xlsx` (Excel), CSV, and TSV exporters calculating total debits, credits, amounts, and row count.
- Added **Transaction Categorization & Tagging Engine** with `--categorize / -c` CLI flag and `config.categorize` setting (defaults off). Tags transactions into `UPI & Transfers`, `Salary & Income`, `Interest & Dividends`, `Investments`, `ATM & Cash`, `Shopping & Merchants`, `Food & Dining`, `Bills & Utilities`, `Bank Fees & Tax`, and `Suspense` (for unmatched transactions).
- Added **Date Range Filtering** via `--from <YYYY-MM-DD>` and `--to <YYYY-MM-DD>` CLI flags and `from_date` / `to_date` config builder methods.

## [0.3.1] - 2026-07-30

### Changed
- Upgraded `lopdf` to `0.44` and `rust_xlsxwriter` to `0.97`.

## [0.3.0] - 2026-07-30

### Added
- Added TSV (Tab-Separated Values) format export support via `exporter::export_to_tsv`.
- Added **Copy TSV to Clipboard** feature in Web UI dashboard for fast copy-pasting directly into Excel / Google Sheets.
- Added explicit `--format / -f` CLI flag to `vpcli` supporting `csv`, `tsv`, `xlsx`, and `json`.
- Added batch directory processing in `vpcli` to process folders of PDF bank statements in a single command.
- Added 5 new native bank statement presets: Axis Bank (`axis`), Bank of Baroda (`bob`), YES Bank (`yes`), IDFC FIRST Bank (`idfc`), and IndusInd Bank (`indusind`).

### Changed
- Updated dependencies in `Cargo.lock` to latest semver-compatible versions.

## [0.2.5] - 2026-07-22

### Added
- Native `/api/detect` HTTP endpoint in Axum web server to auto-detect bank presets and column guide boundaries natively in Rust for uploaded statements (including encrypted PDFs).
- Integrated native `/api/detect` endpoint call in web dashboard `app.js`.

### Fixed
- Fixed row Y-coordinate clustering centroid drift in parser engine by using fixed anchor Y coordinates during assignment.
- Enhanced `is_possible_amount` to handle Indian Rupee symbols (`₹`, `Rs.`, `Rs`, `INR`) and credit/debit indicators (`Cr`, `Dr`, `CR`, `DR`).
- Expanded `is_possible_date` and `standardize_date` to parse timestamped dates (e.g., `30/04/2025 10:15:30`), month-name formats, and single-token fallback values.

## [0.2.4] - 2026-07-15

### Changed
- Updated dependencies to latest semver-compatible versions (notably `pdfsink-rs` 0.2.9 and `tokio` 1.52.3) and removed the yanked `spin` 0.9.8.

## [0.2.3] - 2026-07-15

### Added
- Doctests for the `ExtractionConfig` builder, `BankPreset` helpers, and CSV/Excel/JSON exporters.

## [0.2.2] - 2026-07-06

### Added
- Interactive CLI Wizard mode when executing `vpcli` with no arguments.
- Exporter support for structured JSON representation of extracted transaction ledgers.
- Support for parsing statements with custom presets loaded dynamically from JSON config files.

## [0.2.1] - 2026-07-06

### Fixed
- Configured CLI to show the help menu by default when executed without arguments (`arg_required_else_help = true`).

## [0.2.0] - 2026-07-06

### Added
- Support for saving Excel files (`.xlsx`) directly via the CLI by specifying a `.xlsx` output path.
- Standardized all exported date columns to `DD-MM-YYYY` format.
- Renamed the generic CLI binary from `cli` to a unique command name `vpcli`.

### Changed
- Upgraded dependencies to their latest compatible versions:
  - `rust_xlsxwriter` to `0.96`
  - `lopdf` to `0.43`
  - `indicatif` to `0.18`

## [0.1.7] - 2026-07-06

### Added
- Support for saving Excel files (`.xlsx`) via CLI when the output path ends with `.xlsx`.
- Standardized date exports to `DD-MM-YYYY` format.

## [0.1.6] - 2026-07-03

### Added
- Configuration validation inside `ExtractionConfigBuilder` and `ExtractionConfig` to prevent mismatched mappings, out-of-bounds crop guides, or invalid trim bounds.
- Custom structured error variants (`InvalidConfig`, `PasswordError`) to `ExtractorError` for better API error classification.
- Added comprehensive unit testing for builder validation rules.

### Fixed
- Fixed a decrypted PDF temp-file resource leak on early exit or panic inside extraction, preset detection, and layout analysis by introducing a drop-guard `TempFileGuard`.
- Fixed a concurrency race condition in test suites/parallel runs by appending unique timestamps to decrypted temporary filenames.
- Cleaned up CLI version tracking to pull version details automatically from `Cargo.toml`.

## [0.1.5] - 2026-07-02

### Added
- Integrated `clap` crate for structured command-line argument parsing.
- Integrated `chrono` date parsing to standardize date and value-date columns to ISO `YYYY-MM-DD` format.
- Integrated `indicatif` spinner indicators for interactive visual feedback in the CLI tool.
- Added a dedicated unit test suite for verifying date standardization.

### Fixed
- Fixed CLI panic when arguments are missing or invalid by returning usage hints cleanly.

## [0.1.4] - 2026-07-02

### Added
- Discovered and integrated real-world PNB and Kotak Mahindra bank statements from OneDrive local backup.
- Added two new built-in bank templates to `BankPreset`:
  - **Punjab National Bank (PNB)** (`pnb`): Tailored for standard PNB statement configurations.
  - **Kotak Mahindra Bank** (`kotak`): Formatted for Kotak's single-column transaction amount layouts with correct date guide bounds (`0.15`) to prevent word overlapping.
- Updated local web UI (`index.html` and `app.js`) to support selecting and auto-detecting PNB and Kotak statements.

### Fixed
- Refined the date validation heuristic (`is_possible_date` in `src/parser.rs`) to reject arbitrary strings like long addresses containing digits by imposing a limit of at most 4 alphabetic characters per date cell.

## [0.1.3] - 2026-07-02

### Added
- Discovered and integrated real-world bank statements from OneDrive local backup to calibrate coordinates.
- Added three new built-in bank templates to `BankPreset`:
  - **Indian Bank** (`indian`): Tailored for standard Allahabad/Indian Bank statement formats with multi-line grouping (`y_tolerance = 15.0`).
  - **H P State Co-operative Bank** (`hpscb`): Custom layout for HPSCB landscape A4 and detailed transaction items (`y_tolerance = 15.0`).
  - **ICICI Bank** (`icici`): Accurate coordinates and guides for standard ICICI transaction registers.
- Updated the local interactive web UI (`index.html` and `app.js`) to support selecting and auto-detecting Indian Bank, HPSCB, and ICICI Bank statements.

## [0.1.2] - 2026-07-02

### Added
- Feature flags in `Cargo.toml`: introduced the `web` feature to make web dependencies (`axum`, `tokio`, `tower-http`, `serde_json`) optional and keep library compilation lean.
- README status badges for crates.io version, docs.rs, GitHub Actions release build status, and license.

### Changed
- Configured GitHub Actions build workflow to compile the web binary with the `--features web` flag.

## [0.1.1] - 2026-07-02

### Added
- Comprehensive Rust doc comments (`///`) for all public API items (`ExtractionConfig`, `ExtractionConfigBuilder`, `BankPreset`, `ExtractorError`, `WordItem`, `PageRow`, `ExtractedTable`, `export_to_csv`, `export_to_xlsx`) to support crates.io and docs.rs.
- GitHub Actions CI/CD workflow (`release.yml`) to automatically build, package, and attach binaries (Windows, Linux, macOS) to GitHub Releases upon tag pushes.

### Changed
- Configured package `exclude` rules in `Cargo.toml` to prevent bundling bank statement PDFs, output CSVs, temp files, and debug logs into crates.io packages.
- Updated examples in `README.md` to reference a generic `"hdfc bank.pdf"` instead of user-specific filenames.
- Formatted the codebase using `cargo fmt`.

---

## [0.1.0] - 2026-07-02

### Added
- Initial release of VaultParser library and command-line extractor.
- High-performance native Rust PDF parsing with empty-password decryption support.
- Builder pattern for custom extraction config (`ExtractionConfigBuilder`).
- Presets for popular Indian banks: HDFC, State Bank of India (SBI), Canara Bank, Union Bank of India, and UCO Bank.
- Multi-format exporters (CSV and Excel `.xlsx` via `rust_xlsxwriter`).
- Embedded interactive local web interface to visually customize column delimiters and trimming rules.

### Fixed
- Fixed State Bank of India (SBI) preset's `y_tolerance` (increased from `6.0` to `15.0`) to correctly cluster and extract transactions split across multiple lines.

### Changed
- Relicensed the project under the GNU Affero General Public License v3.0 (`AGPL-3.0-only`).
