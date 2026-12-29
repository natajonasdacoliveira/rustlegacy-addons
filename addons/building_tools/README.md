# BuildingTools

[BuildingTools.sbproj](building_tools.sbproj) is the client addon for the [BuildingTools server plugin](https://github.com/rustlegacyio/rustlegacy-plugins/pull/7). The project targets `redfive.rustlegacy`. It contains no server plugin.

The three scripts draw the held plan, handle construction controls and render twig pieces. The current server selector uses [TriangleBuilding](https://github.com/rustlegacyio/rustlegacy-plugins/pull/6). The radial controls use the pointer and geometry supplied by [ActionWheel](../action_wheel/).

## Artwork

The server plugin uses the game's Paper icon for the plan and the Uber Hammer icon and models for the hammer. The addon uses the hammer's view model for the player's hands. These resources load from the game at runtime. The addon contains no copy of those icons or models.

The package includes three PNGs in [legacy_construction](Assets/ui/icons/legacy_construction/).

| File | Use |
| --- | --- |
| `plan_sheet.png` | Texture on the folded plan in first person |
| `repair_wrench.png` | Repair option on the radial menu |
| `wheel_grain.png` | Surface texture on the radial menu |

The three files were part of the [original addon import](https://github.com/natajonasdacoliveira/rustlegacy-addons/commit/c7cf6de). Their authorship and redistribution terms still need confirmation before Workshop publication.
