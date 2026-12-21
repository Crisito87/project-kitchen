# Frequently asked questions

## Which file do I download?

Choose **[Project_Kitchen_English_1.0.1.zip](https://github.com/Crisito87/project-kitchen/releases/download/v1.0.1/Project_Kitchen_English_1.0.1.zip)** under the [English 1.0.1 release](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.1). GitHub’s automatic source archives omit the BPS. The patch requires your own Japanese copy of the game.

## How do I upgrade from English 1.0?

Apply the full 1.0.1 BPS to a clean Japanese BIN in a new folder. Keep your original memory card backed up. [English 1.0](https://github.com/Crisito87/project-kitchen/releases/tag/v1.0.0) and its [checksums](RELEASE_NOTES.md) are still available.

## My patcher reports a checksum mismatch. What should I check?

Check the original **BIN** before patching. It must be the 555,166,080-byte Japanese track with CRC32 `fd086dfa`. Compare the full [SHA-256 in the installation guide](INSTALL.md). Choose the clean raw BIN as input and keep checksum validation enabled. The ZIP, BPS, CUE and patched BIN each have their own hashes.

## Why does the patch mention RC1?

The ZIP was prepared before final acceptance. Its documents still refer to a candidate and the BPS retains its RC1 label. Cris approved those exact bytes for English 1.0.1. Compare the [published checksums](RELEASE_NOTES.md) to verify your copy.

## Do I need to patch the films separately?

No. The same BPS includes the illustrated narration, English movie captions and both staff rolls. The Japanese voices and music remain intact. Some details behind the original captions had to be reconstructed. See [known limitations](KNOWN_ISSUES.md).

## How do I get past the title and start cooking?

Set port 1 to an analog DualShock, enable analog mode and map both sticks. Press Start and use Circle to confirm. In **Story → New Game**, choose Easy for the illustrated Frog Army introduction or Normal for the cooking contest film. The lessons let you practise before service.

## Can I keep my Story save?

An existing Story save loaded successfully in PCSX-ReARMed with English 1.0.1. Back up your memory card before playing. If your emulator creates a blank card for the new filename, select a copy of your existing card. The reload check covered a memory-card save. Emulator save states depend on the emulator and build.

## Where can I see the translation in play?

Watch the [English 1.0 showcase](https://www.youtube.com/watch?v=R5lbUUVKCII). It combines edited sessions, controller replays, earned unlocks and resumed checkpoints. The [Romhack Plaza listing](https://romhackplaza.org/translations/ore-no-ryouri-project-kitchen-english-translation-playstation) also features this recording.
