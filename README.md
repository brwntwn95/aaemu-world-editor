# AAEmu World Editor

A 3D world editor for [AAEmu-3.5](https://github.com/AAEmu/AAEmu-3.5) game servers. It runs inside the
game server and opens in your browser. Fly over the real terrain, see every NPC and object spawn point,
and move, turn, resize, remove or add spawn points. Changes show up in game straight away, and **Save**
keeps them across restarts.

This is an add-on for AAEmu. It is not part of the AAEmu project and is not made by its developers.

## What you need

- An AAEmu-3.5 server that you build from source (with the .NET SDK, as for the server itself).
- The game client files set up for your server, as for height maps and collision. They give the terrain
  and the real object shapes. Without them the terrain is flat and objects are drawn as cubes.
- A browser on the server PC with internet access: the page loads the three.js 3D library from
  cdn.jsdelivr.net.

## Install

1. Download `world-editor.patch` from this repository.
2. In your AAEmu-3.5 folder, apply it:

   ```
   git apply --check path/to/world-editor.patch
   git apply path/to/world-editor.patch
   ```

   The first command only tests; if it reports no errors, the second one adds the editor. The patch
   was made against AAEmu-3.5 commit `27c2c14` (29 Nov 2026). On a newer or changed server a few lines
   may not match; `git apply --3way` can help, or add those lines by hand.
3. Rebuild the game server (`dotnet build AAEmu.Game/AAEmu.Game.csproj -c Release`) and start it as usual.
4. On the server PC, open **http://127.0.0.1:1290**.

To remove it again: `git apply -R path/to/world-editor.patch`, then rebuild.

### Settings

Both are optional, in your World config:

- `WorldEditorEnabled` (default `true`): turn the editor off with `false`.
- `WorldEditorPort` (default `1290`).

The editor only listens on 127.0.0.1, so only the server PC can open it. Edit requests from other
websites are refused.

## Using it

- Mouse and WASD to fly. Click a cube for details, **F** to fly to it.
- **G** move arrows, **R** turn, **[** / **]** size, **Del** remove (it can be restored),
  **Ctrl+Z / Ctrl+Y** undo and redo.
- **Add to the world** panel: search NPCs or objects by name or id, then click the ground to place them.
- **Save** (or Ctrl+S) writes your changes. Until you save, a restart undoes them.

Cube colours: red = enemy, orange = faction guard, green = friendly, blue = object, yellow = player.

## Where changes go

Saved edits go to `Data/Worlds/main_world/world_editor.json` in the server's output folder (next to the
exe). The original spawn files are never changed. The previous file is backed up to
`world_editor_backups/` on every save. The server applies the file at startup, right after the spawn
files load, and logs "World editor: applied world_editor.json".

To undo everything you saved: stop the server and delete or rename `world_editor.json`.

That file lives in the build output, so copy it somewhere safe before you wipe or rebuild that folder.

## Good to know

- It shows spawn points, not live NPCs (most NPCs only exist while a player is nearby).
- Several game spawners often share one spot. The editor moves and removes them together.
- Back up your server before trying it, as with any change to your server.

## What the patch changes

- Adds `AAEmu.Game/Services/WorldEditor/` (the editor: web page, data, edits, saving, object shapes).
- Small hooks in the server: the service is registered in `Program.cs`, two settings are added to
  `Configurations.cs`, the page is added in `AAEmu.Game.csproj`, saved edits are applied in
  `SpawnManager.cs`, and the spawner and NPC classes get the fields needed to move, remove and resize
  spawn points.

## Licence

AAEmu is distributed under the GNU GPL v3, and so is this add-on (see `LICENSE`). It is based on
AAEmu-3.5 by the AAEmu developers: https://github.com/AAEmu/AAEmu-3.5
