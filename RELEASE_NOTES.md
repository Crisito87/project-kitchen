# Ore no Ryouri — English Translation v1.0.2

[GitHub release](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.2) · `v1.0.2`

## Version 1.0.2 — Gameplay Instructions and Display

This maintenance release follows a second AI-assisted review against the Japanese, checked in the running game.

- **Corrected instructions.** The Crab Remote veer now goes the right way: the left stick turns harder, so equal tilt drifts right. The rules also explain how to move forward. Ramen chops go down, then diagonally down-left. Batching uses the newest ticket in the ramen duel and FoodFast. Batching tickets turn red, tempura coating ends when you let go, and every castle udon step can be batched.
- **Direction arrows.** Lesson text shows ← → ↑ ↓ where earlier versions left the Japanese characters 左, 右, 上 and 下 inside English sentences.
- **Translated graphics.** The Crab Remote movement display now reads “Going forward?...”, “Turning right?...” and “Turning left!...”.
- **Display fixes.** Lessons and Hazards menu entries fit their rows. Clipped or run-together lines in the Make Ramen demo, Chop Drill, the Batching lesson and the Edo story are fixed. Several Story lines were corrected.

See the [changelog](CHANGELOG.md) for the full list. The original Japanese voices, music, sound effects, controls, difficulty, timing and save format are unchanged.

## Installation

**[Download Project_Kitchen_English_1.0.2.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.2/Project_Kitchen_English_1.0.2.zip)** · 89,814,093 bytes

Apply the included BPS once to a clean Japanese *Ore no Ryouri* BIN (SCPS-10099, MODE2/2352, 555,166,080 bytes). If you use an earlier English version, start again from your original Japanese BIN. Keep your old installation and back up your memory card. [Installation and verification](INSTALL.md)

| File | SHA-256 |
| --- | --- |
| Project_Kitchen_English_1.0.2.zip | `608700509084bcd5c7a3050c76be7ae5774376aee7d40858703c9da0a3da7c6c` |
| Project_Kitchen_English_1.0.2.bps | `dcfd013c752d6778dbe7757d7640ac78bb071e721d0b4d8e9f24bc397ed3c4f2` |
| English 1.0.2 BIN | `f35923698ebf3eaed456954eb82ed8ab4faa65fa30c781190cc361c69766a2ae` |

## Verification

The update revises 72 text records, adds four arrow glyphs and translates three status graphics. Compared with English 1.0.1, 62 sectors changed. All 79 regression tests passed. All 236,040 sectors passed with zero errors or warnings, and all 110,216 audio and XA sectors matched retail. Independent application of the packaged patch reproduced the approved BIN byte for byte.

Every revised line and graphic was checked in the game’s own renderer: 43 on ordinary play routes and 36 through controlled emulator fixtures. Crab Remote, Chop Drill and Pour Beer instructions were checked with real stick input. Saving, loading and overwriting a memory card passed in PCSX-ReARMed. A DuckStation smoke test covered boot, saving, reloading after a restart, Crab Remote and a lesson.

The review did not cover every line. The script has not undergone independent human Japanese-language review. See [compatibility and testing limits](KNOWN_ISSUES.md) and [credits](CREDITS.md).

[English 1.0.1](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.1) and [English 1.0](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0) remain available.

## English 1.0.1 archive and checksums

[GitHub release](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.1) · December 21, 2026 · `v1.0.1`

| File | SHA-256 |
| --- | --- |
| Project_Kitchen_English_1.0.1.zip | `c1580f58f6f6adf25afe49c996cef98010832e5b5322cb18d358d9e9fc0e1707` |
| Project_Kitchen_English_1.0.1.bps | `bba96e024e9dc314439e9a265dbe10eb8c15e7ed8a802a739d9cdfcbaa3f1e0d` |
| English 1.0.1 BIN | `af790760ef2ee7e40c42b6b9be5130aa2df8ed13d8e84d0862f96d4a8d78cf21` |

The 1.0.1 ZIP is 89,803,440 bytes. Its BPS carries the internal label “Project Kitchen v1.0.1 English RC1”, and some of its bundled documents still say “candidate”. Cris approved those exact bytes for English 1.0.1.

## English 1.0 archive and checksums

[Original GitHub release](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0) · December 21, 2026 · `v1.0.0`

**[Project_Kitchen_English_1.0.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.0/Project_Kitchen_English_1.0.zip)** is 89,790,844 bytes. It contains the approved BPS and five documents. Follow the instructions inside that ZIP to patch your own Japanese SCPS-10099 single-track MODE2/2352 BIN. No separate movie tools are needed.

| File | SHA-256 |
| --- | --- |
| Project_Kitchen_English_1.0.zip | `35e42892addf65d8031164f16fbaf98f83e9dacf8af9270f23c8680bd04f4ea8` |
| Project_Kitchen_English_1.0.bps | `6ff1b9f5632e5999b1715cfb1668d37cce23c6dd4b029328d17afb09d029d74b` |
| Original Japanese BIN | `eab97782bf370d94268b4698363b2e140f6945189989960a92039c9c40a84a5a` |
| English 1.0 BIN | `233f1ec6b3c3d9471a8b397baaf8310971a64cac11ecafa57b02b7d8d3e96ea3` |

The English 1.0 BIN has CRC32 `64670e25` and SHA-1 `28f32a4177024cab9504010370ed57494d61166c`. The reference English 1.0 CUE with CRLF line endings and track name `Ore no Ryouri (English v1.0).bin` has SHA-256 `7bf4ffc37db987ed0fd93466bdf3ae4500db40b9d417d4d23178d7a5b2924c44`.
