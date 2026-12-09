# Installation

## Requirements

- **Minecraft 1.20.1**
- **Java 17+**
- One mod loader:
    - [Fabric Loader](https://fabricmc.net/) ≥ 0.15.11 + [Fabric API](https://modrinth.com/mod/fabric-api)
    - **Forge** 1.20.1

## Fabric

1. Install Fabric Loader for Minecraft `1.20.1`.
2. Download [Fabric API](https://modrinth.com/mod/fabric-api) and `galacticube-fabric-<version>.jar` from [Modrinth](https://modrinth.com/mod/galacticube) or [GitHub Releases](https://github.com/Galacticube-Labs/Galacticube/releases).
3. Drop both jars into your `mods/` folder and launch.

## Forge

1. Install Forge for Minecraft `1.20.1`.
2. Download `galacticube-forge-<version>.jar`.
3. Drop it into your `mods/` folder and launch.

!!! warning "Do not mix loader jars"
    Fabric (`galacticube-fabric-*.jar`) and Forge (`galacticube-forge-*.jar`) are **not interchangeable**. Keep only the jar matching your loader.

## Dedicated Servers

Galacticube is required on **both client and server** with matching versions:

| Loader | Required on server |
|--------|--------------------|
| Fabric | Fabric API + `galacticube-fabric-*.jar` |
| Forge | `galacticube-forge-*.jar` |

## Verify Installation

- Open the **Advancements** menu — you should see the Galacticube exploration tree.
- Recommended companion mod: **JEI** or **REI** for browsing every survival recipe in-game.
