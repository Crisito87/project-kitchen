# Project Kitchen — English patch for *Ore no Ryouri* (PS1)

[**Download English v1.0**](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.0/Project_Kitchen_English_1.0.zip) · [Install](INSTALL.md) · [Release notes](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0) · [Known limitations](KNOWN_ISSUES.md) · [Report a bug](https://github.com/Crisito87/project-kitchen/issues)

In *Ore no Ryouri* (俺の料理), the two analog sticks are your hands. Slice the onions, keep an eye on the noodles and pour a beer without letting the foam spill over. Then do it all at once as the orders pile up.

Project Kitchen is a free, unofficial English fan translation of the 1999 Japanese PlayStation game by Argent (Agenda), published by Sony Computer Entertainment. One BPS patch translates the game from the first cooking lesson through the endings and staff rolls.

**You need your own Japanese disc image and a DualShock-compatible controller.** The download contains only the patch and documentation.

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="images/title.png" alt="Japanese title logo and English Start prompt" width="100%"><br><sub>Title screen</sub></td>
<td width="50%" align="center"><img src="images/story.png" alt="The diner owner hears why the hero came to fight frogs" width="100%"><br><sub>Story dialogue</sub></td>
</tr>
<tr>
<td align="center"><img src="images/frog-army.png" alt="English narration over the Frog Army illustration" width="100%"><br><sub>Easy Story · The Frog Army</sub></td>
<td align="center"><img src="images/contest.png" alt="Paris cooking contest photo with English captions" width="100%"><br><sub>Normal Story · Opening film</sub></td>
</tr>
<tr>
<td align="center"><img src="images/now-open.png" alt="Gold Now open! banner beneath the diner sign" width="100%"><br><sub>Now open!</sub></td>
<td align="center"><img src="images/foodfast.png" alt="Preparing a burger while the next order waits" width="100%"><br><sub>FoodFast · 3-Minute Cooking</sub></td>
</tr>
<tr>
<td align="center"><img src="images/stage-clear.png" alt="The Master congratulates Tadao after the duel" width="100%"><br><sub>Stage Clear</sub></td>
<td align="center"><img src="images/candy-shop.png" alt="Selecting Rowing in the Candy Shop" width="100%"><br><sub>Candy Shop</sub></td>
</tr>
</table>

## What’s in English

| Area | Coverage |
| --- | --- |
| At the counter | Menus, options, order tickets, cooking lessons, prompts, results and Rankings labels |
| Story | Character dialogue with the player’s name, illustrated narration, 43 movie caption cues, endings and both staff rolls |
| Graphics | Controller warning, title instructions, Candy Shop labels and restaurant banners across all nine venues |
| Original presentation | Japanese voices, music, title logo and restaurant signs stay intact. Some packaging, decorative text and prefilled names remain in Japanese. The patch preserves the original controls, difficulty and timing. |

## Install and play

1. Download **[Project_Kitchen_English_1.0.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.0/Project_Kitchen_English_1.0.zip)** from Releases. The automatic GitHub source archives contain documentation and screenshots only.
2. Verify your Japanese **SCPS-10099** BIN against the table below. It must be a single raw MODE2/2352 track of 555,166,080 bytes.
3. Apply the BPS to that BIN with a BPS patcher. Save the result as a new file. Follow the [installation guide](INSTALL.md) to point a copy of the CUE at it.
4. Open the new CUE. Enable analog mode on port 1, map both sticks, press Start and use Circle to confirm. Choose **Story → New Game**. Easy opens with illustrated narration. Normal opens with the cooking contest film.

| File | SHA-256 |
| --- | --- |
| Japanese BIN | `eab97782bf370d94268b4698363b2e140f6945189989960a92039c9c40a84a5a` |
| English v1.0 BIN | `233f1ec6b3c3d9471a8b397baaf8310971a64cac11ecafa57b02b7d8d3e96ea3` |

## Compatibility and validation

- **DuckStation and PCSX-ReARMed** passed the tested routes. An existing Story save loaded successfully. Some screens were reached with controller replays, earned saves or emulator checkpoints. See [test scope and limitations](KNOWN_ISSUES.md).
- **Automated checks** passed 61 of 61 tests. All 236,040 sectors were verified with zero errors or warnings. All 110,216 checked original audio and XA sectors matched byte for byte.
- **Reproducibility** passed independent BPS reconstruction and a byte-identical clean rebuild.
- **Human acceptance** was granted by Cris after playing the release build in DuckStation. Physical PlayStation, CRT testing and a complete natural playthrough remain unverified.

## Credits and acknowledgments

**Cris** directed the localization, playtested the game and approved the release. **ORCA · Project Kitchen** produced the English patch with AI assistance from **OpenAI Codex** for translation, engineering and automated QA. See the [full credits](CREDITS.md) and [changelog](CHANGELOG.md).

To [report a problem](https://github.com/Crisito87/project-kitchen/issues), include your patch version, BIN checksum, emulator or hardware, steps to reproduce and a screenshot if useful. Please keep game images, BIOS files and extracted assets out of bug reports.

*This unofficial, non-commercial project is independent of Sony Computer Entertainment, Agenda and the original rights holders. All rights to the game remain with their respective owners.*
