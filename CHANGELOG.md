# Changelog

## [Unreleased]

### Changed
- Turnusgemäße Profil-Gesundheits- und Discoverability-Prüfung (`[GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH]`) für doc-bricks durchgeführt.
- Refreshed the repository inventory verification date to `2026-12-05` across `README.md`, `profile/README.md`, `profile/README_de.md`, and `llms.txt`; all 12 active public repositories remain represented.
- Refreshed both complete activity snapshots from live UTC `pushed_at` dates, led by UniversalDocsGrabber (2026-12-01), UniversalInvoiceMail and llm-note (2026-11-30), DokuZen (2026-11-27), MailProcessor (2026-11-26), and PDFtoPDFocr (2026-11-24).
- Fixed MailProcessor showcase banner image URLs in both profile READMEs by switching to raw GitHub content URLs.
- Harmonized showcase banner layout across organization profiles to 700px width with modern 16px vertical spacing.
- Refreshed "Current Public Activity Snapshot" ("Aktueller öffentlicher Aktivitäts-Snapshot") with latest live UTC `pushed_at` timestamps across all 12 public repositories (reflecting recent updates across 7 software repositories from 2026-10-31 to 2026-11-02).
- Updated automated contract test suite in `tests/test_profile_parity.py` with refreshed verification timestamp parity and added showcase banner URL contract test.

### Changed
- Refreshed the public repository index, bilingual activity snapshots, and LLM context against the live GitHub inventory on 2026-10-13; all 12 active public repositories remain represented.
- Replaced the absolute-local-data badge and wording with accurate local-first language for optional Gmail/IMAP integrations.
- Removed the unsupported MIT badge because this repository has no LICENSE file and GitHub reports no detected license.
- Removed private repository identifiers from the tracked test source; the privacy guard now accepts a denylist through DOC_BRICKS_PRIVATE_REPOS supplied outside the repository.

All notable changes to the `doc-bricks/.github` repository will be documented in this file.

## [1.0.11] - 2026-09-29

### Changed
- Turnusgemäße Profil-Gesundheits- und Discoverability-Prüfung (`[GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH]`) für doc-bricks durchgeführt.
- Synchronized public repository verification date to `2026-09-29` across `README.md`, `profile/README.md`, `profile/README_de.md`, and `llms.txt`.
- Refreshed "Current Public Activity Snapshot" ("Aktueller öffentlicher Aktivitäts-Snapshot") with latest live UTC `pushed_at` timestamps across all 12 public repositories (reflecting recent updates across 8 software repos from 2026-09-26..28).
- Maximized internal and external GitHub discoverability: 100% saturation (20/20 topics) across all 12 public repositories achieved via GitHub CLI (enriched `CleanMarkdown`, `LitZentrum`, `MailProcessor`, `MediaBrain`, and `llm-note`).
- Verified HTTP 200 availability and content types for all 11 repository showcase banner assets on GitHub raw.
- Updated automated contract test suite in `tests/test_profile_parity.py` with refreshed verification timestamp parity (10/10 tests passed | 100% green, including new showcase banner links verification).

## [1.0.10] - 2026-09-21

### Changed
- Turnusgemäße Profil-Gesundheits- und Discoverability-Prüfung (`[GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH]`) für doc-bricks durchgeführt.
- Synchronized public repository verification date to `2026-09-21` across `README.md`, `profile/README.md`, `profile/README_de.md`, and `llms.txt`.
- Refreshed "Current Public Activity Snapshot" ("Aktueller öffentlicher Aktivitäts-Snapshot") with latest live UTC `pushed_at` timestamps across all 12 public repositories (`DokuZen` and `PDFtoPDFocr` with fresh 2026-09-21 pushes).
- Harmonized `llm-note` descriptions across all landing pages to accurately reflect its human-centric notebook role with AI assistant integration (ref f78542c).
- Updated automated contract test suite in `tests/test_profile_parity.py` with refreshed verification timestamp parity and comprehensive snapshot verification.

## [1.0.9] - 2026-09-11

### Changed
- Turnusgemäße Profil-Gesundheits- und Discoverability-Prüfung (`[GITHUBBOT_ORGA_README_MD_STARTSEITE_HEALTH]`) für doc-bricks durchgeführt.
- Synchronized public repository verification date to `2026-09-11` across `README.md`, `profile/README.md`, `profile/README_de.md`, and `llms.txt`.
- Added "Current Public Activity Snapshot" ("Aktueller öffentlicher Aktivitäts-Snapshot") with exact UTC pushed_at timestamps across all 12 public repositories.
- Expanded Ecosystem section with the complete 10-organization sister ecosystem table (`open-bricks`, `ellmos-ai`, `file-bricks`, `doc-bricks`, `dev-bricks`, `research-line`, `biotec-line`, `entertain-and-more`, `assistassets-ai`, `um-bruch`, `lukisch`) across English and German organization profiles.
- Established external discoverability on GitHub for `doc-bricks/llm-note` by setting the official homepage URL (`https://github.com/doc-bricks/llm-note#readme`).
- Verified HTTP 200 availability for all 11 repository showcase banner assets on GitHub raw.
- Enhanced `SECURITY.md` with maintainer contact emails, response timeline, supported versions matrix, and local-first/zero-egress security invariants.
- Implemented automated contract test suite in `tests/test_profile_parity.py` covering markdown fence balance, 12 public repos inventory, private repo leak protection, timestamp parity, activity snapshot integrity, sister org cross-linking, mermaid flowchart boundaries, genuine German umlauts, and security policy integrity.

