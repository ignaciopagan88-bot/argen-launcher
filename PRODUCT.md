# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Minecraft players on Windows (also Linux and Mac) who search Google for a launcher (mostly non-premium, Spanish-speaking, also English). They arrive cold, compare against other launchers, and decide in seconds whether to download.

## Product Purpose
Argen Launcher is a free Minecraft launcher for Windows 10/11 (64-bit), Linux (AppImage) and, as a test version, macOS 14+ on Apple chips. The site exists to make a cold visitor trust it and download the installer.

## Positioning
One installer with everything inside: no Python, no Java hunting. Instances with any loader (Vanilla, Fabric, Forge, NeoForge, Quilt, OptiFine) and any version from alphas to latest; Modrinth mods, shaders, resource packs and modpacks (.mrpack import/share); update-all with undo; local or Ely.by accounts with skins in game; explains crashes and offers the fix in one button.

## Capabilities and Constraints
- Download links must not change: `https://github.com/ignaciopagan88-bot/argen-launcher/releases/latest/download/ArgenLauncher-Instalador.exe`, `.../releases`, repo link.
- Version and size are hand-written (currently v1.6.0 · 87 MB).
- Linux and Mac files live in release `v1.7.0` (fixed links, prerelease so `latest` stays the Windows one). All systems share one Download section with a selector (user's decision, 2026-12-29).
- The Mac panel must keep its warning: not 100% functional, may fail. No Intel Mac build.
- Installer is unsigned: SmartScreen "Windows protected your PC" step must stay explained.
- Data lives in `%APPDATA%\.argenlauncher`; worlds kept on uninstall unless chosen.
- Other features: world backups, recommended non-premium servers by version, desktop shortcut per instance, screenshot gallery, time played, 20 instance icons or own image, 6 neon UI colors, 12 languages.
- Static site, hosted on Firebase Hosting; no build step.

## Brand Commitments
- Name "Argen Launcher"; icon at `img/icono.png`.
- Site must stay bilingual Spanish (Rioplatense voseo) and English, with a language toggle.
- Disclaimer: not an official Minecraft product, not associated with Mojang or Microsoft.
- Visual style: black + neon blue like the launcher, with the block-world layout (user's decision, 2026-12-21).

## Evidence on Hand
Real screenshots in `img/`: instancias, crear, versiones, login, iconos, instalador (webp). No testimonials, download counts or reviews exist: do not invent them.

## Product Principles
- Get the visitor to the download in seconds.
- Show the real app, never claims without the screen behind them.
- Honest about limits (Mac still a test version, unsigned installer, non-official).
