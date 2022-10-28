# Setup

## Installation
![GitHub](https://img.shields.io/github/license/GamerCoder215/MobChip)
[![GitHub branch checks state](https://github.com/GamerCoder215/MobChip/actions/workflows/build.yml/badge.svg)](https://github.com/GamerCoder215/MobChip/actions/workflows/build.yml)
[![](https://jitpack.io/v/GamerCoder215/MobChip.svg)](https://jitpack.io/#GamerCoder215/MobChip)
[![](https://jitci.com/gh/GamerCoder215/MobChip/svg)](https://jitci.com/gh/GamerCoder215/MobChip)
![GitHub release (latest by date)](https://img.shields.io/github/v/release/GamerCoder215/MobChip?style=plastic)

<details>
    <summary>Maven</summary>

```xml
<project>
    
    <!-- Import JitPack Repo -->
    
    <repositories>
        <repository>
            <id>codemc-snapshots</id>
            <url>https://repo.codemc.io/repository/maven-snapshots/</url>
        </repository>
    </repositories>
    
    <dependencies>
        <dependency>
            <groupId>me.gamercoder215</groupId>
            <artifactId>mobchip-bukkit</artifactId>
            <version>[VERSION]</version>
            
            <!-- Use master-SNAPSHOT for Experimental Features on master branch -->
            
            <!-- Use something like 1.6.1-SNAPSHOT for a stable release -->
        </dependency>
    </dependencies>
    
</project>
```
</details>

<details>
    <summary>Gradle (Groovy)</summary>

```gradle
repositories {
    maven { url 'https://repo.codemc.io/repository/maven-snapshots/' }
}

dependencies {
    implementation 'me.gamercoder215:mobchip-bukkit:[VERSION]'
    
    // Use "master-SNAPSHOT" as version for Experimental Features on master branch
    // Use something like "1.6.1-SNAPSHOT" as version for a stable release
}
```
</details>

<details>
    <summary>Gradle (Kotlin DSL)</summary>

```kotlin
repositories {
    maven(url = "https://repo.codemc.io/repository/maven-snapshots/")
}

dependencies {
    implementation('me.gamercoder215:mobchip-bukkit:[VERSION]')

    // Use "master-SNAPSHOT" as version for Experimental Features on master branch
    // Use something like "1.6.1-SNAPSHOT" as version for a stable release
}
```
</details>
<!-- Base Module - Used for Base Classes -->

<dependencies>
    <dependency>
        <groupId>com.github.GamerCoder215.MobChip</groupId>
        <artifactId>mobchip-base</artifactId>
        <version>[VERSION]</version>
    </dependency>
    
    <!-- Bukkit Module - Used for Development & Events - Contains Base -->
    <dependency>
        <groupId>com.github.GamerCoder215.MobChip</groupId>
        <artifactId>mobchip-bukkit</artifactId>
        <version>[VERSION]</version> <!-- Example: 1.0.0 -->
    </dependency>
</dependencies>
```
</details>

<details>
    <summary>Gradle (Groovy)</summary>

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.GamerCoder215.MobChip:mobchip-base:[VERSION]'
}
```
</details>