# Field Loadout Terminal — v1.1.1

An unofficial Windows save editor for **House of Necrosis**, created by **Pierrewoll**.

## Features

- Search the item pool by item name, internal ID, or description, then filter by item category.
- Add weapons, armor, stackable items, spellbooks, and other listed items.
- Adjust gear level, rarity, and the ability slots available for that rarity.
- Set stack amounts within the game's configured per-item limits.
- Switch between Inventory and Storage; equip melee, ranged, and armor items.
- Duplicate, move, remove, and edit existing entries.
- Use Favorites, Recently Used, and Undo/Redo (Ctrl+Z / Ctrl+Y).
- Export a separate save copy or replace the selected save with a timestamped backup.

## Requirements and start

Windows 10/11 x64. The release executable is self-contained and includes its .NET desktop runtime. Extract the archive and run `FieldLoadoutTerminal.exe`.

Choose a House of Necrosis `.save` file with **OPEN SAVE**. The editor stages changes in memory. Use **EXPORT COPY** to write a separate file, or **REPLACE SAVE** to overwrite the selected file after creating a backup. Close the game before replacing a save. Back up your save before editing.

## Privacy and scope

The app works locally and has no telemetry or network features. The distributed release does not contain a player save or personal voice sample. It edits save files; it is not an in-game overlay or a game executable patch.

## Build from source

1. Install the .NET 10 SDK on Windows.
2. Open `Source/FieldLoadoutTerminal.csproj` or run:

   ```powershell
   dotnet publish Source/FieldLoadoutTerminal.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
   ```

The item catalog, stack limits, ability data, descriptions, and icons are embedded resources in `Source/`.

## Credits and disclaimer

Made by **Pierrewoll**. This is an unofficial community utility and is not affiliated with or endorsed by the developers or publisher of House of Necrosis. Game names, descriptions, and icon art may belong to their respective rights holders. This project does not grant permission to reuse game assets.

