# DeadWest

DeadWest is a 2D supernatural western action-adventure made with Unity. Play as a sheriff investigating a curse, collect clues, and fight hostile spirits as you make your way through the town's locations.

## Gameplay

- Explore the town and collect three skulls to unlock the Saloon.
- Progress through the Saloon, Horse Stable, Race Track, County Jail, Graveyard, and Church.
- Battle ghosts and other enemies with your revolver, and follow the story's objectives to uncover the source of the curse.

## Controls

| Action | Control |
| --- | --- |
| Move | `W` `A` `S` `D` or arrow keys |
| Sprint | Hold `Left Shift` |
| Aim | Move the mouse |
| Shoot | Left mouse button |
| Enter or exit buildings / dismiss prompts | `E` |
| Open or close inventory | `Tab` |

## Run the project

1. Clone or download this repository.
2. Install **Unity 6.3 (6000.3.6f1)** using Unity Hub.
3. In Unity Hub, choose **Add** and select the cloned `DeadWest` folder. Open it with the specified Unity version and allow Unity to import the project and resolve packages.
4. Open `Assets/Scenes/MainScene.unity` and press **Play**.

The project uses the Unity packages declared in `Packages/manifest.json`. The build scene list is configured in `ProjectSettings/EditorBuildSettings.asset`.

## Project layout

- `Assets/Scenes/` — gameplay scenes
- `Assets/Scripts/` — player, combat, NPC, inventory, and level logic
- `Assets/` — art, animations, audio, and other Unity assets
- `Packages/` — Unity package manifest and lock file
- `ProjectSettings/` — Unity editor and build settings

## License

No license file is currently included in this repository. Check with the maintainers before redistributing or reusing the project.
