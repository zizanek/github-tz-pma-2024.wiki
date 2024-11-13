Room DB postup

## 1) Databázová vrstva aplikace - gradle soubory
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

## 2) Databázová vrstva aplikace - entita/třída Note

vytvoříme nový Kotlin soubor s názvem `Note.kt`
```
package com.example.myapp014amynotehub

import android.icu.text.CaseMap.Title
import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "note_table")

data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // ID poznámky, automaticky generované
    val title: String,  // Název poznámky
    val content: String,  // Obsah poznámky
    val categoryId: Int? = null  // Volitelný odkaz na kategorii
)

```

## 3) Databázová vrstva aplikace - entita/třída Category
```
package com.example.myapp014amynotehub

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "category_table")

data class Category(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // Automaticky generované ID kategorie
    val name: String  // Název kategorie
)
```
## 4) Databázová vrstva aplikace - entita/třída Tag - pro štítky
```
package com.example.myapp014amynotehub

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "tag_table")
data class Tag(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // Automaticky generované ID štítku
    val name: String  // Název štítku
)
```


## 5) Databázová vrstva aplikace - Vytvoření křížové tabulky mezi poznámkami a štítky

`NoteTagCrossRef.kt`
```
package com.example.myapp014amynotehub

import androidx.room.Entity

@Entity(primaryKeys = ["noteId", "tagId"])

data class NoteTagCrossRef(
    val noteId: Int,  // ID poznámky
    val tagId: Int    // ID štítku
)
```
## 6) Databázová vrstva aplikace - 
## 7) Databázová vrstva aplikace - 
## 8) Databázová vrstva aplikace - 
## 9) Databázová vrstva aplikace - 
## 10) Databázová vrstva aplikace - 
## 11) Databázová vrstva aplikace - 
## 12) Databázová vrstva aplikace - 