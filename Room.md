Room DB postup

## 0) příprava pro viewBinding
```
buildFeatures {
        viewBinding = true
    }
```

```
private lateinit var binding: ActivityMainBinding

binding = ActivityMainBinding.inflate(layoutInflater)
setContentView(binding.root)

```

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


## 12) Vytvoření Layoutu - Layout pro seznam poznámek activity_main.xml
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

## 13) Vytvoření Layoutu - vytvoříme **CardView** pro jednotlivé položky v seznamu (`item_note.xml`)
```
<com.google.android.material.card.MaterialCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginVertical="8dp"
    android:padding="16dp"
    app:cardElevation="4dp"
    app:cardBackgroundColor="@color/cardBackgroundColor">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <TextView
            android:id="@+id/note_title"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Název Poznámky"
            android:textColor="@color/primaryTextColor"
            android:textSize="18sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/note_content_preview"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Úryvek obsahu poznámky"
            android:maxLines="2"
            android:ellipsize="end"
            android:textColor="@color/secondaryTextColor"
            android:textSize="14sp"
            android:layout_marginTop="4dp" />

    </LinearLayout>
</com.google.android.material.card.MaterialCardView>
```

## 14) Vytvoření Adapteru pro RecyclerView (`NoteAdapter.kt`)
Implementujeme **RecyclerView Adapter**, který zobrazí seznam poznámek pomocí item_note.xml a naplníme seznam poznámkami z databáze.
Tento adapter bude řídit, jak se data z databáze zobrazí v **RecyclerView**.
 
```
package com.example.myapp014amynotehub

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.RecyclerView
import com.example.myapp014amynotehub.databinding.ItemNoteBinding

class NoteAdapter(private val notes: List<Note>) : RecyclerView.Adapter<NoteAdapter.NoteViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): NoteViewHolder {
        val binding = ItemNoteBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return NoteViewHolder(binding)
    }

    override fun getItemCount() = notes.size

    override fun onBindViewHolder(holder: NoteViewHolder, position: Int) {
        val note = notes[position]
        holder.bind(note)
    }

    class NoteViewHolder(private val binding: ItemNoteBinding) : RecyclerView.ViewHolder(binding.root) {
        fun bind(note: Note) {
            binding.noteTitle.text = note.title
            binding.noteContentPreview.text = note.content
        }
    }
}
```
## 15) Nastavení RecyclerView v MainActivity
```
package com.example.myapp014amynotehub

import android.os.Bundle
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.myapp014amynotehub.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var noteAdapter: NoteAdapter


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)


        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Inicializace RecyclerView
        binding.recyclerView.layoutManager = LinearLayoutManager(this)
        noteAdapter = NoteAdapter(getSampleNotes())
        binding.recyclerView.adapter = noteAdapter
    }

    private fun getSampleNotes(): List<Note> {
        // Testovací seznam poznámek
        return listOf(
            Note(title = "Poznámka 1", content = "Obsah první poznámky"),
            Note(title = "Poznámka 2", content = "Obsah druhé poznámky"),
            Note(title = "Poznámka 3", content = "Obsah třetí poznámky")
        )
    }

}
```
## 16)  Vytvoření instance databáze v MainActivity a naplnění DB sample daty

