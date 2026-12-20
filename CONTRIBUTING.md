# Contributing to Console Modding Arena

Thanks for helping. This guide applies to every repository in the org unless a repo has its own.

## Before you start

- Check open issues and ask on [Discord](https://discord.gg/UhgCaxv9ZY) if you plan something big.
- Read the repo's README: it lists the console, firmware, payload and game versions the tool targets.

## Reporting bugs

Use the **Bug report** issue form and include:

- console model and firmware (for example PS4 9.00)
- HEN and payload versions (for example GoldHEN 2.4, ps4debug v1.1.19)
- game title, ID and update (for example WWE 2K19, CUSA12320, v1.04)
- what you clicked, what you expected, what happened, and the exact error text

Never attach game files, save files from other people, or copyrighted assets.

## Pull requests

1. Fork, branch from `main`, keep the change focused on one thing.
2. **Reuse before you write.** Search the codebase first and extend what exists instead of copying it.
3. **Tests for logic.** New parsing, addresses, file formats or network code need tests. Where a repo has a fake console server, use it.
4. **No regressions.** Existing tests must keep passing. Do not delete or weaken a test to make it pass.
5. **Say what you could not test.** If the change needs a real console, say whether you tested it on hardware and on which firmware.
6. CI must be green before review.

## Addresses and offsets

Memory addresses are tied to a specific game ID and update. When you add or change one:

- name the game ID and update it belongs to
- say where it came from (your own dump, a table, another tool) and credit the source
- mark anything not confirmed on hardware as unverified

## Third-party code and binaries

- Credit original authors in the README.
- Do not commit payloads or binaries that their authors distribute themselves (for example ps4debug.bin). Link to the official release instead.
- Only include third-party code whose license allows it, or that is already widely shared by its author for reuse, and say so in the PR.

## Conduct

Be respectful. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
