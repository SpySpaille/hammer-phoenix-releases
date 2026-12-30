<p align="center">
  <img src="banner.png" alt="Hammer Phoenix, Source engine level editor, closed alpha" width="100%">
</p>

<p align="center">
  <b>A level editor for the Source engine, rebuilt around seeing your map while you make it.</b>
</p>

<p align="center">
  <a href="https://github.com/SpySpaille/hammer-phoenix-releases/releases/latest"><b>Download the latest build</b></a>
</p>

---

> **Closed alpha.** The project is private for now. The download is public, but it only starts for Steam
> accounts on the alpha list, and the source code is not published.

## What it does

| Feature | What you get |
|---|---|
| **Live lighting** | The 3D view shows the map with its light, shadows, water and sky, and follows every edit. |
| **Play Preview** | Walk in the map with collision, sounds, doors and entities, without starting the game. |
| **Built-in compile** | BSP, visibility and lighting are part of the editor. No compile tools to set up. |
| **Export Assets** | Every file a map uses, gathered into a folder or packed inside the `.bsp`. |
| **Road and terrain** | Dedicated tools, with procedural materials. |
| **Problems panel** | What is wrong in the map, why, and a fix when there is one. |
| **AI agents** | For accounts that have them: an agent builds in the open map, with undo and a pause button. |

## Getting started

1. Download `hammer_phoenix.exe` from the [latest release](https://github.com/SpySpaille/hammer-phoenix-releases/releases/latest).
   It is a single file: there is no installer.
2. Run it and sign in with Steam.
3. Not on the list yet? Use **Request access**. It sends your SteamID, with an optional message.

You need 64-bit Windows, and a Source engine game installed for its textures and models
(the alpha is developed with Garry's Mod).

Updates install themselves: the editor checks for a newer build when it starts.

## Good to know

- This is an **alpha**. Expect rough edges and keep backups of your maps.
- AI features keep a usage record (which tools ran, how long they took, which errors came back). Names,
  texts, pictures and maps are never part of it.
- The editor records launches (version, Windows build, processor count, memory, session length) to help
  with support. No file paths and no machine name.

## What is in this repository

Only the releases: `hammer_phoenix.exe`, a single encrypted file, and `manifest.json`, the signed update
manifest that the editor verifies before it installs anything.
