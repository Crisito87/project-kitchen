# Compatibility and known limitations

## What stays in Japanese

The original Japanese voice performances and music remain intact. The title logo, restaurant calligraphy, some decorative lettering, packaging and prefilled ranking names remain in Japanese. Japanese player names are supported. Some English interface labels use short forms to fit the original layout.

## Illustrated backgrounds

Some original Japanese captions were part of the illustration itself. The translation reconstructs the small areas those letters covered. Shapes and colours in those areas approximate the hidden artwork.

## English 1.0.1

The focused editorial review covers the revised passages and related terminology. PCSX-ReARMed checks used controller replays, checkpoints and a disposable copy of an earned Story save. Three display checks selected messages directly in emulator memory. These cover the Auto Load notice, the alien’s wordplay and a late narration passage. They establish how the text displays. The exact Auto Load interruption was not reproduced through ordinary play.

All 61 regression tests passed. A comparison against English 1.0 found 20 updated text records on 17 sectors. No change was made to game code, save handling, graphics or sound. Cris approved English 1.0.1. A copy of an earned Story save loaded in both versions. DuckStation testing below applies to 1.0.

## Prior English 1.0 evidence

| Check | Result |
| --- | --- |
| DuckStation 0.1-13282 | Cold boot, analog warning, title, menus and Normal Story opening. Automated playback used the software renderer at 1×, nearest sampling, PGXP off and a Japanese BIOS. |
| PCSX-ReARMed libretro | Boot, both Story openings, lessons, diner service, a duel, Stage Clear, timed FoodFast, Candy Shop and an existing Story memory-card reload passed with a Japanese BIOS, interpreter and DualShock. |
| Assisted presentation checks | Controller replays, earned saves and emulator checkpoints were used to reach selected screens. Earlier controlled fixtures also checked result and ending presentation. |
| Automated tests | 61/61 regression tests passed. |
| Disc and audio | All 236,040 sectors verified with zero errors and zero warnings. 110,216 original audio and XA sectors matched byte for byte. |
| Reproducibility | Independent BPS application reproduced the approved English BIN. A clean rebuild was byte-identical. |
| Human acceptance | Cris completed final playtesting in DuckStation and approved English v1.0 for public release. |

## Limits of testing

Physical PlayStation hardware, CRT displays, a complete natural playthrough and every conditional branch remain unverified. The translated script has not undergone independent human Japanese-language review. Only the [specified Japanese track](INSTALL.md) is supported. Keep a backup of your memory card. Emulator save states can depend on the particular build and emulator.

[Report a reproducible problem](https://github.com/Crisito87/project-kitchen/issues) with the game serial, patch version, BIN SHA-256, emulator settings or hardware details, and steps to reproduce it. Please omit game files, BIOS files and private data.
