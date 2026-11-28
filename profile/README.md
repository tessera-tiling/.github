# Tessera

**A tiling layout manager that works with your existing window manager rather than replacing it.**

Tessera watches the windows in your session and tells your window manager where each one should go. Your panels, themes, compositor, and window rules continue to work as usual.

## Key Features

- **Non-invasive architecture:** Written in Rust, Tessera coordinates window placement without taking over window management.
- **18 built-in layouts + custom JS:** Choose from Tall, Wide, Grid, BSP, Middle-Wide, and more, or write your own layouts in JavaScript.
- **Native desktop preferences:** Run-time UI plugins for GTK 4, libadwaita, Qt 6, AppKit (macOS), and WinUI 3 (Windows), or configure everything in YAML.
- **Multilingual interface:** Shipped in 10 languages (`en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-CN`, `ja`, `ko`).
- **Optional AI integration:** Off-by-default Model Context Protocol (MCP) server for inspecting and controlling window layouts from AI agents.

## Platform Support

| Desktop / OS | Status | UI Plugin |
| --- | --- | --- |
| **Xfce on X11** (Xfwm4) | Primary target (in development) | GTK 4 |
| **GNOME** (Wayland) | In active development | GTK 4 / libadwaita |
| **KDE Plasma** (Wayland) | In active development | Qt 6 |
| **macOS** | In active development | AppKit |
| **Windows** | In active development | WinUI 3 |

## Links

- **Website:** [tesseratiling.app](https://tesseratiling.app/)
- **Packages & Downloads:** [pkg.tesseratiling.app](https://pkg.tesseratiling.app/)
- **Documentation:** [Tessera Wiki](https://github.com/tessera-tiling/tessera-tiling/wiki)

## Repositories

| Repository | Purpose |
| --- | --- |
| [tessera-tiling](https://github.com/tessera-tiling/tessera-tiling) | Core Rust application, desktop backends, UI plugins, and CLI |
| [homepage](https://github.com/tessera-tiling/homepage) | Astro source for `tesseratiling.app` |
| [pkg-tessera-tiling](https://github.com/tessera-tiling/pkg-tessera-tiling) | APT/RPM package repository and download portal (`pkg.tesseratiling.app`) |
| [homebrew-tessera-tiling](https://github.com/tessera-tiling/homebrew-tessera-tiling) | Homebrew tap (`Casks/tessera.rb`) for macOS |
| [aur-tessera-tiling](https://github.com/tessera-tiling/aur-tessera-tiling) | Arch Linux AUR package (`PKGBUILD` and `.SRCINFO`) |
| [tessera-tiling.wiki](https://github.com/tessera-tiling/tessera-tiling/wiki) | User guides, architecture docs, and platform troubleshooting |

## Contributing & Security

- Read [CONTRIBUTING.md](https://github.com/tessera-tiling/tessera-tiling/blob/main/CONTRIBUTING.md) before opening a pull request.
- Report bugs or request features on the [issue tracker](https://github.com/tessera-tiling/tessera-tiling/issues).
- Report security vulnerabilities following [SECURITY.md](https://github.com/tessera-tiling/tessera-tiling/blob/main/SECURITY.md).
- Licensed under the [MIT License](https://github.com/tessera-tiling/tessera-tiling/blob/main/LICENSE).
