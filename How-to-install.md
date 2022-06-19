# Using hologram-framework as a dependency
[![](https://jitpack.io/v/eokasta/hologram-framework.svg)](https://jitpack.io/#eokasta/hologram-framework)

## Adding the repository and dependency

### Gradle
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.eokasta:hologram-framework:1.0.1'
}
```

### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.eokasta</groupId>
        <artifactId>hologram-framework</artifactId>
        <version>1.0.1</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```