```
package com.example.myapp014amynotehub

import android.os.Bundle
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.myapp014amynotehub.databinding.ActivityMainBinding
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var noteAdapter: NoteAdapter
    private lateinit var database: NoteHubDatabase


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)


        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Inicializace databáze
       database = NoteHubDatabaseInstance.getDatabase(this)

        // Inicializace RecyclerView
        binding.recyclerView.layoutManager = LinearLayoutManager(this)
        //noteAdapter = NoteAdapter(getSampleNotes())

        noteAdapter = NoteAdapter(emptyList()) // Inicializace s prázdným seznamem
        binding.recyclerView.adapter = noteAdapter

        // Vložení testovacích dat
        insertSampleNotes()

        // Načtení poznámek z databáze
        loadNotes()
    }

    private fun loadNotes() {
        lifecycleScope.launch {
            database.noteDao().getAllNotes().collect { notes ->
                noteAdapter = NoteAdapter(notes)
                binding.recyclerView.adapter = noteAdapter
            }
        }
    }

    private fun insertSampleNotes() {
        lifecycleScope.launch {
            val sampleNotes = listOf(
                Note(title = "Vzorek 1", content = "Obsah první testovací poznámky"),
                Note(title = "Vzorek 2", content = "Obsah druhé testovací poznámky"),
                Note(title = "Vzorek 3", content = "Obsah třetí testovací poznámky")
            )
            sampleNotes.forEach { database.noteDao().insert(it) }
        }
    }

    /*private fun getSampleNotes(): List<Note> {
        // Testovací seznam poznámek
        return listOf(
            Note(title = "Poznámka 1", content = "Obsah první poznámky"),
            Note(title = "Poznámka 2", content = "Obsah druhé poznámky"),
            Note(title = "Poznámka 3", content = "Obsah třetí poznámky")
        )
    }*/


}
```
## 17) Nastavení onClick Listeneru na FAB v MainActivity 
```
binding.fabAddNote.setOnClickListener {
    showAddNoteDialog()
}
```
## 18) Vytvoření funkce `showAddNoteDialog`

Nejprve vytvoříme layoutový soubor `dialog_add_note.xml` ve složce res/layout

```
<?xml version="1.0" encoding="utf-8"?>

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/editTextTitle"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Název poznámky" />

    <EditText
        android:id="@+id/editTextContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Obsah poznámky"
        android:layout_marginTop="8dp" />
</LinearLayout>
```
A do MainActivity přidáme metodu `showAddNoteDialog`, která vytvoří a zobrazí tento dialog:

```
private fun showAddNoteDialog() {
    val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
    val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
    val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)

    val dialog = AlertDialog.Builder(this)
        .setTitle("Přidat poznámku")
        .setView(dialogView)
        .setPositiveButton("Přidat") { _, _ ->
            val title = titleEditText.text.toString()
            val content = contentEditText.text.toString()
            addNoteToDatabase(title, content)
        }
        .setNegativeButton("Zrušit", null)
        .create()

    dialog.show()
}
```



## 19) Vytvoření funkce `addNoteToDatabase` v `MainActivity.kt`
```
private fun addNoteToDatabase(title: String, content: String) {
    lifecycleScope.launch {
        val newNote = Note(title = title, content = content)
        database.noteDao().insert(newNote)  // Vloží poznámku do databáze
        loadNotes()  // Aktualizuje seznam poznámek
    }
}
```
## 20) Úprava layoutu `dialog_add_note.xml` pro přidání kategorií a štítků

Do souboru `dialog_add_note.xml` přidáme

```
    <!-- Label pro kategorii -->
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Kategorie"
        android:textStyle="bold"
        android:layout_marginTop="16dp" />

    <!-- Spinner pro výběr jedné kategorie -->
    <Spinner
        android:id="@+id/spinnerCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp" />

    <!-- Label pro štítky -->
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Štítky"
        android:textStyle="bold"
        android:layout_marginTop="16dp" />

    <!-- EditText pro zobrazení a spuštění MultiChoice dialogu pro štítky -->
    <EditText
        android:id="@+id/editTextTags"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Vyberte štítky"
        android:focusable="false"
        android:layout_marginTop="8dp" />
```

## 21) Nastavení Spinneru a MultiChoice dialogu pro výběr štítků pomocí metody `showAddNoteDialog`

Upravíme existující metodu `showAddNoteDialog`
- Přidáme Naplnnění **Spinneru kategoriemi** načtenými z databáze.
- Otevře **MultiChoice dialog** pro výběr více štítků po kliknutí na `editTextTags`.

