# Install

## Requirements

- Minecraft **1.20.1**
- **Java 17+**
- One loader:
    - [Fabric Loader](https://fabricmc.net/) ≥ 0.15.11 + [Fabric API](https://modrinth.com/mod/fabric-api)
    - **Forge** 1.20.1 (use `galacticube-forge-*.jar`)

## Fabric

1. Install Fabric Loader for 1.20.1.
2. Put into `mods/`:
    - `fabric-api-*.jar`
    - `galacticube-fabric-<version>.jar`
3. Launch the game.

Downloads: [Modrinth](https://modrinth.com/mod/galacticube) or [GitHub Releases](https://github.com/Galacticube-Labs/Galacticube/releases).

## Forge

1. Install Forge 1.20.1.
2. Put only `galacticube-forge-<version>.jar` into `mods/` (not the Fabric jar).
3. Launch the game.

!!! warning "Do not mix jars"
    Fabric and Forge builds are **not interchangeable**. Use the jar for your loader.

## Dedicated server

Install the same dependencies and the same jar as clients.

| Loader | Server jars |
|--------|-------------|
| Fabric | Fabric API + `galacticube-fabric-*.jar` |
| Forge | `galacticube-forge-*.jar` |

Everyone must use the same mod version.

## Sanity check

1. In creative, find **Orbital Rocket Mk I**.
2. Open advancements — a Galacticube tree should appear.
3. Board a rocket / open the map UI.

If the mod fails to load, search `logs/latest.log` for `galacticube`.
