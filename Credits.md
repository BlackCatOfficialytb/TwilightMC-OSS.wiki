# Credits & acknowledgments

TwilightMC is an independent launcher built on the shoulders of the Minecraft
launcher and modding community. The full attribution list lives in
[CREDITS.md](https://github.com/BlackCatOfficialytb/TwilightMC-OSS/blob/main/CREDITS.md).

## Upstream reference projects

`upstream/` vendors complete snapshots of these projects as **reference
material only** — none of it is compiled into TwilightMC. Their licenses
(GPL-3.0 unless noted) govern those snapshots.

| Project | What shaped TwilightMC |
|:--|:--|
| [Prism Launcher](https://github.com/PrismLauncher/PrismLauncher) | instance-library model, `instance.cfg` + `mmc-pack.json` compatibility, metadata failover chain, instance-root conventions, icon artwork conventions |
| [Horizon Launcher](https://github.com/horizon-rust/horizon) | read-only reference for the native engine's asset layout and integration |
| [Freesm Launcher](https://github.com/FreesmTeam/FreesmLauncher) | offline-bypass guidance, authlib-injector custom Yggdrasil integration, the third metadata mirror |
| [Modrinth code](https://github.com/modrinth/code) | launcher engineering standards, composite launch-overlay approach, the Modrinth ecosystem |

## Ecosystem, APIs & services

- **Mojang** — `piston-meta` manifests, `libraries.minecraft.net`, the asset
  store at `resources.download.minecraft.net`.
- **Fabric** — meta v2 (`meta.fabricmc.net`), `maven.fabricmc.net`, the Knot
  loader.
- **Quilt** — meta v3 (`meta.quiltmc.org`), `maven.quiltmc.org`.
- **Legacy Fabric** — meta v2 at `meta.legacyfabric.net`,
  `maven.legacyfabric.net`.
- **CleanroomMC** — [Cleanroom](https://github.com/CleanroomMC/Cleanroom), a
  1.12.2 Forge fork on modern Java; published MMC component packs and
  `maven.cleanroommc.com`.
- **Modrinth** — the v2 API, `.mrpack`, `cdn.modrinth.com`; the in-app browser
  and pack installer.
- **OrnitheMC** — [ornithemc.net](https://ornithemc.net/) loader/meta/maven
  stack (Calamus mappings, Ornithe Meta v2).
- **OneClient (Polyfrost)** —
  [modrinth.com/modpack/oneclient-modpack](https://modrinth.com/modpack/oneclient-modpack),
  a third-party modpack fetched at runtime; no GPL artifacts are bundled.
- **MultiMC** — the original launcher whose instance metadata Prism carried
  forward.
- **XMCL** — inspiration for the dynamic accent-color engine.

## Interface iconography

The launcher ships four vendored icon packs plus a Twemoji fallback. The
**Fluent (Auto)** default picks Fluent or Fluent Dark by the theme ground; a
missing glyph falls back to Twemoji.

- **Fluent / Fluent Dark** — Freesm Launcher icon pack, based on
  [Microsoft's Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons)
  (MIT). Credited to the FreesmTeam (GPL-3.0 packaging) and Microsoft.
- **Breeze Dark / Light** — Prism Launcher icon pack, vendored from KDE's
  [Breeze icons](https://invent.kde.org/frameworks/breeze-icons)
  (LGPL-2.1-or-later). Credited to the Prism team and the KDE Visual Design
  Group.
- **Prism PE Colored** — Prism Launcher PE icon pack (GPL-3.0).
- **Twemoji** — [twitter/twemoji](https://github.com/twitter/twemoji) and
  [jdecked/twemoji](https://github.com/jdecked/twemoji), CC-BY-4.0.

### Instance icons

- **Prism / MultiMC classic icons** — the grass/dirt/stone/diamond/creeper/
  enderman/netherstar/loader-brand set, GPL-3.0, vendored under
  `public/instance-icons/prism/`.
- **Freesm legacy 32×32 PNGs** — the original pixel-art set (grass, dirt,
  stone, brick, planks, diamond, gold, iron, tnt, creeper, skeleton, steve,
  herobrine, gear, magitech, meat, …), GPL-3.0, vendored under
  `public/instance-icons/legacy/`.
- **Twemoji instance tab** — a curated gaming/Minecraft subset under
  `public/twemoji/`, CC-BY-4.0.

## Special thanks

- `cheryy_on_top` and `mimoji` from `discord.gg/sabatank` — the late-night
  Minecraft Narrator jumpscare debate that sparked Blind Mode and Deaf Mode.
- Every contributor who filed a bug, translated a string, or tested a
  snapshot.

## TwilightMC

Built and maintained by **BlackCat** and the TwilightMC contributors.
Contributions are welcome under the CLA in
[CONTRIBUTING.md](https://github.com/BlackCatOfficialytb/TwilightMC-OSS/blob/main/CONTRIBUTING.md);
the license model lives in
[LICENSE.md](https://github.com/BlackCatOfficialytb/TwilightMC-OSS/blob/main/LICENSE.md).
