Welcome to the M4id wiki!

# Getting Started


M4id is published through [JitPack](https://jitpack.io/#DoctorM4id/M4id). Each Minecraft version and loader is its own artifact, named `<minecraft>-<loader>` (for example `1.21.1-fabric`).

**Gradle (Kotlin DSL)**

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    // Fabric
    modImplementation("com.github.DoctorM4id.M4id:1.21.1-fabric:0.1.0-alpha.4")

    // NeoForge
    implementation("com.github.DoctorM4id.M4id:1.21.1-neoforge:0.1.0-alpha.4")
}
```

The JitPack page shows the exact snippet for each tag. See the [tags](https://github.com/DoctorM4id/M4id/tags) for available versions.

**Loader notes**

- **Fabric:** the Kotlin standard library and `kotlinx.serialization` are bundled into the jar.
- **NeoForge:** requires [Kotlin for Forge](https://github.com/thedarkcolour/KotlinForForge) at runtime.


```
</details>

### NeoForge

<details>
  <summary>gradle.kts</summary>

```groovy
repositories {
	maven { url = uri("https://jitpack.io") }
}

dependencies {
	modImplementation("com.github.DoctorM4id.M4id:${project.minecraft_version}-neoforge:${project.m4id_version}")
}

```
</details>
