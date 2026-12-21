# Project Kitchen — English patch for *Ore no Ryouri* (PS1)

[**Download 1.0.1**](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.1) · [Report a bug](https://github.com/Crisito87/project-kitchen/issues) · [Install](INSTALL.md) · [FAQ](FAQ.md) · [Known issues](KNOWN_ISSUES.md)

In *Ore no Ryouri* (俺の料理), the two analog sticks are your hands. Slice the onions, keep an eye on the noodles and pour a beer without letting the foam spill over. Then do it all at once as the orders pile up.

Project Kitchen is a free, unofficial English fan translation of the 1999 Japanese PlayStation game by Argent (Agenda), published by Sony Computer Entertainment. One BPS patch translates the game from the first cooking lesson through the endings and staff rolls.

**You need your own Japanese disc image and a DualShock-compatible controller.** The download contains only the patch and documentation.

[English 1.0.1](CHANGELOG.md) corrects cooking and minigame instructions, the Auto Load notice, menu labels and selected Story passages.

## Screenshots

These screenshots were captured from English 1.0.

<table>
<tr>
<td width="50%" align="center"><img src="images/title.png" alt="Japanese title logo and English Start prompt" width="100%"><br><sub>Title screen</sub></td>
<td width="50%" align="center"><img src="images/story.png" alt="The hero tells the diner owner he came to fight frogs" width="100%"><br><sub>Story dialogue</sub></td>
</tr>
<tr>
<td align="center"><img src="images/frog-army.png" alt="English captions introduce the Frog Army in Frog Year 20XX" width="100%"><br><sub>Easy Story · The Frog Army</sub></td>
<td align="center"><img src="images/contest.png" alt="Paris cooking contest photo with English captions" width="100%"><br><sub>Normal Story · Opening film</sub></td>
</tr>
<tr>
<td align="center"><img src="images/now-open.png" alt="Gold Now open! banner beneath the diner sign" width="100%"><br><sub>Diner · Now open!</sub></td>
<td align="center"><img src="images/foodfast.png" alt="Preparing a burger while the next order waits" width="100%"><br><sub>FoodFast · 3-Minute Cooking</sub></td>
</tr>
<tr>
<td align="center"><img src="images/stage-clear.png" alt="The Master congratulates Tadao after the duel" width="100%"><br><sub>Stage Clear · The Master and Tadao</sub></td>
<td align="center"><img src="images/candy-shop.png" alt="Selecting Rowing in the Candy Shop" width="100%"><br><sub>Candy Shop · Rowing</sub></td>
</tr>
</table>

## Gameplay video

[**Watch Project Kitchen 1.0 on YouTube — English gameplay, no commentary**](https://www.youtube.com/watch?v=R5lbUUVKCII)

This 13½-minute showcase combines edited gameplay sessions, controller replays, earned unlocks and resumed checkpoints. It covers both Story openings, cooking lessons, restaurant service and the Candy Shop without revealing the endings.

## Status at a glance

| Area | English 1.0.1 |
| --- | --- |
| Translated | Story dialogue, menus, options, cooking lessons, order tickets, results, Rankings and Candy Shop labels |
| Cinematics | Illustrated narration, 43 narrative movie cues, endings and both staff rolls. Reconstructed details behind baked-in Japanese captions are approximations. |
| Graphics | English controller warning, title instructions, result lettering and corrected “Now open!” banners at all nine restaurants |
| Preserved | Japanese voices, music, sound effects, title logo and restaurant signs, plus the original controls, difficulty and timing. Some packaging, decorative lettering and prefilled names remain in Japanese. |
| Executable | The patch updates text and graphics in `SCPS_100.99`, including menu labels and the loading caption. |
| Tested | PCSX-ReARMed replays, controlled fixtures and an existing Story save reload for 1.0.1. [DuckStation checks](KNOWN_ISSUES.md) cover 1.0. |
| Human acceptance | Cris approved English 1.0 and 1.0.1 for release. |
| Unverified | Physical PlayStation hardware, CRT display, a complete natural playthrough and exhaustive branch coverage |

The [release checks](RELEASE_NOTES.md) passed all 61 regression tests. All 236,040 sectors were verified with zero errors or warnings, and all 110,216 checked audio and XA sectors matched the original.

## Download

**[Project_Kitchen_English_1.0.1.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.1/Project_Kitchen_English_1.0.1.zip)** (89,803,440 bytes) contains one BPS patch and nine documents. GitHub’s automatic source archives omit the patch.

Cris approved the exact ZIP prepared for review. Some bundled documents still say “candidate”. See the [FAQ](FAQ.md) for details. [English 1.0 remains available](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0).

[Release notes and checksums](RELEASE_NOTES.md) · [Romhack Plaza listing](https://romhackplaza.org/translations/ore-no-ryouri-project-kitchen-english-translation-playstation)

## Installation and verification

1. Check your Japanese **SCPS-10099** BIN against the table. It must be a single raw MODE2/2352 track of 555,166,080 bytes.
2. Even if you have English 1.0, apply the BPS once to the original Japanese BIN and save the result as a new file. Verify the English BIN, then [update a copy of the CUE](INSTALL.md) to point to it.
3. Open the new CUE. Enable analog mode on port 1, map both sticks, press Start and use Circle to confirm. Choose **Story → New Game** for illustrated narration on Easy or the cooking contest film on Normal.

| File | SHA-256 |
| --- | --- |
| Japanese BIN | `eab97782bf370d94268b4698363b2e140f6945189989960a92039c9c40a84a5a` |
| English 1.0.1 BIN | `af790760ef2ee7e40c42b6b9be5130aa2df8ed13d8e84d0862f96d4a8d78cf21` |

## AI assistance

**Cris** led the project and directed the localization. The team used AI extensively under his direction. **Íris (ChatGPT / OpenAI)** supported planning, localization strategy and QA coordination. **OpenAI Codex** assisted with translation, reverse engineering, graphical localization, implementation and automated testing.

Cris playtested English 1.0 and approved both releases. The 1.0.1 update followed an independent AI-assisted review of selected passages against the Japanese. **The translated script has not undergone independent human Japanese-language review.** OpenAI does not endorse this project.

## Credits and licence

See [credits and acknowledgments](CREDITS.md), [licensing of project contributions](LICENSES.md) and [third-party notices](THIRD_PARTY_NOTICES.md).

## Bug reports

Open [GitHub Issues](https://github.com/Crisito87/project-kitchen/issues), choose **New issue** and select **Bug report**. Include the disc serial, patch version, BIN checksum, emulator settings or hardware and steps to reproduce the problem. Please keep game images, BIOS files, saves and private details out of reports.

*This free, unofficial fan translation is independent of Sony Computer Entertainment, Argent (Agenda) and all original rights holders. None of them endorses the project.*