**TO-DO**
```

```

## 22) Funkce pro vložení výchozích hodnot do kategorií a štítků 
V `MainActivity.kt` vytvoříme dvě funkce, `insertDefaultCategories` a `insertDefaultTags`, které zkontrolují, zda jsou tabulky `Category` a `Tag` prázdné, a pokud ano, vloží do nich výchozí hodnoty.

Do metody `onCreate` přidáme
```
 // Vložení výchozích kategorií a štítků do databáze
        insertDefaultCategories()
        insertDefaultTags()
```

a dále vložíme dvě nové metody

```
private fun insertDefaultCategories() {
        lifecycleScope.launch {
            val existingCategories = database.categoryDao().getAllCategories().first()  // Použití first() pro získání seznamu
            if (existingCategories.isEmpty()) {
                val defaultCategories = listOf(
                    Category(name = "Práce"),
                    Category(name = "Osobní"),
                    Category(name = "Nápady")
                )
                defaultCategories.forEach { database.categoryDao().insert(it) }
            }
        }
    }

    private fun insertDefaultTags() {
        lifecycleScope.launch {
            val existingTags = database.tagDao().getAllTags().first()  // Použití first() pro získání seznamu
            if (existingTags.isEmpty()) {
                val defaultTags = listOf(
                    Tag(name = "Důležité"),
                    Tag(name = "Rychlé úkoly"),
                    Tag(name = "Projekt"),
                    Tag(name = "Nápad")
                )
                defaultTags.forEach { database.tagDao().insert(it) }
            }
        }
    }
```

## 23) Funckionalita pro mazání poznámek  
V `NoteDao.kt` je nutné mít funkci pro odstranění poznámek, což máme. Ale raději se přesvědčíme.
Tato metoda využívá anotaci `@Delete`, která automaticky odstraní záznam z databáze na základě objektu `Note`, který jí předáme.

### Přidání metody pro mazání poznámky v `MainActivity.kt`
Přidáme metodu `deleteNote` do `MainActivity`, která zavolá metodu `delete` z `NoteDao` a odstraní vybranou poznámku. Pro jednoduchost použijeme kontextovou nabídku nebo dialog pro potvrzení, aby uživatel omylem nesmazal poznámku.
Tato funkce používá `lifecycleScope` pro spuštění korutiny, protože mazání dat je asynchronní operace.
```
private fun deleteNote(note: Note) {
    lifecycleScope.launch {
        database.noteDao().delete(note)  // Smazání poznámky z databáze
        loadNotes()  // Aktualizace seznamu poznámek
    }
}
```
### Úprava layoutu položky poznámky (`item_note.xml`)
Přidáme ikonky pro **editaci** a **mazání** poznámek
```
<LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal">
            <!-- Ikonka pro editaci -->
            <ImageView
                android:id="@+id/icon_edit"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:padding="8dp"
                android:src="@drawable/baseline_edit_24"
                android:contentDescription="Upravit poznámku" />
    
            <!-- Ikonka pro mazání -->
            <ImageView
                android:id="@+id/icon_delete"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:padding="8dp"
                android:src="@drawable/baseline_delete_outline_24"
                android:contentDescription="Smazat poznámku" />
        </LinearLayout>
```
### Nastavení `NoteAdapter` pro mazání poznámky
V `NoteAdapter` přidáme `OnClickListener` na ikonu pro mazání. Přidáme také metodu `onDeleteClick` jako parametr adapteru, abychom mohli přímo volat smazání poznámky z MainActivity.

Kompletní nový kód.

