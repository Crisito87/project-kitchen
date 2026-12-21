# Installing Ore no Ryouri — English Translation v1.0.1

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

1. Check the [archive SHA-256](RELEASE_NOTES.md) and extract [Project_Kitchen_English_1.0.1.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.1/Project_Kitchen_English_1.0.1.zip) into a fresh folder. Back up your original BIN, CUE and memory card.
2. Open a BPS patcher such as Floating IPS. Choose **Apply Patch** and select `Project_Kitchen_English_1.0.1.bps`.
3. Choose the verified Japanese **BIN** as the input. Use the file picker’s **All files** option if needed. A CUE, CHD, ISO or previously translated image cannot serve as the input. Keep checksum validation enabled.
4. Save to a separate folder as `Ore no Ryouri (English v1.0.1).bin`. The BPS includes the English movie captions. No second patch is needed.
5. Verify the result below. Stop if the BIN hash differs and recheck the original track and patch.

| File | SHA-256 |
| --- | --- |
| Project_Kitchen_English_1.0.1.bps | `bba96e024e9dc314439e9a265dbe10eb8c15e7ed8a802a739d9cdfcbaa3f1e0d` |
| Ore no Ryouri (English v1.0.1).bin | `af790760ef2ee7e40c42b6b9be5130aa2df8ed13d8e84d0862f96d4a8d78cf21` |

The English BIN is 555,166,080 bytes with CRC32 `ff1994b0` and SHA-1 `f973ab56c7c7201027d4a08aa9b5f93b5c5fb91a`. Some patchers display the internal label “Project Kitchen v1.0.1 English RC1”. Cris approved this exact patch for stable English 1.0.1. [Why does the ZIP mention RC1?](FAQ.md)

## 3. Point a copy of your CUE at the new BIN

Copy your CUE into the new folder. Rename the copy to `Ore no Ryouri (English v1.0.1).cue`. Open that copy in a plain-text editor and update the quoted BIN filename on the first line. Keep the track and index lines unchanged.

```text
FILE "Ore no Ryouri (English v1.0.1).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

The exact three lines above, saved as ASCII with Windows CRLF endings including the final newline, have SHA-256 `edfea415e644645d06a562ccae6658f413b9866d329117fbf6334f59a380b113`. Check that the editor did not append `.txt`.

## 4. Start the game

Open the English CUE in your emulator. Testing used a Japanese PlayStation BIOS and an analog DualShock on port 1. Enable analog mode and map both sticks. Press Start, then Circle to confirm. If your save appears missing, check which memory card the emulator assigned to the new filename. Try a backup copy of your original card.
