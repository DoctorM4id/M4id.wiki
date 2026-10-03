Welcome to the M4id wiki!

# Getting Started

### Fabric

<details>
  <summary>gradle.kts</summary>

```groovy
repositories {
	maven { url = uri("https://jitpack.io") }
}

dependencies {
	modImplementation("com.github.DoctorM4id.M4id:${project.minecraft_version}-fabric:${project.m4id_version}")
}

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
