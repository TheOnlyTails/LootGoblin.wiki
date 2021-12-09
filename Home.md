# Welcome to the LootGoblin wiki!

LootGoblin is a [Kotlin](https://kotl.in) wrapper and DSL for the loot table creation system in [Minecraft](https://minecraft.net), using the [Minecraft Forge](https://github.com/MinecraftForge/MinecraftForge) mod loader.

## Setting up

It's simple! LootGoblin is uploaded to the Maven Central Repository, and you can access it in your projects using the `mavenCentral()` method, like so:

_Don't forget to replace the `VERSION` parameter with this version_: [![Maven metadata URL](https://img.shields.io/maven-central/v/com.theonlytails/lootgoblin?color=blue)](https://search.maven.org/artifact/com.theonlytails/lootgoblin)

#### For Gradle/Groovy (`build.gradle`)
```gradle
repositories {
    mavenCentral()
}

dependencies {
	implementation fg.deobf("com.theonlytails:lootgoblin:VERSION")
}
```

#### Gradle/Kotlin (`build.gradle.kts`)
```kt
repositories {
    mavenCentral()
}

dependencies {
	implementation(fg.deobf(group = "com.theonlytails", name = "lootgoblin", version = "VERSION"))
}
```

## Contributing to LootGoblin

Before contributing, please read the [contribution guidelines](https://github.com/TheOnlyTails/LootGoblin/blob/main/CONTRIBUTING.md) carefully and follow the steps in them one-by-one.