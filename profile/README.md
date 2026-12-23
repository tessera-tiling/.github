# Tessera

**A tiling layout manager that works with your existing window manager rather than replacing it.**

Tessera watches the windows in your session and tells your window manager where each one should go. Your panels, themes, compositor, and window rules continue to work as usual.

## Key Features

- **Non-invasive architecture:** Written in Rust, Tessera coordinates window placement without taking over window management.
- **20 built-in layouts:** Choose from Tall, Wide, Grid, BSP, Middle-Wide, and more.
- **Native desktop preferences:** GTK 4, libadwaita, Qt 6, AppKit (macOS) and WinUI 3 (Windows), or configure everything in YAML.
- **Multilingual interface:** Shipped in 10 languages (`en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-CN`, `ja`, `ko`).

**Tessera Pro** needs a license key and adds:

- your own layouts in JavaScript, and layout presets
- sync of the configuration between computers
- context profiles and saved window sessions
- an off-by-default Model Context Protocol (MCP) server, which lets AI agents inspect and control window layouts (not on Windows)

## Platform Support

| Desktop / OS | Status | Interface |
| --- | --- | --- |
| **Xfce on X11** (Xfwm4) | Verified backend | GTK 4 |
| **GNOME** (Wayland) | Verified backend; you install the GNOME Shell extension | GTK 4 / libadwaita |
| **KDE Plasma** (Wayland) | Verified backend; you install the KWin script | Qt 6 |
| **macOS** | Verified backend | AppKit |
| **Windows** | Verified backend | WinUI 3 |

## Download

Tessera is in **beta**. Each [release](https://github.com/tessera-tiling/tessera-tiling/releases) ships `.deb`, `.rpm`, AppImage, Flatpak and portable `tar.gz` for Linux (x86_64, aarch64), a universal `.dmg` and `.zip` for macOS, and `.msi` and `.zip` for Windows (x64, arm64). The notes are on the page of the release.

## Links

- **Website:** [tesseratiling.app](https://tesseratiling.app/)
- **Packages & Downloads:** [pkg.tesseratiling.app](https://pkg.tesseratiling.app/)
- **Documentation:** [tesseratiling.app](https://tesseratiling.app/)

## Repositories

| Repository | Purpose |
| --- | --- |
| [tessera-tiling](https://github.com/tessera-tiling/tessera-tiling) | Source of the core and of Tessera Pro, issues, changelog and downloads |
| [homepage](https://github.com/tessera-tiling/homepage) | Astro source for `tesseratiling.app` |
| [pkg-tessera-tiling](https://github.com/tessera-tiling/pkg-tessera-tiling) | APT/RPM package repository and download portal (`pkg.tesseratiling.app`) |
| [homebrew-tessera-tiling](https://github.com/tessera-tiling/homebrew-tessera-tiling) | Homebrew tap (`Casks/tessera.rb`) for macOS |
| [aur-tessera-tiling](https://github.com/tessera-tiling/aur-tessera-tiling) | Arch Linux AUR package (`PKGBUILD` and `.SRCINFO`) |

## Contributing & Security

- Report bugs or request features on the [issue tracker](https://github.com/tessera-tiling/tessera-tiling/issues).
- Report security vulnerabilities by writing to contact@tesseratiling.app, not in a public issue.

## License

- **Core:** free software under the [GNU General Public License, version 3 or later](https://github.com/tessera-tiling/tessera-tiling/blob/beta/LICENSE), with an [additional permission](https://github.com/tessera-tiling/tessera-tiling/blob/beta/LICENSE-EXCEPTION.md) for the Microsoft Windows App SDK. The GNOME Shell extension and the KWin script are GPL-2.0-or-later.
- **Tessera Pro:** the source is public under the [Elastic License 2.0](https://github.com/tessera-tiling/tessera-tiling/blob/beta/crates/tessera-pro/LICENSE), not under the GPL. It is in the folder [`crates/tessera-pro`](https://github.com/tessera-tiling/tessera-tiling/tree/beta/crates/tessera-pro) on the branch `beta`.
- **Official builds:** covered by the [Tessera End User License Agreement](https://github.com/tessera-tiling/tessera-tiling/blob/beta/crates/tessera-pro/EULA.txt). For the core inside them, the GPL prevails.
