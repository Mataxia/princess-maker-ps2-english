# Princess Maker (PS2) — English Translation Patch

**Version 1.0** · by Mataxia

An English translation patch for the 2004 Japanese PlayStation 2 release of *Princess Maker*.

- **Game:** Princess Maker (プリンセスメーカー)
- **Platform:** PlayStation 2
- **Serial:** SLPS-20361
- **Developer:** Gainax Network Systems
- **Publisher:** GeneX (April 28, 2004)

<p align="center">
  <img src="screenshots/main.png" width="32%">
  <img src="screenshots/stats.png" width="32%">
  <img src="screenshots/battle.png" width="32%">
</p>
<p align="center">
  <img src="screenshots/shop.png" width="32%">
  <img src="screenshots/work.png" width="32%">
</p>

## About

This patch translates the game into English, including menus, dialogue, events, battles, item and job descriptions, monster and tournament names, and endings.

The translation was **machine translated with AI**, then playtested and corrected by hand. It aims to follow the original closely, including its tone. I don't read Japanese, so there will be mistakes. **Feedback, corrections and help from Japanese speakers are very welcome.** Please open an [issue](../../issues) if you spot anything.

## Download

Get the latest patch from the [Releases](../../releases) page.

## Required file

The patch must be applied to this exact disc image (Redump-style `.bin`/`.cue`):

- **File:** `Princess Maker (Japan).bin`
- **Size:** 364,950,432 bytes
- **CRC32:** `4B400E64`
- **MD5:** `07D83C3AC1EE09380717D2BD83D835F8`
- **SHA-1:** `03CDED73A603AB921AA8AA56E93CFD660EB4DC67`

The patch will not apply to a different dump. This repository does not include the game, and I can't help you get it.

## How to patch

1. Use an xdelta patcher, such as **Delta Patcher** (Windows) or **Rom Patcher JS** (in your browser).
2. Select the files:
   - Original file: `Princess Maker (Japan).bin`
   - Patch file: `Princess Maker (English v1.0).xdelta`
3. Save the result, for example as `Princess Maker (English v1.0).bin`.
4. Make a copy of the original `.cue`, rename it to match the new `.bin`, and open it in a text editor. Change the file name on the `FILE` line to the new `.bin`.
5. Load the `.cue` in PCSX2, or burn it to disc.

## Known issues

- The Laborer job shows almost no text. This also happens in the original Japanese game.
- Names keep the game's original letter spacing (e.g. "M o i r a").
- When a text box scrolls, a stray pixel can appear at the left edge of some lines. It's purely cosmetic.

## Technical changes

Besides the text, the patch changes the game's text display so English word-wraps correctly. It also fixes crashes that the longer English text would otherwise cause, including a crash to the PS2 browser when an adventure ends.

## Credits

- **Mataxia**: project lead, testing, editing
- Translation and hacking done with AI assistance (Claude by Anthropic)

## Disclaimer

*Princess Maker* © its respective owners. This is an unofficial fan translation and is not affiliated with or endorsed by the rights holders. This patch contains no game data. Please support the original release.
