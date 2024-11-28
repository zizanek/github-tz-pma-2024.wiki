## 25) Implementace kategorie

### Layout přidávání poznámky: `dialog_add_note.xml`
```
    <!-- Label pro Spinner -->
    <TextView
        android:id="@+id/labelCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Kategorie"
        android:textSize="14sp"
        android:textColor="@color/primaryTextColor"
        android:layout_marginTop="12dp" />

    <!-- Spinner pro výběr kategorie -->
    <Spinner
        android:id="@+id/spinnerCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:spinnerMode="dropdown" />
```

### Úprava `CategoryDao.kt`
přidáme funkci `getAllCategories`, která vyhledá kategorii podle názvu

```
    // Najde kategorii podle jejího názvu
    @Query("SELECT * FROM category_table WHERE name = :name LIMIT 1")
    suspend fun getCategoryByName(name: String): Category?
    
    // Najde kategorii podle ID
    @Query("SELECT * FROM category_table WHERE id = :categoryId LIMIT 1")
    suspend fun getCategoryById(categoryId: Int): Category?

```


### Úprava `MainActivity.kt` pro načítání kategorií
Logika pro načtení kategorií z databáze do Spinneru a jejich přiřazení k poznámce.

#### Nová verze funkce `showAddNoteDialog`
```
private fun showAddNoteDialog() {
    val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
    val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
    val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
    val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)

    // Načtení kategorií z databáze a jejich zobrazení ve Spinneru
    lifecycleScope.launch {
        val categories = database.categoryDao().getAllCategories().first()  // Načteme kategorie
        val categoryNames = categories.map { it.name }  // Převedeme na seznam názvů kategorií
        val adapter = ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        spinnerCategory.adapter = adapter
    }

    val dialog = AlertDialog.Builder(this)
        .setTitle("Přidat poznámku")
        .setView(dialogView)
        .setPositiveButton("Přidat") { _, _ ->
            val title = titleEditText.text.toString()
            val content = contentEditText.text.toString()
            val selectedCategory = spinnerCategory.selectedItem.toString()  // Získáme vybranou kategorii

            // Najdeme ID vybrané kategorie
            lifecycleScope.launch {
                val category = database.categoryDao().getCategoryByName(selectedCategory)
                if (category != null) {
                    addNoteToDatabase(title, content, category.id)
                }
            }
        }
        .setNegativeButton("Zrušit", null)
        .create()

    dialog.show()
}
```
#### Nová verze funkce `addNoteToDatabase`
- musí se zde samozřejmě projevit to, že chceme k poznámce uložit i kategorii

```
private fun addNoteToDatabase(title: String, content: String, categoryId: Int) {
    lifecycleScope.launch {
        val newNote = Note(title = title, content = content, categoryId = categoryId)
        database.noteDao().insert(newNote)  // Vloží poznámku do databáze
        loadNotes()  // Aktualizuje seznam poznámek
    }
}
```

#### Načtení kategorií do databáze
do třídy `MainActivity.kt` přidáme ještě metodu `insertDefaultCategories`, která přidá do tabulky výchozí kategorie, pokud tam ještě nejsou...
```
    private fun insertDefaultCategories() {
        lifecycleScope.launch {
            val defaultCategories = listOf(
                "Osobní",
                "Práce",
                "Nápady"
            )

            for (categoryName in defaultCategories) {
                val existingCategory = database.categoryDao().getCategoryByName(categoryName)
                if (existingCategory == null) {
                    // Kategorie s tímto názvem neexistuje, vložíme ji
                    database.categoryDao().insert(Category(name = categoryName))
                }
            }
        }
    }
```

### Úprava v zobrazování poznámek
- `NoteAdapter.kt` a  `item_note.xml`

#### `item_note.xml`
- nový `TextView` pro zobrazení názvu kategorie
```
<TextView
    android:id="@+id/note_category"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Kategorie"
    android:textColor="@color/secondaryTextColor"
    android:textSize="12sp"
    android:layout_marginTop="4dp" />
```

#### `NoteAdapter.kt`
- úprava funkce `bind`, aby se k poznámce načetl název kategorie z databáze
- `lifecycleScope` je kotlinová korutinová scope (scope = oblast působnosti, rozsah působnosti) připojená k životnímu cyklu **Activity** nebo **Fragmentu** v Android aplikaci. Je poskytována knihovnou **AndroidX Lifecycle** a umožňuje bezpečně spouštět korutiny vázané na životní cyklus konkrétního komponenty.

**konstruktory**
```
private val lifecycleScope: LifecycleCoroutineScope,  // Přidán lifecycleScope
private val database: NoteHubDatabase  // Přidána instance databáze
```