```
class NoteAdapter(
    private val notes: List<Note>,
    private val onDeleteClick: (Note) -> Unit  // Funkce pro mazání poznámky
) : RecyclerView.Adapter<NoteAdapter.NoteViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): NoteViewHolder {
        val binding = ItemNoteBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return NoteViewHolder(binding)
    }

    override fun getItemCount() = notes.size

    override fun onBindViewHolder(holder: NoteViewHolder, position: Int) {
        val note = notes[position]
        holder.bind(note)
    }

    inner class NoteViewHolder(private val binding: ItemNoteBinding) : RecyclerView.ViewHolder(binding.root) {

        fun bind(note: Note) {
            binding.noteTitle.text = note.title
            binding.noteContentPreview.text = note.content

            // Kliknutí na ikonu pro mazání
            binding.iconDelete.setOnClickListener {
                AlertDialog.Builder(itemView.context)
                    .setTitle("Smazat poznámku")
                    .setMessage("Opravdu chcete tuto poznámku smazat?")
                    .setPositiveButton("Ano") { _, _ ->
                        onDeleteClick(note)  // Vyvolání funkce pro mazání poznámky
                    }
                    .setNegativeButton("Ne", null)
                    .show()
            }
        }
    }
}
```
### Úprava metody `loadNotes()` v `MainActivity`

```
private fun loadNotes() {
    lifecycleScope.launch {
        database.noteDao().getAllNotes().collect { notes ->
            noteAdapter = NoteAdapter(notes, onDeleteClick = { note ->
                deleteNote(note)
            })
            binding.recyclerView.adapter = noteAdapter
        }
    }
}

```
### Úprava metody `onCreate`
```
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)


        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Inicializace databáze
        database = NoteHubDatabaseInstance.getDatabase(this)

        // Vložení výchozích kategorií a štítků do databáze
        insertDefaultCategories()
        insertDefaultTags()

        // Inicializace RecyclerView
        binding.recyclerView.layoutManager = LinearLayoutManager(this)
        //noteAdapter = NoteAdapter(getSampleNotes())

        //noteAdapter = NoteAdapter(emptyList()) // Inicializace s prázdným seznamem
        //binding.recyclerView.adapter = noteAdapter

        // Vložení testovacích dat
        //insertSampleNotes()

        // Načtení poznámek z databáze
        loadNotes()

        binding.fabAddNote.setOnClickListener {
            showAddNoteDialog()
        }
    }
```

## 24) Editace poznámek
### Do souboru `NoteAdapter.kt` přidáme na příslušná místa
```
private val onEditClick: (Note) -> Unit    // Funkce pro editaci poznámky
```

```
// Kliknutí na ikonu pro editaci
binding.iconEdit.setOnClickListener {
  onEditClick(note)  // Vyvolání funkce pro editaci poznámky
}
```
- V `NoteAdapter` se při kliknutí na ikonku editace zavolá metoda `onEditClick` s příslušnou poznámkou. Tato poznámka `(note)` je specifická pro danou položku v seznamu.
- Každá položka v seznamu má svůj vlastní objekt `Note` z pole `notes`. Když uživatel klikne na ikonku editace, tento objekt se předá jako argument metodě `onEditClick`.

**Kompletní nový kód `NoteAdapter.kt`**
```
class NoteAdapter(
    private val notes: List<Note>,
    private val onDeleteClick: (Note) -> Unit,  // Funkce pro mazání poznámky
    private val onEditClick: (Note) -> Unit    // Funkce pro editaci poznámky
) : RecyclerView.Adapter<NoteAdapter.NoteViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): NoteViewHolder {
        val binding = ItemNoteBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return NoteViewHolder(binding)
    }

    override fun getItemCount() = notes.size

    override fun onBindViewHolder(holder: NoteViewHolder, position: Int) {
        val note = notes[position]
        holder.bind(note)
    }

    inner class NoteViewHolder(private val binding: ItemNoteBinding) : RecyclerView.ViewHolder(binding.root) {

        fun bind(note: Note) {
            binding.noteTitle.text = note.title
            binding.noteContentPreview.text = note.content

            // Kliknutí na ikonu pro mazání
            binding.iconDelete.setOnClickListener {
                AlertDialog.Builder(itemView.context)
                    .setTitle("Smazat poznámku")
                    .setMessage("Opravdu chcete tuto poznámku smazat?")
                    .setPositiveButton("Ano") { _, _ ->
                        onDeleteClick(note)
                    }
                    .setNegativeButton("Ne", null)
                    .show()
            }

            // Kliknutí na ikonu pro editaci
            binding.iconEdit.setOnClickListener {
                onEditClick(note)  // Vyvolání funkce pro editaci poznámky
            }
        }
    }
}
```

