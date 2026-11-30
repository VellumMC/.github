<div align="center">

<img src="https://raw.githubusercontent.com/VellumMC/Vellum/main/branding/vellum-256.png" alt="Vellum" width="160" height="160">

# Vellum

[![Stars](https://img.shields.io/github/stars/VellumMC/Vellum?style=for-the-badge&logo=github)](https://github.com/VellumMC/Vellum/stargazers)
[![Issues](https://img.shields.io/github/issues/VellumMC/Vellum?style=for-the-badge&logo=github)](https://github.com/VellumMC/Vellum/issues)
[![Last commit](https://img.shields.io/github/last-commit/VellumMC/Vellum?style=for-the-badge&logo=github)](https://github.com/VellumMC/Vellum/commits/main)
[![Minecraft](https://img.shields.io/badge/minecraft-26.3-blue?style=for-the-badge)](#status)
[![Language](https://img.shields.io/badge/java-25-orange?style=for-the-badge&logo=openjdk)](https://github.com/VellumMC/Vellum)
[![Status](https://img.shields.io/badge/status-early-yellow?style=for-the-badge)](#status)

> A Minecraft mod loader that reloads the whole game without closing it.
> Vellum runs on a stock JVM, loads Fabric and Quilt mods, and can reboot the game in-process, so mods can be added, changed or removed without restarting Minecraft.

</div>

---

## What is Vellum

Vellum is a mod loader for Minecraft: Java Edition. It runs on top of your own copy of the game and does not ship any Minecraft files.

- **Runs Fabric and Quilt mods.** It has its own Mixin weaver built on the JDK ClassFile API, so mods that patch the game run without changes.
- **Reloads in place.** The game and its mods live in a fresh class loader each time. A reload builds a new one inside the same JVM, keeps the window, and rejoins your world or server.
- **Live updates.** Changed mod classes, resources and Mixin handlers can be swapped into a running game when the change allows it. Anything that needs a reboot is reported as such.
- **Server-requested mods.** A server can offer its modpack before you connect. It is off by default, and you choose whether to accept.
- **Modrinth packs.** Support for `.mrpack` modpacks from Modrinth is built and tested, with the menu for it still to come.

## Status

Vellum is early and **not ready for general use**. The reload engine, the Mixin weaver and the launcher entry work in our tests. The installer and the Prism Launcher integration are in progress.

| Area | State |
|---|---|
| Generation reboot, client and server | working |
| Mixin weaver and MixinExtras features | working, run against a large real modpack |
| Live mod, resource and Mixin updates | working |
| Dependency check and load order | working |
| Server-requested mod install | working, off by default |
| Modrinth pack core | built, no menu yet |
| Prism Launcher patch | written, not built or run yet |
| GUI installer | not started |
| NeoForge mods | planned |

The full checklist is the [roadmap](https://github.com/VellumMC/Vellum/blob/main/ROADMAP.md).

## Repositories

| Repository | What it is |
|---|---|
| [**Vellum**](https://github.com/VellumMC/Vellum) | The loader, the launcher entry points and the release workflow |
| [**vellum-prism**](https://github.com/VellumMC/vellum-prism) | A small patch that adds Vellum to Prism Launcher's Install Loader dialog |
| [**vellummc.github.io**](https://github.com/VellumMC/vellummc.github.io) | The site, and the metadata Prism reads for Vellum releases |
| [**.github**](https://github.com/VellumMC/.github) | This profile |

## Team

| Member | Role |
|---|---|
| [RATR2](https://github.com/RATR2) | Owner |

## Contributing

1. Look at the [roadmap](https://github.com/VellumMC/Vellum/blob/main/ROADMAP.md) and the [open issues](https://github.com/VellumMC/Vellum/issues).
2. Open an issue or discussion before large changes.
3. Send changes as a pull request.

Bugs and feature requests go to the issue tracker of the repository they concern.

## Acknowledgements

Vellum runs mods built for Fabric and Quilt and uses the Mixin and MixinExtras annotations they rely on. It is an independent project and not affiliated with those projects. Vellum is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.

---

<div align="center">

*Reload the game, keep the window.*

</div>