**úprava uvnitř funkce `bind`**
```
            // Ověření, zda categoryId není null
            val categoryId = note.categoryId
            if (categoryId != null) {
                lifecycleScope.launch {
                    val category = database.categoryDao().getCategoryById(categoryId)
                    if (category != null) {
                        binding.noteCategory.text = category.name  // Zobrazíme název kategorie
                    } else {
                        binding.noteCategory.text = "Neznámá kategorie"
                    }
                }
            } else {
                binding.noteCategory.text = "Bez kategorie"  // Pokud není přiřazena žádná kategorie
            }
```

**celý kód souboru `NoteAdapter.kt`** - po úpravách
```
package com.example.myapp014amynotehub

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.appcompat.app.AlertDialog
import androidx.lifecycle.LifecycleCoroutineScope
import androidx.recyclerview.widget.RecyclerView
import com.example.myapp014amynotehub.databinding.ItemNoteBinding
import kotlinx.coroutines.launch

class NoteAdapter(
    private val notes: List<Note>,
    private val onDeleteClick: (Note) -> Unit,  // Funkce pro mazání poznámky
    private val onEditClick: (Note) -> Unit,    // Funkce pro editaci poznámky
    private val lifecycleScope: LifecycleCoroutineScope,  // Přidán lifecycleScope
    private val database: NoteHubDatabase  // Přidána instance databáze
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

            // Ověření, zda categoryId není null
            val categoryId = note.categoryId
            if (categoryId != null) {
                lifecycleScope.launch {
                    val category = database.categoryDao().getCategoryById(categoryId)
                    if (category != null) {
                        binding.noteCategory.text = category.name  // Zobrazíme název kategorie
                    } else {
                        binding.noteCategory.text = "Neznámá kategorie"
                    }
                }
            } else {
                binding.noteCategory.text = "Bez kategorie"  // Pokud není přiřazena žádná kategorie
            }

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

            // Kliknutí na ikonu pro editaci
            binding.iconEdit.setOnClickListener {
                onEditClick(note)  // Vyvolání funkce pro editaci poznámky
            }


        }
    }
}
```
Poznámka: **Proč se pro zobrazování kategorie použil tento přístup???**
-  Jde o práci s asynchronními operacemi
  - Načítání kategorie podle `categoryId` z databáze (Room) je asynchronní operace, protože Room funguje na pozadí.
  - Korutiny (`lifecycleScope.launch`) umožňují spouštět asynchronní operace bez blokování hlavního (UI) vlákna.
  - Bez korutin nebo jiného asynchronního přístupu by aplikace mohla zamrznout, pokud by byla databáze příliš pomalá.



#### Úprava vytvoření `NoteAdapter` v `MainActivity.kt`
- nyní ještě poslední krok a to úprava funkce `loadNotes`
- Při inicializaci `NoteAdapter` v `MainActivity` se předá `lifecycleScope` a `database`:  
```
private fun loadNotes() {
    lifecycleScope.launch {
        database.noteDao().getAllNotes().collect { notes ->
            noteAdapter = NoteAdapter(
                notes = notes,
                onDeleteClick = { note -> deleteNote(note) },
                onEditClick = { note -> editNote(note) },
                lifecycleScope = lifecycleScope,  // Předáváme lifecycleScope
                database = database  // Předáváme databázi
            )
            binding.recyclerView.adapter = noteAdapter
        }
    }
}
```

## 26) Možnost vymazat všechny záznamy ve všech tabulkách - jen pro účely testování a ladění
### Úprava `MainActivity.kt` 
- přidáme funkci `clearDatabase` a `resetAutoIncrement` 

```
private fun clearDatabase() {
    lifecycleScope.launch {
        // Smazání všech poznámek
        database.noteDao().deleteAllNotes()

        // Smazání všech kategorií
        database.categoryDao().deleteAllCategories()

        // Resetování auto-increment hodnoty
        resetAutoIncrement("note_table")
        resetAutoIncrement("category_table")
    }
}

private fun resetAutoIncrement(tableName: String) {
    lifecycleScope.launch {
        database.openHelper.writableDatabase.execSQL("DELETE FROM sqlite_sequence WHERE name = '$tableName'")
    }
}

```
### Úprava `NoteDao.kt`
```
// Vymaže všechny záznamy z tabulky
@Query("DELETE FROM note_table")
suspend fun deleteAllNotes()
```

### Úprava `CategoryDao.kt`
```
// Vymaže všechny záznamy z tabulky
@Query("DELETE FROM category_table")
suspend fun deleteAllCategories()
```

### Úprava funkce `onCreate`
- z ní budeme funkci `clearDatabase`, když to budeme potřebovat
- standartně ale necháme zakomentováno
- umístíme za inicializaci databáze

```
    // Pro účely ladění: odkomentujeme jen v případě, že chceme  vymazat tabulky a resetovat ID
    // clearDatabase()

```

