# ASE-StructureCollision

Lets structures be placed against and into world collision (caves, cliffs). A moment after placement it checks whether a shot from the player's position could hit the structure, and hands it back to the player if it is buried in the rock.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Commands**
- `StructureCollision.Reload` (console, admin)

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/StructureCollision/` and run `plugins.load StructureCollision` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
