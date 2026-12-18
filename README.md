# Rust Legacy Addons

Independent addon projects for Rust Legacy (`redfive.rustlegacy`) on s&box. Each folder under `addons/` is a separate Workshop project.

| Addon | Source project | Original review | Status |
| --- | --- | --- | --- |
| ActionWheel | [Project](addons/action_wheel/action_wheel.sbproj) | [#8](https://github.com/rustlegacyio/rustlegacy-plugins/pull/8) | Packaged for Workshop testing |
| Crafting HUD | [Project](addons/crafting_hud/crafting_hud.sbproj) | [#15](https://github.com/rustlegacyio/rustlegacy-plugins/pull/15) | Packaged for Workshop testing |
| Craft Sprint | [Project](addons/craft_sprint/craft_sprint.sbproj) | [#14](https://github.com/rustlegacyio/rustlegacy-plugins/pull/14) | Pending sprint command changes |
| Loot Around | [Project](addons/loot_around/loot_around.sbproj) | [#10](https://github.com/rustlegacyio/rustlegacy-plugins/pull/10) | Pending view command changes |
| BuildingTools | [Project](addons/building_tools/building_tools.sbproj) | [#7](https://github.com/rustlegacyio/rustlegacy-plugins/pull/7) | Client assets; pending review fixes and icon replacement or license confirmation |
| TriangleBuilding | [Project](addons/triangle_building/triangle_building.sbproj) | [#6](https://github.com/rustlegacyio/rustlegacy-plugins/pull/6) | Client assets; pending 3.2 building API migration |

ActionWheel, Craft Sprint and Loot Around contain both shared client scripts (`.csx`) and server plugins (`.server.csx`). Crafting HUD is client-only. BuildingTools and TriangleBuilding are asset/client projects; the server plugin work remains in the corresponding original PRs.

## Publishing

Open the individual `.sbproj` in the s&box editor. Select **Publish** in the project menu, create an Unlisted Workshop item, subscribe and test it in a private Rust Legacy lobby. Once the item passes testing, set its visibility to Public. For updates, select the existing Workshop item.

Server plugins from a local `data/redfive/rustlegacy/plugins/` directory take precedence over addon plugins of the same name. Remove or move old local copies before testing the Workshop versions. A dedicated server can subscribe using the Workshop IDs in `config/workshop.json`.

See the [Rust Legacy addon guide](https://github.com/rustlegacyio/rustlegacy-plugins/blob/main/GUIDE.md#plugins-in-a-workshop-addon) and [s&box publishing documentation](https://sbox.game/dev/doc/getting-started/project-types/addon-project#publishing).

No Workshop items have been published from this repository yet.
