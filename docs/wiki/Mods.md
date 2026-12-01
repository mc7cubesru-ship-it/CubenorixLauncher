# Mods

## Catalog

**РљР°С‚Р°Р»РѕРі / Catalog** searches Modrinth: mods, shaders, resource packs, modpacks.

- Required dependencies are installed automatically (for mods).
- Shaders and resource packs go to `shaderpacks` / `resourcepacks`.
- Modpacks open the project page вЂ” they are not installed automatically.

## Repair a build

**РЎР±РѕСЂРєРё в†’ РСЃРїСЂР°РІРёС‚СЊ** runs a full check of the selected instance:

- restores files listed in the instance manifest;
- moves mods built for another game version into `mods-disabled`;
- moves duplicates (`sodium (1).jar`) into `mods-disabled`.

Nothing is deleted вЂ” everything moved can be restored by dragging it back into `mods`.

## Optimization

**РЎР±РѕСЂРєРё в†’ РћРїС‚РёРјРёР·РёСЂРѕРІР°С‚СЊ** installs Fabric performance mods for the instance version:

| Mod | Effect |
|---|---|
| Sodium | rendering, big FPS gain |
| Lithium | game logic and ticks |
| FerriteCore | memory usage |
| ImmediatelyFast | immediate-mode rendering |
| EntityCulling | skips hidden entities |

Only Fabric is supported; Forge/NeoForge instances are not touched.

## Custom server clients

7Cubes and Jubik ship their own client mods (splash screen, AutoJoin, reconnect screen).

- They are mandatory: the launcher blocks disabling or deleting them.
- They are mutually exclusive вЂ” starting one moves the other into `mods-disabled`.
- The 7Cubes client is built for Minecraft **1.21.5**. On 26.3 the launcher disables it and connects through the server address instead; the info panel says so.

## Version mismatch

If a mod targets another Minecraft version, the launcher disables it rather than letting it crash the game. The panel shows which version the client supports.
