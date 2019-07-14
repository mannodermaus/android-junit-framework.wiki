> Using Groovy for your build scripts? Check out [this guide](https://github.com/mannodermaus/android-junit5/wiki/Configuration-DSL) instead.

When you apply the android-junit 5 plugin to your project, you will get some additional configuration options for your new power. This configuration can be found as a new category on `android.testOptions`, and it's called `junitPlatform`.

```kotlin
plugins {
  id("com.android.application")
  id("de.mannodermaus.android-junit5")
}

android {
  testOptions {
    junitPlatform {
      // Here it is!
    }
  }
}
```

### Configuration Parameters

You can pass a [Configuration Parameter](https://junit.org/junit5/docs/current/user-guide/#running-tests-config-params) to the JUnit Platform using the `configurationParameter(String, String)` method, or its pluralized companion, `configurationParameters(Map<String, String>)`.

```kotlin
android {
  testOptions {
    junitPlatform {
      configurationParameter("junit.jupiter.testinstance.lifecycle.default", "per_class")
      configurationParameters(mapOf(
        "some.other.parameter" to "a.value",
        "another.parameter" to "false"
      ))
    }
  }
}
```

### Per-Variant Test Filters

Arguably the most common usage of configuring unit tests is related to filtering and selecting which tests to actually run. The android-junit5 plugin provides a powerful and expressive language to specify [Tags & Engines](https://junit.org/junit5/docs/current/user-guide/#writing-tests-tagging-and-filtering) on each build variant of your project.

To specify rules for all build variants at once, use the `filters` clause:

```kotlin
android {
  testOptions {
    junitPlatform {
      filters {
// These patterns follow the same format as Gradle's include() API.
        // For example, include all classes containing "Test" or "Tests" in their name,
        // and exclude those containing "Ignored".
        // More info in the Gradle docs: 
        // https://docs.gradle.org/current/dsl/org.gradle.api.tasks.testing.Test.html#org.gradle.api.tasks.testing.Test:include(java.lang.String%5B%5D)
        includePattern("**/*Tests?*")
        excludePattern("**/*Ignored*")

        // Include all test classes tagged with @Tag("slow"), but exclude those annotated with @Tag("integration")
        includeTags("slow")
        excludeTags("integration")

        // Include the "my-framework" TestEngine, but exclude the "other-framework" TestEngine
        includeEngines("my-framework")
        excludeEngines("other-framework")
      }
    }
  }
}
```

On top of these global settings, you can specify specialized rules for each build variant, build type or flavor of your project through an optional `qualifier` on the `filters` method. Have a look at the following example:

```kotlin
android {
  // Assume two product flavors, and the default build types, "debug" and "release"
  flavorDimensions("my-dimension")
  productFlavors {
    create("flavor1") {
      setDimension("my-dimension")
    }
    create("flavor2") {
      setDimension("my-dimension")
    }
  }

  testOptions {
    junitPlatform {
      filters {
        // Exclude all "slow" tests by default
        excludeTags("slow")
      }
      filters("debug") {
        // Include all test classes tagged with @Tag("slow"), 
        // but only for the flavor1Debug & flavor2Debug variants.
        // This will overwrite the value inherited from the "filters" closure!
        includeTags("slow")
      }
      filters("flavor1Release") {
        // Exclude the "staging-engine" TestEngine, but only for the flavor1Release variant
        excludeEngines("staging-engine")
      }
    }
  }
}
```

The different specialization levels take priority over each other. From top to bottom, the following list shows the order of how the filters are applied to a build variant. Settings applied at a later point in the list overwrite contrarian settings applied before then:

1) Default
2) Build-type-specific (e.g. "debug")
3) Flavor-specific (e.g. "flavor1")
4) Variant-specific (e.g. "flavor1Debug")

### Instrumentation Tests

If you use JUnit 5 to write instrumentation tests running on-device, the Gradle Plugin provides a couple of safeguards to assist you with the integration. Specifically, it will alert you about some inconsistencies in the integration process as outlined [on this Wiki page](https://github.com/mannodermaus/android-junit5/wiki/Instrumentation-Tests-Setup).

```kotlin
android {
    testOptions {
        junitPlatform {
            instrumentationTests {
                // Whether or not to validate configuration of instrumentation tests in this build
                integrityCheckEnabled = true
            }
        }
    }
}
```