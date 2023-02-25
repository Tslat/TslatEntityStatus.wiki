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
| hudEnabled | true | Whether the TES HUD should be enabled or not | | |
| hudTargetDistance | 64 | How close (in blocks) the player has to be to render a HUD for an entity under the crosshairs | 4 | 256 |
| hudTargetGracePeriod | 10 | How long (in ticks) after looking away from an entity before its HUD should stop rendering | 0 | ~ |
| hudEntityRender | true | Whether the TES HUD should render the entity's image | | |
| healthRenderType | COMBINED | Select the health render type for the TES HUD<br>
Options:<br>
NUMERIC - Use numeric values for health only<br>
BAR - Use a health-bar style render<br>
COMBINED - Use a health-bar style render with numeric values overlaid | | |
| hudHealthBarSegments | true | Set whether the TES HUD health bar should render bar-segments | | |
| hudHealthBarLength | 100 | Set how long the TES HUD health bar should be | 10 | ~ |
| hudEntityDamageTint | false | Set whether the TES HUD's entity icon should keep the red 'tint' entities get when the real entity takes damage or not | | |
| hudEntityName | true | Whether the TES HUD should render the entity's name | | |
| hudArmour | true | Whether the TES HUD should render the entity's armour and toughness | | |
| hudEntityIcons | true | Whether the TES HUD should render the entity's alignment icons | | |
| hudPotionIcons | true | Whether the TES HUD should render the entity's effect icons | | |
| hudOpacity | 1 | Set how opaque the TES HUD should be, overall. The lower the value, the more transparent the HUD will be | 0 | 1 |
| hudBarFontBackingOpacity | 0.5 |Set how opaque the background behind the text on TES bars, if a render type is set that renders text | 0 | 1 |
| | | **In-World HUD Settings** | | |
| inWorldBarsEnabled | true | Whether TES should do in-world entity status bars | | |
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