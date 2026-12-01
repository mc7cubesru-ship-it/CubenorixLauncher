# Server

The **Servers** screen starts a local Minecraft server and gives you an address for friends.

## Start a server

1. Open **Servers**.
2. Pick the core: **Vanilla** (mojang) or **Paper** (plugins, better performance).
3. Press **Р—Р°РїСѓСЃС‚РёС‚СЊ / Start**. The launcher downloads the core with progress, accepts the EULA and starts Java.
4. Wait for `Done` in the log; the address appears above the log.

## Addresses

- **LAN** вЂ” `192.168.x.x:25565`, works for people on the same Wi-Fi.
- **External** вЂ” press **РЈР·РЅР°С‚СЊ IP**; the port must be reachable from outside.

## Opening the port

Two ways:

1. **РџСЂРѕР±СЂРѕСЃ (UPnP)** вЂ” asks the router to forward the port automatically. Requires UPnP enabled in the router and no CGNAT from the ISP.
2. **РћС‚РєСЂС‹С‚СЊ РїРѕСЂС‚** вЂ” creates Windows Firewall rules for TCP/UDP 25565 (needs the UAC prompt).

If neither works you need manual port forwarding on the router or a tunnel (ProximaMP or PlayIt.gg).

## ProximaMP tunnel

The server panel can install the ProximaMP plugin and connect the server to `hosting.proximamp.com`, which gives an address without touching the router. Fill in the icon and password in the plugin settings and press **РЈСЃС‚Р°РЅРѕРІРёС‚СЊ РїР»Р°РіРёРЅ**.

## Ports and files

| Item | Default |
|---|---|
| Game port | 25565 |
| Server folder | `%APPDATA%\cubenorix\servers\MyServer` |
| Plugins | `<server>\plugins` |
| Log | panel console, mirrored to the launcher log |

## World safety

If the world was created by another core version, the launcher moves it to `world-broken-<timestamp>` instead of refusing to start, so the server still comes up.
