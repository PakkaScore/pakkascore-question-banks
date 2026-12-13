# PakkaScore Question Banks (Static Publication Package)

Static JSON question-bank release prepared for:
`https://github.com/PakkaScore/pakkascore-question-banks`

This directory contains only static data and GitHub Pages configuration files (no executable application code).

## Contents

- `.nojekyll` — Disables Jekyll processing so GitHub Pages serves static JSON files directly.
- `manifest.json` — Versioned manifest (`manifestSchemaVersion: 1`, `releaseVersion: "2026.12.06"`) listing each bank's version, byte size, SHA-256 digest, and relative download path.
- `banks/class-9/ch09-set01.json` through `ch09-set06.json` — Validated Class 9 Science Chapter 9 question banks (*Atomic Foundations of Matter*, 6 sets × 20 questions = 120 questions total), matching `bankSchemaVersion: 1`.

## Class & Chapter Coverage

### Included
- **Class 9 Science — Chapter 9: Atomic Foundations of Matter** (`c9_ch9_s1` to `c9_ch9_s6`, 6 sets, 120 questions)

### Missing (Not Yet Authored / Not Included)
- **Class 9 Science (*Exploration*, Chapters 1–8 and 10–13):**
  - Ch 1: *Exploration: Entering the World of Secondary Science*
  - Ch 2: *Cell: The Building Block of Life*
  - Ch 3: *Tissues in Action*
  - Ch 4: *Describing Motion Around Us*
  - Ch 5: *Exploring Mixtures and Their Separation*
  - Ch 6: *How Forces Affect Motion*
  - Ch 7: *Work, Energy, and Simple Machines*
  - Ch 8: *Journey Inside the Atom*
  - Ch 10: *Sound Waves: Characteristics and Applications*
  - Ch 11: *Reproduction: How Life Continues*
  - Ch 12: *Patterns in Life: Diversity and Classification*
  - Ch 13: *Earth as a System: Energy, Matter, and Life*
- **Class 10 Science:** Chapters 1–13 (`Chemical Reactions and Equations`, `Acids, Bases and Salts`, `Metals and Non-Metals`, `Carbon and Its Compounds`, `Life Processes`, `Control and Coordination`, `How do Organisms Reproduce?`, `Heredity`, `Light – Reflection and Refraction`, `The Human Eye and the Colourful World`, `Electricity`, `Magnetic Effects of Electric Current`, `Our Environment`).

## Relative Paths & Hosting

All `path` entries in `manifest.json` (e.g. `banks/class-9/ch09-set01.json`) are strictly relative to the GitHub Pages deployment root. Once GitHub Pages is enabled on your HTTPS URL, configure `VITE_QUESTION_BANK_UPDATE_BASE_URL` in the PakkaScore app build with your live HTTPS Pages base URL.

## Updating Banks Later

1. Edit or add a question-bank `.json` file under `banks/`, keeping existing `question.id` values intact so student progress, bookmarks, and revision lists remain linked.
2. Recompute byte size (`wc -c <file>`) and SHA-256 checksum (`sha256sum <file>`).
3. Increment `bankVersion` only for modified/new banks, update `releaseVersion` and `updatedAt` in `manifest.json` (and add `10` to `supportedClasses` once Class 10 banks are published).
