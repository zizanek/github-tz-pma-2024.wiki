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

Tímto způsobem můžeme každé poznámce přiřadit více štítků a každý štítek může být připojen k více poznámkám, což vytváří mnoho-na-mnoho (**m:n**) vztah mezi poznámkami a štítky.

`NoteTagCrossRef.kt`
```
package com.example.myapp014amynotehub

import androidx.room.Entity

@Entity(tableName = "note_tag_cross_ref", primaryKeys = ["noteId", "tagId"])

data class NoteTagCrossRef(
    val noteId: Int,  // ID poznámky
    val tagId: Int    // ID štítku
)
```
## 6) Databázová vrstva aplikace - Vytvoření DAO rozhraní pro poznámky (`NoteDao.kt`) - interface
Vytvoření prvního DAO (Data Access Object) rozhraní, které nám umožní manipulaci s daty v tabulce Note.
```
package com.example.myapp014amynotehub

import androidx.room.Dao
import androidx.room.Delete
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import kotlinx.coroutines.flow.Flow

@Dao
interface NoteDao {

    // Vloží novou poznámku do databáze
    @Insert
    suspend fun insert(note: Note)

    // Aktualizuje existující poznámku
    @Update
    suspend fun update(note: Note)

    // Smaže zadanou poznámku
    @Delete
    suspend fun delete(note: Note)

    // Načte všechny poznámky a vrátí je jako Flow, které umožňuje pozorování změn
    @Query("SELECT * FROM note_table ORDER BY id DESC")
    fun getAllNotes(): Flow<List<Note>>

}
```

## 7) Databázová vrstva aplikace - Vytvoření DAO rozhraní pro kategorie (CategoryDao)
```
package com.example.myapp014amynotehub

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import androidx.room.Delete
import kotlinx.coroutines.flow.Flow

@Dao
interface CategoryDao {

    // Vloží novou kategorii do databáze
    @Insert
    suspend fun insert(category: Category)

    // Aktualizuje existující kategorii
    @Update
    suspend fun update(category: Category)

    // Smaže zadanou kategorii
    @Delete
    suspend fun delete(category: Category)

    // Načte všechny kategorie a vrátí je jako Flow
    @Query("SELECT * FROM category_table ORDER BY name ASC")
    fun getAllCategories(): Flow<List<Category>>
}
```
## 8) Databázová vrstva aplikace - Vytvoření DAO rozhraní pro štítky (TagDao)
```
package com.example.myapp014amynotehub

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import androidx.room.Delete
import kotlinx.coroutines.flow.Flow

@Dao
interface TagDao {

    // Vloží nový štítek do databáze
    @Insert
    suspend fun insert(tag: Tag)

    // Aktualizuje existující štítek
    @Update
    suspend fun update(tag: Tag)

    // Smaže zadaný štítek
    @Delete
    suspend fun delete(tag: Tag)

    // Načte všechny štítky a vrátí je jako Flow
    @Query("SELECT * FROM tag_table ORDER BY name ASC")
    fun getAllTags(): Flow<List<Tag>>
}
```

## 9) Databázová vrstva aplikace - Vytvoření DAO rozhraní pro křížovou tabulku (NoteTagDao)
```
package com.example.myapp014amynotehub

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Transaction
import kotlinx.coroutines.flow.Flow

@Dao
interface NoteTagDao {

    // Vloží vazbu mezi poznámkou a štítkem
    @Insert
    suspend fun insert(noteTagCrossRef: NoteTagCrossRef)

    // Načte všechny štítky přidružené k určité poznámce
    @Transaction
    @Query("SELECT * FROM tag_table INNER JOIN note_tag_cross_ref ON tag_table.id = note_tag_cross_ref.tagId WHERE note_tag_cross_ref.noteId = :noteId")
    fun getTagsForNote(noteId: Int): Flow<List<Tag>>

    // Načte všechny poznámky přidružené k určitému štítku
    @Transaction
    @Query("SELECT * FROM note_table INNER JOIN note_tag_cross_ref ON note_table.id = note_tag_cross_ref.noteId WHERE note_tag_cross_ref.tagId = :tagId")
    fun getNotesForTag(tagId: Int): Flow<List<Note>>
}
```
`getTagsForNote`: Vrátí všechny štítky, které jsou připojené k dané poznámce (identifikované noteId), pomocí SQL spojení mezi `tag_table` a `note_tag_cross_ref`.

