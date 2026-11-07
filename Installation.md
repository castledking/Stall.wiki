# Installation

Stall supports Minecraft 26.1.2, 26.2 and 26.3. It is installed on the server; players don't install anything.

Download Stall from [Modrinth](https://modrinth.com/mod/Stall) or the [GitHub releases](https://github.com/castledking/Stall/releases). There is one jar per platform:

| Jar | Platform | Requirements |
| --- | --- | --- |
| `Stall-Paper-<version>.jar` | Spigot, Paper, Purpur or Folia (26.1, 26.2, 26.3) | Java 25 |
| `Stall-Fabric-<version>.jar` | Fabric dedicated server (26.1.2, 26.2, 26.3) | Java 25, Fabric Loader 0.19.3 or newer, [Fabric API](https://modrinth.com/mod/fabric-api) |

## Spigot, Paper, Purpur and Folia

1. Put `Stall-Paper-<version>.jar` in the server's `plugins` folder.
2. Restart the server.

Use `Stall-Paper-<version>.jar` on all four server platforms. The filename is kept for existing downloads and automation. Folia 26.3 build 5 was used for server verification.

## Fabric

1. Install Fabric Loader 0.19.3 or newer on the server.
2. Put Fabric API for 26.3 and `Stall-Fabric-<version>.jar` in the server's `mods` folder.
3. Restart the server.

Stall is built and tested for dedicated servers.

## Permissions plugin

[LuckPerms](https://luckperms.net) is optional on both platforms, and permissions are written the same way on each, for example `stall.limit.5`. Without a permissions plugin or mod, everyone can trade and own 3 shops, and operators can manage every shop. See [Commands and permissions](Commands-and-Permissions).

## Configuration and messages

Stall creates `config.yml` and `lang.yml` on first startup (`plugins/Stall/` on Spigot, Paper, Purpur and Folia; `config/stall/` on Fabric). Edit them and run `/stall admin reload` to apply changes live. See [Administration](Administration#configuration-and-messages).

## Where shops are saved

Stall saves everything inside the world's own folder, so a world backup includes its shops:

```
<world>/stall/
  shops/<shop id>.json   one file per shop: its owner, location and offers
  shops/_broken/         files that couldn't be loaded, moved aside instead of deleted
  shops/_orphaned/       removed shop records kept for recovery
  returns.json           tokens waiting for /stall reclaim
```

Spigot, Paper and Fabric read and write the same files. See [Administration](Administration) for moving a world between them.
