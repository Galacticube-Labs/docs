# Galactic map

Opens during rocket flight (and related destination screens). Shows systems, planets, moons, and service points such as Earth Orbit.

## Navigation

- **Drag** — pan
- **Scroll** — zoom
- **Reset View** — camera reset (does not cover planet labels)
- Click a body — card / confirm flight

## Destination icons

Map icons are **opaque 16×16 cubes** in Galacticube house style (`v3d_bevel`).

!!! info "Exception"
    **Earth Orbit** (`orbital_station`) uses a station silhouette with alpha, rotated ~45°.

## Systems

Besides Sol you will see extra systems (Alpha Centauri / Proxima, far objects like DeeDee, …). Full overview: [Worlds](../worlds/overview.md).

Addons can register systems via the [Addon API](../addon/overview.md).
