TES provides a pretty accessible and flexible API for developers to use to integrate their own HUD elements or particle implementations.
It also gives easy access to the config options, held entity states, and other runtime data TES uses.

This opens the mod up for plenty of inter-compatibility options in an easy-to-use manner.

## Setup
First we'll need to add in the maven repo and dependency to the build.gradle file
### Repository
```groovy
repositories {
	maven {
		name = "TslatEntityStatus (TES) Maven Repo"
		url = "https://repo.repsy.io/mvn/tslat/tslatentitystatus"
	}
}
```
### Dependency
Then add in the dependency to your dependencies block:
**Forge:**
```groovy
dependencies {
	implementation fg.deobf("net.tslat.tes:TES-forge-${project.minecraft_version}:${project.tes_version}")
	// Example: implementation fg.deobf("net.tslat.tes:TES-forge-1.19.3:1.0.2")
}
```

**Fabric/Quilt:**
```groovy
dependencies {
	modImplementation "net.tslat.tes:TES-fabric-${project.minecraft_version}:${project.tes_version}"
	// Example: modImplementation "net.tslat.tes:TES-fabric-1.19.3-1.0.2"
}
```

### Mixin Plugin markers
You'll need to add plugin marker support to your `settings.gradle` file so that MixinGradle can function properly:
```groovy
pluginManagement {
    resolutionStrategy {
        eachPlugin {
            if (requested.id.toString() == 'org.spongepowered.mixin') {
                useModule("org.spongepowered:mixingradle:${requested.version}")
            }
        }
    }
}
```

### Forge Mixin Support
TES uses mixins to run, and if you're on Forge you will need to include mixin support for it to run in your IDE
```groovy
// Include the mixin plugin in your plugins block at the top of your build.gradle
plugins {
	id 'org.spongepowered.mixin' version '0.7-SNAPSHOT'
}

// Then add the refmap properties to your run configurations
runs {
	client {
		// Other existing lines here
		property 'mixin.env.remapRefMap', 'true'
		property 'mixin.env.refMapRemappingFile', "${buildDir}/createSrgToMcp/output.srg"
	}

	server {
		// Other existing lines here
		property 'mixin.env.remapRefMap', 'true'
		property 'mixin.env.refMapRemappingFile', "${buildDir}/createSrgToMcp/output.srg"
	}
}

// Then add the annotations processor to your dependencies
dependencies {
	// Other dependencies here

    if (System.getProperty("idea.sync.active") != "true") {
        annotationProcessor 'org.spongepowered:mixin:0.8.5:processor'
    }
}
```

Then refresh your gradle project and regen your run configurations, and you're good to go!

## Usage
Almost all of the files useful to you as a mod developer will be found in the [`api`](https://github.com/Tslat/TslatEntityStatus/tree/1.19.3/Common/src/main/java/net/tslat/tes/api) package.

Of particular note are the following classes, which are most likely to contain the things you're looking for:
* [TESAPI](https://github.com/Tslat/TslatEntityStatus/blob/1.19.3/Common/src/main/java/net/tslat/tes/api/TESAPI.java) - General access for most areas of the mod on any platform
* [TESConstants](https://github.com/Tslat/TslatEntityStatus/blob/1.19.3/Common/src/main/java/net/tslat/tes/api/TESConstants.java) - Access to mod-constants, including platform-agnostic [utils](https://github.com/Tslat/TslatEntityStatus/blob/1.19.3/Common/src/main/java/net/tslat/tes/api/util/TESUtil.java) and [networking](https://github.com/Tslat/TslatEntityStatus/blob/1.19.3/Common/src/main/java/net/tslat/tes/core/networking/TESNetworking.java) access
* [TESHudElement](https://github.com/Tslat/TslatEntityStatus/blob/1.19.3/Common/src/main/java/net/tslat/tes/api/TESHudElement.java) - Base interface for all TES HUD element renderers
* [TESParticle](https://github.com/Tslat/TslatEntityStatus/blob/1.19.3/Common/src/main/java/net/tslat/tes/api/TESParticle.java) - Base interface for all TES particle implementations

## Adding a TES Particle
TES makes particle access easy! Simply make a new instance of `TESParticle` or one of its existing subclasses, then pass it to `TESAPI#addTESParticle`
The rest will be taken care of for you.

Rendering, positioning, validity, and everything else is handled inside the TESParticle instance
Naturally, TES's particles are **client-side** only, and so particles must be added on the client-side. TES does not provide functionality for adding particles from the server

## Adding a TES HUD Element
TES has two 'HUD' components; the on-screen HUD, and the in-world HUD.
Both of these components are handled simultaneously in the same instance of `TESHudElement`

To add your own HUD element, create a new instance of `TESHudElement` and pass it to `TESAPI#addTESHudElement` at mod-initialization time along with its ID, and the rest will be handled for you.
Elements added to the HUD will be dependably-ordered, with each sequential being pre-positioned relative to the last element automatically before your `render` method is called