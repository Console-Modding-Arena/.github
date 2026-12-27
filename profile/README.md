# Console Modding Arena

**This is where I build and publish my PS4 modding tools and game ports.**

That's the idea behind Console Modding Arena: one home for every tool I make or port for modding games on a jailbroken PS4, and for native PS4 ports of games. Memory editors, trainers, save and slot tools, recomp toolchains, all with source code, tests and ready-to-run downloads.

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/UhgCaxv9ZY)

---

## Tools

| Tool | Firmware | Game | Status | Download | Guide |
|------|--------------------|------|--------|----------|-------|
| [PS4 Memory Editor 9.00](https://github.com/Console-Modding-Arena/ps4-memory-editor-900) | 9.00 (GoldHEN + ps4debug) | WWE 2K19 (CUSA12320, v1.04) | Pre-release, needs hardware testers | [v0.2.0](https://github.com/Console-Modding-Arena/ps4-memory-editor-900/releases/tag/v0.2.0) | [How to use](https://github.com/Console-Modding-Arena/ps4-memory-editor-900/blob/main/docs/how-to/README.md) |
| [WWE 2K23 PS4 Modding Wiki](https://github.com/Console-Modding-Arena/wwe-2k23-ps4-modding) | 5.05 to 9.00 (GoldHEN) | WWE 2K23 (update 1.16 or lower) | Guide, tested by the author on 1.16 | Not needed (guide) | [Read the wiki](https://console-modding-arena.github.io/wwe-2k23-ps4-modding/) |
| [PS4 Recomp Toolchain](https://github.com/Console-Modding-Arena/PS4-Recomp-Toolchain) | 9.00 (GoldHEN) | Any ReXGlue Xbox 360 recomp | Working, powers the game ports below | [Toolchain bundle](https://github.com/Console-Modding-Arena/PS4-Recomp-Toolchain/releases/tag/ps4-toolchain-6163727) | [README](https://github.com/Console-Modding-Arena/PS4-Recomp-Toolchain#readme) |
| [WWE 2K19 PS4 Modding Wiki](https://github.com/Console-Modding-Arena/wwe-2k19-ps4-modding) | 5.05 to 9.00 (GoldHEN) | WWE 2K19 (CUSA12320, update 1.04) | Guide, method 1 recorded by the author on 9.00 | Not needed (guide) | [Read the wiki](https://console-modding-arena.github.io/wwe-2k19-ps4-modding/) |

New tools get added to this table as they are released.

## Games

Native PS4 ports of Xbox 360 games, built with the PS4 Recomp Toolchain. You bring your own legally dumped disc and title update; the repos contain no game files.

| Game | Firmware | Status | Availability |
|------|----------|--------|--------------|
| WWE All Stars | 9.00 (GoldHEN) | Boots, menus and full matches at about 60 FPS, clean exit | Not public yet |
| WWE SmackDown vs. Raw 2007 | 9.00 (GoldHEN) | In development | Not public yet |

Games get a repository link here when they go public.

### PS4 Memory Editor 9.00

A port of Skiffaw's PS4 Memory Editor and tekken57's WWE 2K19 trainer from 5.05 to **firmware 9.00**:

- Peek, poke and dump game memory over ps4debug
- WWE 2K19: wrestler info (pofo), movesets, teams, universe saves, unlimited money
- **Slot Batch Builder:** pick any of the 409 superstar slots, drop in a pofo or moveset, edit height, gender, entrances and victory animations, then build one injectable file per table
- Safety checks before every write, so a wrong address never overwrites random game memory

---

## Getting a tool

1. Open the tool's repository and go to **Releases**. Download the zip from the latest release.
2. Read the tool's README for setup. Most tools here need:
   - a PS4 on a supported firmware with **GoldHEN** loaded
   - the **ps4debug** payload from [GoldHEN/ps4debug](https://github.com/GoldHEN/ps4debug/releases) (we do not redistribute it)
   - a Windows PC on the same network
3. **Always dump before you poke.** Keep a copy of the original data so you can restore it.

Pre-releases are builds that pass all automated tests but have not been confirmed on a real PS4 yet. Testers welcome: report back on Discord or open an issue.

Every push is built and tested automatically (GitHub Actions). Each run also uploads the build as an artifact, so you can grab the very latest from a repo's **Actions** tab.

---

## Ground rules

- **Your PS4, your games.** Tools here are for modding games you own on a PS4 you own.
- **No piracy.** Do not ask for, share or link game files, backups or copyrighted assets.
- **Offline only.** No tools for cheating in online play or against other players.
- **Back up first.** Memory and save edits can corrupt saves. Dump and keep originals.
- **Credit the original authors.** Most PS4 tools build on years of community work. Our READMEs credit everyone whose work we build on, and we expect the same from forks.

---

## Community and support

- **Discord:** [discord.gg/UhgCaxv9ZY](https://discord.gg/UhgCaxv9ZY) for questions, testing, mod showcases and requests.
- **Bugs:** open an issue in the tool's repository. Include PS4 model, firmware, payload version, game ID and update.
- **Tool requests:** open a tool request issue or ask on Discord.

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](https://github.com/Console-Modding-Arena/.github/blob/main/CONTRIBUTING.md). In short: keep changes small, add tests for logic, and test on a real PS4 where tests cannot reach.

## Credits

Our tools stand on the work of the PS4 scene. Thank you to:

- **golden:** ps4debug and libdebug
- **ctn123 and SiSTRo (GoldHEN team):** ps4debug updates for 9.00 and newer firmwares, with special thanks to Kameleon ([GoldHEN/ps4debug](https://github.com/GoldHEN/ps4debug))
- **SiSTRo and the GoldHEN team:** [GoldHEN](https://github.com/GoldHEN/GoldHEN)
- **Skiffaw (Matrix):** the original PS4 Memory Editor
- **tekken57:** the WWE 2K19 trainer, addresses, [video](https://www.youtube.com/watch?v=Pyz64HosuIc) and [tutorial](https://www.psxhax.com/threads/wwe-2k19-ps4-mod-ports-and-modding-tutorial-by-tekken57.8221/)
- **Pozzum, Tich and Caveman:** WWE 2K19 memory tables
