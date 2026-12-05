# Cornerstone builds (alpha)

Compiled alpha builds of **Cornerstone**, an original block-building island game: gather, build, and bring villagers home to help restore the island.

This repository holds binaries only. The source is private. Launch page: <https://sammye.rs/cornerstone/>.

> **Alpha.** Expect bugs, missing pieces, and saves that stop loading between builds. The builds are not code-signed.

## Download

Every build of the game's `main` branch is copied here as a release. The newest one is always at these stable links:

| Platform | File |
|---|---|
| Windows 10 / 11, 64-bit | [Cornerstone-win-x64.zip](https://github.com/sam-myers/cornerstone-builds/releases/latest/download/Cornerstone-win-x64.zip) |
| macOS, Apple silicon | [Cornerstone-macos-arm64.zip](https://github.com/sam-myers/cornerstone-builds/releases/latest/download/Cornerstone-macos-arm64.zip) |
| macOS, Intel | [Cornerstone-macos-x64.zip](https://github.com/sam-myers/cornerstone-builds/releases/latest/download/Cornerstone-macos-x64.zip) |
| Linux, 64-bit (also Steam Deck and Steam Machine) | [Cornerstone-linux-x64.zip](https://github.com/sam-myers/cornerstone-builds/releases/latest/download/Cornerstone-linux-x64.zip) |

Each release also carries `SHA256SUMS` (check with `sha256sum -c SHA256SUMS`) and `build.json` (commit, date, sizes). The last five builds are kept.

## Running it

- **Windows:** unzip, run `Cornerstone.exe`. SmartScreen may say "Windows protected your PC": choose More info, then Run anyway.
- **macOS:** unzip and open `Cornerstone.app`. The app is ad-hoc signed but not notarized, so macOS says it could not verify it. Open System Settings, Privacy & Security, click Open Anyway, then open it again.
- **Linux, Steam Deck, Steam Machine:** unzip, then `chmod +x Cornerstone/Cornerstone` and run it. It needs a Vulkan driver.

Keyboard and mouse and gamepads both work. Saves live in `%APPDATA%\Cornerstone`, `~/Library/Application Support/Cornerstone`, or `~/.config/Cornerstone`.

## Credits

See [CREDITS.md](CREDITS.md).