## [1.0.8] - 2026-09-07

### Changed
- Reconciled the local profile repository with `origin/main` by fast-forward before updating the public index.
- Re-verified 12 live public, non-fork, non-archived repositories (`.github` plus 11 product/tool repositories) and synchronized the count and verification date across `README.md`, `profile/README.md`, `profile/README_de.md`, and `llms.txt`.
- Integrated `DokuZen` and `PDFtoPDFocr` with source-backed roles, links, architecture diagrams, capability matrix, tool family, showcase banners, and machine-readable `llms.txt` discovery entries while keeping private/internal repos strictly excluded.
- Enhanced GitHub discoverability for `doc-bricks/DokuZen` by establishing descriptive topics (`desktop-app`, `document-processing`, `local-first`, `ocr`, `offline-first`, `pdf`, `pdf-tools`, `pyside6`, `python`, `redaction`, `windows`), description, and homepage.
- Cleaned up and polished the showcase banner layout across English and German organization profiles with individual centered blocks.

## [1.0.7] - 2026-08-16

### Changed
- Re-verified the public repository index against the live GitHub organization: 10 public repositories (`.github` plus 9 product/tool repositories) remain fully represented in `README.md`, `profile/README.md`, `profile/README_de.md`, and `llms.txt`.
- Updated the verification date across all four index files to `2026-08-16` after confirming the live public repository list.
- Preserved bilingual parity, Shields.io badges, GFM callouts, Mermaid architecture diagrams, and authentic German umlauts.

## [1.0.6] - 2026-08-14

### Added
- Added a structured "Capability & Format Matrix" to `profile/README.md` and `profile/README_de.md`, outlining input formats, core capabilities, primary use cases, and output/export formats across all 9 product repositories.
- Modernized root `README.md` header with Shields.io status and ecosystem badges (Public Repos, Umbrella, Ecosystem, Focus, Privacy, License, LLM Context, Language Switcher) and GFM landing page callout boxes.

### Changed
- Updated verification timestamps across `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt` to `2026-08-14`.
- Enhanced `llms.txt` AI discovery index with capability matrix summary, expanded search terms, and cross-organization links.
- Verified 1:1 bilingual parity and authentic German umlauts throughout all documentation files.

## [1.0.5] - 2026-08-06

### Added
- Added a "Repository Showcase" banner grid to `profile/README.md` and `profile/README_de.md`, following the ellmos-ai org-profile pattern: verified `banner.svg` artwork for all 9 public product/tool repositories, each linking to its repository, with the existing text tables kept as the detail reference below the banners.

### Changed
- Updated verification timestamps across `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt` to `2026-08-06`.
- Re-verified the public repository index against the live GitHub organization: still 10 public repositories (`.github` plus 9 product/tool repositories); no private repository is referenced anywhere in this repository's documentation.

## [1.0.4] - 2026-08-01

### Fixed
- Corrected the ecosystem architecture diagram in `profile/README.md` and `profile/README_de.md`: `llm-note` is a notepad for humans whose content is filled by LLMs on the user's behalf — not a notepad for LLM agents. (Ref T-20260801-02)

### Changed
- Updated verification timestamps across `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt` to `2026-08-01`.
- Enhanced Shields.io badges in `profile/README.md` and `profile/README_de.md` with explicit `open-bricks` umbrella and `ellmos-ai` ecosystem integration.
- Verified 1:1 bilingual parity and public repository directory completeness across all 10 public `doc-bricks` repositories.

## [1.0.3] - 2026-07-29

### Changed
- Updated verification timestamps across `profile/README.md`, `profile/README_de.md`, `README.md`, and `llms.txt` to `2026-07-29`.
- Refined repository index descriptions for `MediaBrain`, `LitZentrum`, `DokuReader`, and `llm-note` to reflect latest feature sets.
- Verified bilingual 1:1 parity between English (`profile/README.md`) and German (`profile/README_de.md`) organization profile landing pages.
- Verified 100% clean UTF-8 encoding and link integrity across all public profile documentation.

## [1.0.2] - 2026-07-26

### Added
- Created German organization profile landing page `profile/README_de.md` for bilingual accessibility.
- Embedded interactive Mermaid architecture flowchart in `profile/README.md` and `profile/README_de.md` detailing document, mail, reading, and agent note workflows.
- Added modern Shields.io badges for public repository count, privacy focus, MIT license, LLM context, and language switcher.
- Added GitHub-Flavored Markdown Callouts (`> [!NOTE]`, `> [!TIP]`) highlighting local-first guarantees and LLM-readable context.

### Changed
- Updated verification timestamps across `profile/README.md`, `README.md`, and `llms.txt` to `2026-07-26`.
- Upgraded `.github/workflows/stale.yml` to `actions/stale@v10`.
- Upgraded `.github/workflows/welcome.yml` to `actions/first-interaction@v3`.

### Fixed
- Fixed UTF-8 character encoding artifact in WikiStub-Seed description within `profile/README.md`.
