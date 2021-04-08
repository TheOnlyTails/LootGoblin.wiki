# Welcome to the LootTables wiki!

LootTables is a [Kotlin](https://kotl.in) wrapper and DSL for the loot table creation system in [Minecraft](https://minecraft.net), using the [Minecraft Forge](https://github.com/MinecraftForge/MinecraftForge) mod loader.

## Setting up

It's simple! LootTables is stored here, on GitHub, and you can access it in your projects using [JitPack](https://jitpack.io), like this:

###### Don't forget to replace the VERSION key with this version: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.theonlytails/loottables/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.theonlytails/loottables)


#### For Gradle/Groovy (`build.gradle`):
```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation fg.deobf(project.dependencies.create(group: "com.theonlytails", name: "loottables", version: VERSION) {
	transitive = false
    })
}
```

#### For Gradle/Kotlin (`build.gradle.kts`):
```kotlin
repositories {
    maven(url = "https://jitpack.io")
}

dependencies {
    implementation(project.the<DependencyManagementExtension>()
	.deobf(project.dependencies.create(group = "com.theonlytails", name = "loottables", version = VERSION)
		.apply {
			isTransitive = false
		}
	))
}
```

## Contributing to LootTables

Before contributing, please read the [contribution guidelines](https://github.com/TheOnlyTails/LootTables/blob/main/CONTRIBUTING.md) carefully, and follow the steps in them one-by-one. (Note: A full list of the triage team members can be found [here](https://github.com/TheOnlyTails/LootTables/wiki/Triage-Team))