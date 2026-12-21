# Ore no Ryouri — English Translation v1.0

[Stable GitHub release](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0) · December 21, 2026 · `v1.0.0`

## What changed

Project Kitchen’s first public release translates Story dialogue, menus, cooking lessons, order tickets, results and Rankings labels. English narration appears on the illustrated plates and across 43 narrative movie cues. The endings and both staff rolls are localized.

Player names and line breaks fit the original speech balloons. The controller warning, title instructions, Candy Shop labels and restaurant result graphics use English lettering. The gold “Now open!” banner was corrected for all nine restaurants.

The original Japanese voices, music, title logo and restaurant branding remain. Gameplay controls, timing and difficulty are unchanged. See the [changelog](CHANGELOG.md) and [known limitations](KNOWN_ISSUES.md).

## Download and verify

**[Project_Kitchen_English_1.0.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.0/Project_Kitchen_English_1.0.zip)** is 89,790,844 bytes. It contains the approved BPS and five documents. Follow the [installation guide](INSTALL.md) to patch your own Japanese SCPS-10099 single-track MODE2/2352 BIN. No separate movie tools are needed.

| File | SHA-256 |
| --- | --- |
| Project_Kitchen_English_1.0.zip | `35e42892addf65d8031164f16fbaf98f83e9dacf8af9270f23c8680bd04f4ea8` |
| Project_Kitchen_English_1.0.bps | `6ff1b9f5632e5999b1715cfb1668d37cce23c6dd4b029328d17afb09d029d74b` |
| Original Japanese BIN | `eab97782bf370d94268b4698363b2e140f6945189989960a92039c9c40a84a5a` |
| English 1.0 BIN | `233f1ec6b3c3d9471a8b397baaf8310971a64cac11ecafa57b02b7d8d3e96ea3` |

## Release evidence

- **Automated checks** passed 61/61 regression tests. All 236,040 sectors were verified with zero errors or warnings. All 110,216 checked original audio and XA sectors matched byte for byte.
- **Reproducibility** passed independent BPS reconstruction and a byte-identical clean rebuild.
- **Emulation** passed the documented DuckStation and PCSX-ReARMed routes, including an existing Story card reload in PCSX-ReARMed. Some presentation checks used controller replays, earned saves and controlled fixtures.
- **Human acceptance** was granted by Cris after testing the release in DuckStation. The translated script has not undergone independent human Japanese-language review.
- **Unverified** areas include physical PlayStation and CRT use, a complete natural playthrough and exhaustive coverage of conditional branches.

The [credits](CREDITS.md) describe project leadership, AI assistance and the original development team.