### Úprava `MainActivity.kt` pro podporu editace
Do `MainActivity.kt` přidáme metodu `editNote`, která zobrazí dialog s předvyplněnými daty existující poznámky a umožní její úpravu.
```
private fun editNote(note: Note) {
    val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
    val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
    val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)

    // Předvyplnění stávajících dat poznámky
    titleEditText.setText(note.title)
    contentEditText.setText(note.content)

    val dialog = AlertDialog.Builder(this)
        .setTitle("Upravit poznámku")
        .setView(dialogView)
        .setPositiveButton("Uložit") { _, _ ->
            val updatedTitle = titleEditText.text.toString()
            val updatedContent = contentEditText.text.toString()

            // Aktualizace poznámky v databázi
            lifecycleScope.launch {
                val updatedNote = note.copy(title = updatedTitle, content = updatedContent)
                database.noteDao().update(updatedNote)  // Uloží aktualizovanou poznámku
                loadNotes()  // Načte a aktualizuje seznam poznámek
            }
        }
        .setNegativeButton("Zrušit", null)
        .create()

    dialog.show()
}
```
- V `MainActivity` je nyní metoda `editNote`, která přijímá jako parametr právě tu poznámku, kterou uživatel vybral ke změně. **Tím je zajištěno, že dialog zpracovává správnou poznámku.**
- Předané `note` obsahuje vlastnosti `title` a `content`, které se nastaví do odpovídajících polí dialogu (`EditText`). Tím je dialog vždy předvyplněn daty z poznámky, na kterou uživatel klikl.
- Když uživatel změní data v dialogu a klikne na "Uložit", vytvoří se nová instance poznámky s upravenými daty, přičemž se použije původní `id` poznámky. To zajistí, že databáze aktualizuje právě tu poznámku, kterou uživatel editoval.

**Aktualizace metody `loadNotes` pro předání metody `editNote`**
V metodě `loadNotes` upravíme inicializaci adapteru, aby kromě mazání podporoval také editaci.
```
private fun loadNotes() {
    lifecycleScope.launch {
        database.noteDao().getAllNotes().collect { notes ->
            noteAdapter = NoteAdapter(
                notes,
                onDeleteClick = { note -> deleteNote(note) },
                onEditClick = { note -> editNote(note) }
            )
            binding.recyclerView.adapter = noteAdapter
        }
    }
}
```

### kontrola, zda `NoteDao.kt` obsahuje metodu pro aktualizaci dat (měla by ji obsahovat z minulé hodiny)
```
@Dao
interface NoteDao {

    @Update
    suspend fun update(note: Note)
}
```
Souhrn - jak funguje UPDATE

**Předání správné poznámky z adapteru**
- Kliknutí na ikonku editace v `NoteAdapter` předá příslušný objekt `Note` metodě `onEditClick`.
**Vyplnění dat v dialogu**
- Metoda `editNote` zobrazí dialog s daty z předané poznámky (`note.title` a `note.content`).
**Aktualizace správné poznámky**
- Dialog upraví data a uloží aktualizovaný objekt poznámky do databáze pomocí `noteDao.update`.

## 25) XXXXXXX
```

```

## 26) XXXXXXX
```

```

## 27) XXXXXXX
```

```

## 28) XXXXXXX
```

```

## 29) XXXXXXX
```

```

## 30) XXXXXXX
```

```






