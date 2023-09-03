# Set Up Your Gradle Build Script

To integrate and automatically download Soulbound using Gradle, add the following to your `build.gradle`:

## Repositories
```gradle
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        forRepositories(fg.repository)
        filter {
            includeGroup "maven.modrinth"
        }
    }
}
```

## Dependencies

```gradle
dependencies {
    // This Is Version 1.6.0-ALPHA. It is recommended to always use the newest version
    implementation fg.deobf("maven.modrinth:soul-magic:U8tsvFK6")
}
```