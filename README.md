# Coin Run

An AR game for fpvOS goggles, made with [fpvOS ModKit](https://github.com/gehee/fpvOS_modkit) 2.

![Coin Run](cover.jpg)

**How it is played:** 20 coins against the clock, in any order. In a Play Area they are spread over it; without one they are left where you fly. In the air, Down starts again, twice sets new ones. It cannot see trees, wires or people.

**Runs on:** Caddx Ascent VRX Pro (fpvOS with ModKit 2).

**It comes with fpvOS:** there is nothing to put on. A newer version is released here, and the fpvOS Companion offers it
as an update.

**Make your own from it:** give it another `id` and `name` in `mod.json` first. `main.luau` starts the game; `mod.json` says what it is and its options; `sounds.json` its sounds; `assets/` its own models and pictures (made by kestrel-gnd's `tools/mods2/make_coin-run.py`).

A mod cannot see trees, wires or people. Fly where it is safe and allowed.

MIT licence (`LICENSE`).
