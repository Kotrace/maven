# kotrace-maven

A static [Maven repository](https://maven.apache.org/) served over GitHub Pages at
**`https://maven.kotrace.dev`**. Anonymous pull, no credentials.

## Consume

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven { url = uri("https://maven.kotrace.dev") }
    }
}
// build.gradle.kts
implementation(platform("dev.kotrace:kotrace-bom:<version>"))
implementation("dev.kotrace:kotrace")
implementation("dev.kotrace:kotrace-okhttp")       // OkHttp
implementation("dev.kotrace:kotrace-ktor-client")  // Ktor client
implementation("dev.kotrace:kotrace-room")         // Android Room
```

The [changelog](https://github.com/Kotrace/kotrace/blob/main/CHANGELOG.md) lists the versions, newest first.

## Contents

All of them are built from [`Kotrace/kotrace`](https://github.com/Kotrace/kotrace).

| Artifact | For |
|---|---|
| `dev.kotrace:kotrace` | the core: JVM, Android and iOS. A Maven build takes `kotrace-jvm` |
| `dev.kotrace:kotrace-okhttp` | OkHttp, on the JVM and Android |
| `dev.kotrace:kotrace-ktor-client` | the Ktor client, on the JVM, Android and iOS. A Maven build takes `kotrace-ktor-client-jvm` |
| `dev.kotrace:kotrace-room` | Android Room |
| `dev.kotrace:kotrace-bom` | one version for all of the above |

The `-iosarm64` and `-iossimulatorarm64` artifacts are what Gradle picks for iOS; do not depend on them directly.

## Publish into it

From a source repo's build, point `maven-publish` at a local checkout of this repo and publish, then
commit + push here. GitHub Pages serves the new files. Example (kotrace):

```bash
./gradlew publishAllPublicationsToKotraceMavenRepository -Pkotrace.maven.repo.dir=/path/to/this/checkout
```

`CNAME` pins the custom domain; `.nojekyll` stops GitHub Pages from hiding the `_`-prefixed metadata.
