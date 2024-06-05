# Setup

## Installation

<details>
    <summary>Maven</summary>

```xml
<project>
    
    <!-- Import Jitpack Repo -->
    
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
    
    <dependencies>
        <dependency>
            <groupId>com.github.datatags.MobChipLite</groupId>
            <artifactId>mobchip-bukkit</artifactId>
            <version>[VERSION]</version>
        </dependency>
    </dependencies>
    
</project>
```
</details>

<details>
    <summary>Gradle (Groovy)</summary>

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    // Use something like 1.9.1-SNAPSHOT for a stable release
    implementation 'com.github.datatags.MobChipLite:mobchip-bukkit:[VERSION]'
}
```
</details>

<details>
    <summary>Gradle (Kotlin DSL)</summary>

```kotlin
repositories {
    maven(url = "https://jitpack.io")
}

dependencies {
    implementation('com.github.datatags.MobChipLite:mobchip-bukkit:[VERSION]')
}
```
</details>