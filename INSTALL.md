# Installing Ore no Ryouri — English Translation v1.0

## 1. Identify the Japanese disc

Use your own clean dump of *Ore no Ryouri* (Japan), PlayStation NTSC-J, **SCPS-10099**, volume `SCPS10099`. It contains one raw MODE2/2352 track of 236,040 sectors, 555,166,080 bytes. The [same track data](https://titlescreen.org/release/r1bzr8hr/ore-no-ryouri) is also catalogued under SCPS-91207. Verify the bytes even if the serial matches.

| Original file | SHA-256 | SHA-1 |
| --- | --- | --- |
| Ore no Ryouri (Japan).bin | `eab97782bf370d94268b4698363b2e140f6945189989960a92039c9c40a84a5a` | `4b9c493743017ab1a1dee7540888d03cd87b3f33` |
| Ore no Ryouri (Japan).cue | `89458b5f24ff7aabd3d8519f6db7469f41e532af33e45be251ad1d2d114b0513` | `d781ad3b157a0b379776bc7490e7f4952e574d97` |

The Japanese BIN has CRC32 `fd086dfa`. Verify its SHA-256 before patching. A CUE is a text file, so its hash depends on the track filename, spacing and line endings.

To check a file, substitute its path for `filename` in the command for your system.

| System | Command |
| --- | --- |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 "filename"` |
| macOS | `shasum -a 256 "filename"` |
| Linux | `sha256sum "filename"` |

## 2. Apply the patch

1. Extract [Project_Kitchen_English_1.0.zip](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0). Check the [archive SHA-256](RELEASE_NOTES.md) and back up your original BIN, CUE and memory card.
2. Open a BPS patcher such as Floating IPS. Choose **Apply Patch** and select `Project_Kitchen_English_1.0.bps`.
3. Choose the verified Japanese **BIN** as the input. Use the file picker’s **All files** option if needed. A CUE, CHD, ISO or previously translated image cannot serve as the input. Keep checksum validation enabled.
4. Save to a separate folder as `Ore no Ryouri (English v1.0).bin`. The BPS includes the English movie captions. No second patch is needed.
5. Verify the result below. Stop if the BIN hash differs and recheck the original track and patch.

| File | SHA-256 |
| --- | --- |
| Project_Kitchen_English_1.0.bps | `6ff1b9f5632e5999b1715cfb1668d37cce23c6dd4b029328d17afb09d029d74b` |
| Ore no Ryouri (English v1.0).bin | `233f1ec6b3c3d9471a8b397baaf8310971a64cac11ecafa57b02b7d8d3e96ea3` |

The English BIN is 555,166,080 bytes with CRC32 `64670e25` and SHA-1 `28f32a4177024cab9504010370ed57494d61166c`. Some patchers display the internal label “Project Kitchen v1.0 English RC1”. This is the exact patch approved for the stable v1.0 release.

## 3. Point a copy of your CUE at the new BIN

Copy your CUE into the new folder. Rename the copy to `Ore no Ryouri (English v1.0).cue`. Open that copy in a plain-text editor and update the quoted BIN filename on the first line. Keep the track and index lines unchanged.

```text
FILE "Ore no Ryouri (English v1.0).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

The exact three lines above, saved as ASCII with Windows CRLF endings including the final newline, have SHA-256 `7bf4ffc37db987ed0fd93466bdf3ae4500db40b9d417d4d23178d7a5b2924c44`. Check that the editor did not append `.txt`.

## 4. Start the game

Open the English CUE in your emulator. Testing used a Japanese PlayStation BIOS and an analog DualShock on port 1. Enable analog mode and map both sticks. Press Start, then Circle to confirm. If your save appears missing, check which memory card the emulator assigned to the new filename. Try a backup copy of your original card.
