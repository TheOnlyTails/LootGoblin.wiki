# Welcome to the LootTables wiki!

LootTables is a [Kotlin](https://kotl.in) wrapper and DSL for the loot table creation system in [Minecraft](https://minecraft.net), using the [Minecraft Forge](https://github.com/MinecraftForge/MinecraftForge) mod loader.

## Setting up

It's simple! LootTables is uploaded to the Maven Central Repository, and you can access it in your projects using the `mavenCentral()` method, like so:

_Don't forget to replace the VERSION key with this version_: [![Maven metadata URL](https://img.shields.io/maven-metadata/v?color=blue&label=maven%20central&logo=gradle&metadataUrl=https%3A%2F%2Fs01.oss.sonatype.org%2Fservice%2Flocal%2Frepositories%2Freleases%2Fcontent%2Fcom%2Ftheonlytails%2Floottables%2Fmaven-metadata.xml&style=flat)](https://search.maven.org/artifact/com.theonlytails/loottables)

#### For Gradle/Groovy (`build.gradle`):
```groovy
repositories {
    mavenCentral()
}

dependencies {
    def lootTables = fg.deobf(project.dependencies.create(group: "com.theonlytails", name: "loottables", version: VERSION) {
	    transitive = false
    })
    
    implementation fg.deobf(lootTables)
}
```

#### Gradle/Kotlin
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    val lootTables = project.dependencies.create(group = "com.theonlytails", name = "loottables", version = VERSION)
		.apply { isTransitive = false }

    implementation(project.the<DependencyManagementExtension>().deobf(lootTables))
}
```
The `isTransitive` property is added to make sure the library is imported correctly.


## Contributing to LootTables

Before contributing, please read the [contribution guidelines](https://github.com/TheOnlyTails/LootTables/blob/main/CONTRIBUTING.md) carefully, and follow the steps in them one-by-one. (Note: A full list of the triage team members can be found [here](https://github.com/TheOnlyTails/LootTables/wiki/Triage-Team))