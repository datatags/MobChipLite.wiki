# Setup

## Installation
![GitHub](https://img.shields.io/github/license/gmitch215/MobChip)
[![GitHub branch checks state](https://github.com/gmitch215/MobChip/actions/workflows/build.yml/badge.svg)](https://github.com/gmitch215/MobChip/actions/workflows/build.yml)
[![](https://jitpack.io/v/gmitch215/MobChip.svg)](https://jitpack.io/#gmitch215/MobChip)
![GitHub release (latest by date)](https://img.shields.io/github/v/release/gmitch215/MobChip?style=plastic)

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