TES aims to be as configurable as possible.

It provides a standard Forge config for the Forge version, and uses [MidnightLib](https://www.curseforge.com/minecraft/mc-mods/midnightlib/files) on Quilt & Fabric.

All configuration options are the same across all platforms.

## Config options
| Config Key | Default Value | Description | Min Value | Max Value |
|------------|---------------|-------------|-----------|-----------|
| | | **General Settings** | | |
| entityTrackingDistance | 64 | How close (in blocks) entities should be before TES starts tracking them | 8 | 512 |
| cacheCleanFrequency | 400 | How frequently TES should clear out its tracking cache. Generally this should stay at default, but if you are noticing issues you can try adjusting it | 20 | ~ |
| | | **HUD Settings** | | |
| hudEnabled | true | Whether the TES HUD should be enabled or not | - | - |
| hudTargetDistance | 64 | How close (in blocks) the player has to be to render a HUD for an entity under the crosshairs | 4 | 256 |
| hudTargetGracePeriod | 10 | How long (in ticks) after looking away from an entity before its HUD should stop rendering | 0 | ~ |
| hudEntityRender | true | Whether the TES HUD should render the entity's image | - | - |
| healthRenderType | COMBINED | Select the health render type for the TES HUD<br>Options:<br>NUMERIC - Use numeric values for health only<br>BAR - Use a health-bar style render<br>COMBINED - Use a health-bar style render with numeric values overlaid | - | - |
| hudHealthBarSegments | 
| hudHealthBarLength | 
| hudEntityDamageTint | 
| hudEntityName | 
| hudArmour | 
| hudEntityName | 
| hudPotionIcons | 
| hudOpacity | 
| hudBarFontBackingOpacity | 
| | | **In-World HUD Settings** | | |
| inWorldBarsEnabled | 
| inWorldHudActivation | 
| inWorldBarsRenderType | 
| inWorldHudOpacity | 
| inWorldBarsLength | 
| inWorldBarsSegments | 
| inWorldHudEntityName | 
| inWorldHudArmour | 
| inWorldHudEntityIcons | 
| inWorldHudPotionIcons | 
| inWorldHudNameOverride | 
| inWorldHudManualVerticalOffset | 
| | | **TES Particle Settings** | | |
| tesParticlesEnabled | 
| particleDecimalPoints | 
| particleScale | 
| verbalHealthParticles | 
| damageParticleColour | 
| healParticleColour | 