getNotesForTag: Vrátí všechny poznámky, které mají daný štítek (identifikované tagId), pomocí SQL spojení mezi `note_table` a `note_tag_cross_ref`.

## 10) Databázová vrstva aplikace - Vytvoření třídy databáze (NoteHubDatabase)
Nyní vytvoříme hlavní Room Database třídu, která propojí všechny naše DAO a bude sloužit jako centrální bod pro práci s databází.

```
package com.example.myapp014amynotehub

import androidx.room.Database
import androidx.room.RoomDatabase

@Database(
    entities = [Note::class, Category::class, Tag::class, NoteTagCrossRef::class],
    version = 1,
    exportSchema = false
)

abstract class NoteHubDatabase : RoomDatabase() {

    abstract fun noteDao(): NoteDao
    abstract fun categoryDao(): CategoryDao
    abstract fun tagDao(): TagDao
    abstract fun noteTagDao(): NoteTagDao
}
```
- `@Database`: Tato anotace označuje třídu jako Room Database. Uvádíme zde seznam entit (tabulek), které budou součástí databáze, a verzi databáze (version = 1).
- `abstract class NoteHubDatabase`: Třída `NoteHubDatabase` dědí od `RoomDatabase`, což umožňuje `Room` vytvořit instanci databáze.
- `abstract fun noteDao()`, `categoryDao()`,` tagDao()`, `noteTagDao()`: Metody, které poskytují přístup k jednotlivým DAO.


## 11) Databázová vrstva aplikace - Vytvoření Singleton instance pro NoteHubDatabase (`NoteHubDatabaseInstance.kt`)
Nastavíme instanci databáze jako Singleton. To zajistí, že databáze bude inicializována jen jednou a pak opakovaně používána, což je efektivní a bezpečný přístup.

Tento soubor (`NoteHubDatabaseInstance.kt`) bude obsahovat logiku pro vytvoření jediného instance databáze.

```
package com.example.myapp014amynotehub

import android.content.Context
import androidx.room.Room

object NoteHubDatabaseInstance {

    // Lazy inicializace instance databáze
    @Volatile
    private var INSTANCE: NoteHubDatabase? = null

    // Funkce pro získání instance databáze
    fun getDatabase(context: Context): NoteHubDatabase {
        // Pokud je instance null, inicializuje ji
        return INSTANCE ?: synchronized(this) {
            val instance = Room.databaseBuilder(
                context.applicationContext,
                NoteHubDatabase::class.java,
                "notehub_database"
            ).build()
            INSTANCE = instance
            instance
        }
    }

}
```
`@Volatile`: Zajistí, že se hodnota INSTANCE okamžitě projeví všem vláknům, což je důležité pro bezpečný přístup k jediné instanci.
`synchronized(this)`: Zajistí, že při inicializaci databáze ji vytvoří pouze jedno vlákno, což je klíčové pro správnou inicializaci.
`Room.databaseBuilder`: Vytváří instanci databáze pomocí názvu "notehub_database". Tento název je identifikátorem databáze v zařízení.


## 13) Vytvoření Layoutu - Layout pro seznam poznámek activity_main.xml
```
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- RecyclerView pro seznam poznámek -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:padding="16dp" />

    <!-- FAB pro přidání nové poznámky -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fab_add_note"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignParentEnd="true"
        android:layout_margin="16dp"
        android:contentDescription="Přidat poznámku"
        android:src="@drawable/ic_add"
        app:backgroundTint="@color/primaryColor"
        app:tint="@color/white" />
</RelativeLayout>
```
`colors.xml`
```
<color name="primaryColor">#6200EE</color>
<color name="secondaryColor">#03DAC5</color>
<color name="cardBackgroundColor">#FFFFFF</color>
<color name="primaryTextColor">#000000</color>
<color name="secondaryTextColor">#757575</color>
```

## 14) Vytvoření Layoutu - 
```

```

## 15) Vytvoření Layoutu - 
```

```
