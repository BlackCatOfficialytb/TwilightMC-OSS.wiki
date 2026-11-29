# Licensing

TwilightMC uses a **multi-tier** model: the reusable core is permissive, the
applications are copyleft. The authoritative text is
[LICENSE.md](https://github.com/BlackCatOfficialytb/TwilightMC-OSS/blob/main/LICENSE.md).

## The tiers

| Tier | License | Crates |
|:--|:--|:--|
| **Core libraries** | Apache-2.0 | `twilight-manifest`, `twilight-downloader`, `twilight-runtime`, `twilight-horizon`, `twilight-cas`, `twilight-pack`, `twilight-modrinth`, `twilight-modloader`, `twilight-server`, `twilight-oneclient-modpack-compatible-layer` |
| **Applications** | AGPL-3.0-or-later | `twilight-cli`, `twilight-ui`, `twilight-launch`, `twilight-auth` |

### Apache-2.0 core

You may integrate and reuse the core crates in your own software, including
closed-source software, provided you retain the copyright and license notices.
`twilight-cas` is self-contained and crates.io-ready at `v0.1.0`.

### AGPL-3.0-or-later applications

The launcher applications are copyleft. If you modify them and distribute the
result — or expose a modified version as a network service — the AGPL requires
you to offer the corresponding source under the same license.

## Contributor License Agreement

By submitting a pull request, commit or patch you accept the CLA in
[CONTRIBUTING.md §1](https://github.com/BlackCatOfficialytb/TwilightMC-OSS/blob/main/CONTRIBUTING.md#1-contributor-license-agreement-cla).
In short, you grant the project:

- a perpetual, worldwide, non-exclusive, royalty-free, transferable and
  irrevocable copyright license to use and relicense your contribution;
- the Apache-2.0 patent grant, with patent-retaliation termination;
- the right to distribute official binaries and variants under alternate or
  commercial terms.

You confirm the contribution is your original work and is provided **as is**,
without warranty.

## What is not bundled

- **No Mojang assets.** Textures, audio, language files and `client.jar` are
  downloaded from Mojang's CDN at runtime and stored locally.
- **No copied launcher code.** `upstream/` is reference material only; the
  Rust implementation is original.
- **No GPL OneClient artifacts.** OneClient (by Polyfrost) is fetched at
  runtime from Modrinth as a third-party modpack preset, with attribution.

## Third-party components

The launcher vendors icon packs and libraries under their own licenses:

- **Fluent / Fluent Dark** — Microsoft Fluent UI System Icons (MIT), packaged
  by the FreesmTeam (GPL-3.0).
- **Breeze Dark / Light** — KDE Breeze icons (LGPL-2.1-or-later), packaged by
  the Prism team (GPL-3.0).
- **Prism PE Colored** — Prism Launcher (GPL-3.0).
- **Twemoji** — CC-BY-4.0, with additions from `jdecked/twemoji`.
- **Prism / MultiMC classic instance icons** — GPL-3.0.
- **Freesm legacy instance icons** — GPL-3.0.

The full attribution list is in
[CREDITS.md](https://github.com/BlackCatOfficialytb/TwilightMC-OSS/blob/main/CREDITS.md)
and on the [Credits](Credits) page.

## Trademarks

TwilightMC is an independent project and is not affiliated with Mojang Studios
or Microsoft. Minecraft is a trademark of Mojang Synergies AB.
