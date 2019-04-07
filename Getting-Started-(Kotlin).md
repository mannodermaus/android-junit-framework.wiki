This is a small guide designed to get you started with JUnit 5 integration in your Android project using the Kotlin DSL. For more detailed instructions and information on selected topics, please check the sidebar.

> Using Groovy for your build scripts? Check out [this guide](https://github.com/mannodermaus/android-junit5/wiki/Getting-Started) instead.

### Step 0: Check requirements

Using this plugin comes with a few requirements. Before you start, make sure to update your environment:

* Use Android Gradle Plugin `3.2.0-alpha18` or higher
* Use Gradle `4.7` or higher
* Use Java 8

### Step 1: Download plugin

In your root `build.gradle.kts` file, add the plugin:

```kotlin
buildscript {
  dependencies {
    classpath("de.mannodermaus.gradle.plugins:android-junit5:<latest-version>")
  }
}
```

Please replace `<latest-version>` with whatever comes up on top on [the Releases page](https://github.com/mannodermaus/android-junit5/releases).

### Step 2: Apply plugin

In your module's `build.gradle.kts` file, apply the plugin at the top, below your Android plugin.

```kotlin
plugins {
  id("com.android.application")
  id("de.mannodermaus.android-junit5")
}
```

### Step 3: Add dependencies

Finally, add the JUnit 5 dependencies that you need to your module's `build.gradle.kts`, too.

```kotlin
dependencies {
  // (Required) Writing and executing Unit Tests on the JUnit Platform
  testImplementation("org.junit.jupiter:junit-jupiter-api:5.4.1")
  testRuntimeOnly("org.junit.jupiter:junit-jupiter-engine:5.4.1")

  // (Optional) If you need "Parameterized Tests"
  testImplementation("org.junit.jupiter:junit-jupiter-params:5.4.1")

  // (Optional) If you also have JUnit 4-based tests
  testImplementation("junit:junit:4.12")
  testImplementation("org.junit.vintage:junit-vintage-engine:5.4.1")
}
```

### Step 4: Configure Java 8

To leverage all the fancy features provided by JUnit 5, it might be necessary to manually configure your project for Java 8. To achieve this, you add the following to your module's `build.gradle`:

```groovy
// For Java
android {
  compileOptions {
      sourceCompatibility = JavaVersion.VERSION_1_8
      targetCompatibility = JavaVersion.VERSION_1_8
  }
}

// For Kotlin
import org.jetbrains.kotlin.gradle.tasks.KotlinCompile

tasks.withType(KotlinCompile::class).configureEach {
    kotlinOptions {
        jvmTarget = JavaVersion.VERSION_1_8.toString()
    }
}
```

Now you're ready to write JUnit 5!

## Full example

<details>
<summary>Click to expand</summary>

#### Assumed File Structure

```
root/
|__ build/
|__ module/
    |__ build/
    |__ src/
    |__ build.gradle.kts
|__ build.gradle.kts
|__ settings.gradle.kts
```
#### 1) `root/build.gradle.kts`

```kotlin
buildscript {
  repositories {
    google()
    // 1) Add JCenter repository
    jcenter()
  }
  dependencies {
    classpath("com.android.tools.build:gradle:3.4.0-rc03")
    classpath(kotlin("gradle-plugin", "1.3.21"))
    // 2) Add Plugin dependency
    classpath("de.mannodermaus.gradle.plugins:android-junit5:1.4.1.0")
  }
}

allprojects {
  repositories {
    google()
    jcenter()
  }
}
```

#### 2) `module/build.gradle.kts`

```kotlin
import de.mannodermaus.gradle.plugins.junit5.junitPlatform
import org.jetbrains.kotlin.gradle.tasks.KotlinCompile

plugins {
  id("com.android.application")
  id("kotlin-android")
  // 3) Apply Plugin
  id("de.mannodermaus.android-junit5")
}

// 4a) Enable Java 8 (for Kotlin)
tasks.withType(KotlinCompile::class).configureEach {
  kotlinOptions {
    jvmTarget = JavaVersion.VERSION_1_8.toString()
  }
}

android {
  compileSdkVersion(28)
  defaultConfig {
    minSdkVersion(15)
    targetSdkVersion(28)
    versionCode = 1
    versionName = "1.0"
    testInstrumentationRunner = "android.support.test.runner.AndroidJUnitRunner"
  }

  // 4b) Enable Java 8 (for Java)
  compileOptions {
    sourceCompatibility = JavaVersion.VERSION_1_8
    targetCompatibility = JavaVersion.VERSION_1_8
  }

  testOptions {
    // 5) Configure JUnit 5, if necessary
    junitPlatform {
      // Configuration goes here!
    }
  }
}

dependencies {
  // 6) Add JUnit 5 dependencies
  testImplementation("org.junit.jupiter:junit-jupiter-api:5.4.1")
  testRuntimeOnly("org.junit.jupiter:junit-jupiter-engine:5.4.1")
}
```
</details>
