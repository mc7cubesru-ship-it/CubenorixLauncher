# Troubleshooting

## The launcher does not start

- Windows SmartScreen warns because the build is not signed вЂ” use **More info в†’ Run anyway**.
- 32-bit Windows needs the ia32 build; the installer picks it automatically.
- If nothing happens, check `%APPDATA%\cubenorix\renderer-debug.log`.

## Game closes right after launch

1. Open **РЎР±РѕСЂРєРё**, select the instance, press **РСЃРїСЂР°РІРёС‚СЊ**.
2. Check that mods match the instance version вЂ” mismatched ones are moved to `mods-disabled`.
3. Look at the console/log for the first error line; a mixin crash usually names the mod.

## "Mixin apply failed" or mod version mismatch

The mod was built for another Minecraft version. The launcher moves such mods aside during repair. For 7Cubes/Jubik clients the supported version is shown in the info panel.

## Server does not accept connections

- Port closed: use **РџСЂРѕР±СЂРѕСЃ (UPnP)** or **РћС‚РєСЂС‹С‚СЊ РїРѕСЂС‚**, or forward the port manually.
- UPnP fails on routers with it disabled or behind carrier-grade NAT (CGNAT) вЂ” then only a tunnel (ProximaMP, PlayIt.gg) helps.
- Check that the server log has `Done` and the port in the panel matches.

## Downloads fail or stall

- The launcher uses your Windows proxy if one is enabled. A dead proxy is skipped for a minute automatically.
- If a proxy is configured in **Settings в†’ Network**, clear it to test a direct connection.
- Corporate networks may block Modrinth or Mojang; try another network.

## Language

The interface starts in the language chosen during setup. Change it in the header dropdown or **Settings в†’ Interface**. English and Russian are fully translated; other locales fall back to English.

## Nothing helps

Attach `%APPDATA%\cubenorix\renderer-debug.log` and the launcher console output, then open an issue. Do not attach your account profile вЂ” it contains personal data.
