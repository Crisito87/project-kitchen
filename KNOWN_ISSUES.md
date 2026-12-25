# Compatibility and known limitations

## What stays in Japanese

The original Japanese voice performances and music remain intact. The title logo, restaurant calligraphy, some decorative lettering, packaging and prefilled ranking names remain in Japanese. The Toy Stove order ticket keeps its Japanese table label; the doneness you need is in English. Japanese player names are supported. Some English interface labels use short forms to fit the original layout.

## Illustrated backgrounds

Some original Japanese captions were part of the illustration itself. The translation reconstructs the small areas those letters covered. Shapes and colours in those areas approximate the hidden artwork.

## Minor display details

A few lines keep the spacing of the original layout. In one Chop Drill hint the player’s name is followed directly by the highlighted word (“MasaoChop only?”). The Crab Remote steering page ends without a full stop because its row is full. One Make Ramen hint leaves wide gaps around the arrow.

## English 1.0.2

The review compared the effective English with the Japanese and checked the results in the running game with PCSX-ReARMed. Every revised line and graphic was seen in the game’s own renderer. 43 appeared on ordinary play routes from a cold boot or an earned save. 36 were displayed through controlled emulator fixtures that place the exact patched text in a dialogue window. Those fixtures show how the text looks, not how a player reaches it. Two Stand chapter lines were shown in a window borrowed from another chapter.

Real stick input confirmed the Crab Remote steering and balance, the Chop Drill directions and the Pour Beer directions. FoodFast and ramen duel ticket behaviour was observed during play. The tempura, udon and alien result lines were checked against the Japanese and displayed through fixtures.

All 79 regression tests passed. Compared with English 1.0.1, 62 sectors changed. All 110,216 audio and XA sectors match the original. An automated Toy Stove replay shows an inaudible difference of a few audio samples that is identical in English 1.0.1; no audio data on the disc changed.

| Check | Result |
| --- | --- |
| PCSX-ReARMed libretro | Lessons, menus, Crab Remote play, Rankings, FoodFast and Story routes, and a memory-card save, load and overwrite, with a Japanese BIOS, interpreter and analog DualShock. |
| DuckStation 0.1-13282 | The release image booted. Title, menus, Options save, Crab Remote rules and play, reloading the save after restarting the emulator, and a Chop Drill lesson with arrows. Software renderer at 1× and a Japanese BIOS. |
| Disc | All 236,040 sectors verified with zero errors and zero warnings. |
| Reproducibility | Independent BPS application reproduced the approved English BIN. A clean rebuild was byte-identical. |
| Human review | Cris approved every 1.0.2 correction. |

## Prior English 1.0 and 1.0.1 evidence

| Check | Result |
| --- | --- |
| DuckStation 0.1-13282 | English 1.0: cold boot, analog warning, title, menus and Normal Story opening. |
| PCSX-ReARMed libretro | English 1.0: boot, both Story openings, lessons, diner service, a duel, Stage Clear, timed FoodFast, Candy Shop and an existing Story memory-card reload. English 1.0.1: replays, checkpoints and a copy of an earned Story save. |
| Human acceptance | Cris completed final playtesting in DuckStation and approved English 1.0, then approved English 1.0.1. |

## Limits of testing

Physical PlayStation hardware, CRT displays, a complete natural playthrough and every conditional branch remain unverified. The translated script has not undergone independent human Japanese-language review. Only the [specified Japanese track](INSTALL.md) is supported. Keep a backup of your memory card. Emulator save states can depend on the particular build and emulator.

[Report a reproducible problem](https://github.com/Crisito87/project-kitchen/issues) with the game serial, patch version, BIN SHA-256, emulator settings or hardware details, and steps to reproduce it. Please omit game files, BIOS files and private data.
