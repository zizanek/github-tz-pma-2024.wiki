Room DB postup

1) Databázová vrstva aplikace
https://developer.android.com/training/data-storage/room#kts
https://developer.android.com/build/migrate-to-ksp#add-ksp

_First, declare the KSP plugin in your top level build.gradle.kts file. _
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


build.gradle

dependencies {
    def room_version = "2.5.0"
    implementation "androidx.room:room-runtime:$room_version"
    kapt "androidx.room:room-compiler:$room_version"
    // Optional: Room with Kotlin Extensions and Coroutines support
    implementation "androidx.room:room-ktx:$room_version"
}