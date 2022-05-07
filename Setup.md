# Setup
![GitHub branch checks state](https://img.shields.io/github/checks-status/GamerCoder215/MobChip/master)
[![](https://jitpack.io/v/GamerCoder215/MobChip.svg)](https://jitpack.io/#GamerCoder215/MobChip)
[![](https://jitci.com/gh/GamerCoder215/MobChip/svg)](https://jitci.com/gh/GamerCoder215/MobChip)

## Installation

<details>
    <summary>Maven</summary>

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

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