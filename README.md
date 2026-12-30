# TimeTrackerSDK

![Version](https://img.shields.io/github/v/tag/gurnoorpannu/TimeTrackersdk?label=version)
[![JitPack](https://jitpack.io/v/gurnoorpannu/TimeTrackersdk.svg)](https://jitpack.io/#gurnoorpannu/TimeTrackersdk)

A small Kotlin library that tells you how long things take in your Android app.

Requires Android 7.0 (API 24) or higher.

---

## Installation

**1. Add JitPack to `settings.gradle.kts`:**

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

**2. Add the library to `app/build.gradle.kts`:**

```kotlin
dependencies {
    implementation("com.github.gurnoorpannu:TimeTrackersdk:v1.0.1")
}
```

---

## Usage

### Turn it on for debug builds only

Put this in your activity's `onCreate()`:

```kotlin
TimeTracker.isEnabled = BuildConfig.DEBUG
TimeTracker.logger = { tag, msg -> Log.d(tag, msg) }
```

`BuildConfig.DEBUG` needs `buildFeatures { buildConfig = true }` in your `app/build.gradle.kts`.

### Time a block of code

```kotlin
TimeTracker.measure("load_settings") {
    loadSettings()
}
```

### Start and stop by hand

```kotlin
TimeTracker.start("load_user")
loadUser()
TimeTracker.stop("load_user")

val duration = TimeTracker.getDuration("load_user") // milliseconds, or null
```

### Log every recorded time

```kotlin
TimeTracker.printAllDurations()
```

### Clear everything

```kotlin
TimeTracker.reset()
```

Results appear in Logcat under the tag `TimeTracker`.

---

## Jetpack Compose example

```kotlin
@Composable
fun Greeting(name: String) {
    LaunchedEffect(Unit) {
        TimeTracker.measure("greeting") {
            delay(100) // your work here
        }
    }

    Text("Hello $name!")
}
```

Call `TimeTracker` from an effect such as `LaunchedEffect`, not directly in the composable body, which can run many times.

---

## ViewModel example

```kotlin
class UserViewModel(private val repository: UserRepository) : ViewModel() {
    fun loadUser() {
        viewModelScope.launch {
            TimeTracker.measure("load_user") {
                repository.fetchUser()
            }
        }
    }
}
```

---

## Where to use it

- Activities and fragments
- ViewModels
- Repositories and use cases
- Compose, inside effects

---

## Good to know

- When `isEnabled` is `false`, nothing is timed, and your code inside `measure` still runs.
- Set your own `logger` to send messages somewhere other than Logcat, or set it to `null` for no logging.
