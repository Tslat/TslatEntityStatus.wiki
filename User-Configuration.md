TES aims to be as configurable as possible.

It provides a standard Forge config for the Forge version, and uses [MidnightLib](https://www.curseforge.com/minecraft/mc-mods/midnightlib/files) on Quilt & Fabric.

All configuration options are the same across all platforms.

## Config options
| Config Key | Default Value | Description | Min Value | Max Value |
|------------|---------------|-------------|-----------|-----------|
| entityTrackingDistance | 64 | How close (in blocks) entities should be before TES starts tracking them | 8 | 512 |
| cacheCleanFrequency | 400 | How frequently TES should clear out its tracking cache. Generally this should stay at default, but if you are noticing issues you can try adjusting it | 20 | ~ |
| hudEnabled | true | Whether the TES HUD should be enabled or not | - | - |