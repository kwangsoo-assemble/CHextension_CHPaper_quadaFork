# CHextension_CHPaper_quadaFork

An AI-assisted fork of the CommandHelper (MethodScript) extension [CHPaper](https://github.com/PseudoKnight/CHPaper).
It exposes Paper-only server APIs as MethodScript functions and events.
All upstream functions and events are kept, and one event is added.

This is an unofficial fork and is not affiliated with the original author.
The changes were written with an AI coding tool (Claude Code) and verified by the maintainer on a live server.
Please make sure a problem is not caused by this fork before reporting it upstream.

## At a glance

| | 26.4.1 (`main`) | 1.21.8 ([`1.21.8`](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork/tree/1.21.8) branch) |
|---|---|---|
| Version | `0.4.4.4+26.4.1` | `0.4.4.2` |
| CommandHelper | [CommandHelper quadaFork](https://github.com/kwangsoo-assemble/MCplugin_CommandHelper_quadaFork) `3.3.5.3` | 3.3.5-SNAPSHOT, build 649 or later |
| Server | Paper 26.4.1 (`paper-api 26.4.1.build.72-alpha`) | Paper-based 1.20.4+ (in use: Purpur 1.21.8) |
| Java | 25 | build with 21 (source `release 16`) |

Put `chpaper-<version>.jar` in the server's `plugins/CommandHelper/extensions/`.
Remove any old CHPaper jar first, because both would load.
Downloads are on the [Releases](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork/releases) page.

## What it does

- New event `entity_add_to_world`, the counterpart of `entity_remove_from_world`.
- Events now extend `AbstractGenericEvent`, with the same behaviour.
- No duplicate listeners on reload.
- `paper-api` is not bundled into the jar.
- On 26.4.1, `minimessage()` uses the fork's text rules.

The upstream function and event docs are kept as-is in [`README.upstream.md`](README.upstream.md).

## More

The [wiki](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork/wiki) has the details.

- [Changes from upstream](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork/wiki/Changes-From-Upstream)
- [Builds](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork/wiki/Builds): the two builds and how to build them
- [History](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork/wiki/History)

## License

MIT (`LICENSE`), unchanged from upstream.
Copyright (c) 2019 Michael Smith.
