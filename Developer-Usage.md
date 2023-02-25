TES provides a pretty accessible and flexible API for developers to use to integrate their own HUD elements or particle implementations.
It also gives easy access to the config options, held entity states, and other runtime data TES uses.

This opens the mod up for plenty of inter-compatibility options in an easy-to-use manner.

## Setup
First we'll need to add in the maven repo and dependency to the build.gradle file
```groovy
repositories {
 ...other repositories here

	maven {
		name = "TslatEntityStatus (TES) Maven Repo"
		url = "https://repo.repsy.io/mvn/tslat/tslatentitystatus"
	}
}
```

Then add in the dependency to your dependencies block:
**Forge:**
```groovy
dependencies {
...other dependencies here

	implementation fg.deobf("net.tslat.tes:TES-forge-${project.minecraft_version}:${project.tes_version}")
	// Example: implementation fg.deobf("net.tslat.tes:TES-forge-1.19.3:1.0.1")
}
```

**Fabric/Quilt:**
```groovy
dependencies {
	modImplementation "net.tslat.tes:TES-fabric-${project.minecraft_version}:${project.tes_version}"
	// Example: modImplementation "net.tslat.tes:TES-fabric-1.19.3-1.0.1"
}
```