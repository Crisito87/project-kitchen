# Project Kitchen — English patch for *Ore no Ryouri* (PS1)

[**Download the current stable release (1.0.2)**](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.2) · [Report a bug](https://github.com/Crisito87/project-kitchen/issues) · [Install](INSTALL.md) · [FAQ](FAQ.md) · [Known issues](KNOWN_ISSUES.md)

In *Ore no Ryouri* (俺の料理), the two analog sticks are your hands. Slice the onions, keep an eye on the noodles and pour a beer without letting the foam spill over. Then do it all at once as the orders pile up.

Project Kitchen is a free, unofficial English fan translation of the 1999 Japanese PlayStation game by Argent (Agenda), published by Sony Computer Entertainment. One BPS patch translates the game from the first cooking lesson through the endings and staff rolls.

**You need your own Japanese disc image and a DualShock-compatible controller.** The download contains only the patch and documentation.

[English 1.0.2](CHANGELOG.md) corrects gameplay instructions that pointed the wrong way, replaces Japanese direction characters in the lessons with arrows, translates the Crab Remote movement display and fixes clipped menu entries.

## Screenshots

Captured from English 1.0.2.

<table>
<tr>
<td width="50%" align="center"><img src="images/english-1.0.2/title.png" alt="Title screen" width="100%"><br><sub>Title screen</sub></td>
<td width="50%" align="center"><img src="images/english-1.0.2/opening.png" alt="Normal Story opening film" width="100%"><br><sub>Normal Story opening film</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/english-1.0.2/story-menu.png" alt="Story menu" width="100%"><br><sub>Story menu</sub></td>
<td width="50%" align="center"><img src="images/english-1.0.2/lessons.png" alt="Lessons menu" width="100%"><br><sub>Lessons menu</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/english-1.0.2/chop-drill.png" alt="Chop Drill direction arrows" width="100%"><br><sub>Chop Drill direction arrows</sub></td>
<td width="50%" align="center"><img src="images/english-1.0.2/crab-remote-rules.png" alt="Corrected Crab Remote steering instructions" width="100%"><br><sub>Corrected Crab Remote steering instructions</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/english-1.0.2/crab-remote-display.png" alt="English Crab Remote movement display" width="100%"><br><sub>English Crab Remote movement display</sub></td>
<td width="50%" align="center"><img src="images/english-1.0.2/toy-stove-rules.png" alt="Toy Stove colour-change instructions" width="100%"><br><sub>Toy Stove colour-change instructions</sub></td>
</tr>
</table>

[See the original English 1.0 gallery](https://github.com/Crisito87/project-kitchen/blob/v1.0.0/README.md#screenshots).

## Gameplay video

[**Watch Project Kitchen 1.0 on YouTube — English gameplay, no commentary**](https://www.youtube.com/watch?v=R5lbUUVKCII)

This 13½-minute showcase combines edited gameplay sessions, controller replays, earned unlocks and resumed checkpoints. It covers both Story openings, cooking lessons, restaurant service and the Candy Shop without revealing the endings.

## Translation, compatibility and testing

| Area | English 1.0.2 |
| --- | --- |
| Translated | Story dialogue, menus, options, cooking lessons, order tickets, results, Rankings and Candy Shop labels |
| Cinematics | Illustrated narration, 43 narrative movie cues, endings and both staff rolls. Reconstructed details behind baked-in Japanese captions are approximations. |
| Graphics | English controller warning, title instructions, result lettering, corrected “Now open!” banners at all nine restaurants, direction arrows in lesson text and the Crab Remote movement display |
| Preserved | Japanese voices, music, sound effects, title logo and restaurant signs, plus the original controls, difficulty, timing and save format. Some packaging, decorative lettering, a ticket table label and prefilled names remain in Japanese. |
| Executable | The patch updates text and graphics in `SCPS_100.99`, including menu labels and the loading caption. |
| Tested | PCSX-ReARMed replays, gameplay input checks, controlled fixtures and memory-card save, load and overwrite for 1.0.2. A [DuckStation](KNOWN_ISSUES.md) smoke test covered boot, saving, reloading, Crab Remote and a lesson. |
| Human acceptance | English 1.0 received human playtesting. English 1.0, 1.0.1 and the 1.0.2 corrections received human acceptance. |
| Unverified | Physical PlayStation hardware, CRT display, a complete natural playthrough and exhaustive branch coverage |

The [release checks](RELEASE_NOTES.md) passed all 79 regression tests. All 236,040 sectors were verified with zero errors or warnings, and all 110,216 audio and XA sectors matched the original.

## Download

**[Project_Kitchen_English_1.0.2.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.2/Project_Kitchen_English_1.0.2.zip)** (89,814,093 bytes) contains one BPS patch and nine documents. GitHub’s automatic source archives omit the patch. [English 1.0.1](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.1) and [English 1.0](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0) remain available.

[Release notes and checksums](RELEASE_NOTES.md) · [Romhack Plaza listing](https://romhackplaza.org/translations/ore-no-ryouri-project-kitchen-english-translation-playstation)

## Installation and verification

1. Check your Japanese **SCPS-10099** BIN against the table. It must be a single raw MODE2/2352 track of 555,166,080 bytes.
2. Even if you have an earlier English version, apply the BPS once to the original Japanese BIN and save the result as a new file. Verify the English BIN, then [update a copy of the CUE](INSTALL.md) to point to it.
3. Open the new CUE. Enable analog mode on port 1, map both sticks, press Start and use Circle to confirm. Choose **Story → New Game** for illustrated narration on Easy or the cooking contest film on Normal.

| File | SHA-256 |
| --- | --- |
| Japanese BIN | `eab97782bf370d94268b4698363b2e140f6945189989960a92039c9c40a84a5a` |
| English 1.0.2 BIN | `f35923698ebf3eaed456954eb82ed8ab4faa65fa30c781190cc361c69766a2ae` |

## AI assistance

The project used extensive AI assistance under human direction. **Íris (ChatGPT / OpenAI)** supported planning, localization strategy and QA coordination. **OpenAI Codex** assisted with translation, reverse engineering, graphical localization, implementation and automated testing. **Claude (Anthropic)** carried out the 1.0.2 review against the Japanese, traced the lesson direction routine, implemented the corrections and ran the runtime, gameplay and emulator checks.

The 1.0.1 and 1.0.2 updates followed AI-assisted reviews against the Japanese. **The translated script has not undergone independent human Japanese-language review.** OpenAI and Anthropic do not endorse this project.

## Credits and licence

**Cris — Project Lead & Localization Director**

See [credits and acknowledgments](CREDITS.md), [licensing of project contributions](LICENSES.md) and [third-party notices](THIRD_PARTY_NOTICES.md).

## Bug reports

Open [GitHub Issues](https://github.com/Crisito87/project-kitchen/issues), choose **New issue** and select **Bug report**. Include the disc serial, patch version, BIN checksum, emulator settings or hardware and steps to reproduce the problem. Please keep game images, BIOS files, saves and private details out of reports.

*This free, unofficial fan translation is independent of Sony Computer Entertainment, Argent (Agenda) and all original rights holders. None of them endorses the project.*
