This wiki page will explain how you can use an experimental version of MobChip through your build tool.

## Setup
This project uses the following JDKs, and building will fail without all 3:
- JDK 8 for MC 1.13-1.16.5
- JDK 16 for MC 1.17
- JDK 17 for MC 1.18+

If you haven't already installed all 3, go ahead and do so from your [favorite distribution center](https://adoptium.net/temurin/releases/).

You can check by running the following command in your terminal:
```bash
java --version

# Example Output
openjdk 17.0.1 2021-10-19
OpenJDK Runtime Environment Temurin-17.0.1+12 (build 17.0.1+12)
OpenJDK 64-Bit Server VM Temurin-17.0.1+12 (build 17.0.1+12, mixed mode, sharing)
```

First, clone the repository:
```bash
git clone https://github.com/GamerCoder215/MobChip.git

cd MobChip
```

Next, checkout on the branch/commit you want to use:

```bash
# In the folder with .git shown, the cloned repository

git checkout <branch_name>
git checkout <commit_hash>

# Checking out the v1.8.1 Branch
git checkout ver/1.8.1

# Checking out the commit with hash "840a4c6c"
git checkout 840a4c6c
```

Finally, Build and Install MobChip to your local Maven Repository.

**Versions before 1.9.0**

This step requires the [Maven Build Tool](https://maven.apache.org/install.html) to be installed.
```bash
# In the folder with .git shown, the cloned repository

# Cleans the working space, then installs the builds to your Local Maven Repository
mvn clean install
```

**Versions 1.9.0 and after**

v1.9.0 converted MobChip's build tool to [Gradle](https://gradle.org/install/), which means that tool has to be installed.
```bash
# In the folder with .git shown, the cloned repository

# Some unix-based (macOS and Linux) machines require additional permissions
chmod +x ./gradlew

# Cleans the working space, then installs the builds to your Local Maven Repository
./gradlew clean build publishToMavenLocal

# Or, if on windows
gradlew clean build publishToMavenLocal
```

## Implementation

### Maven Project
This will show you how to **shade** the experimental version if your project is using the Maven Build Tool.

If you don't already have the [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/), make sure you do:
```xml
<plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-shade-plugin</artifactId>
	<version>3.4.1</version>
	<executions>
		<execution>
			<phase>package</phase>
			<goals>
				<goal>shade</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```

Then, Insert this snippet into your `<dependencies>` list:
```xml
<dependency>
  <groupId>me.gamercoder215</groupId>
  <artifactId>mobchip-bukkit</artifactId>
  <version>[YOUR_EXPERIMENTAL_VERSION]-SNAPSHOT</version>
  <scope>compile</scope>
</dependency>

<!-- Shading v1.8.1-SNAPSHOT from the ver/1.8.1 branch -->
<dependency>
  <groupId>me.gamercoder215</groupId>
  <artifactId>mobchip-bukkit</artifactId>
  <version>1.8.1-SNAPSHOT</version>
  <scope>compile</scope>
</dependency>
```

### Gradle Project
This will show you how to use the experimental version if your project is using the Gradle Build Tool.

#### build.gradle
```groovy
repositories {
    // Other Repositories...
    mavenLocal()
}

dependencies {
    implementation 'me.gamercoder215:mobchip-bukkit:[YOUR_EXPERIMENTAL_VERSION]'

    // Example: v1.8.1
    implementation 'me.gamercoder215:mobchip-bukkit:1.8.1-SNAPSHOT'
}
```

#### build.gradle.kts
```kts
repositories {
    // Other Repositories...
    mavenLocal()
}

dependencies {
    implementation("me.gamercoder215:mobchip-bukkit:[YOUR_EXPERIMENTAL_VERSION]")

    // Example: v1.8.1
    implementation("me.gamercoder215:mobchip-bukkit:1.8.1-SNAPSHOT")
}
```


