Room DB postup

## 1) Databázová vrstva aplikace
https://developer.android.com/training/data-storage/room#kts
https://developer.android.com/build/migrate-to-ksp#add-ksp

First, declare the KSP plugin in your top level build.gradle.kts file. 
```
plugins {
    id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false
}
```

Then, enable KSP in your module-level build.gradle.kts file:
```
plugins {
    id("com.google.devtools.ksp")
}
```
```
dependencies {
    val room_version = "2.6.1"

    implementation("androidx.room:room-runtime:$room_version")

    // If this project uses any Kotlin source, use Kotlin Symbol Processing (KSP)
    // See [Add the KSP plugin to your project](https://developer.android.com/build/migrate-to-ksp#add-ksp)
    ksp("androidx.room:room-compiler:$room_version")


}
```

provedeme **gradle sync**
