# BuildingTools

[BuildingTools.sbproj](building_tools.sbproj) is the client addon for the [BuildingTools server plugin](https://github.com/rustlegacyio/rustlegacy-plugins/pull/7). The project targets `redfive.rustlegacy`. It contains no server plugin.

## Controls

Equip a Building Plan and use the Construction button or `/buildingplan` to choose a learned piece. Click to place it and use `/buildingplancancel` to stop the standalone preview. With this addon, hold right click or the configured construction key for the radial menu. Escape cancels the preview.

With both the addon and server plugin active, equip the regular Hammer and left-click a damaged piece to repair it. Hold left click to repeat repairs. Hold right click for the tool menu and choose **Remove** to demolish an eligible piece. Opening the menu cancels a repair that has not landed yet. Existing Building Hammers use the same repair controls.

Without the client addon, the regular Hammer keeps the game's default demolition input. Use the Construction button or `/buildinghammer` to repair through the server menu. A game build without the regular Hammer gets a fallback recipe.

## Server setup

The server needs a game build with `UpgradeBuilding`. Square pieces and the standard menus work with the server plugin alone. [TriangleBuilding](https://github.com/rustlegacyio/rustlegacy-plugins/pull/6) adds triangle placement and snapping when available. The radial menu includes its own controls and works without ActionWheel. The client script draws twig pieces from their replicated variants, including pieces already present when a player joins.

Stock structure crafting stays enabled by default. Existing configurations retain their `BlockStructureCrafting` setting. The plugin blocks upgrades and removal for five minutes after the piece takes damage. Removal also requires the original placer and an open placement edit window. Upgrading preserves the health percentage and does not restart that window.

## Artwork

The plan uses the game's Paper icon. The addon uses the Hammer view model for the player's hands. These resources load from the game at runtime.

The package includes three PNGs in [legacy_construction](Assets/ui/icons/legacy_construction/).

| File | Use |
| --- | --- |
| `plan_sheet.png` | Texture on the folded plan in first person |
| `repair_wrench.png` | Repair option on the radial menu |
| `wheel_grain.png` | Surface texture on the radial menu |

The three files were part of the [original addon import](https://github.com/natajonasdacoliveira/rustlegacy-addons/commit/c7cf6de). Their authorship and redistribution terms still need confirmation before Workshop publication.
