# Classic Particle — Android ARM64

Target: Geometry Dash 2.2091 / Geode 6.2.0 / Android ARM64-v8a.

This project ports the True Legacy Particles player-behavior hooks under the
Classic Particle name. It restores legacy player particle positioning,
gravity/angle flipping and vehicle-size scaling. The `Enabled` setting toggles
the mod hooks; `2.1 Scaling` controls the legacy scaling mode.

## Important scope note

This revision restores legacy *behavior* through C++ hooks. It does not yet
bundle a verified set of four original GD 2.1 `.plist` particle presets or
replacement textures. The original resource values have not been authenticated
against a trusted GD 2.1 resource dump, so this package does not fabricate them.

The particle-scaling hook is deliberately scoped: non-player `CCParticleSystem`
instances continue through the original game method. Player particle systems
are marked by `PlayerObject` before legacy scaling is applied.

## Build target

The included GitHub Actions workflow is configured to build Android64 with
Geode SDK `v6.2.0`. A successful workflow run uploads an artifact named
`ClassicParticle-Android64` containing the `.geode` package.

## Local requirements

- Geode SDK v6.2.0 and matching Android64 bindings/binaries
- Android NDK supported by the SDK
- CMake 3.21+ and Ninja

This source archive is not itself an installable `.geode` binary. It must pass
the Android64 build and in-game testing before being called a working release.
