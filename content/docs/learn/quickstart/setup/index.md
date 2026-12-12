---
id: setup
title: Setup
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Setup

The setup for using Arrow in your project doesn't differ much from any other Kotlin library,
although some special steps are required for Android and Optics.
Check the [library reference](/learn/quickstart/libs) for the whole list of libraries
under the Arrow umbrella.

All Arrow libraries are Multiplatform-ready, so you can use them in all of your
[KMP](https://kotlinlang.org/docs/multiplatform.html) projects. Be aware that
some instructions here may need to be slightly changed in that situation.

### Enable the Maven Central repository

Arrow is published in [Maven Central](https://search.maven.org/), so you need to
enable it as a source of dependencies in your build.

<Tabs groupId="build">
  <TabItem value="gradleKotlin" label="Gradle (Kotlin)">

  ```kotlin
  repositories {
    mavenCentral()
  }
  ```

  </TabItem>
  <TabItem value="gradleGroovy" label="Gradle (Groovy)">

  ```groovy
  repositories {
    mavenCentral()
  }
  ```

  </TabItem>
  <TabItem value="maven" label="Maven">

:::info
  
Maven includes the Maven Central repository by default.

:::

  </TabItem>
  <TabItem value="amper" label="Kotlin Toolchain">

:::info

The Kotlin Toolchain includes the Maven Central repository by default.

:::

  </TabItem>
</Tabs>

### Include the dependencies

You're now ready to include Arrow in your project.
We recommend using
[version catalogs](https://docs.gradle.org/current/userguide/platforms.html)
in order to provide centralized management of versions.
This is especially helpful when
your Gradle build has several subprojects.

<Tabs groupId="build">

<TabItem value="gradleToml" label="libs.version.toml (Common)">

```yaml
[versions]
arrow = "2.4.0"
# other versions

[libraries]
arrow-core = { module = "io.arrow-kt:arrow-core", version.ref = "arrow" }
arrow-fx-coroutines = { module = "io.arrow-kt:arrow-fx-coroutines", version.ref = "arrow" }
# other dependencies
```

</TabItem>

<TabItem value="gradleKotlin" label="Gradle (Kotlin)">

```kotlin
dependencies {
  implementation(libs.arrow.core)
  implementation(libs.arrow.fx.coroutines)
}
```

</TabItem>

<TabItem value="gradleGroovy" label="Gradle (Groovy)">

```groovy
dependencies {
  implementation(libs.arrow.core)
  implementation(libs.arrow.fx.coroutines)
}
```

</TabItem>

<TabItem value="maven" label="Maven">

:::info

Version catalogs are not supported in Maven.

:::

</TabItem>
<TabItem value="amper" label="Kotlin Toolchain">

```yaml
dependencies:
  - $libs.arrow.core
  - $libs.arrow.fx.coroutines
```

</TabItem>
</Tabs>

There are other options to use Arrow in your project, which we summarize below.

<details>
<summary>Using a Bill-of-Materials (BOM)</summary>

Another way to keep a single version for all Arrow dependencies in your build is
to include `arrow-stack`, which declares versions for the rest of the components.

<Tabs groupId="build">
<TabItem value="gradleKotlin" label="Gradle (Kotlin)">

```kotlin
dependencies {
  implementation(platform("io.arrow-kt:arrow-stack:2.4.0"))
  // no versions on libraries
  implementation("io.arrow-kt:arrow-core")
  implementation("io.arrow-kt:arrow-fx-coroutines")
}
```

</TabItem>
<TabItem value="gradleGroovy" label="Gradle (Groovy)">

```groovy
dependencies {
  implementation platform('io.arrow-kt:arrow-stack:2.4.0')
  // no versions on libraries
  implementation 'io.arrow-kt:arrow-core'
  implementation 'io.arrow-kt:arrow-fx-coroutines'
}
```

</TabItem>
<TabItem value="maven" label="Maven">


```xml
<dependency>
    <groupId>io.arrow-kt</groupId>
    <artifactId>arrow-stack</artifactId>
    <version>2.4.0</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
<!-- no versions on libraries -->
<dependency>
  <groupId>io.arrow-kt</groupId>
  <artifactId>arrow-core</artifactId>
</dependency>
<dependency>
  <groupId>io.arrow-kt</groupId>
  <artifactId>arrow-fx-coroutines</artifactId>
</dependency>
```

</TabItem>
<TabItem value="amper" label="Kotlin Toolchain">

```yaml
dependencies:
  - bom: io.arrow-kt:arrow-stack:2.4.0
  - io.arrow-kt:arrow-core
  - io.arrow-kt:arrow-fx-coroutines
```

</TabItem>
</Tabs>

</details>

<details>
<summary>One by one</summary>

Simply include the desired library in the corresponding dependencies section.

<Tabs groupId="build">
<TabItem value="gradleKotlin" label="Gradle (Kotlin)">

```kotlin
dependencies {
  implementation("io.arrow-kt:arrow-core:2.4.0")
  implementation("io.arrow-kt:arrow-fx-coroutines:2.4.0")
}
```

</TabItem>
<TabItem value="gradleGroovy" label="Gradle (Groovy)">

```groovy
dependencies {
  implementation 'io.arrow-kt:arrow-core:2.4.0'
  implementation 'io.arrow-kt:arrow-fx-coroutines:2.4.0'
}
```

</TabItem>
<TabItem value="maven" label="Maven">


```xml
<dependency>
  <groupId>io.arrow-kt</groupId>
  <artifactId>arrow-core</artifactId>
  <version>2.4.0</version>
</dependency>
<dependency>
  <groupId>io.arrow-kt</groupId>
  <artifactId>arrow-fx-coroutines</artifactId>
  <version>2.4.0</version>
</dependency>
```

</TabItem>
<TabItem value="amper" label="Kotlin Toolchain">

```yaml
dependencies:
  - io.arrow-kt:arrow-core:2.4.0
  - io.arrow-kt:arrow-fx-coroutines:2.4.0
```

</TabItem>
</Tabs>

</details>

:::caution Eager dependency update policy

The Arrow team follows an eager dependency update policy. That means that Arrow libraries always depend on the most up-to-date version of the dependencies at the moment of release. In most cases, it is fine to use older versions of the dependencies; but in rare cases, the conflict leads to [`NoClassDefFoundError`](https://docs.oracle.com/javase/8/docs/api/java/lang/NoClassDefFoundError.html)s. If that happens, please try to update your dependencies to a more recent version, or [open an issue](https://github.com/arrow-kt/arrow/issues).

:::

### Library desugaring (for Android)

If you are using Arrow in Android, you should enable
[library desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) in your final application.
This is especially important if you use `arrow-collectors`, since that library uses APIs available only from Java 11 on.

### Plugin for Optics

If you're using the Optics component of Arrow, we provide a Kotlin compiler 
plugin that can derive most of the boilerplate required to use it.
We recommend to use the _compiler_ plugin, which supports Kotlin from 2.3.0 on.

<Tabs groupId="build">
<TabItem value="gradleKotlin" label="Gradle (Kotlin)">

```kotlin
plugins {
  id("io.arrow-kt.optics") version "2.4.0"
}
```

</TabItem>
<TabItem value="gradleGroovy" label="Gradle (Groovy)">

```groovy
plugins {
  id 'io.arrow-kt.optics' version '2.4.0'
}
```

</TabItem>
<TabItem value="amper" label="Kotlin Toolchain">

```yaml
settings:
  kotlin:
    # other settings
    compilerPlugins:
      - id: arrow.optics.plugin
        dependency: io.arrow-kt:arrow-optics-compiler-plugin:2.4.0
```

</TabItem>
</Tabs>

<details>
<summary>Arrow Optics via KSP</summary>

If you cannot use the compiler plugin for any reason (unsupported build tool,
or Kotlin older than 2.4.0), you should use the 
[KSP](https://kotlinlang.org/docs/ksp-overview.html) implementation instead.
If you are using it in a Multiplatform project or plan to,
we recommend checking the [official guide in Kotlin docs](https://kotlinlang.org/docs/ksp-multiplatform.html)
and the [related documentation in Koin](https://insert-koin.io/docs/setup/annotations/#kotlin-kts)
for guidance.

<Tabs groupId="build">
<TabItem value="gradleKotlin" label="Gradle (Kotlin)">

```kotlin
plugins {
  id("com.google.devtools.ksp") version "2.3.15"
}

dependencies {
  implementation("io.arrow-kt:arrow-optics:2.4.0")
  ksp("io.arrow-kt:arrow-optics-ksp-plugin:2.4.0")
}
```

</TabItem>
<TabItem value="gradleGroovy" label="Gradle (Groovy)">

```groovy
plugins {
  id 'com.google.devtools.ksp' version '2.3.15'
}

dependencies {
  implementation 'io.arrow-kt:arrow-optics:2.4.0'
  ksp 'io.arrow-kt:arrow-optics-ksp-plugin:2.4.0'
}
```

</TabItem>

<TabItem value="maven" label="Maven">

:::caution

There's no official support for KSP in Maven. 
[This project](https://github.com/Dyescape/kotlin-maven-symbol-processing)
provides unofficial support for that scenario.

:::

</TabItem>
<TabItem value="amper" label="Kotlin Toolchain">

```yaml
settings:
  kotlin:
    # other settings
    ksp:
      processors:
        - io.arrow-kt:arrow-optics-ksp-plugin:2.4.0
```

</TabItem>
</Tabs>

</details>

### Plugin for IntelliJ-based IDEs

If you are using an [IntelliJ IDEA](https://www.jetbrains.com/idea/) or any
other IDE from JetBrains, we strongly recommend installing the
[Arrow plugin](https://plugins.jetbrains.com/plugin/24550-arrow).
The plugin helps fix common problems, especially in the realm of
[typed errors](/learn/typed-errors/index.md) and suggests more idiomatic
alternatives when available.

### Alphas (development builds)

For those wanting to live on the edge, we provide alphas of our [development
branch](https://github.com/arrow-kt/arrow). Those are tagged with the upcoming
version, followed by `-alpha.` and the sequence number of the compilation. 
Check [Maven Central](https://central.sonatype.com/artifact/io.arrow-kt/arrow-core/versions)
for the most recent list of available versions.
