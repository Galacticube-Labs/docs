# Rockets

Galacticube rockets use an **entity model** (not a stack of block cubes) with a per-tier 128² skin.

## Mk lineup

| Tier | Block | Role |
|------|-------|------|
| **Mk I** Scout | Orbital rocket | Nearby destinations, early game |
| **Mk II** Ranger | Planetary | Deeper Sol routes |
| **Mk III** Hauler | Explorer | Heavy / expedition routes |
| **Mk IV** Starliner | Interstellar | Inter-system travel |

!!! note "Classic rocket"
    **Classic Lunar Rocket** keeps the old block-model look (legacy).

## Controls

| Action | Default |
|--------|---------|
| Sit | Right-click rocket (full tall hitbox) |
| Launch | **G** |
| Dismount | Shift |
| Destination map | After launch / rocket UI |

Rebind keys in Minecraft controls if needed.

## Placement

- Solid **2×2** pad under the footprint.
- Model is centered on that 2×2.
- Leave vertical clearance for the mesh (~6 blocks).

## Collision & interaction

A single invisible **hitbox entity** (2×2×5.5) covers the body so you can:

- walk into a solid rocket volume (no phasing through),
- right-click anywhere on the tall body to sit / open fuel UI,
- break the rocket by attacking the body.

## Art pipeline

- Mesh: `GalacticubeRocketModel` (tiers 1–4)
- Skins: `textures/entity/rocket/tier_*_rocket.png`
- Inventory items use the builtin entity renderer
